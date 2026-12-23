# Artifact Crew (autonomous agents)

Each artifact can run a **crew** — an autonomous agent with tools to query data, refresh snapshots, write JSON summaries, deliver to destinations, and more. Crews are triggered on a schedule, by metric-alert follow-up (`on_trigger`), from the Telegram bot (`ask_crew`), or manually via the crew API.

> **Different from in-artifact chat:** `sdk.agent` is a visitor-facing widget inside the published page. Crew runs server-side with owner-scoped tools. See [overview.md](overview.md) for visitor chat.

## Refresh → narrate → deliver

A common automation chain for warehouse-backed dashboards:

1. **Refresh (deterministic)** — a `query_snapshot` cron job runs fixed SQL against a workspace connection and writes results into `sdk.json` (or a table/dataset). No LLM; SQL lives in job config. See [../api/jobs.md](../api/jobs.md#querysnapshotconfig).
2. **Narrate (crew)** — a scheduled crew reads the refreshed json, calls `json_set` to store a summary, and uses `connection_query` for small follow-up lookups if needed.
3. **Deliver (crew or job)** — `notify_send` posts the narrative (+ optional snapshot/PDF) to Slack/Telegram/email, or a separate delivery job runs on the same schedule.

Use `query_snapshot` when SQL is stable; use crew `materialize_query` when the agent should decide what to refresh interactively.

## Data tools

### `connection_query` (read)

Query a workspace connection by name. Works for REST (`query = "GET /endpoint"`) **and** SQL warehouses like BigQuery (`query` = SQL string; pass `params.projectId` for BigQuery). Returns rows to the crew context — best for aggregates and small result sets.

A REST connection whose `baseUrl` is this instance's own origin is routed in-process (a Worker cannot fetch its own zone: 522). Runs on the **artifact owner's** per-user credentials when the connection is `per_user`, so unattended crews can query BigQuery the same way the interactive data API does.

### `materialize_query` (write)

Run a connection query and **save** results without loading every row into the conversation. Targets:

| `target.type` | Writes to |
|---------------|-----------|
| `table` | `sdk.table(name)` |
| `dataset` | `sdk.dataset(name)` |
| `json` | `sdk.json` key `name`; optional `path` merges at a field inside the key's object |

```jsonc
{
  "connection": "team_bigquery",
  "query": "SELECT * FROM `project.dataset.table` LIMIT 500",
  "params": { "projectId": "my-gcp-project" },
  "target": { "type": "json", "name": "snapshot", "path": "rows" }
}
```

### `json_set` (write)

Owner-scoped write to the artifact JSON store. Creates or replaces a key; optional `path` sets one field inside the key's object (same merge semantics as materialize json targets). Blocked when a row-level `access_policy` is active (JSON store is owner/editor-only under a policy).

Use for computed summaries, status flags, or narratives the page reads on next load.

## Delivery tools

### `notify_send` (write, always requires approval)

One-shot delivery via the shared destination layer (Slack, email, Discord, webhook). Pass a top-level `message` to send the crew's own narrative text — it is forwarded as the destination's `customMessage` (Slack `mode: "both"` attaches screenshot + link alongside the message).

```jsonc
{
  "destination": "slack",
  "message": "*Daily summary*\nRevenue up 12% vs yesterday.",
  "source": {
    "connection": "acme_snowflake",
    "query": "SELECT SUM(amount) FROM orders WHERE day = CURRENT_DATE",
    "asOf": "2026-06-22"
  },
  "config": {
    "connection": "team",
    "channelId": "C0123456789",
    "mode": "both"
  }
}
```

**Always pass `source`** when delivering data-derived numbers — `{ connection|label, query, asOf, tables?, columns?, filters? }`. A compact attribution footer is appended (`_Source: … · as of …_` plus Tables/Columns/Filters lines or a clipped one-line query) so recipients can trace where the figures came from. State the source + as-of in your narrative too. See [patterns/data-provenance.md](../patterns/data-provenance.md).

### `scheduled_job_create` (write)

Create a recurring delivery job (`POST /v1/jobs` under the hood). Config shapes match [../api/jobs.md](../api/jobs.md).

## Collaboration tools

### `comment_create` (write)

Post a comment on the artifact. Requires comments enabled and owner/editor identity.
`content` is Markdown (bold, lists, links render in the Comments panel and Home).

### `action_item_create` / `action_item_list` (write / read)

Create or list **action items** — comments assigned to a workspace member or collaborator with an optional due date. The assignee is notified by email and Telegram. See [../sdk/comments.md](../sdk/comments.md#action-items).

## REST API

All routes live under the artifact's data API and are for **the page's owner** (owner's
`Authorization: Bearer so_…` token or session) **and the workspace's owners and admins who can open
the page** — never the page's editors: the crew acts with the page owner's data scope and no author
cap, so defining, changing, running or reading it stays with them; others get `403`. A workspace
owner or admin who can't open the page (a member's private page) gets its status only: `GET /crew`
(id, name, model, status, times), `GET /crew/runs` (without `input_json` or `result_text`),
`GET /crew/triggers` (without `condition_json`), pausing a trigger (`PATCH /crew/triggers/{id}`
with exactly `{ "enabled": false }`), `DELETE /crew/triggers/{id}` and `DELETE /crew`; anything else
answers `403`. In Admin → AI tasks
(`PATCH /v1/workspaces/{id}/automations/{triggerId}`), an admin who can't open the page (a private
page) only pauses it (`enabled: false`), runs or deletes it. Responses use the data envelope
`{ "success": true, "data": … }`. One crew per artifact.

