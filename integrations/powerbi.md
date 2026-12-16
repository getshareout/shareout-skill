# Power BI

Workspace platform connector (`provider: "powerbi"`, `kind: platform`): DAX on one Power BI
semantic model through the executeQueries REST API, on an Azure AD app (client credentials).
Server-side only; the page never sees the secret. Read-only by construction (executeQueries
cannot write). Docs: /integrations/powerbi/ · /es/integrations/powerbi/

## Create

By chat, MCP `add_connection` gives the person the link to the Connectors screen, where they type the
keys and press **Test**. Over the REST API:

```json
{ "name": "modelo_ventas", "kind": "platform", "provider": "powerbi",
  "config": { "workspace_id": "<Power BI workspace id>", "dataset_id": "<semantic model id>" },
  "credentials": { "type": "client_credentials",
    "data": { "tenant_id": "…", "client_id": "…", "client_secret": "…" } } }
```

Optional `config.impersonated_user` reads as that user (row-level security). **Test** first:
`POST /v1/workspaces/{id}/connections/test` runs `EVALUATE ROW("ok", 1)`.
Power BI side: the tenant must allow service principals to use the APIs and the Execute Queries
REST API, and the app must be in the model's workspace (Member/Contributor, or Viewer + Build).

One connector = one model; add one per model, no limit. Owners/admins add it, and External members when
their type has `add_connections` (Admin → Member types): theirs starts `restricted`, shared only with
them, until an admin shares it.

## Query

- Endpoint `dax.query`: body `{ dax, maxRows? }` → `{ columns, rows }`. Queries start with
  `EVALUATE` (or `DEFINE … EVALUATE`); SQL is refused. Columns drop the table (`Fecha[Mes]` → `Mes`)
  unless two would collide.
- Jobs (`query_snapshot`, `materialize`, `sheets_append`) and synced tables (`connection_query`)
  take the DAX as `query`. Use a nightly `query_snapshot` into a dataset for dashboards: a failed
  query fails the run and leaves the last good data.
- By MCP: `set_query_snapshot` `{ artifact_id, connection, queries: [{ query, dataset }], time, timezone }`
  creates that nightly copy and runs it once (`loaded`: rows per dataset); `job_id` changes it,
  `remove_query_snapshot` stops it. Try each DAX with `query_connection` first. An External member can
  do it on a connector they added when their type shows Automations. 5 new schedules per person per
  day: put a page's queries (up to 20, same model) in one copy. Synced tables refuse External members.
- Assistant: with the connector's AI switch on, `query_connection` runs DAX in `sql`.
- Limits: 100,000 rows / 1,000,000 values per query; 120 queries a minute per app.
