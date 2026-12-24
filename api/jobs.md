# REST API: Jobs

Scheduled and event-driven tasks for email, webhooks, Slack, Discord, and HTTP triggers.

## Endpoints

```http
POST   /v1/jobs              # Create job
GET    /v1/jobs              # List your jobs (add ?artifact_id=… for one artifact)
GET    /v1/jobs/{id}         # Get job
PATCH  /v1/jobs/{id}         # Update job (enable/pause, schedule, config, title, description)
DELETE /v1/jobs/{id}         # Delete job
POST   /v1/jobs/{id}/run     # Manual trigger
GET    /v1/jobs/{id}/logs    # Recent execution logs (status, error, duration)
```

**Automations follow their page.** A job is managed — seen with its runs and logs, paused, run or
deleted by id — by its creator, the page's editors (its owner, and members of its workspace who are
editor collaborators or whom the page or its folder is shared with to edit; never someone outside the
workspace — a client's or a guest's share, an email invite) and the
workspace's owners and admins; the same rule as metric alerts. **Changing** it (`config` — where it
sends and what it reads —, `schedule`, `title`, `description`) is for its creator and for admins who
can open its page; the page's other editors may only send `enabled` (pause/resume), and an admin who
can't open the page (a private page) only `enabled: false`. Anything else is `403 FORBIDDEN` with the
reason; Admin → Schedules (`PATCH /v1/workspaces/{id}/schedules/{jobId}`) follows the same rule.
`GET /v1/jobs?artifact_id=…`
follows it: those people see the page's **shared** schedules plus their own personal deliveries;
other people's personal subscriptions (a Slack DM, an email to their own address, their own linked
Telegram) stay hidden. Anyone else sees only their own (the search palette too). Without
`artifact_id` you get your own jobs, optionally narrowed with `?workspace_id=`. An admin who
changes someone else's job's `config` can point it only at data they can use themselves (the job
keeps reading as its creator).
**Who may schedule a page** — one rule, checked on create, on turning a job back on, on every run and
on "send now" (`POST /v1/artifacts/{id}/deliver`):

| Person | May schedule |
|--------|--------------|
| The page's owner and the people added to it as editors (collaborators with role `editor`) | Any action, to anyone, with what the page shows |
| A workspace owner or admin who can open the page | Sends (`email`, `slack`, `telegram`, `discord`, `webhook`) to anyone. On a page that isn't open to the whole workspace (private, or in a restricted folder), filters rows or shares a restricted table, other people get the message with the link, not the PDF, image, page HTML (`includeArtifactContent`) or data, even when they edit the page through a share (directly, a group or a folder). To themselves nothing changes, except that a page that filters rows or shares a restricted table is never rendered (PDF, CSV, image) for them. No edit access comes with it |
| Someone on the team with the reader role on the page (added to it by name) | Only to themselves (their own email, their linked Telegram, a Slack DM) |
| Someone the page is only shared with to edit (directly, a group or a folder) and no admin, someone on the team who only opens it because the workspace can, a client or guest invited to read, and anyone else | Nothing |

Anything else is `403` with `code: "FORBIDDEN"` and a reason in the person's language. When a run finds
its creator may no longer schedule, the job turns off and that person gets one email: which report, why,
and who to ask.
Cron schedules run in **UTC**: convert the recipient's local time before sending.
**Granularity is one hour.** The platform cron fires at the top of every hour and runs whatever is due, so `30 10 * * 1` runs at 11:00, not 10:30, and `*/15 * * * *` runs once an hour. Use minute `0` for an exact time. Creating a job or a crew trigger with another minute still succeeds but the response carries a `notice` saying so. (A self-hoster can add a denser cron trigger in `wrangler.toml`.)

## Action Types

