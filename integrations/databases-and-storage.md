# Amazon S3, Supabase, Amazon Redshift, Amazon Aurora, PostgreSQL

Five workspace platform connectors (`kind: platform`). All run server-side —
the page never sees a key. Admins add them in **Connectors** (Home) or with the API below;
**Test** works before saving (`POST /v1/workspaces/{id}/connections/test`).

| Provider id | Reaches | Auth | Endpoints |
|---|---|---|---|
| `s3` | One S3 bucket (or S3-compatible: R2, MinIO) | IAM access key | `objects.list`, `objects.get`, `objects.presign` |
| `supabase` | One Supabase project's Postgres | Supabase access token | `sql.query` (read-only, enforced by Supabase) |
| `redshift` | Redshift Serverless workgroup or provisioned cluster | IAM access key | `sql.query` (Redshift Data API) |
| `aurora` | Aurora PostgreSQL / MySQL cluster | IAM access key + Secrets Manager secret | `sql.query` (RDS Data API) |
| `postgresql` | Amazon RDS for PostgreSQL or any Postgres reachable from the internet | Database user + password (`basic_auth`) | `sql.query` (verified TLS, read-only transaction) |

`postgresql` connects only over TLS whose certificate chains to a public CA or Amazon RDS's and
names the host given (`config.host`: the endpoint, e.g. `….rds.amazonaws.com`, never an IP);
nothing skips that check. The database must be reachable from the internet (RDS: Publicly
accessible + security group open), from no fixed address. Supabase hosts are refused: use
`supabase`. Errors: `POSTGRES_TLS_UNVERIFIED`, `POSTGRES_TLS_REQUIRED`, `POSTGRES_LOGIN_FAILED`,
`POSTGRES_UNREACHABLE`, `POSTGRES_HOST_NOT_ALLOWED`, `POSTGRES_UNAVAILABLE` (server without the
Postgres container). Plain RDS for MySQL is not supported.

All five connectors are **read-only**. S3 has no write endpoint; Supabase runs as
`supabase_read_only_user`. (The one write into Supabase is the `table_export` job, which copies a
page table into schemas an admin allowed: [supabase.md](supabase.md).) For Redshift and Aurora the database user is the boundary —
give the connector a read-only login. From pages, `sql.query` on a workspace connector shared
with the team also runs one read-only statement per call (a single `SELECT` or `WITH … SELECT`);
anything else answers `403 READ_ONLY_REQUIRED`.

## Create (API)

`credentials.type: "aws_access_key"` → `data: { access_key_id, secret_access_key, session_token? }`.
PostgreSQL uses `credentials.type: "basic_auth"` → `data: { username, password }`, with `config: { host, port?, database }`.
Supabase uses `credentials.type: "oauth"` → `data: { access_token: "sbp_…" }`.

```json
{ "name": "exports", "kind": "platform", "provider": "s3",
  "config": { "bucket": "acme-exports", "region": "us-east-1", "prefix": "exports/" },
  "credentials": { "type": "aws_access_key", "data": { "access_key_id": "AKIA…", "secret_access_key": "…" } } }
```

| Provider | `config` |
|---|---|
| `s3` | `bucket`, `region` · optional `prefix` (locks the connector to that folder), `endpoint` (https S3-compatible URL; `region` then optional) |
| `supabase` | `project_ref` — the 20-char ref, the project URL, a dashboard URL or a pooler connection string all work |
| `redshift` | `region`, `database`, and **one of** `workgroup_name` (Serverless) or `cluster_identifier` (provisioned; also needs `db_user` or `secret_arn`) |
| `aurora` | `resource_arn` (cluster ARN — the region is read from it), `secret_arn`, `database` · optional `schema` |

IAM permissions: S3 → `s3:ListBucket` + `s3:GetObject` on the bucket. Redshift →
`redshift-data:*` plus `redshift-serverless:GetCredentials` / `redshift:GetClusterCredentials`
or `secretsmanager:GetSecretValue`. Aurora → `rds-data:ExecuteStatement` +
`secretsmanager:GetSecretValue` on the secret, and the cluster's Data API turned on.

## Query from an artifact

```javascript
const sdk = await ShareOut.create();
const conns = await sdk.platform.connections();
const wh = conns.find((c) => c.name === 'warehouse');

// Supabase, Redshift, Aurora, PostgreSQL — same call, same shape: { columns, rows }
const { data } = await sdk.platform.execute('redshift', 'sql.query', {
  connectionId: wh.id,
  params: { body: { sql: 'select region, sum(revenue) as revenue from sales group by 1', maxRows: 5000 } },
});
data.rows; // [{ region: 'EU', revenue: 1200.5 }, …]
```

