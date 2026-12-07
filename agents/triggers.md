# Workspace triggers (Events → Triggers)

Start a crew when something happens in a workspace: a chat message (WhatsApp, Telegram, Slack), an
email to a page's inbox, a table row added / changed / deleted, a file uploaded, a schedule, a call to
the workspace's signed webhook. Owners and admins only; a trigger sees only its own workspace's events.
People docs: `/crew/triggers/` on the docs site.

## Shape

```jsonc
{
  "name": "Orders by WhatsApp",
  "event_type": "message.received",     // message.received | table.row.inserted | table.row.updated | table.row.deleted
                                        // | file.uploaded | webhook.received | schedule.tick | sync.* | confirmation.* | send.*
  "filter": {
    "all": [{ "path": "channel", "op": "equals", "value": "whatsapp" }],   // every one passes
    "any": [{ "path": "text", "op": "contains", "value": "pedido" }],      // optional: one passes
    "classify": { "question": "Is this a customer placing an order?", "path": "text" } // optional, asked last
  },
  "target_kind": "crew", "target_id": "crew_…",   // send / process targets come with their slices
  "input_map": { "who": "from.user_id", "text": "text" }, // optional: what the crew gets (default: the payload)
  "priority": 100, "exclusive": true,             // lower first; exclusive stops the rest
  "rate_limit": 10, "rate_window_s": 3600,        // optional
  "dedupe_window_s": 600,                         // same dedupe key starts it once
  "artifact_id": "art_…",                         // optional: only that page's events
  "cron": "0 9 * * 1"                             // schedule.tick only (UTC)
}
```

Ops: `equals`, `not_equals`, `in`, `not_in`, `contains`, `regex`, `exists`, `not_exists`, `gt`, `gte`,
`lt`, `lte`; `ref: "other.path"` instead of `value` compares two fields (`row.spend` gt ref `row.budget`).
`regex` is RE2 (linear time): classes, `\d \s \w \b`, `{n,m}`, alternation, groups, `ignore_case`; no
backreferences or lookarounds (refused at save). `\s`/`\w` are ASCII (Unicode spaces in the text are read
as a plain space first); write `\x{e9}`, not `\u00e9`. ≤ 200 chars, reads 2,000 chars of the value; one
write's regex matchers read ≤ 50,000 chars in all. `(?:pedido|order)\s*#?\d+` and `order\s*#\s*\d+` work.
`classify` is one yes/no call to a cheap model, asked last (after the matchers, the rate limit and the
dedupe), billed to the workspace's AI budget, at most 200 per workspace per hour. It is not a security
boundary: for email also match `from.verified` equals `true`.

Payloads: `message.received` → `channel`, `from` (`user_id`, `address`), `text`, `attachments`,
`thread` (+ `subject` for email); `table.row.*` → `table`, `row`, `previous`, `changes`, `row_id`;
`file.uploaded` → `filename`, `mime`, `size_bytes`, `file_id`; `webhook.received` → `body`.

## Behavior to rely on

- A chat message a trigger takes goes to its crew **instead of** the assistant; one nothing takes
  reaches the assistant as before. Email always lands in the page's inbox and runs its email jobs.
- Who can be started: a trigger scoped to a page (`artifact_id`) needs a crew whose owner opens that
  page; a trigger on the whole workspace needs a crew owned by an owner or admin, and an event about a
  page reaches it only if that owner opens the page (`NO_ACCESS` otherwise). A crew's owner reads every
  chat message the crew takes. A `schedule.tick` + `cron` that starts a crew is stored on the crew's page.
- One write starts each crew at most once, its matching rows' values (or input_map fields) in the input up
  to 32 KB, then ids with `truncated`; joining rows don't classify — they carry `"classified": false` (rows past the
  5-per-write cap `"classified": "skipped_cap"`), so the crew re-checks them. A trigger's events join its waiting run
  instead of queuing another. At most 3 regex matchers per trigger, 50,000 regex
  characters per write, 60 classify questions per trigger per hour, 5 per write. Saving a crew schedule
  returns a `note` when it moved `artifact_id` to the crew's page. `ack_text` is sent as
  "<Workspace>: <text>", plain. `ack_text` (message triggers) is sent once to the sender when
  the crew takes the message. The crew routes
  (`/v1/data/{id}/crew/triggers`) only see the crew's own triggers.
- A paused crew, or one that can't run on the instance, doesn't start (the message then goes to the
  assistant); a busy owner queues the run, and if the queued run expires the assistant answers it.