| Method | Path | Notes |
|--------|------|-------|
| GET | `/v1/data/{id}/crew` | `{ crew, grants[] }`; `404` if none defined. A paused crew's `crew.paused_reason` says why it can't run now: `owner_left`, `owner_external` or `page_moved` (null when nothing stops it). `crew.flow`: what it reads, does and delivers (below), or null |
| DELETE | `/v1/data/{id}/crew` | Delete the crew and its grants, triggers, runs and approvals (`404` if none) |
| POST | `/v1/data/{id}/crew/define` | Create or replace the crew (upsert). Body below. Grants are rewritten from `tools` |
| PATCH | `/v1/data/{id}/crew` | Update only the fields sent (same body as define); grants kept unless `tools` is sent. `404` if none defined. `{ "status": "active" }` turns a paused or disabled crew back on in the page's workspace now, as the page's owner now (`409 AI_TASK_OWNER_NOT_MEMBER` while that owner isn't a full member there). SDK: `sdk.crew.update({...})` |
| POST | `/v1/data/{id}/crew/run` | `{ "input": "…" }` (optional). Streams **SSE** events: `run_start`, `reasoning`, `tool_call`, `tool_result`, `finish`, `error`, `done` (plus a `{ "type": "ping" }` keep-alive every 20 s while quiet: skip it). The run executes on the server and goes on if the client leaves. `429 CONCURRENCY_LIMIT` when the owner is at their cap or this crew already has a run going; `503 CREW_RUNS_UNAVAILABLE` on an instance without the `CREW_RUNS` binding |
| GET | `/v1/data/{id}/crew/runs` | Last 20 runs |
| GET | `/v1/data/{id}/crew/runs/{runId}` | `{ run, events[] }` |
| GET | `/v1/data/{id}/crew/runs/{runId}/stream` | While the run is going: its steps so far, then live until it ends (same events as `/crew/run`) — reattach with it after a dropped connection. After: replays the stored events as SSE |
| GET / POST | `/v1/data/{id}/crew/triggers` | List / create a trigger |
| PATCH / DELETE | `/v1/data/{id}/crew/triggers/{triggerId}` | Update (`enabled`, `cron`, `eventType`) / delete |
| GET | `/v1/data/{id}/crew/approvals?status=pending` | Pending write-tool approvals |
| POST | `/v1/data/{id}/crew/approvals/{approvalId}/reject` | Reject it: works from anywhere (a person's session, an API token, the page's own code) |
| POST | `/v1/data/{id}/crew/approvals/{approvalId}/approve` | Approve (executes the tool) — only a person: a signed-in session approves; an API token or the page's own access token gets `409 NEEDS_TAP` with the person's one-tap link in `redirect_url` (they open it, see exactly what runs, and tap Confirm, signed in). `sdk.crew.approvals.approve(id)` from the page opens that link in a new tab (call it from a click) and resolves `{ status: 'needs_tap', link }` |

```jsonc
// POST /v1/data/{id}/crew/define
{
  "name": "Daily narrator",
  "instructions": "Read json key `snapshot`, write a 3-line summary to `summary`, then notify Slack.",
  "model": "<optional; unsupported values fall back to the default>",
  "maxIterations": 8,                 // optional; 1–40 (or the plan cap), default 8, else 400
  "maxTokensPerCall": 4096,           // optional; 256–16384, default 4096, else 400
  "runBudgetMicroUsd": 200000,        // optional
  "maxRuntimeMs": 240000,             // optional; every run however it starts, 5000–600000 (default 300000 = 5 min), else 400
  "tools": {
    "read":  ["json_get", "table_query", "connection_query"],
    "write": ["json_set", "notify_send"],
    "approval": { "json_set": "never" },   // never | always | whenPublic
    "limits": { "connection_query": { "maxRows": 500, "maxCalls": 5 } }   // maxRows/maxCalls/maxBytes/maxResults
  },
  "flow": {                           // always send it: what it reads, does and delivers (below); null = ShareOut writes it
    "sources": [{ "kind": "page", "label": "Sales snapshot" }],
    "steps":   [{ "verb": "read" }, { "verb": "summarize", "label": "Three lines" }],
    "outputs": [{ "kind": "page_update", "label": "Summary" }, { "kind": "slack", "label": "#sales" }]
  }
}
```

**`flow` — always send it.** The Agents page draws it so people understand the task at a glance
(what it reads → what it does → what it delivers). Fixed lists: `sources[].kind` `page` `table` `file`
`folder` `connection` `knowledge` `web` `email_in` `people`; `steps[].verb` `investigate` `search` `read`
`analyze` `compare` `verify` `summarize` `write` `decide` `notify`; `outputs[].kind` `page_update` `rows`
`file` `email` `slack` `message` `task` `comment` `alert`. Up to 8 items a list, at least one step and one
output; labels 1–80 characters, plain words naming the real page, table, source, team or channel, never an
email address; optional `ref` (an id or name, no spaces). Anything else is `400` with `param` (e.g.
`flow.outputs[0].kind`). Yours stays until you send another; without one, ShareOut writes it in the
background from the instructions with a small model (`by: "ai"`, on the workspace AI budget) and again
when the instructions change — so when you change `instructions`, send the new `flow` with them.
Details: [team/api.md](../team/api.md#an-agents-flow).

Tool names — read: `table_query`, `table_schema`, `json_get`, `file_list`, `file_read`,
`web_search`, `connection_query`, `action_item_list`, `workspace_artifacts` (list the workspace's artifacts the owner can open), `workspace_data_read` (another artifact in the same workspace, in-process: `artifact_id` alone lists its tables, datasets and files; then a JSON key, a table or dataset by name, or a text file by path; a name that is not there is an error naming it; for totals, counts and rankings over a table, dataset or CSV file pass `aggregate` `{count?, sum?, group_by?}` and optionally `date_range` `{column, from?, to?}`, both days included: ShareOut works out `{count, sum, groups}` over every row the owner may read, so never have the crew add rows up itself; have it report `rows_without_date`, `rows_without_amount`, `rows_left_out` and `possible_total_rows` when they come), `knowledge_search` (cited passages from workspace Knowledge, as the crew owner). Write: `json_set`, `table_insert`,
`table_update`, `comment_create`, `action_item_create`, `email_send`, `materialize_query`,
`scheduled_job_create`, `notify_send`, `pilot_verify`. Unknown names, or a name listed under
the wrong mode, are ignored silently — check `grants` in `GET /crew` after defining.

The table tools (`table_query`, `table_schema`, `table_insert`, `table_update`, `workspace_data_read`,
`materialize_query` into a table) follow the table rule of a page's `/tables` routes, as the crew's
owner: a table a page shares restricted to chosen people ([workspace tables](../team/workspace-tables.md#who-can-use-a-table))
is read only when the owner may read it and written only with Can edit — otherwise it answers like a
missing table (`Table "…" not found`, not listed by `table_schema`), or says it is read-only for them.
Other tables and JSON keys read as before.

The task also reads with its owner's **row-level access policy** — on its own page and with
`workspace_data_read` on another: the rows that page's own reads give the owner (every row for the
page's owner and its owner/editor collaborators; the page's `access_policy` for anyone else, whose
JSON store is then closed to them). Condition triggers count the same rows. `pilot_verify` drives a
page through a session that reads every row, so it refuses a page whose row-level access policy
limits the task's owner (`{ success: false, error }`), and a task whose owner has no sign-in address
(an agent token's account) checks only pages that owner owns.

`email_send` (and every artifact email: scheduled jobs, `sdk.email`) sends one message per recipient with an unsubscribe footer link and RFC 8058 `List-Unsubscribe` / `List-Unsubscribe-Post` headers. A recipient who unsubscribes is stored per artifact (`artifact_email_optouts`), skipped on later sends, and reported back as `skipped_opted_out`; the owner can list them with `GET /v1/data/{id}/email/optouts`. The unsubscribe page is Spanish (es-AR) for Spanish workspaces, English otherwise, and can opt back in.

Every artifact email (`email_send`, scheduled jobs, templates, `sdk.email`) is sent inside ShareOut's email layout (logo, card, footer). Write only the message as an HTML fragment with inline `style=""`; a full document is reduced to its `<body>`, and `<style>` / `<script>` blocks are dropped.

Crew emails (`email_send`, and `notify_send` to email) also carry a "Sent automatically by the AI agent «crew name» from <artifact>" footer linking the artifact. Repeat guard: the same subject to the same recipient from the same artifact goes out at most once per 12 h; repeats are skipped and `email_send` returns them as `skipped_already_sent` (all recipients repeats → `{ error: "This email was already sent to these recipients in the last 12 hours" }`). Vary the subject (e.g. include the date) when a crew legitimately emails the same person twice a day.

**Ending a run.** Every run ends with the built-in `finish` tool: `summary` (required), `status` (`complete` | `blocked`), `nextRunInHours` (optional), and `nothing_to_report` (optional boolean). `nothing_to_report: true` = the run found nothing new: it sends no email or message, nobody gets the "your agent finished" notice, and the run still keeps its summary (`result_text`). `status: "blocked"` = it could not do the task: it emails nobody it reports to, and its owner is told (a blocked run is never quiet). A run that fails (error, timeout, out of budget) tells its owner and the workspace's internal owners/admins with full access; never the report's recipients, never External or limited members. For a report that should stay quiet on empty days, put this sentence in the crew's instructions: *If there is nothing new to report, don't send any email or message: call finish with nothing_to_report: true and a one-line summary.*

Who it runs as: a crew acts as its page's owner at the time it was defined, and only while that person is a full member of the crew's workspace and the page is still in it. Checked fresh at the start of every run, before an approved action runs and by `file_list` / `file_read`: when its owner was removed or made an External member, or its page was published into another workspace, the run ends `error` and the crew is **paused** (`status: "paused"`, its pending approvals cancelled, an `agent.pause` entry in the Activity log). Removing a member pauses their crews in that workspace (their pages go to the admin; the crews are never re-owned silently). Turn it back on with `PATCH /crew { "status": "active" }`. A crew switched off with Delete agent in Home is `status: "disabled"` and stays off: define, edits, re-sending the same trigger and republishing its `flows/*.json` never turn it on; that same PATCH does, and so does adding or enabling a trigger, or a new `cron` on an enabled one, by someone who manages the crew.

Step limit: a run that uses all its steps (`maxIterations`) ends with `termination_reason: "max_iterations"`. Its `status` is `error` when it saved and sent nothing, and `done` when it saved or sent something or left an action for a person (an approval, a draft, a send in 10 minutes). Reads and failed writes don't count. Nothing runs it again on its own. Runs that ended before this rule keep the `status` they had.

Workspace AI budget: crews bill the workspace. When its monthly AI budget (Admin → Billing) is reached, the run ends with `terminationReason: "workspace_budget"` until the budget is raised or the next UTC month.

Where runs happen: every run — Run now, `/crew/run`, schedules, conditions, events, `ask_crew`, alert follow-ups — executes in its crew's own Durable Object (one per crew), never inside the request, `waitUntil` or hourly cron that started it, under one wall-clock cap (`maxRuntimeMs`: 5 min unless set, at most 10; checked between model turns; a run still going 12 min in is stopped and ends `timeout`). A crew runs one run at a time; different crews run in parallel. `ask_crew`, a metric alert's crew follow-up and the assistant's "run this agent now" wait up to 25 s for the outcome; a longer run goes on and its result lands in the crew's runs (no summary is posted back then).

Concurrency: an owner runs one crew at a time by default (`plan_crew_limits.max_concurrent_runs`, or 1 without a row). An **event** trigger that fires while the owner (or the crew) is busy is not dropped: it is queued (`crew_runs.status = 'queued'`, max 20 per owner, 24 h) and starts, oldest first, as soon as one of the owner's runs ends, or at the next hourly tick. A run a server restart (a deploy) cut off is closed by its object the next time it wakes, or reaped 20 minutes after it started at the next dispatch or tick, and frees the slot: one that started on its own (event, cron, condition) and hadn't called a tool yet is re-queued once under the same run id (a cron run keeps its trigger for `nextRunInHours`); any other ends `terminationReason: "interrupted"` with a note to run it again. Live reattach (`/crew/runs/{runId}/stream`) sends tool steps as the run's record keeps them (secret-looking keys `[redacted]`, size capped); only the caller that started the run gets them raw. Cron and condition triggers that find the owner busy stay due and start as soon as one of the owner's runs ends, or at an hourly tick, for 6 h.

Triggers (`POST /crew/triggers`):

```jsonc
{ "kind": "cron", "cron": "0 9 * * 1-5" }                     // hourly-granular worker cron
{ "kind": "event", "eventType": "table.row.inserted" }          // a row added on this page (one run a minute at most)
{ "kind": "condition", "condition": {                           // checked hourly
    "predicate": { "table": "orders", "where": { "status": "late" }, "op": "gt", "value": 5 },
    "cooldownSeconds": 86400 } }
```

Any other event — a WhatsApp/Telegram/Slack/email message, a row changed or deleted, a file, a webhook call — starts a crew through a workspace trigger: [triggers.md](triggers.md). Crew triggers are stored there too (same ids).

There is no crew catalog/template endpoint; define each crew per artifact.

## Permissions & limits

- Crew tools run with **owner** identity (`principal.ownerId`) for data writes and warehouse queries.
- Write tools may require owner approval when the artifact is public (`whenPublic`) or always (`notify_send`).
- Sends to other people (`email_send`, `notify_send`, `scheduled_job_create`) follow the scheduled-send rule: the page's owner and editors, or an admin on a page the whole team opens in full. If anyone else changes the crew or runs it with their own text, its sends wait for approval (saving answers with `notice`: tell the person). An alert (`on_trigger.crew`) or an event trigger for a crew that sends is refused for them, and so is approving a send. A trigger always belongs to the signed-in person who creates it; in one someone else set up (an alert that starts the crew too), a person who can't send for the page only turns it on or off or changes the time of an existing schedule; any other field is refused.
- Feature flag `ai.crew` must be enabled for the workspace. See [../api/features.md](../api/features.md).
- Per-user connectors work for crew warehouse queries; scheduled `materialize`/`query_snapshot` jobs still need shared connectors or owner-linked credentials.

## Related

- [triggers.md](triggers.md) — start a crew on a message, row, file or webhook; dry-run; why an event did or didn't start it
- [../api/jobs.md](../api/jobs.md) — `query_snapshot`, event triggers, delivery configs
- [../api/destinations.md](../api/destinations.md) — destination layer shared by jobs and crew
- [../integrations/slack.md](../integrations/slack.md) — Slack delivery from `notify_send`
- [telegram.md](telegram.md) — `ask_crew` from Telegram