| Action | Description | Config Interface |
|--------|-------------|------------------|
| `email` | Send email to recipients | `EmailConfig` |
| `webhook` | HTTP request to URL | `WebhookConfig` |
| `slack` | Post to a Slack channel or DM a user (message, snapshot, or PDF) | `SlackConfig` |
| `discord` | Post to Discord webhook | `DiscordConfig` |
| `telegram` | Message / snapshot / PDF to a linked Telegram chat | `TelegramConfig` |
| `http_get` | Simple GET request | `HttpGetConfig` |
| `materialize` | Re-run a connection query and store the result as a dataset/table/json key (extract refresh) | `MaterializeConfig` |
| `email_sheet_sync` | Someone emails an Excel/CSV file to the page's own address → one tab of it replaces one of the page's datasets (event `email.received` only; allowed senders required) | [`EmailSheetSyncConfig`](#emailsheetsyncconfig) |
| `query_snapshot` | Deterministic multi-query refresh: run fixed SQL/paths against a workspace connection → write each result to json/dataset/table | `QuerySnapshotConfig` |
| `connector_snapshot` | Read every page of one app-connector list (Humand people, Freshservice…) → save the records, what was added / removed / changed since the last run, and counts per run, in one json key. No AI | [`ConnectorSnapshotConfig`](#connectorsnapshotconfig) |
| `sheets_append` | Run one connection query → append the result rows to a connected Google Sheet (a new dated row-set each run) | `SheetsAppendConfig` |
| `public_sheet_sync` | Copy one tab of a spreadsheet shared as "Anyone with the link" into one of the page's datasets — no Google sign-in | `PublicSheetSyncConfig` |
| `drive_file_sync` | Copy one tab of a private Google Drive spreadsheet the creator picked in Google into one of the page's datasets | `DriveFileSyncConfig` |
| `table_export` | Copy one of the page's own tables into a Supabase table ShareOut creates and keeps (upsert by row id, mirror deletes) — the one way ShareOut writes to a database | [`TableExportConfig`](#tableexportconfig) |

Keeping a page in sync with a spreadsheet the person edits? Guide them through
[integrations/spreadsheet-sync.md](../integrations/spreadsheet-sync.md) (which way, what to
click, what they will see); the two config sections below are the wire format.

## Trigger Types

| Type | Description |
|------|-------------|
| `cron` | Time-based schedule (default) |
| `event` | Triggered by artifact events |

**Event Types:**
- `artifact.updated` - When artifact is published or updated
- `artifact.viewed` - When artifact is viewed (throttled: 1/hour/visitor)
- `comment.added` - When a comment is added
- `email.received` - When inbound mail arrives at the artifact's inbox (see [../integrations/inbound-email.md](../integrations/inbound-email.md))
  — `email_sheet_sync` turns an emailed spreadsheet into the page's data ([guide](../integrations/inbound-email.md#update-a-pages-data-by-email))

## POST /v1/jobs (Create)

### Cron-Triggered Job

```json
{
  "artifact_id": "art_abc123",
  "title": "Weekly revenue email",
  "description": "Emails the team the latest revenue summary every Monday 9am UTC.",
  "action": "email",
  "trigger_type": "cron",
  "schedule": "0 9 * * 1",
  "config": {
    "recipients": ["team@company.com"],
    "subject": "Weekly report",
    "html": "<h1>Update</h1>",
    "includeArtifactLink": true
  },
  "retry_config": {
    "maxAttempts": 3,
    "backoffType": "exponential",
    "initialDelay": 60
  }
}
```

### Event-Triggered Job

```json
{
  "artifact_id": "art_abc123",
  "action": "slack",
  "trigger_type": "event",
  "event_type": "artifact.updated",
  "config": {
    "webhookUrl": "https://hooks.slack.com/services/...",
    "channel": "#updates",
    "includeArtifactLink": true
  }
}
```

### Request Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `artifact_id` | string | Yes | Associated artifact |
| `title` | string | No | Short human name shown in the schedules UI (≤200 chars). Strongly recommended — without it the UI synthesizes a generic name. |
| `description` | string | No | One-line description of what the schedule does and why (≤1000 chars). Shown under the title. |
| `action` | string | Yes | `email`, `webhook`, `slack`, `discord`, `telegram`, `http_get`, `materialize`, `query_snapshot`, `connector_snapshot`, `sheets_append`, `drive_file_sync`, `public_sheet_sync`, `email_sheet_sync`, `table_export` |
| `trigger_type` | string | No | `cron` (default) or `event` |
| `schedule` | string | Cron only | Cron expression (required for cron jobs) |
| `event_type` | string | Event only | Event to trigger on (required for event jobs) |
| `config` | object | Yes | Action-specific config |
| `retry_config` | object | No | Retry configuration |

> **Always set `title` and `description`** when creating a schedule. They appear in the user's **My schedules** view and the workspace **Admin → Automations** page. `PATCH /v1/jobs/{id}` accepts `title` / `description` too (send `null` to clear).

### Job object

`POST /v1/jobs` (201), `GET /v1/jobs`, `GET /v1/jobs/{id}` and `PATCH /v1/jobs/{id}` all return the same shape: `enabled` is a boolean; `next_run_at`, `last_run_at`, `created_at`, `updated_at` are ISO 8601 strings (or `null`). Event-triggered jobs have `schedule: ""` and `next_run_at: null`. `GET /v1/jobs/{id}/logs` entries also carry an ISO `created_at`.

### Retry Configuration

```typescript
interface RetryConfig {
  maxAttempts: number;      // 0-10, default: 1
  backoffType: 'fixed' | 'linear' | 'exponential';  // default: 'fixed'
  initialDelay: number;     // 60-3600 seconds, default: 300
}
```

**Backoff Calculation:**
- `fixed`: delay = initialDelay
- `linear`: delay = initialDelay × (attempt + 1)
- `exponential`: delay = initialDelay × 2^attempt

## POST /v1/jobs/{id}/run (Manual Trigger)

Execute a job immediately without waiting for schedule.

**Request:** None (empty body)

**Response:**
```json
{
  "message": "Job executed successfully",
  "execution": {
    "success": true,
    "job_id": "job_xyz789",
    "execution_id": "log_abc123",
    "status": "success",
    "duration_ms": 234
  }
}
```

**Notes:**
- Does NOT update `next_run_at` (manual runs don't affect schedule)
- Creates execution log entry
- Respects rate limits for email jobs

## Config Interfaces

### EmailConfig

```typescript
interface EmailConfig {
  recipients: string[];           // Max 10
  subject?: string;               // Required if no template_id
  html?: string;                  // Required if no template_id (also the FALLBACK body, see below)
  text?: string;
  replyTo?: string;               // `from` is NOT settable — the platform sets it
  includeArtifactLink?: boolean;
  includeArtifactContent?: boolean;
  // Live-render fields — re-render the artifact server-side and use its output:
  useArtifactEmailHtml?: boolean; // Use window.__shareoutExport.emailHtml/emailSubject as the body
  attachArtifactCsv?: boolean;    // Attach window.__shareoutExport.csv
  renderPdf?: boolean;            // Attach a full-height PDF of the rendered page
  pdfFormat?: 'A4' | 'Letter' | 'Legal'; // Paginate that PDF at this paper size with the page's print CSS
  pdfLandscape?: boolean;         // With pdfFormat; default portrait
  pdfFilename?: string;
  template_id?: string;           // Use email template (see /v1/templates)
  template_data?: Record<string, unknown>;  // Variables for template interpolation
}
```

**Data-driven report emails (live render):** {#live-render}

For a daily report whose numbers change every run (e.g. a dashboard fed by a `query_snapshot` job), do **not** hardcode the body in `html`. Instead set `useArtifactEmailHtml: true` and have the artifact publish a ready-to-send body. At send time the worker renders the live page **once** with an injected read-only owner session (so the page's own data reads succeed against the workspace connection), then reads:

```js
// In the artifact page, after rendering with live data:
window.__shareoutExport = {
  emailSubject: `Daily report — ${date}`,
  emailHtml,        // a self-contained, INLINE-STYLED HTML body (email clients drop <style>/<head> CSS)
  csv,              // optional; attached when attachArtifactCsv is true
  csvFilename: `report-${date}.csv`,
};
window.__shareoutReady = true;   // REQUIRED — tells the renderer data is ready to capture
```

Contract — every one of these is load-bearing (omitting any silently falls back to the plain `html`):

- **Bootstrap with `await ShareOut.create()`** (not `new ShareOut()`, and there is no `ShareOut.connect()`). If `create()` throws or is misnamed, the page never sets `__shareoutExport` and the email falls back to `config.html`.
- **Set `window.__shareoutReady = true`** once the page has rendered with data — in *every* code path (success, empty, and error). The renderer waits for this flag before capturing; without it the capture races your async data load and grabs nothing. Report emails always wait for it (up to 12 s); other captures (thumbnails, PDFs, verify) wait only for a page that visibly uses it — the flag is defined at load or an inline script mentions it — so if you set it from a separate `.js` file after async work, also put `window.__shareoutReady = false;` in an inline `<script>` at the top of the page.
- **Inline every style in `emailHtml`.** Use table-based layout for KPI rows/grids (Outlook ignores fl/grid). The on-page CSS in `<style>`/`<head>` is for the dashboard view only.
- Keep `html` set to a short plain fallback (e.g. `"<p>Report attached.</p>"`) — it ships only if the render fails, so seeing it in your inbox means the contract above broke.

`renderPdf: true` attaches one continuous page of the screen layout; add `pdfFormat: 'A4'` (or `'Letter'` / `'Legal'`) to get a paginated PDF printed with the page's own `@media print` CSS instead, where a `@page { size; margin }` rule wins over `pdfFormat`.

Pair this with a `query_snapshot` job a bit earlier in the day to refresh the json the page reads (see [QuerySnapshotConfig](#querysnapshotconfig)). Verify a real send with `POST /v1/jobs/{id}/run` and read the delivered email — a successful job status only means it sent *something*, not that the live body was captured.

**Using Templates:**

When `template_id` is provided, the template's subject and HTML are used instead of inline values. Pass `template_data` to populate `{{data.*}}` variables.

```json
{
  "artifact_id": "art_abc123",
  "action": "email",
  "schedule": "0 9 * * 1",
  "config": {
    "recipients": ["team@company.com"],
    "template_id": "tpl_xyz789",
    "template_data": {
      "summary": "Weekly sales report",
      "highlight": "Revenue up 15%"
    }
  }
}
```

See [REST API: Templates](templates.md) for template CRUD operations.

### WebhookConfig

```typescript
interface WebhookConfig {
  url: string;                    // HTTPS only
  method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';  // Default: POST
  headers?: Record<string, string>;
  includeArtifactData?: boolean;  // Include up to 50 sdk.json keys as `data`
}
```

**Webhook Payload (for POST/PUT/PATCH):**
```json
{
  "artifact_id": "art_abc123",
  "artifact_name": "My Report",
  "artifact_url": "$ORIGIN/a/my-report/",
  "triggered_at": "2024-01-08T09:00:00Z",
  "data": {...}  // Only if includeArtifactData=true
}
```

**Note:** GET and DELETE methods do not send a request body.

### SlackConfig

Slack delivery has two modes. **Bot-token** (recommended) uses a workspace Slack
connection (OAuth app) and can post to channels **or** DM a user, and can attach a
rendered snapshot or PDF of the artifact. **Legacy webhook** posts a text message
to an incoming-webhook URL.

```typescript
interface SlackConfig {
  // ── Bot-token delivery (recommended) ──────────────────────────────
  connection?: string;            // workspace Slack connection name (required for bot-token)
  targetType?: 'channel' | 'dm';  // default 'channel'
  channelId?: string;             // Slack channel id (C…/G…) — required when targetType 'channel'
  slackUserId?: string;           // Slack member id (U…) — required when targetType 'dm'
  mode?: 'message' | 'snapshot' | 'pdf' | 'both'; // default 'message'
  waitMs?: number;                // max ms to wait for data to load before capture
  customMessage?: string;         // message / image caption text

  // ── Legacy incoming-webhook delivery ──────────────────────────────
  webhookUrl?: string;            // HTTPS only (use this OR connection)
  channel?: string;               // Override default channel
  username?: string;              // Default: "ShareOut"
  iconEmoji?: string;             // Default: ":chart_with_upwards_trend:"
  includeArtifactLink?: boolean;  // Add attachment with link
}
```

**Preconditions for bot-token delivery:** the artifact's workspace must have a Slack
connection set up (see [../integrations/slack.md](../integrations/slack.md)). DM
delivery (`targetType: 'dm'`) needs the `im:write` scope — reconnect Slack if a job
fails with `missing_scope`.

**Modes:** `message` posts text + an "Open in ShareOut" button; `snapshot` uploads a
full-page PNG of the rendered artifact; `pdf` uploads a full-height PDF; `both` posts
the message then the snapshot. Any other value (`"Snapshot"`, `["both"]`) is a
`400 INVALID_REQUEST` when saving; a job saved earlier with one fails its run and sends nothing.

```json
{
  "artifact_id": "art_abc123",
  "action": "slack",
  "schedule": "0 9 * * 1",
  "config": { "connection": "team", "channelId": "C0123456789", "mode": "snapshot" }
}
```

**Reader self-subscription:** a reader of the artifact who is on the team may schedule a
Slack **DM to themselves** (`targetType: 'dm'` with their own `slackUserId`) or an
email to their own account address — no other channels/recipients. Such a subscription is
private to its creator: it does not appear in the owner's `GET /v1/jobs?artifact_id=…`
list, though the page's editors and workspace admins can still pause/delete it by id. Each run re-checks that the creator may still
schedule it; if not, the job turns off.

### TelegramConfig

Deliver to a **linked Telegram chat**. Requires the recipient (usually the job
creator) to have connected Telegram in ShareOut Settings.

```typescript
interface TelegramConfig {
  /** Chat to deliver to. Omit to use the creator's own linked Telegram chat. */
  chatId?: string;
  /** message (default), snapshot image, PDF, or message + snapshot. */
  mode?: 'message' | 'snapshot' | 'pdf' | 'both';
  customMessage?: string;
  includeArtifactLink?: boolean;
  /** Max ms to wait for artifact data to load before capturing image/PDF. */
  waitMs?: number;
}
```

**Preconditions:** target user has a linked chat
(Settings → Connect Telegram). Validation error if no linked chat: *"No linked
Telegram chat — open ShareOut → Settings → Connect Telegram first"*.

**Modes:** same semantics as Slack — `message` posts text (+ optional artifact link);
`snapshot` uploads a full-page PNG; `pdf` uploads a full-height PDF; `both` posts
the message then the snapshot.

```json
{
  "artifact_id": "art_abc123",
  "action": "telegram",
  "schedule": "0 9 * * 1",
  "config": { "mode": "snapshot", "customMessage": "Weekly dashboard" }
}
```

**Reader self-subscription:** a reader on the team may schedule Telegram delivery **only to
their own linked chat** (omit `chatId`). They cannot target another user's chat id.

### DiscordConfig

```typescript
interface DiscordConfig {
  webhookUrl: string;             // HTTPS only
  username?: string;              // Default: "ShareOut"
  avatarUrl?: string;
  embedTitle?: string;            // Default: artifact name
  embedColor?: number;            // Decimal color (default: 3978236 blue)
  includeArtifactLink?: boolean;  // Add embed with link
  customMessage?: string;
}
```

### HttpGetConfig

```typescript
interface HttpGetConfig {
  url: string;                    // HTTPS only
  headers?: Record<string, string>;
}
```

### MaterializeConfig

Re-runs a connection query on a schedule and stores the result durably (extract
refresh). Reads of the materialized data stay direct-from-R2. See
[../sdk/connections.md](../sdk/connections.md).

```typescript
interface MaterializeConfig {
  connection: string;                          // connection name to query
  query: string | object;                      // server-side query (rest_api) or SQL (warehouse)
  target: { type: 'dataset' | 'table' | 'json'; name: string; path?: string };
  mode?: 'replace' | 'append';                 // default 'replace'
  format?: 'json' | 'csv';                     // dataset only, default 'json'
}
```

`target.type: "json"` writes rows into the artifact's JSON store under `name`, optionally merging at `path` inside that key's object — useful for dashboards that read a snapshot from `sdk.json`.

### QuerySnapshotConfig

Deterministic, owner-authored refresh: run a **fixed list** of queries against one workspace connection (REST or a warehouse like BigQuery, on the **artifact owner's** credentials) and write each result into the artifact store. SQL lives in job config — not in an agent prompt — so dashboards get a reliable daily snapshot without LLM involvement.

Typical pattern: a `query_snapshot` cron job refreshes json fields the page reads; a separate crew trigger (or `notify_send`) reads that json, writes a narrative, and delivers to Slack/Telegram.

```typescript
interface QuerySnapshotConfig {
  connection: string;                          // workspace connection name (e.g. platform BigQuery)
  params?: Record<string, unknown>;          // shared params for every query (e.g. { projectId })
  queries: Array<{
    query: string;                             // SQL (warehouse) or path (REST)
    target: { type: 'dataset' | 'table' | 'json'; name: string; path?: string };
    mode?: 'replace' | 'append';               // default 'replace'
  }>;
}
```

**Example cron job (BigQuery → json snapshot):**

```json
{
  "artifact_id": "art_dashboard",
  "action": "query_snapshot",
  "trigger_type": "cron",
  "schedule": "0 6 * * *",
  "config": {
    "connection": "team_bigquery",
    "params": { "projectId": "my-gcp-project" },
    "queries": [
      {
        "query": "SELECT date, revenue FROM `my-gcp-project.analytics.daily` WHERE date >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)",
        "target": { "type": "json", "name": "snapshot", "path": "daily_revenue" }
      }
    ]
  }
}
```

Requires **owner/editor**. Uses `queryConnectionAny` under the hood — per-user warehouse connectors work when the artifact owner has linked credentials. See [../agents/crew.md](../agents/crew.md) for the interactive crew equivalent (`materialize_query`).

MCP shortcut for dataset targets: `set_query_snapshot` (creates or changes it and runs it once) and `remove_query_snapshot`.

**Data-source rules (`materialize`, `query_snapshot`, `sheets_append`; checked when the job is saved and on every run).** The job's owner must be allowed to use the connection in the workspace (an External member: one their member type includes and no one keeps private). On a workspace connection shared with the team, a warehouse query is one read-only statement — a single `SELECT` or `WITH … SELECT`, optionally after a `#standardSQL` line. Anything else is refused when the job is saved, and a run that meets it fails with the reason. The owner's own per-person connection and the page's own connections run as written.

**Writing a page table (`materialize` and `query_snapshot` with a `table` target; checked when the job is saved and on every run, before any query runs).** A table the page shares with the workspace restricted to chosen people ([workspace tables](../team/workspace-tables.md#who-can-use-a-table)) is written only when the job's creator has Can edit on it: someone who can't read it gets `Table "…" not found`, someone who only reads it is told the table is read-only for them, and a run that meets either fails with that reason.

### ConnectorSnapshotConfig

"Who joined, who left, who changed department this week" from an app connector, with no AI.
Each run reads **every page** of one list of a workspace app connector, keeps the chosen fields,
compares them with the last run and writes two json keys on the page. Then an AI task (or the
page) only reads `<key>_changes` and tells people.

```typescript
interface ConnectorSnapshotConfig {
  connection: string;          // the app connector's name in the workspace, e.g. "humand"
  endpoint: string;            // a list it can snapshot, e.g. "users.list" (a wrong one: the error lists them)
  fields: string[];            // 1–20 fields to keep and compare, e.g. ["firstName", "lastName", "fields.Department"]
  key?: string;                // json key (default "snapshot")
  allow_large_changes?: boolean; // save even when >20% (and >10) of the records are gone at once
}
```

```json
{
  "artifact_id": "art_people_news",
  "title": "Humand people — weekly copy",
  "action": "connector_snapshot",
  "trigger_type": "cron",
  "schedule": "0 10 * * 1",
  "config": { "connection": "humand", "endpoint": "users.list", "fields": ["firstName", "lastName", "fields.Department"] }
}
```

- `key` (default `snapshot`) = `{ records }`: `[{ id, <field>: "value", … }]` — `id` is a hash of the
  app's id, never the id itself. The next run compares against it; nobody needs to read it.
- `<key>_changes` (`snapshot_changes`) = `{ changes, runs }` — small, read this one:
  - `changes`: `[{ change: "added" | "removed" | "changed", record, fields?: [{ field, from, to }] }]`.
    The first run has none: it saves the starting point. People the app marks deleted or deactivated count as removed.
  - `runs`: `[{ at, total, added, removed, changed, compared_with }]`, newest first, the last 26.

Field names are the ones Knowledge reads: top-level (`firstName`) and name/value lists as
`list.Name` (`fields.Department`, `segmentations.Area`). Not sure? Save the job with your best
guess and `POST /v1/jobs/{id}/run`: a field no record has fails the run with the list of fields
it does have. Personal data (emails, phones, ID numbers, birth dates, salaries…) is never kept,
whatever `fields` says.

A run saves nothing — and keeps the last copy — when a page fails, the list is empty, or over a
fifth of the records (and more than 10) would be gone at once. The job's owner must be able to use
the connector. Pair it with an AI task an hour later whose instructions say: read json key
`snapshot_changes` with `json_get`, tell `changes` in plain words (`runs[0].compared_with: null` = first run).

### EmailSheetSyncConfig

An Excel (`.xlsx`) or CSV file emailed — or auto-forwarded — to the page's own address → one tab
of it replaces the page's dataset `dataset` (JSON rows keyed by the header row). Event-triggered
only (`trigger_type: "event"`, `event_type: "email.received"`). No model in the loop: the same
bounded parser and limits as the Drive syncs (8 MB file, 100,000 rows; the email itself up to 25 MB,
200 emails a day per page), and the write is skipped when the rows are unchanged. Any failure keeps
the last good data.

```typescript
interface EmailSheetSyncConfig {
  dataset: string;      // letters, digits, _ . -, up to 64 — the page reads sdk.dataset(dataset)
  sheet?: string;       // tab name; empty = the first tab with cells
  attachment?: string;  // file name, * = anything ("ventas*.xlsx"); empty = the first .xlsx/.csv
}
```

Safety (the point of this action):

- **Allowed senders first.** `PUT /v1/artifacts/{id}/email-sync/senders { "senders": ["ana@acme.com"] }`
  turns the inbox on and returns the `address`. Creating the job with nobody allowed is refused,
  and so is a whole free-mail domain (`@gmail.com`). While the job exists the list cannot be emptied or given a free-mail domain (also through the inbox API).
- **Verified senders only.** Mail is bounced unless the header From is on the list and Cloudflare
  vouches for its domain (DMARC pass, or a DKIM signature by that domain). Each run checks again.
- Nothing in the mail is executed or rendered; a `.xlsx` must be a real zip, a `.csv` plain text.
- A failed run emails the job owner the reason in one sentence with what to do (no attachment,
  wrong type, tab not found, headers but no rows, too big, sender not allowed), in their language; `last_error` holds
  the same sentence.
- **The dataset the page reads.** `GET /v1/artifacts/{id}/email-sync` → `suggestedDataset` (the one
  the live page reads when it reads exactly one; `null` = it reads several, ask). A dataset the
  page does not read is accepted but the `201` carries a `warning` — the page would stay empty.
- **One per page and dataset.** A second identical create is `409 DUPLICATE_JOB` with the existing
  `job_id`; change that one with `PATCH`.

Answers specific to this action:

| Call | Answer |
|---|---|
| `POST /v1/jobs` | `201 { job, address, senders, warning? }` · `400 NO_SENDERS` (names `PUT /v1/artifacts/{id}/email-sync/senders` with the page's id) · `400 FREE_MAIL_DOMAIN` · `400 BAD_DATASET_NAME` (says what is wrong and suggests a valid name) · `409 DUPLICATE_JOB { job_id }` |
| `POST /v1/jobs/{id}/run` | `409 NOT_RUNNABLE { address }` — it runs when mail arrives; nothing changes (no failed run, no `last_error`) |
| `DELETE /v1/jobs/{id}` | `200 { success, senders_kept }` — the address turns off; the page's data and the sender list stay |
| `GET /v1/artifacts/{id}/email-sync` | `state`: `off` · `inbox_off` · `waiting_first_email` · `ok` · `failed`, plus a one-line `message`, `lastRejected` (the last bounced email and why), `recentRejected` (up to 5; `canAllow` = a report an allowed mailbox forwarded), `forwarding` (a Gmail forwarding confirmation to open: `requester`, `confirmUrl`) and `limits` |

```json
{
  "artifact_id": "art_abc123",
  "action": "email_sheet_sync",
  "trigger_type": "event",
  "event_type": "email.received",
  "title": "Update by email",
  "config": { "dataset": "ventas" }
}
```

Guide the person through it step by step:
[../integrations/inbound-email.md#update-a-pages-data-by-email](../integrations/inbound-email.md#update-a-pages-data-by-email).

### SheetsAppendConfig

Run one connection query and **append the result rows to a connected Google Sheet** — a new dated row-set on every run, so any artifact can keep a growing daily history in a spreadsheet the customer already shares (no dashboard required).

```typescript
interface SheetsAppendConfig {
  spreadsheetId?: string;   // target sheet — bare id …
  spreadsheetUrl?: string;  // … or the full https://docs.google.com/spreadsheets/d/<id>/… URL
  range?: string;           // tab (optionally an A1 range) to append into. Default 'Sheet1'
  connection: string;       // workspace connection to query (e.g. a BigQuery platform connection)
  params?: Record<string, unknown>;  // e.g. { projectId } for BigQuery, { timeoutMs }
  query: string;            // SQL (warehouse) or path (REST) producing the rows
  columns?: string[];       // ordered output columns → cells. Default: keys of the first row
  skipIfEmpty?: boolean;    // no-op (success) when the query returns 0 rows. Default true
}
```

```json
{
  "artifact_id": "art_abc123",
  "action": "sheets_append",
  "trigger_type": "cron",
  "schedule": "0 12 * * *",
  "config": {
    "connection": "bigquery",
    "params": { "projectId": "my-gcp-project" },
    "query": "SELECT FORMAT_DATE('%Y-%m-%d', date) AS date, site, revenue, impressions, cpm FROM `my-gcp-project.analytics.daily` WHERE date = DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)",
    "spreadsheetUrl": "https://docs.google.com/spreadsheets/d/1AbCdEf.../edit",
    "range": "Daily",
    "columns": ["date", "site", "revenue", "impressions", "cpm"]
  }
}
```

**Prerequisites & behavior:**
- The artifact **owner must have Google Sheets connected** (`POST /v1/data/{id}/sheets/authorize`) — the append uses the owner's token. Missing → the job fails with *"Google Sheets not connected"*.
- The owner needs **edit access** to the target spreadsheet, and the tab in `range` must already exist. Append uses `valueInputOption=USER_ENTERED`, `insertDataOption=INSERT_ROWS`.
- Rows are appended **without a header** — set up the header row in the sheet once. `columns` fixes the cell order (recommended); otherwise the first row's key order is used, which can drift.
- Pair with a slightly-earlier `query_snapshot`/data refresh if the same numbers also feed a dashboard, or just run the query directly here — it's independent.
- `null`/`undefined` cells become empty strings; objects/arrays are JSON-encoded.

### PublicSheetSyncConfig

One tab of a spreadsheet shared as **"Anyone with the link can view"** (a Google Sheet, or an
Excel file in Google Drive) → the page's dataset `dataset`, as JSON rows keyed by the header row.
No Google sign-in: ShareOut builds Google's export URL from the link's file id and fetches only
from Google's hosts. Every run downloads the file and skips the write when the rows are unchanged.

> **Anyone who has the link can read the file.** Only for data that can be public — never
> personal or confidential data. Say so to the person before you save; a private file goes
> through `drive_file_sync` instead.

```typescript
interface PublicSheetSyncConfig {
  link: string;       // the share link as pasted: docs.google.com/spreadsheets/d/… or drive.google.com/file/d/…
  dataset: string;    // letters, digits, _ . -, up to 64 — the page reads sdk.dataset(dataset)
  sheet?: string;     // tab name; empty = the first tab with cells. Keep it by name (a tab added in front won't move it)
  fileName?: string;  // label in the UI; each run reads the live title
}
```

Check the link first — it saves nothing and names the tabs:

```http
POST /v1/workspaces/{workspaceId}/sheet-links/inspect
{ "link": "https://docs.google.com/spreadsheets/d/1Bxi…/edit?usp=sharing" }

200 { "kind": "sheets", "fileName": "Sales 2026.xlsx", "sheets": ["Summary", "Raw"],
      "sheet": "Summary", "rowCount": 2, "columns": ["Region", "Sales"] }
```

| Error | Status | Means → tell the person |
|---|---|---|
| `NOT_PUBLIC` | 422 | Not shared with anyone who has the link → **Share → General access → "Anyone with the link" → Viewer** (Spanish Google: Compartir → Acceso general → "Cualquier persona que tenga el vínculo" → Lector), then check again |
| `NOT_FOUND` | 422 | Deleted, or an incomplete link → copy it again with Share → Copy link |
| `BAD_LINK` | 400 | Not a Google spreadsheet link (folder, document, "Publish to the web", another site) |
| `NOT_SPREADSHEET` / `TOO_LARGE` / `SHEET_*` | 422 | Not readable as a spreadsheet, or too big |
| `RATE_LIMITED` | 429 | 60 checks per person per hour |

Workspace members only; saving the job needs owner or editor access to the page (viewers get
`403`), and the page must be in a workspace.

```json
{
  "artifact_id": "art_abc123",
  "action": "public_sheet_sync",
  "schedule": "0 11 * * *",
  "title": "Sync Sales 2026.xlsx from link",
  "config": { "link": "https://docs.google.com/spreadsheets/d/1Bxi…/edit?usp=sharing", "dataset": "sales_2026", "sheet": "Summary" }
}
```

Then `POST /v1/jobs/{id}/run` once so the page has data now (the Inspector does the same).

### DriveFileSyncConfig

One tab of a **private** Google Drive spreadsheet (Excel, Google Sheets, OpenDocument or CSV) →
the page's dataset `dataset`. It reads through the job creator's own Google consent, which is
`drive.file`: Google lets ShareOut read **only the files that person picked** in Google's file
picker. An unchanged Drive revision is skipped (one metadata call per run).

```typescript
interface DriveFileSyncConfig {
  provider?: 'google_drive';
  fileId: string;     // a file the creator picked — GET …/file-imports/sheet-sync → picked.id
  dataset: string;    // letters, digits, _ . -, up to 64
  sheet?: string;     // tab name; empty = the first tab with cells
  fileName?: string;  // label in the UI; each run reads the live name
}
```

**Picking the file is the person's click in Google, once — there is no way around it.** Hand
them the pick link, then read the pick back:

```http
GET /v1/workspaces/{workspaceId}/file-imports/sheet-sync/pick?return=assistant   → 302 Google consent + picker (their browser)
GET /v1/workspaces/{workspaceId}/file-imports/sheet-sync
200 { "available": true, "connected": true, "accountEmail": "ana@acme.com",
      "picked": { "id": "1DrIvE…", "name": "Stock.xlsx", "pickedAt": "2026-11-18T13:32:10.000Z" } }
```

- The pick link is opened by the person in **their own browser**: signed out, ShareOut sends them
  to sign in and back; `&file=<id>` (from a Drive/Sheets link) narrows the picker to that file.
  With `return=assistant` the last page (English or Spanish) tells them to go back to the
  conversation and offers "Pick the spreadsheet again" if nothing was picked.
- `picked` is the last file that person picked in that workspace, visible only to them.
- A job saved with a `fileId` nobody picked is accepted, but its first run fails with *"The job
  owner has not chosen this spreadsheet in Google Drive…"*. Run it once after saving.
- Only the creator can point the sync at another file (workspace admins who can open the page can change the rest; the page's editors pause, resume, run or delete it).
- Needs a role that may import files (workspace admins and editors) for the pick, and owner or
  editor access to the page for the job. `available: false` = this instance has no Google client.

Step by step for an assistant: [integrations/spreadsheet-sync.md](../integrations/spreadsheet-sync.md#private-file).

### TableExportConfig

One of the page's own tables (rows people enter in the page) → a table in the workspace's
Supabase, so reports reading the database see it. ShareOut creates the target on the first run,
adds columns for new fields and writes only to tables carrying its comment marker. Full recipe,
column mapping and errors: [integrations/supabase.md](../integrations/supabase.md).

```typescript
interface TableExportConfig {
  connection: string;               // a Supabase workspace connection's name
  table: string;                    // the page table (manifest sources.tables)
  target: string;                   // "schema.table", lower case: [a-z_][a-z0-9_]{0,62}
  mode?: 'mirror' | 'upsert';       // mirror (default) also deletes rows removed on the page
  allowEmpty?: boolean;             // let an empty page table empty a copy that has rows
  types?: Record<string, string>;   // new columns: text|numeric|integer|boolean|date|timestamptz|jsonb
}
```

```json
{
  "artifact_id": "art_abc123",
  "title": "Copy “items” to reporting.items",
  "action": "table_export",
  "trigger_type": "cron",
  "schedule": "0 * * * *",
  "config": { "connection": "supabase", "table": "items", "target": "reporting.items" }
}
```

- Needs `write_schemas` on the connection to include the target's schema (a workspace admin:
  `PATCH /v1/workspaces/{id}/connections/{connId}` or MCP `set_supabase_write_access`), a PAT
  with Database "Read and write", and **Can use and write** on the connection for the job's
  owner, who must also be able to read the whole page table. Checked on save and every run.
- `POST /v1/jobs/{id}/run` → `execution.steps`: `read` `{ table, rowCount }`, `write` `{ target, rows,
  upserted, deleted, created, addedColumns, skippedFields }`.
- MCP shortcut: `set_table_export` (creates or changes it and runs it once) and
  `remove_table_export`.


### Weekly Report Email

```json
{
  "artifact_id": "art_abc123",
  "action": "email",
  "schedule": "0 9 * * 1",
  "config": {
    "recipients": ["team@company.com"],
    "subject": "Weekly Dashboard Update",
    "includeArtifactLink": true,
    "includeArtifactContent": true
  },
  "retry_config": {
    "maxAttempts": 2,
    "backoffType": "fixed",
    "initialDelay": 300
  }
}
```

### Slack Notification on Update

```json
{
  "artifact_id": "art_abc123",
  "action": "slack",
  "trigger_type": "event",
  "event_type": "artifact.updated",
  "config": {
    "webhookUrl": "https://hooks.slack.com/services/T.../B.../xxx",
    "channel": "#dashboard-updates",
    "customMessage": "Dashboard has been updated!",
    "includeArtifactLink": true
  }
}
```

### Discord Alert on Comments

```json
{
  "artifact_id": "art_abc123",
  "action": "discord",
  "trigger_type": "event",
  "event_type": "comment.added",
  "config": {
    "webhookUrl": "https://discord.com/api/webhooks/.../...",
    "embedTitle": "New Comment",
    "embedColor": 5814783,
    "includeArtifactLink": true
  }
}
```

### Webhook with Exponential Backoff

```json
{
  "artifact_id": "art_abc123",
  "action": "webhook",
  "schedule": "0 */6 * * *",
  "config": {
    "url": "https://api.example.com/webhook",
    "method": "POST",
    "headers": { "X-API-Key": "secret" },
    "includeArtifactData": true
  },
  "retry_config": {
    "maxAttempts": 5,
    "backoffType": "exponential",
    "initialDelay": 60
  }
}
```

## Related

- [Keep a page in sync with a spreadsheet](../integrations/spreadsheet-sync.md) - Guided flow for `public_sheet_sync` / `drive_file_sync`
- [SDK: Email](../sdk/email.md) - SDK email methods
- [REST API: Templates](templates.md) - Email templates CRUD
- [Overview](overview.md) - API intro
