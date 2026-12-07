# Sends

A **send** is a message to people — the workspace **Contacts** or its **members** — on `email`,
`whatsapp` or `telegram`, `now`, `at` a time, on a `cron` or when a trigger fires it. People-facing
guide: docs-site *Teams → Sends*. Full members only; agent tokens get 403; someone outside the
workspace 404.

**Every firing waits for a person's tap.** ShareOut renders each recipient's exact message, seals
it in a confirmation (kind `send`) and sends exactly that once a person approves it. From an API
token, an AI app (MCP) or a page, approving answers `409 NEEDS_TAP` with the person's one-tap link:
hand them the link, never approve for them. Only a workspace owner or admin, in the app, lets a
send go on its own (`policy` `auto_undo` / `auto`, or `set_action_policy` on `send:<id>`); from a
token or MCP that answers `403 APP_ONLY`.

## Set one up

`POST $ORIGIN/v1/workspaces/{id}/sends` (MCP / assistant `create_send`):

```json
{
  "name": "Weekly report",
  "channel": "email",
  "what": { "kind": "artifact", "subject": "Your weekly report", "body": "Hi {{first_name}}: {{link}}",
            "per_recipient": { "<contact id>": { "artifact_id": "<their page>" } } },
  "to": { "selector": { "tags": ["weekly"] } },
  "when": { "kind": "cron", "cron": "0 8 * * 1" },
  "basis": "consent"
}
```

- `what.kind`: `text` (`subject`, `body`), `template` (WhatsApp: `template { name, params }` from the
  registry), `artifact` (`artifact_id` for everyone, or `per_recipient.<id>.artifact_id` — each one
  only their own page; someone with none is skipped, never given another's), `file` (`file_id`,
  members only). Fill-ins: `{{name}}`, `{{first_name}}`, `{{organization}}`, `{{link}}`,
  `{{data.x}}` (from `data` and `per_recipient.<id>.data`), `{{event.x}}` (the triggering event).
  Values are text only: never an address or a header.
- `to`: `contact_ids`, `selector` (`tags`, `external_ids`, `emails`, `all`) — needs Contacts access —
  and/or `members` (user ids or emails). A raw `addresses` entry must be a member's own email or
  linked chat (`400 NOT_A_MEMBER` otherwise): outside people go in Contacts first (`upsert_contacts`).
  200 per firing.
- `basis`: `consent` (default: contacts who opted in on the channel) or `transactional` (also those
  never asked). An opt-out, an unsubscribe or a bounced email always wins.
- WhatsApp: free-form text only within 24 h of the person's last message to the workspace; outside
  it the `what.template` goes (opted-in contacts only). Register templates (owners, admins):
  `PUT …/sends/templates/{name}` `{ provider_name, language, body }` (body with `{{1}}`, `{{2}}`…).

The answer carries `send` and, for `now`, `run` (`messages`, `skipped` with reasons, `confirmation`).

## Check, follow, stop

- `POST …/sends/preview` (MCP `preview_send`): who it reaches, each exact message, who not and why —
  nothing sent or asked. The reply and unsubscribe links are added when it fires.
- `GET …/sends` (`list_sends`), `GET …/sends/{send}` (`get_send`): deliveries per recipient and
  firing — `awaiting_confirmation`, `queued`, `sent`, `delivered`, `read`, `replied`, `failed`,
  `suppressed` — with the provider's message id and why one failed or was held back.
- `POST …/sends/{send}/fire` fires it again now (still waits for a tap); `DELETE …/sends/{send}`
  cancels it and its waiting firings.

## Triggers and replies

- A trigger with `target_kind: "send"` and a send made with `when: { kind: "trigger" }` fires it; a
  cron send owns its `schedule.tick` trigger.
- A reply (email to its reply address, WhatsApp, a Telegram reply) emits `send.replied` with
  `send_id`, `delivery_id`, `from`, `text` — filter a trigger on `send_id` to resume the next step.
  `send.delivered` / `send.failed` follow each message. On WhatsApp an unquoted message counts as a
  reply only when one workspace wrote to that number in the last two weeks; a quoted one always does.
- A send whose creator is no longer a full member, or lost access to Contacts it sends to, is
  `paused` on its next firing (`status_reason` says why; owners and admins are told). Nothing is asked.
