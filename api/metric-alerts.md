# REST API: Metric Alerts

Follow a number on an artifact and get alerted when it crosses a threshold. A
metric alert evaluates a value from the artifact's own data (`sdk.json` or a
table) on a cron schedule and, when the condition matches, delivers through the
shared destination layer (Slack, email, Discord, webhook).

Two object types:

- **Metric definitions** — the followable numbers an owner exposes on an artifact.
- **Alert rules** — subscriptions that watch a defined metric and deliver when it crosses a threshold.

> **Make the dashboard and the alert share the same number.** The evaluator reads
> stored data, never the rendered page. Write displayed KPIs to `sdk.json` (or a
> table) and point the metric definition at that same key. See
> [../patterns/dashboards.md](../patterns/dashboards.md#followable-kpis-metric-alerts).

## Endpoints

```http
PUT    /v1/metric-alerts/definitions                  # Create/update a followable metric
GET    /v1/metric-alerts/definitions?artifact_id=…    # List metrics on an artifact
DELETE /v1/metric-alerts/definitions/{artifactId}/{metricId}

POST   /v1/metric-alerts              # Create an alert rule
GET    /v1/metric-alerts?artifact_id=…  # List alert rules on an artifact
GET    /v1/metric-alerts/{id}         # Get one rule
PATCH  /v1/metric-alerts/{id}         # Update (enable/pause, schedule, condition, message, cooldown)
DELETE /v1/metric-alerts/{id}         # Delete
POST   /v1/metric-alerts/{id}/run     # Evaluate now (manual)
GET    /v1/metric-alerts/{id}/events  # Recent evaluation history (value, matched, delivered)
```

All endpoints use the standard ShareOut API token (same auth as `/v1/jobs`), not
the artifact-scoped data tokens.

## Permissions (workspace-aware)

| Role | Who | Can do |
|------|-----|--------|
| **manager** | The page's editors (owner, editor collaborators, workspace members it is shared with to edit — never a client's or a guest's share; an editor invited by email from outside the workspace sees and manages only their own alerts), or owner/admin of the artifact's workspace | Define metrics; create alerts to any destination (team Slack channels, webhooks, multiple email recipients); list every alert on the artifact and pause, resume, run or delete it. Changing someone else's alert (condition, schedule, message, cooldown, follow-up) is for workspace admins who can open the page. |
| **viewer** | Viewer-collaborator, or a workspace member | Read metric definitions; create **personal** alerts only — a Slack DM to their own member id or an email to their own account address. Cannot define metrics or use channel/webhook destinations. |

What the page shows (PDF, image, page HTML, rows) follows the rule of scheduled reports
([jobs.md](jobs.md)): on a page that isn't open to the whole workspace, filters rows or shares a
restricted table, only its owner and the people added to it as editors (collaborators) send it to other
people. A manager who edits it through a share, a group or a folder, or is only an admin, sends them the
message with the link.

`GET /v1/metric-alerts?artifact_id=…` is manager-aware: a manager sees **every**
alert on the artifact (including viewer self-subscriptions); a viewer sees only
their own. A rule's creator **or** a manager may pause/delete/run it — the one rule for every
automation (scheduled jobs too); changing it (`PATCH` beyond `enabled`) is for its creator and admins
who can open its page (`403` otherwise). A workspace owner/admin manages any alert of the workspace
(Admin → Alerts); on a private page they can't open they pause, run or delete it only. An AI-task follow-up (`on_trigger.crew`) is only for the
page's owner and workspace admins who can open the page: the task reads with the owner's data access
(`403` for anyone else, and an existing follow-up stops running once its creator is neither).

If a creator loses access to the artifact, the rule fails closed: it is disabled
on its next evaluation and stops delivering.

**Row-level access policies.** A metric is evaluated over every row, so on an artifact
with an `access_policy` only callers the policy does not scope (the owner and
owner/editor collaborators) can create, change or run alerts and see their values.
Anyone else gets `403` on create, change and run (pausing their own alert still
works), and reads `last_value`, `last_triggered_value`, `history` and run-log values as
`null`/empty. A rule whose creator the policy scopes is disabled on its next
evaluation, and the viewer toolbar does not offer **Follow** to scoped viewers.

**Who sees the values.** An alert's or a watch's numbers are computed with its creator's access,
so its value, `history`, run results, run log and its Home lines show only to someone who can open
the page, whom its row policy doesn't limit and — when the metric reads a table the page shares
restricted to chosen people ([workspace tables](../team/workspace-tables.md#who-can-use-a-table)) —
who may read that table. Anyone else (a page editor without the table, a workspace admin on a
private page they can't open, a viewer invited from outside) sees the alert's name and settings
with `restricted: true` and `last_status: "restricted"`: no value, history, `last_triggered_*` or
whether it triggered (that compares the value with its threshold); its run log keeps the times
only, and running it answers `{ "outcome": { "ran": true, "restricted": true } }` at once — the run
happens after that answer. The same in Admin → Alerts and the run inspector, and the Home feed and
the search palette leave such alerts' lines and badges out. A watch over such a table shows
`last_value: null`, `restricted: true`. Every value an alert stores — `last_value`, `last_triggered_*`,
each history point, each run's value and message, its Home lines — is judged by the tables it was
read from, not by what its metric reads today: a metric pointed at another table, or removed and
defined again, never shows what it read before to someone that table isn't for (each field and
history point on its own). `GET /v1/metric-alerts/definitions?artifact_id=…` lists a metric over
such a table that the caller may not read as its `metric_id`, `label` and `restricted: true` —
without `source` — and a page's sources (`GET /v1/artifacts/{id}/sources`) give it
`restricted: true`, with no store, freshness or details.
Creating an alert or a watch over a metric that reads such a table, changing an alert (anything
but pausing and resuming), and defining, changing or removing a metric definition (API or a
publish's `shareout/metrics` block, which then leaves it as it is) need every such table the metric
reads — the one it reads now and the one it would read after the change: anyone else gets the
answer a missing table gets (`Table "…" not found`), and while one of the page's tables is hidden
from them, so does a table the page doesn't have. Pointing a metric that other people's alerts
follow at such a table is for the page's owner and workspace admins (`403`; a publish leaves it as
it is).

**Who such an alert reaches.** When its metric reads a table restricted to chosen people, a firing
reaches only recipient people who may see its values: an email address of someone who can open the
page and read the table, a Slack DM to their linked Slack account (through a Slack `connection`: a
destination without one posts through its incoming webhook to that webhook's channel, so it counts
as a webhook, and `targetType: "dm"` without `connection` is refused with `400`), their private
Telegram chat (the creator's own when `chatId` is left out). Every other email address, a Slack channel, a Telegram
group, Discord, a webhook and an HTTP GET receive nothing — not even an empty request — so a firing
tells them nothing. Email goes to the readers among its recipients only, and an `on_trigger.crew`
summary goes only where the alert went. A run with no one left to send to is recorded as matched,
not delivered. Every read of the alert — `GET /v1/metric-alerts`, `…?artifact_id=`, `GET …/{id}`,
Admin → Alerts, the assistant's `list_alerts` — adds, for whoever can change it, `withheld` when
that is a workspace owner or admin its values are for or its creator who owns the page: the
destinations that won't receive it (an email address, or the kind of destination such as
`Slack channel C0123`, `Slack webhook`, `Webhook`; never a URL). Any other creator gets
`restricted_data: true` while the metric reads such a table, whoever it sends to: values from
restricted data go only to people who can read it (say only that; never guess who).

## Metric Definitions

A definition names a number and says where to read it from. Define it once; many
viewers can then follow it.

**Declare in HTML (recommended for agents):** add a `<script type="shareout/metrics">`
block to the page; on publish it's parsed and the definitions are registered
automatically — no API call. Upsert-only (removing one from the HTML doesn't delete
it). See [../patterns/dashboards.md](../patterns/dashboards.md#followable-kpis-metric-alerts).

```html
<script type="shareout/metrics">
{ "metrics": [ { "id": "revenue", "label": "Revenue", "format": "currency:USD",
  "source": { "type": "json_path", "key": "metrics", "path": "$.revenue" } } ] }
</script>
```

Or register/manage them over the API:

### PUT /v1/metric-alerts/definitions

```json
{
  "artifact_id": "art_abc123",
  "metric_id": "revenue",
  "label": "Revenue",
  "format": "currency:USD",
  "source": { "type": "json_path", "key": "metrics", "path": "$.revenue" }
}
```

Upserts by `(artifact_id, metric_id)`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `artifact_id` | string | yes | Artifact the metric lives on. |
| `metric_id` | string | yes | Stable key referenced by rules. Letters, digits, `_`, `-`. |
| `label` | string | yes | Human label used in alert messages. |
| `format` | string | no | Display hint: `currency:USD`, `number`, `percent`. |
| `source` | object | yes | Where the number comes from (see Source Types). |

### Source Types

| `type` | Reads | Fields |
|--------|-------|--------|
| `json_path` | A numeric value inside a `sdk.json` key | `key` (json key), `path` (e.g. `$.revenue`, `$.totals.mrr`, `$.rows[0].n`) |
| `table_count` | Row count of a table | `table`, optional `where` filter |
| `table_aggregate` | `sum`/`avg`/`min`/`max` of a numeric field over a table | `table`, `field`, `fn`, optional `where` |

```json
// Count of open tickets
{ "type": "table_count", "table": "tickets", "where": { "status": "open" } }

// Sum of order totals in the last 7 days
{ "type": "table_aggregate", "table": "orders", "field": "total", "fn": "sum",
  "where": { "createdAt": { "$gte": { "$daysAgo": 7 } } } }
```

> `where` uses the same filter operators as `sdk.table().query()` (`$gt`, `$gte`,
> `$lt`, `$eq`, …). `{ "$daysAgo": N }` is replaced with an ISO timestamp at
> evaluation time. Metrics are evaluated at owner scope (the global snapshot), not
> per-viewer row scope.

Up to **10 metrics per artifact**.

## Alert Rules

### POST /v1/metric-alerts (Create)

```json
{
  "artifact_id": "art_abc123",
  "metric_id": "revenue",
  "name": "Revenue dropped below target",
  "condition": { "op": "lt", "value": 100000 },
  "schedule": "0 * * * *",
  "destination": {
    "kind": "slack",
    "config": { "connection": "team", "targetType": "channel", "channelId": "C0123456789", "mode": "message" }
  },
  "message": "Revenue is below target — open the dashboard to see what changed.",
  "cooldown_seconds": 86400
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `artifact_id` | string | yes | Artifact the metric is defined on. |
| `metric_id` | string | yes | Must match an existing definition. |
| `name` | string | yes | Label for the rule. |
| `condition` | object | yes | `{ op, value }` — see Condition Operators. |
| `schedule` | string | yes | 5-field cron (when to check). |
| `destination` | object | yes | `{ kind, config }`. `kind`: `slack`\|`email`\|`discord`\|`webhook`\|`http_get`\|`telegram`. `config` is the matching destination config (see [api/jobs.md](jobs.md#config-interfaces)). |
| `message` | string | no | Author note appended to the alert. |
| `cooldown_seconds` | number | no | Min seconds between deliveries once matched. Default `86400` (1 day), clamped to 60s–30d. |
| `on_trigger` | object | no | Optional follow-up when the alert fires and delivers (manager only). See [Crew investigation](#crew-investigation-on_trigger). |

The default message is built automatically (metric label, current value,
threshold); `message` adds context on top of it.

### Condition Operators

| `op` | Meaning |
|------|---------|
| `gt` / `gte` | Value rises above / at or above `value` |
| `lt` / `lte` | Value drops below / at or below `value` |
| `eq` | Value equals `value` |
| `change_pct_gt` | Percent change vs. the last evaluation is greater than `value` (e.g. `value: 10` = up >10%) |
| `change_pct_lt` | Percent change vs. the last evaluation is less than `value` (e.g. `value: -10` = down >10%) |

> Percent-change operators need a prior reading. The first evaluation only records
> a baseline and never fires; subsequent runs compare against the stored value — only when it was
> read from the same page tables (`[]` for a JSON value). After the metric is pointed elsewhere, the
> next run records a new baseline.
>
> A run is recorded as it is evaluated: its event (`GET …/{id}/events`) and the rule's
> `last_evaluated_at` (and, for a scheduled check, `next_run_at`) are written then, fired or not; a
> run that fires is written as `matched` and gets `delivered` / `error` and `last_status` /
> `last_triggered_*` once it is sent.

When matched, the rule respects `cooldown_seconds` before delivering again, so a
metric that stays below target won't alert every hour.

### Crew investigation (`on_trigger`)

**Manager only** (artifact owner/editor). After the alert **successfully delivers**,
optionally run the artifact's crew to investigate and post a follow-up summary to
the same destination (Slack, Discord, Telegram, or email).

```json
{
  "on_trigger": {
    "crew": true,
    "instruction": "Summarize what changed and list the top 3 likely causes."
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `crew` | boolean | When `true`, run the artifact crew after delivery. |
| `instruction` | string | Optional prompt for the crew (defaults to a generic prompt that names the alert and its condition — not the value: the task reads the metric itself). |

- Viewers cannot enable crew follow-up on personal alerts (prevents spending the owner's crew credits).
- Crew failure never affects the alert outcome — the threshold alert already delivered; the investigation is a bonus message prefixed `Crew investigation:`.
- Set `on_trigger` to `null` on `PATCH` to disable.

### PATCH /v1/metric-alerts/{id}

Supports `enabled`, `schedule`, `condition`, `message`, `cooldown_seconds`, and `on_trigger`.

### Response

```json
{
  "alert": {
    "id": "alert_abc123",
    "artifact_id": "art_abc123",
    "metric_id": "revenue",
    "name": "Revenue dropped below target",
    "condition": { "op": "lt", "value": 100000 },
    "schedule": "0 * * * *",
    "destination_kind": "slack",
    "cooldown_seconds": 86400,
    "next_run_at": 1750000000,
    "last_value": null,
    "last_triggered_at": null,
    "last_status": null,
    "enabled": true
  }
}
```

### GET /v1/metric-alerts/{id}/events

```json
{
  "events": [
    { "id": "mev_…", "evaluated_at": 1750003600, "value": 92420, "matched": 1,
      "delivered": 1, "destination_kind": "slack", "error": null,
      "message": "Revenue is now 92420 (alert threshold: below 100000)." }
  ]
}
```

## Rate Limits

| Limit | Value |
|-------|-------|
| Metrics per artifact | 10 |
| Active alert rules per artifact | 20 |
| Active personal alerts per user (viewers) | 10 |
| Rules evaluated per scheduled tick | 50 |

## Error Codes

| Status | When |
|--------|------|
| 400 | Invalid cron, unknown `op`/`source.type`, undefined `metric_id`, bad destination config, quota reached |
| 403 | Viewer using a non-self destination; non-manager defining a metric; caller scoped by the artifact's row-level access policy |
| 404 | Artifact, metric, or alert not found |

## Examples

### Alert a team Slack channel when revenue drops (manager)

```json
// 1) Define the metric (PUT /v1/metric-alerts/definitions)
{
  "artifact_id": "art_abc123",
  "metric_id": "revenue",
  "label": "Revenue",
  "format": "currency:USD",
  "source": { "type": "json_path", "key": "metrics", "path": "$.revenue" }
}
// 2) Create the rule (POST /v1/metric-alerts)
{
  "artifact_id": "art_abc123",
  "metric_id": "revenue",
  "name": "Revenue below target",
  "condition": { "op": "lt", "value": 100000 },
  "schedule": "0 9 * * 1-5",
  "destination": { "kind": "slack", "config": { "connection": "team", "targetType": "channel", "channelId": "C0123456789", "mode": "message" } }
}
```

### Viewer follows a metric with a Slack DM to themselves

```json
{
  "artifact_id": "art_abc123",
  "metric_id": "signups",
  "name": "Signups spiked",
  "condition": { "op": "change_pct_gt", "value": 25 },
  "schedule": "0 * * * *",
  "destination": { "kind": "slack", "config": { "connection": "team", "targetType": "dm", "slackUserId": "U0123456789", "mode": "message" } }
}
```

### Viewer follows a metric with Telegram (linked chat)

```json
{
  "artifact_id": "art_abc123",
  "metric_id": "signups",
  "name": "Signups spiked",
  "condition": { "op": "change_pct_gt", "value": 25 },
  "schedule": "0 * * * *",
  "destination": { "kind": "telegram", "config": { "mode": "message" } }
}
```

Omit `chatId` in `TelegramConfig` to deliver to the rule creator's linked Telegram chat.

### Alert with crew investigation (manager)

```json
{
  "artifact_id": "art_abc123",
  "metric_id": "revenue",
  "name": "Revenue below target",
  "condition": { "op": "lt", "value": 100000 },
  "schedule": "0 9 * * 1-5",
  "destination": { "kind": "slack", "config": { "connection": "team", "targetType": "channel", "channelId": "C0123456789", "mode": "message" } },
  "on_trigger": { "crew": true, "instruction": "Explain the drop and suggest next steps." }
}
```

### Alert on a table aggregate (open tickets exceed 50)

```json
// definition
{ "artifact_id": "art_abc123", "metric_id": "open_tickets", "label": "Open tickets",
  "source": { "type": "table_count", "table": "tickets", "where": { "status": "open" } } }
// rule
{ "artifact_id": "art_abc123", "metric_id": "open_tickets", "name": "Backlog alert",
  "condition": { "op": "gt", "value": 50 }, "schedule": "0 */2 * * *",
  "destination": { "kind": "email", "config": { "recipients": ["ops@company.com"] } } }
```

## Related

- [Pattern: Dashboards](../patterns/dashboards.md#followable-kpis-metric-alerts) - Make a KPI followable
- [REST API: Jobs](jobs.md) - Scheduled delivery + destination config interfaces
- [Delivery layer](destinations.md) - Slack/email/discord/webhook config shapes
- [SDK: json](../sdk/json.md) - Storing KPI values the evaluator reads
