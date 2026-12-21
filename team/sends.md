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
  only their own page; someone with none is skipped, never given another's; on email
  `page_in_body: true` makes the page itself the email — its published HTML under `body`, in the email
  shell, `<body>` only, no `<style>`/`<script>`, so inline styles), `file` (`file_id`,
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

The answer carries `send` and, for `now`, `run` (`messages`, `skipped` with reasons, `confirmation`)
and, when that firing waits for an OK, `approval { link, needs_tap: true, where }`: the caller's own
one-tap link (an hour). Give the person that link (or tell them it waits in the bell / Home → Needs
you); never approve for them. `POST …/sends/{send}/fire` answers the same way.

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

## Assistant work email (`ai.assistant_mail`, off by default)

- On only where the operator allowed it (`ai.assistant_mail_allowed`, `/v1/admin/features`) and the
  workspace turned it on (`PUT …/assistant-mail` answers `403 NOT_ALLOWED` until the operator allows it).
- The workspace assistant's `write_work_email` drafts one work email on behalf of the workspace (to a
  contact by name, or an address the person typed whole; ≤ 5 recipients, body ≤ 3,500 characters, no
  attachments) and a `mail_send` confirmation only its requester approves with a tap; no autonomy level
  applies. The card shows the whole email (confirmation views: `preview_whole: true`, show every line
  before Confirm). From `EMAIL_AUTOMATED_FROM` as "Sharito de <workspace>", Reply-To
  `reply+<signed token>@<inbox domain>`, mailto `List-Unsubscribe`.
- A reply counts with a valid token from an address this message went to (threading headers are recorded
  as `threaded`, not required); it emits `mail.replied` (`thread_id`, `from`, `threaded`, `text`) and tells
  the requester on Telegram (View the thread / Reply), or the owners and admins if the requester left.
  Another sender is ignored without a bounce; auto-replies are kept quietly; "unsubscribe" suppresses.
- A turn that read a mail thread can only read that thread again and call `write_work_email`.
- REST (full members, not agent tokens): `GET|PUT /v1/workspaces/{id}/assistant-mail` (`{enabled}`,
  owners and admins), `GET …/assistant-mail/threads`, `GET …/assistant-mail/threads/{thread_id}` (a member
  sees their own threads, owners and admins all). Daily caps, counted at the tap: `ASSISTANT_MAIL_NEW_PER_DAY`
  (default 10), `ASSISTANT_MAIL_MEMBER_PER_DAY` (default 20), `ASSISTANT_MAIL_INSTANCE_PER_DAY` (default 200).