- New message triggers default to `rate_limit` 120/h, row triggers 60/h (`null` = none).
- Rows a crew writes with its own tools emit no events; a write is an event only when a trigger listens
  on that page. Synced tables send `table.row.*` with `row_id` and `changed` (field names, no values).
- Events are kept 30 days, only for types (and pages) some trigger listens to, each with one verdict per
  trigger (`matched`, `reason` — field names and tests, never values). An event that started nothing
  keeps no payload; chat text is kept 7 days. Readers see events of pages they open only, and other
  members' chat messages as "message from a member". Reads are in the Activity log.

## Calls

| Do | REST | MCP |
| --- | --- | --- |
| List | `GET /v1/workspaces/{id}/triggers` | `list_triggers` |
| Create / change | `POST …/triggers`, `PATCH …/triggers/{trigger}` | `save_trigger` |
| Delete | `DELETE …/triggers/{trigger}` | `delete_trigger` |
| Would it match, and why (starts nothing) | `POST …/triggers/dry-run` `{ event: { type, payload }, trigger_id?, filter?, classify? }` | `dry_run_trigger` |
| Recent events + matches | `GET …/events[?type=&status=]`, `GET …/events/{event}` | `list_events` |
| Signed endpoints | `GET/POST …/event-webhooks`, `POST …/event-webhooks/{hook}/rotate`, `PATCH/DELETE …/event-webhooks/{hook}` | — |

In the assistant: the `triggers` tool (Automations toolkit). The REST routes take an owner's or admin's
session or personal API token; agent tokens are refused (`INSUFFICIENT_SCOPE`) — agents use the MCP tools,
which act as the owner or admin who connected them. Always dry-run a new filter on a realistic payload
before saving it.

## Flows in a page (Markdown + `flows/*.json`)

A page can carry its own triggers: every file under `flows/` ending in `.json` is one flow, and its
body is exactly the `save_trigger` body (same fields, same checks), except that `artifact_id` is always
the page itself and `trigger_id` / `workspace_id` are not allowed. The main file can be Markdown: with no
`entrypoint`, a multi-file publish picks `index.html`, else `index.md`, else `README.md`, else the lone
file. Relative links from the Markdown (`flows/pedido.json`, `otra.md`) open those files under the page.

```jsonc
// publish_artifact (MCP) or POST /v1/publish — no entrypoint needed
"files": [
  { "path": "index.md", "content": "# Pedidos\n\nLos pedidos por WhatsApp van al equipo de ventas. Flujo: <flows/pedido.json>." },
  { "path": "flows/pedido.json", "content": "{\"name\": \"Pedido por WhatsApp\", \"event_type\": \"message.received\", \"filter\": {\"all\": [{\"path\": \"channel\", \"op\": \"equals\", \"value\": \"whatsapp\"}], \"classify\": {\"question\": \"¿Es un cliente haciendo un pedido?\", \"path\": \"text\"}}, \"target_kind\": \"crew\", \"target_id\": \"crew_…\"}" }
]
```

Every new version of the page (publish, `update_artifact`, `edit_artifact`, a source-editor save,
`restore_version`) applies its flow files: a new file creates its trigger, a changed file updates it (a
field taken out of the file goes back to its default), a file gone deletes its trigger. Only the triggers
made from this page's flow files are touched — never one made by hand, another page's or another
workspace's. The result lists each flow file under `flows` (REST JSON; MCP text "Flows:"): `created`,
`updated`, `removed`, `unchanged` or `skipped` with the reason. A bad flow file never fails the publish:
it is `skipped` and its trigger (if any) stays as it was. Only an owner or admin of the page's workspace,
as a person (not an agent token or an auto-connect connection), applies flows; anyone else still
publishes, every flow is `skipped` and `flows_note` says why. At most 20 flow files of 32 KB each.
Dry-run a new filter with `dry_run_trigger` before writing it into a flow file. Flow files open only for
people who edit the page (viewer, `GET …/files`, `get_artifact` `include_files`, `read_artifact`; never on
the content domain); everyone else gets not-found, on public pages too. Another `.md` of a Markdown page
(`otra.md`) opens rendered, like the main file.

## Signed webhook

`POST /v1/hooks/{whk_id}` with `X-ShareOut-Timestamp: <unix s>`, optional `X-ShareOut-Event-Id`
(dedupe key) and `X-ShareOut-Signature: sha256=<hex HMAC-SHA256("<timestamp>.<event id>.<raw body>",
secret)>` (empty event id when none). Older than 5 min, badly signed or replayed → 401; good → 202 (also
when no trigger listens: then nothing is recorded). Body ≤ 64 KB. The secret is returned once on create /
rotate.
