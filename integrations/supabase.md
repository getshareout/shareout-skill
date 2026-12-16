# Working with Supabase

Workspace platform connector (`provider: "supabase"`, `kind: platform`). Reads are SQL through
Supabase's Management API read-only endpoint, as `supabase_read_only_user`: queries never write,
whatever the token allows. The one write path is the **`table_export` job**: it copies one of a
page's own tables into a Supabase table, so Power BI, Metabase or any SQL client reads what people
enter in ShareOut. Pages, the assistant and `sdk.platform.execute` stay read-only.
Docs: /integrations/supabase/ · /es/integrations/supabase/

Connect and query: [databases-and-storage.md](databases-and-storage.md) (`project_ref` config,
`sql.query`, `maxRows` ≤ 10 000).

## "People load data in ShareOut, it lands in Supabase" — the recipe

Typical ask: a master-data page (maestro de datos), an editable list, a form whose rows a report
reads from the database. Do it in this order; each step names who can do it.

1. **Connection** (workspace owner/admin, or an External member allowed to add sources).
   Supabase PAT from **Account → Access Tokens**, scoped to the project, with
   **Database → Read and write**. The person types it on the Connectors screen
   (MCP `add_connection` gives the link; developers: `POST /v1/workspaces/{id}/connections`) and
   presses **Test**. A read-only token works for queries but every copy fails with
   *This token cannot write to that project*.
2. **The page** (anyone who can create pages). A page table with declared fields and a grid.
   `write: "collaborator"` limits writing to the owner and people with Can edit on the page;
   share it as Can edit with whoever loads data. The declared `type`s become column types.

   ```html
   <script type="shareout/manifest">
   { "version": "2.0", "sources": { "tables": { "items": {
       "write": "collaborator",
       "schema": [
         { "name": "id", "type": "string", "primary": true },
         { "name": "codigo", "type": "string" },
         { "name": "valor", "type": "number" },
         { "name": "activo", "type": "boolean" },
         { "name": "valid_from", "type": "date" }
       ] } } } }
   </script>
   <div id="grid"></div>
   <script>
     const sdk = await ShareOut.create();
     const me = await sdk.me();
     await sdk.grid('items', { editable: me.canEdit }).render('#grid');
   </script>
   ```

3. **Allow writing** (workspace owner/admin only). Choose the schemas ShareOut may write to.
   - MCP `set_supabase_write_access` `{ workspace_id, connection, schemas: ["reporting"] }`:
     first call returns a `confirm_token`, repeat with it to apply. `[]` turns writing off (no token).
   - REST `PATCH /v1/workspaces/{id}/connections/{connId}` `{ "write_schemas": ["reporting"] }`
     (admin only, Supabase only, ≤ 20, audited). System schemas (`auth`, `storage`, `realtime`,
     `vault`, `cron`, `net`, `extensions`, `graphql*`, `pgbouncer`, `supabase_*`, `pg_*`,
     `information_schema`) → 400.
   - UI: Connectors → the Supabase card → **Read-only** / **Writes to …**.
   - The connection list answers `writeSchemas` on Supabase connections.
4. **Give the job owner "Can use and write"** on the connection (a data-source access level, see
   [../team/workspace-connections.md](../team/workspace-connections.md)).
5. **Create the copy** (page owner or editor).
   - MCP `set_table_export` `{ artifact_id, table, connection, target: "reporting.items" }`,
     optional `how_often` (`hourly` default · `daily` · `weekdays` · `weekly`), `time` (HH:MM),
     `timezone`, `mode`, `allow_empty`, `types`, `job_id` (change an existing copy),
     `run_now` (default true). It runs once right away and returns the write step; a new copy
     whose first run fails is deleted again and the reason returned.
   - Web assistant: same tool, the person confirms on a card.
   - REST: `POST /v1/jobs` with `action: "table_export"` ([../api/jobs.md](../api/jobs.md#tableexportconfig)).
   - Stop: MCP `remove_table_export` `{ artifact_id, job_id }` or `DELETE /v1/jobs/{id}`. The
     Supabase table keeps its rows.
6. **Reports**: point Power BI at `schema.table`. A non-`postgres` reader needs
   `grant usage on schema s to r; grant select on s.t to r;` once, in Supabase.

## What a run does

- Reads the page table's rows and the declared schema from the live page's manifest.
- Target missing → `create schema if not exists`, `create table` with `id text primary key`,
  `created_at timestamptz`, `updated_at timestamptz`, one column per field, `_synced_at
  timestamptz not null default now()`, then revokes all from `anon` and `authenticated` (closed to
  the Data API), and the table comment ending in `[shareout:<artifact_id>/<table>]`. Plain
  `create table`: a table that appeared meanwhile makes the run fail, never adopted.
- `id` = the row's own ShareOut key (`artifact_rows.id`), not a page field named `id`, so it never
  repeats. A mirror copy stops if any page row can't be read.
- Target exists without that marker → refused: *X already exists and is not this page table's
  copy…*. ShareOut never writes to a table it did not create. To adopt one, its comment must end
  with the marker.
- New fields → `alter table … add column if not exists`. Never drops, renames or retypes.
- Upserts every row on `id` in ~1 MB batches (`jsonb_populate_recordset`), sets `_synced_at`.
- `mode: "mirror"` (default), after every batch succeeded → deletes ids no longer on the page.
  `"upsert"` never deletes.
- Empty guard: page table empty, copy has rows, `allowEmpty` not set → refused, nothing written.
- Steps: `read` `{ table, rowCount }`, `write` `{ target, rows, upserted, deleted, created,
  addedColumns, skippedFields }`. Data access is logged (`surface: automation`).

Column names: snake_case of the field (`createdAt` → `created_at`, `Fecha alta` → `fecha_alta`,
accents dropped, a leading digit gets `f_`, ≤ 63 chars). Two fields that land on the same
name → the later one is skipped and listed in `skippedFields`.

Types: manifest `string` → `text`, `number` → `numeric`, `integer`, `boolean`, `date`,
`datetime`/`timestamp` → `timestamptz`, `object`/`array`/`json` → `jsonb`; undeclared fields are
inferred from values; `types` overrides (new columns only). `''` → `null` outside text columns;
`"sí"/"si"/"yes"/"true"/"1"` → `true`; `"12,5"` → `12.5`.

## Rules (checked on save and on every run)

- `connection` is a Supabase workspace connection; `target`'s schema is in its `write_schemas`.
- The job owner has **Can use and write** on it and can read the whole page table.
- The copy-audience rule applies (data from a source with chosen tables can't leave to "the
  database table X").
- Schedules run at most hourly (top of the hour). Default `0 * * * *`.

## Errors

| Message | Cause → fix |
|---|---|
| `table_export requires target as "schema.table" in lower case (letters, digits, _)` | Bad `target`. |
| `table_export copies into Supabase connections` | `connection` is not Supabase. |
| `ShareOut may not write to the schema "X" through "conn"…` | Step 3. |
| `This job's owner needs "Can use and write" on the data source "conn"…` | Step 4. |
| `This token cannot write to that project: it needs Database "Read and write"` | New PAT with write. |
| `Supabase rejected the access token` / `No Supabase project with that ref` | Reconnect / fix `project_ref`. |
| `… already exists and is not this page table's copy…` | Other target, or add the marker. |
| `The page table "X" has no rows but S.T has N: not emptying it…` | Load rows or `allowEmpty`. |
| Postgres cast error (`invalid input syntax for type …`) | A cell doesn't fit its column; nothing was deleted. Fix the cell or set `types`. |
