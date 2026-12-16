# Home Activity Feed

The redesigned workspace **Home** surfaces two complementary activity views in the right-rail **Inspector**:

| Surface | Tier | What it shows |
| --- | --- | --- |
| **Needs You** | `actionable` | Individual rows that need action — one event per row |
| **Pulse** | `ambient` | Aggregated counts over a time window — never a raw firehose |

Load [SKILL.md](SKILL.md) first.

## Needs You (actionable kinds)

Each row is a single event the viewer should act on:

| Kind | Default audience | Examples |
| --- | --- | --- |
| `comment` | members | Unresolved comments on artifacts you can see (not your own) |
| `reply` | members | Replies in threads you participate in |
| `mention` | self | Comments whose `mentions` name one of your emails — matched on the stored array, so it agrees with the email/Telegram notifier |
| `share` | self | Artifacts shared directly with you |
| `access` | admins | Access requests to private/workspace pages |
| `alert` | members | Metric-alert triggers |
| `metric_watch` | members | One-click table watches that moved sharply (≥ threshold) |
| `stale_data` | members | Google Sheets connections that stopped syncing (7+ days) |
| `unused_artifacts` | admins (workspace) / self (personal) | Monthly suggestion to archive never-viewed published pages |
| `test` | members | Failed artifact safety-net test runs |
| `file` | admins | Spreadsheets and files members forward to the workspace file inbox |
| `agent_done` · `agent_needs_you` · `agent_failed` | self | Agents preview (`agents.v1`) only: an agent finished (its owner), waits for an OK or couldn't finish (its owner and the workspace admins). Once per run per person, only in the workspace it belongs to. Rows carry `agent_id` (`crew:…` · `job:…` · `alert:…`), `pet_state` (`done` · `needs-you` · `failed`), the agent's name in `artifact_name` and a line already in the recipient's language in `summary` |

Failed **job or crew runs** (`run` kind) are promoted into Needs You at query time even though successful runs appear only in Pulse.

A scheduled job that couldn't read its data source because the source didn't answer or didn't take the key has one `run` row with `source_down: true`: its last failed run. Dismissing it does nothing: it goes when any job reads the source well, or when the job is paused. Only people who can use the source get it, the latest 30 at most; on other failed runs, people who can't use the source get `error: null`, and when the run doesn't say its source (deleted, renamed, the page's own, or a run from before this) only whoever made the job, owners and admins get `error`. A rejected query (400) or a rate limit (429) is an ordinary failed run; so are BigQuery's quotas, answers too large and tables that aren't there (403 and 404), and any failure of a source with `credentialScope: per_user`. The source itself says `failingSince` ([data-source-access.md](data-source-access.md)).

A comment that names you is classified as `mention`, not `comment`/`reply`, so turning
the general comment stream down does not silence being named.

## Pulse (ambient kinds)

Aggregated counts for a selected window (`today`, `7d`, `30d`):

| Kind | Default audience | Examples |
| --- | --- | --- |
| `run` | members | Scheduled job and crew executions |
| `publish` | members | New versions published |
| `create` | members | Artifacts created |
| `favorite` | self | Who starred an artifact |
| `view` | self | Artifact page views |
| `connection` | admins | Data sources and connectors wired up |
| `skill` | members | Skills attached to artifacts |
| `member` | admins | People joining the workspace |
| `agent` | self | Workspace AI assistant activity |

## Activity visibility (admin)

Workspace **owners and admins** control who sees each kind. Defaults are privacy-first (e.g. views and favorites default to `self` only).

| Audience | Who sees the event |
| --- | --- |
| `self` | Only the actor (or recipient for shares) |
| `members` | All workspace members |
| `admins` | Workspace owners and admins only |
| `off` | Kind suppressed in this workspace |

Configure in Home **Activity → settings** or via API.

## REST API

All routes require a signed-in session or bearer token and workspace membership (when `workspace` is set).

| Method | Endpoint | Role | Purpose |
| --- | --- | --- | --- |
| `GET` | `/v1/home/activity-feed?workspace=&window=&limit=` | member+ | Needs You + Pulse payload (`needs`, `agent_needs`, `seen`, `pulse`, `actionItems`, `requestedOpen`) |
| `GET` | `/v1/home/event-visibility?workspace=` | member+ | List kinds with labels, tiers, and effective audiences; `canManage` for admins |
| `PUT` | `/v1/home/event-visibility?workspace=` | admin+ | `{ "kind", "audience" }` — set one kind's audience |

### Activity feed

```http
GET /v1/home/activity-feed?workspace=ws_abc&window=7d&limit=50
Authorization: Bearer {token}
```

`window` — `today`, `7d`, or `30d` (default `7d`).

Response includes:

| Field | What it is |
| --- | --- |
| `needs` | Actionable rows still waiting on you (excludes dismissed/opened items) |
| `agent_needs` | Agents preview (`agents.v1`) only, `[]` otherwise: asks an agent made that you decide (`kind: "ask"`, `id` = the approval id, `POST /v1/workspaces/{id}/agents/approvals/{id}/approve\|reject`) and agents whose last run couldn't finish that you can fix (`kind: "failed"`, put away with `POST /v1/home/dismiss-event`). In the bell until decided or fixed; never in `needs` |
| `seen` | Dismissed or opened Needs You events still within the selected window/limit — powers the notifications panel **Seen** tab |
| `pulse` | Aggregated ambient counts per kind |
| `actionItems` | Comment action items assigned to you |
| `requestedOpen` | Count of your outstanding delegations |

Opening a notification card or calling `POST /v1/home/dismiss-event` moves an event from `needs` into `seen` for the signed-in user.

### Set visibility

```http
PUT /v1/home/event-visibility?workspace=ws_abc
Authorization: Bearer {token}
Content-Type: application/json

{ "kind": "view", "audience": "members" }
```

`workspace` query param is required for writes. Returns `{ "ok": true }`.

## Related

- [../core/workspace-home.md](../core/workspace-home.md) — Home layout, Inspector, Edit-Lite
- [../sdk/comments.md](../sdk/comments.md) — comment threads surface in Needs You
- [api.md](api.md#home-activity) — endpoint table
- [SKILL.md](SKILL.md#workspace-admin-surfaces) — admin surfaces