`sql.query` body: `sql` (required), `maxRows` (≤ 10 000), `timeoutMs` (Redshift, ≤ 120 000).
Numerics come back as numbers. Row-level access policies apply as for Snowflake: a scoped
viewer can only run queries declared in `access_policy.queries` (see [../core/access-policy.md](../core/access-policy.md#data-platform-snowflake--bigquery)).

```javascript
const s3 = sdk.platform.provider('s3');
const ls = await s3.execute('objects.list', { connectionId, params: { queryParams: { prefix: 'exports/' } } });
// ls.data → { objects: [{ key, size, lastModified, etag }], prefixes: ['exports/2026/'], isTruncated, nextContinuationToken }

const f = await s3.execute('objects.get', { connectionId, params: { queryParams: { key: 'exports/orders.csv' } } });
// CSV → f.data.rows (header-keyed strings) · JSON → f.data.data · text → f.data.text

const dl = await s3.execute('objects.presign', { connectionId, params: { body: { key: 'reports/q3.pdf', expiresIn: 900 } } });
// dl.data.url — signed GET, ≤ 3600 s; use for files over 10 MB or binary (parquet, images, PDFs)
```

`objects.get` reads up to **10 MB** and only CSV/JSON/text (inferred from the extension,
or force `format: 'csv' | 'json' | 'text'`). Anything else → `415`, too big → `413`; both
point you at `objects.presign`. A key or prefix outside the connector's `prefix` → `403
PREFIX_FORBIDDEN`. `objects.list` and `objects.get` are cached (60 s / 300 s).

## Live data for viewers who can't use the source

A free `sql.query` from a page runs as **the person viewing it**: it works only for viewers who can
use the source ([../team/data-source-access.md](../team/data-source-access.md)). For a portal whose
viewers can't use the source, keep reading live through the page's **saved queries**:

1. Declare each query the page runs in `access_policy.queries` (the author must be able to use the
   source; an External member counts).
2. An owner or admin turns on the source's switch **Pages can show the results of their saved
   queries** (`declared_queries_for_all`, `set_data_source_access`).
3. Every viewer of the page then sees those queries' results, live from the source. Nobody can send
   their own SQL.

With no per-row rules, the policy is just the queries (`default: "allow"`, `rules: []`; `field` is
any plain column name and is not used):

```json
"access_policy": {
  "version": 1, "field": "id", "default": "allow", "rules": [],
  "queries": {
    "ventas_mes": { "connection": "conn_…", "provider": "supabase", "endpoint": "sql.query",
      "params": { "body": { "sql": "select mes, sum(total) as total from ventas group by 1" } } }
  }
}
```

```javascript
const { data } = await sdk.platform.provider('supabase').execute('sql.query', { query: 'ventas_mes' });
```

No ShareOut dataset or extra job is needed when the source is already modelled (a Supabase table
filled by the team's own job). `sql.query` returns up to 10 000 rows per call (`maxRows`),
`timeoutMs` ≤ 120 000, 60 calls/min and 5/s per connection: aggregate in SQL.

A copy (`sdk.connection(name).materialize({ to: 'dataset:…' \| 'table:…' })` on a
[scheduled job](../api/jobs.md), read with `sdk.dataset()` / `sdk.table()`) is still the choice for
public links or very heavy queries: viewers read the copy, never the source. Tables hold 100 000
rows (1 000 per read), a dataset file up to 500 MB, hourly is the finest refresh.

## Workspace assistant, crews, scheduled jobs

With **AI** switched on for the connector (Connectors card → AI checkbox, or `set_connection_ai` over MCP; owners and admins):

- `query_connection` runs read-only `SELECT`s on `supabase`, `redshift` and `aurora` like Snowflake/BigQuery.
- On `s3`, MCP `list_storage_files` (`prefix`) lists folders and `read_storage_file` (`key`) reads one file;
  the web assistant does both with `browse_storage`.
- `list_connections` reports `queryable` (SQL) and `files` (S3) per connector.

Crews, materialize and scheduled snapshots use `queryConnectionAny`, which accepts the
three SQL providers by name.

The same three tools are on the MCP connector (`{origin}/mcp`), so Claude, ChatGPT and
other MCP clients signed in as a workspace member get the same read-only access, under
the same AI switch — see [mcp-connector.md](mcp-connector.md).
