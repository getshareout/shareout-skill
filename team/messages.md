# Messages: direct messages and channels

People in the same workspace write to each other inside ShareOut: **one-to-one direct messages**, and **channels** (group conversations by topic). A message can point at a page; a channel message can also carry a confirmation the readers who decide it can Confirm or Reject in place. Channels: see [Channels](#channels) below.

Every way in uses the same rules:

| Where | How |
| --- | --- |
| Home | **Messages** menu (conversations + composer, **New** → New message picks a person, New channel starts a channel; chips and search filter the list) and the bell (unread conversations) |
| ShareOut assistant (Home chat, Telegram) | `send_message` (shows a confirm card; sent only after the person taps confirm) and `read_messages` |
| MCP (Claude, ChatGPT…) | `send_message` (two steps: a stored draft, then a single-use `confirm_token` valid 10 minutes) and `read_messages` — see [../integrations/mcp-connector.md](../integrations/mcp-connector.md) |
| REST API | `/v1/workspaces/{workspaceId}/messages…` (below) |

## Rules

- Both people are **internal, active members** of the workspace. External members count only when their type includes Messages: without "see people" they write only to people who already messaged them or shared a page with them (`/messages/people` lists just those), and any internal member can write to them. Client portal guests, service accounts (workspace agent tokens) and disabled users can neither send nor receive. Nobody can message themselves.
- Conversations belong to one workspace; the same two people in two workspaces have two separate conversations.
- `artifact_id` is accepted only for a page in that workspace that the **sender** can open.
- At most 4000 characters per message; 120 messages per sender per hour across every surface (429 `RATE_LIMITED`).
- A message written anywhere but Home's composer carries `sentVia` (`api`, `mcp`, `assistant`) and shows as **written through their assistant**.
- The recipient sees it on Home and gets a ping on their linked Telegram with a link that opens the conversation (`/home#l/messages/{senderUserId}` on the workspace's host).
- Replying marks what came before as read.
- Messages can be turned off per workspace (feature `collab.messages`, on by default; see `GET /v1/features`). Off: no Messages menu or bell entries, every route below answers `403 FEATURE_DISABLED`, and `send_message` / `read_messages` say "Messages are turned off in this workspace." Tell the person plainly; don't retry or look for another way to send. Stored conversations are kept and come back when it is turned on.

## REST endpoints

Session or personal token (`so_…`). Workspace agent tokens (`sot_…`) are refused: a message is from a person.

```http
GET  /v1/workspaces/{workspaceId}/messages                  # your conversations (?unread=1, ?limit) + unread total
POST /v1/workspaces/{workspaceId}/messages                  # send {to, text, artifact_id?}
GET  /v1/workspaces/{workspaceId}/messages/unread           # { unread }
GET  /v1/workspaces/{workspaceId}/messages/people           # who you can write to
GET  /v1/workspaces/{workspaceId}/messages/with/{userId}    # one conversation, newest first (?before=<ISO>, ?limit)
POST /v1/workspaces/{workspaceId}/messages/with/{userId}/read   # {up_to?}: the newest createdAt you showed
```

### Send

```bash
curl -X POST "$SHAREOUT/v1/workspaces/$WS/messages" \
  -H "Authorization: Bearer $SHAREOUT_TOKEN" -H 'Content-Type: application/json' \
  -d '{"to": "Martín", "text": "The October numbers are in", "artifact_id": "art_…"}'
```

`to` takes a user id, an email, or a name (accents and case ignored; first-name or "first last" prefixes work). Answers:

| Status | Code | Meaning |
| --- | --- | --- |
| 201 | — | `{ message, thread_id, recipient }` |
| 409 | `RECIPIENT_AMBIGUOUS` | Several people match; `candidates` lists them — ask which one |
| 404 | `RECIPIENT_NOT_FOUND` | Nobody in this workspace matches (or they are external / a service account) |
| 400 | `RECIPIENT_IS_SELF`, `MESSAGE_EMPTY`, `MESSAGE_TOO_LONG` | |
| 404 | `ARTIFACT_NOT_FOUND` | The page is not in this workspace or the sender cannot open it |
| 403 | `FORBIDDEN` | The caller is not an internal member of the workspace |
| 403 | `FEATURE_DISABLED` | Messages is turned off for this workspace (`feature: "collab.messages"`) |
| 429 | `RATE_LIMITED` | Over 120 messages in the last hour |

### Shapes

```jsonc
// MessageView
{ "id": "dm_…", "body": "…", "sentByMe": true, "senderId": "usr_…",
  "sentVia": "web" /* api | mcp | assistant */, "artifact": { "id": "art_…", "name": "…", "slug": "…" } | null,
  "createdAt": "2026-11-19T22:05:18.374Z" }
// ThreadSummary (GET /messages)
{ "id": "dmt_…", "with": { "id": "usr_…", "name": "…", "email": "…", "picture": null },
  "last": { "body": "…", "sentByMe": false, "sentVia": "web", "at": "…" }, "unread": 2, "lastMessageAt": "…" }
```

## Channels

A channel is a named group conversation with a topic, inside one workspace. Same storage, rate limit (120 posts per sender per hour, shared with direct messages) and `collab.messages` switch as direct messages.

- **Who:** members of the channel who can use Messages in the workspace. Internal members create channels and add people (`members` must be workspace members who can use Messages: internal, or External whose type includes Messages); anyone leaves; the creator and workspace owners/admins take others out. External members see only channels they were added to. Anyone else gets `404 CHANNEL_NOT_FOUND` — never a hint the channel exists. Nothing crosses workspaces.
- **Names** are unique per workspace, case-insensitive (`409 CHANNEL_EXISTS`), ≤ 60 characters; a leading `#` is dropped. Topic ≤ 200. Up to 200 people.
- **Pages:** `artifact_id`, or the first ShareOut page link (`…/a/<slug>/`) in the text, links a page the **sender** can open in this workspace. **Linking shares nothing.** Each reader gets `link: {id, name, slug, visibility}` only if they can open the page *now*; otherwise `link: {hidden: true}` with no name. If people need it, share the page with them (share tools), don't just link it.
- **Confirmations:** `confirmation_id` posts a pending confirmation as a card (the sender must be able to see it). Each reader gets `action: {kind: "confirmation", id, shortId, title, status, canDecide, payloadHash, lines, requestedBy, waitingOn}` if they may see it, else `{kind, hidden: true}`. Deciding goes through the confirmations API (`POST …/confirmations/{id}/decide {decision, payload_hash}`) or `decide_confirmation` — the card adds no new way to approve.
- **Unread:** each channel's `unread` is on its row; the rail badge, the bell and `GET …/messages/unread` count direct messages only. Channel posts ping nobody on Telegram.

```http
GET    /v1/workspaces/{workspaceId}/messages?channels=1                 # conversations + channels (the Messages view)
GET    /v1/workspaces/{workspaceId}/messages/channels                   # { channels: ChannelSummary[] }
POST   /v1/workspaces/{workspaceId}/messages/channels                   # {name, topic?, members?: [userId]} → 201 { channel }
GET    /v1/workspaces/{workspaceId}/messages/channels/{id}              # { channel, messages } newest first (?before, ?limit)
PATCH  /v1/workspaces/{workspaceId}/messages/channels/{id}              # {name?, topic?}
POST   /v1/workspaces/{workspaceId}/messages/channels/{id}/messages     # {text, artifact_id?, confirmation_id?} → 201 { message }
POST   /v1/workspaces/{workspaceId}/messages/channels/{id}/read         # {up_to?}
POST   /v1/workspaces/{workspaceId}/messages/channels/{id}/members      # {users: [userId]} → { added }
DELETE /v1/workspaces/{workspaceId}/messages/channels/{id}/members/{userId}   # leave, or take someone out
```

```jsonc
// ChannelSummary
{ "id": "dmt_…", "name": "ventas", "topic": "…", "memberCount": 4, "unread": 2,
  "last": { "body": "…", "sentByMe": false, "senderName": "Ana", "at": "…" } | null, "lastMessageAt": "…" }
// ChannelDetail
{ "id": "dmt_…", "name": "ventas", "topic": "…", "createdBy": "usr_…", "members": [Person], "you": "usr_…", "canEdit": true, "canRemove": false }
// ChannelMessage
{ "id": "dm_…", "body": "…", "sentByMe": false, "sender": Person | null, "sentVia": "web",
  "link": { "id", "name", "slug", "visibility" } | { "hidden": true } | null,
  "action": { "kind": "confirmation", … } | { "kind": "confirmation", "hidden": true } | null, "createdAt": "…" }
```

MCP: `send_message` with `channel` (name or id) instead of `to` posts to a channel the person is in — same two steps with a `confirm_token`, plus optional `confirmation_id`. `read_messages` with `channel` reads it (unread from the oldest, read up to the last one returned); without arguments it also lists the person's channels. Show the person the draft and that it reaches **everyone in the channel** before confirming. ShareOut's own assistant does not post in channels yet.

Reading a conversation does not mark it read; `POST …/with/{userId}/read` does, up to `up_to` — the createdAt of the newest message you showed — so a message that arrived after it stays unread (it lands on the newest real message at or before `up_to` and never moves back; without a body, everything there is now). Home sends it for what is on screen. `read_messages` (assistant and MCP) returns unread messages from the oldest, 20 at a time with `more_unread` for the rest, and reads up to the last one returned.
