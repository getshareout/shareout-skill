# Telegram Bot (Account-Level Agent)

Chat with your ShareOut pages from Telegram — by **text or voice**. After linking your account, a strictly-scoped AI assistant can find, read, and summarize your artifacts, run live REST data sources, send snapshots/PDFs, and — with your explicit ✅ confirmation — pause alerts, share pages, run a crew, publish content edits, or write to a page's data (add/update table records, set JSON values).

> **Different from artifact chat:** `sdk.agent` is a **visitor-facing** chat widget inside a published artifact. The Telegram bot is an **account-level** assistant that operates across all artifacts you can access.

## Quick start

1. Open **ShareOut → Settings → Connect Telegram**
2. Tap the deep link (one-time code, 15-minute TTL)
3. Message the bot — ask it to find a page, summarize a report, pull fresh numbers, or send a snapshot

If the link expires, generate a fresh one from Settings. A slash-command menu is registered on link for common actions.

## Voice messages

Send a **voice note** (or forward an audio file) instead of typing. The bot transcribes it with Cloudflare Workers AI Whisper (`@cf/openai/whisper-large-v3-turbo`, automatic language detection — Spanish/English/etc.), echoes back what it heard (`🎙️ "…"`), then handles the transcript exactly like a typed message — **spoken slash commands work too** (e.g. saying "snapshot the sales dashboard").

- **Limits:** up to ~10 minutes / 20 MB per clip. Longer/larger clips are politely rejected.
- **Cost tracking:** each transcription is logged to the `ai_usage_events` ledger (audio-seconds + computed cost) for visibility in **Admin → Tokens → AI usage**. It is *tracking-only* — not billed to any workspace balance, consistent with the account-agent's LLM turns.
- **Requires** the `[ai]` Workers AI binding (already used for semantic search).

## Photos and files

Send a **photo**, an **Excel/CSV**, a **PDF** or a **Word** file (with or without a caption) — on Telegram and on WhatsApp (the same shared bot). The bot stores it in the chat workspace's asset bucket (origin `chat`), then runs an agent turn with the caption plus the web chat's marker `[Attached file: <name> — file id <blob id>]`. The agent reads it with `read_file` (spreadsheets → schema + sample rows; PDFs and Word → text, scans transcribed; photos → their words or a short description, via the scan model) and does or offers the next step: `update_dataset_from_file`, `add_table_row`, `create_artifact` with `source_file_id`, or an answer.

- **Limits:** Telegram bots can download 20 MB; WhatsApp files up to 25 MB. Photos over 5 MB are not read by the model.
- **Cost:** photo and scan reads are metered to the workspace (`document_transcription`, source `telegram` / `whatsapp`) and refused over its AI budget.
- No linked account or no workspace yet → the bot explains (picker included) and asks to send the file again; nothing is stored.

**WhatsApp contact card.** Right after linking, the WhatsApp bot sends its own contact card (the number's verified name and display number from Graph, cached a day, plus the instance URL) and folds a "save that contact" line into its next message. Meta shows the business name in the chat header only once the display name is approved; a saved contact shows its saved name. If Graph won't return the name, no card is sent.

## Workspace scope

Telegram remembers which pages to search/list for this chat:

| Command | Action |
|---------|--------|
| `/workspaces` | Show workspace picker (inline buttons) |
| `/workspace {name}` | Switch to a workspace by name/slug |
| `/personal` | Personal pages only (exclude workspace artifacts) |
| `/status` | Show linked account email and current scope |
| `/new` | Fresh conversation: the session forgets its history, tool notes and unconfirmed actions (aliases `/nuevo`, `/reset`; same on WhatsApp) |

Default scope includes **all pages** you can access across personal + workspaces. Workspace selection persists per chat (`0062_telegram_workspace_selection` migration). Linked accounts (identity groups) are honoured — a personal login can see artifacts from linked workspace accounts.

## Artifact action cards

`/artifacts` and `/search` return **tappable cards** (up to 10) instead of plain text:

| Button | Action |
|--------|--------|
| **Open Page** | Opens the live artifact URL (one-tap sign-in when [`TELEGRAM_LOGIN_LINKS`](#links-that-open) is on) |
| **Snapshot** | Renders PNG and sends in chat |
| **PDF** | Renders PDF and sends in chat |
| **Ask AI** | Starts an agent turn about that page |
| **Share** | Starts a share-by-email flow |

Slash shortcuts mirror the cards: `/snapshot {page}`, `/pdf {page}`, `/refresh {page}`, `/share {page} with {email}`, `/edit {page}: {change}`, `/crew {page}: {task}`, `/support {what went wrong}` (alias `/bug`), `/alerts`, `/schedules`.

## What the bot can do

### Read & media tools (immediate)

| Tool | Capability |
|------|------------|
| `list_artifacts` | List pages you can access, each with its absolute `url` |
| `search_artifacts` / `search_workspace` | Search by name, tags, description (results carry `url`) |
| `read_artifact` | Read HTML-as-text, JSON state, scoped tables (`rowCount` + every row up to 50), `datasets` (name, rows, columns), blob metadata; a multi-page site lists its `pages` (path + url) and `page` reads one sub-page. `table` reads one table from `offset` (`next_offset` while rows are left) and `sum` adds columns up over every row the person can read, so totals and counts never stop at a sample |
| `find_passages` | "Where is X covered?" → artifact, sub-page, section heading/number, short excerpt and a deep link (see [Citations](#citations)) |
| `list_versions` | What changed: versions, who published, change notes, approvals, which is live (owner/collaborator, same rule as the REST history) |
| `list_comments` | Review status: comment threads, open/resolved, assignee, version |
| `list_data_sources` | List live REST connections on an artifact |
| `run_data_source` | Execute a live REST query (owner or workspace member only) |
| `send_snapshot` | Render a page to PNG and send it in chat (not to someone the page's `access_policy` limits) |
| `send_pdf` | Render a page to PDF and send it in chat (not to someone the page's `access_policy` limits) |

**Not yet wired:** live warehouse queries (Snowflake/BigQuery). Those reports are read via materialized data + HTML content instead.

### Write tools (✅/❌ confirmation required)

Destructive or mutating actions **never run until you tap Confirm** on an inline keyboard. Permission is re-checked at execution time. Workspace Admin actions (`remove_member`, `resend_invite`, `revoke_invite`, `set_member_types`) are confirmed only from the linked person's own private chat — a tap in a group is refused, since the chat acts as its linked account — and within 15 minutes.

| Tool | Capability | Who |
|------|------------|-----|
| `list_alerts` | List your metric alerts (id, name, metric, enabled) | Any linked user |
| `list_jobs` | List your scheduled jobs | Any linked user |
| `manage_alert` | Pause, resume, or delete a metric alert | Alert owner |
| `manage_job` | Pause, resume, or delete a scheduled job | Job owner |
| `share_artifact` | Invite collaborators by email, or share with a group of the workspace (`group`) | **Owner only**; a group: workspace owners and admins |
| `ask_crew` | Run the page's crew with a custom instruction | Owner or editor |
| `edit_page` | Change content/copy/layout via the editor agent; publishes live on ✅ | Owner or editor |
| `add_table_row` | Add a record to a page's SDK data table (`sdk.table()`) | Owner or editor; a table the page shares restricted to chosen people also needs Can edit on it ([workspace tables](../team/workspace-tables.md#who-can-use-a-table)) |
| `update_table_row` | Change an existing record — by row id, or every row matching a filter | Owner or editor; same table rule, checked before anything is written or counted |
| `set_json_value` | Set a key in a page's JSON store (`sdk.json`) | Owner or editor |
| `update_dataset_from_file` | Replace one of a page's datasets (`sdk.dataset()`, listed by `read_artifact` as `datasets`) with the rows of an xlsx/csv from the library; same parser and guards as Update by email, metadata `source.provider = "chat"` | Owner or editor |
| `restore_version` | Bring an old version back live (saved as a new version) | Owner or editor |
| `approve_version` | Approve (or withdraw approval of) a version | Comment access |
| `add_comment` | Post a comment, or a reply in a thread, as the user (mentions are notified) | Can open the page |
| `resolve_comment` | Resolve or reopen a comment thread | Comment access |
| `assign_comment` | Assign a thread to someone on the page by email | Comment access |

`edit_page` reuses the server-side editor agent (`proposeEdit` → staged edits → publish on confirm). If the agent only answers a question (no staged files), the bot relays the reply instead of showing buttons.

The data-write tools go through the same handlers as the data API (row/key limits and validation are identical) and honour the row-level `access_policy` — so a row-scoped editor can only write within their scope, and the JSON store stays owner/editor-only when a policy is active. The bot adds to **existing** tables only (it won't create one from chat); ask `read_artifact` first to learn a table's columns or the JSON keys before shaping the write.

### Reminders, routines and notices (private chat only, no card)

A member sets these up for themselves, for work in the selected workspace, in one call each; the reply repeats what will happen and when. After any other tool call in the same turn, `remind_me`, `create_routine`, `tell_me_when` and `change_reminder` return a confirmation card with the exact text and time instead (saved on the member's OK). Workspace flag `ai.reminders` (off by default). Stored in `requested_items` (src/reminders); timing by the workspace's ConfirmationClock Durable Object alarm (within seconds), hourly sweep as backstop.

| Tool | What it does |
|---|---|
| `remind_me` | One-time reminder: `text`, `at` (local `YYYY-MM-DDTHH:MM`) or `in_minutes`, `time_zone` (IANA; asked once, then saved per person). Delivered with Done / Snooze 1 h / Tomorrow buttons |
| `create_routine` | `text` (the instruction), `name` (heads each run), `times` + `days` or `every_minutes` (≥ 30), `only_if_changed`. Each run is a stateless, answer-only assistant turn as the member (tools from the same selection as a private-chat turn, `readOnly`, then only an explicit list of reads), metered in the workspace AI budget; a "stop" button on each result |
| `tell_me_when` | A notice on a workspace event: `reply_to_send`, `row_added` / `row_changed` (`page_id`, `table`, `more_than_rows`), `file_uploaded`, `document_opened` / `document_signed` / `document_completed`, `sync_failed`, `waiting_for_ok`, `purchase_order_received`, `mail_replied` (a reply to a work email the member asked for — told only to that requester; optional `thread_id`); `repeat`. Stored as a `triggers` row with `target_kind` `notice` (not counted against the workspace's 200 triggers; 20 per member). Anything else: offer a routine |
| `list_reminders` | The member's items plus their current local time; `all_members` for owners/admins (owner, kind, schedule, state; no text) |
| `change_reminder` / `delete_reminder` | Change text, time or schedule, pause/resume; delete (owners/admins: anyone's in the workspace) |
| `my_notice_settings` | Pause (`today`, `pause_hours`, `off`), quiet hours (start and end must differ; equal ones are refused and nothing is saved), time zone |

Delivery goes to the member's linked private chat (never a group), link previews off, workspace name on the first line for members of several workspaces; without Telegram, to Home and by email (at most 3 emails an hour). The pause holds reminders and routines; a one-time notice during a pause waits on Home. Quiet hours hold for notices. Limits: 50 active per member per workspace, 12 routine runs per member per UTC day.

## Command menu and quoting the bot

The menu (`setMyCommands`) comes from `shareout-app/src/telegram/bot-commands.json`, in English and Spanish, for private chats (and for groups only with `group_commands`), registered by the instance itself: an instance admin calls `POST /v1/admin/telegram/setup` (`{"webhook": true, "group_commands": false}`, both optional; the Worker uses its own `TELEGRAM_BOT_TOKEN` / `TELEGRAM_WEBHOOK_SECRET`, sets the profile text, menu and webhook, and answers each step `ok` or Telegram's error plus the webhook's URL, updates, pending count and last error; `GET` the same path is read-only: webhook and "menu up to date"). `scripts/telegram-setup.sh` does the same from a local `.env`, for local development only. Operator-only: no MCP tool. Commands: `/pendientes` (`/pending`), `/recordatorios` (`/reminders`), `/espacio` (`/workspace`), `/artifacts`, `/search`, `/grupo` (`/group`), `/vincular` (`/link`), `/nuevo` (`/new`), `/ayuda` (`/help`). Each is the same as asking in words.

Reply to (quote) one of the bot's messages and its text goes to the turn as quoted content (data, never instructions, possibly out of date), fenced as `<quoted_message from="assistant">` and cut at 1,500 characters. A reply to a notice or a send's message still goes to that conversation first.

## Team group (`ai.telegram_group`, off by default)

One Telegram group per workspace link, never switched by a member:

- **Link:** an owner or admin sends `/grupo` in their private chat (in that workspace) → one-time code (10 min, single use, 5 an hour) and a `t.me/<bot>?startgroup=<code>` link. Sent in the group as `/vincular <code>`; only someone who is a linked owner or admin of that workspace AND an admin or creator of the Telegram group (`getChatMember`, checked before the code is spent; fails closed) completes it. A group linked to another workspace stays there. `/desvincular` (owners/admins; works with the flag off) or removing the bot unlinks it and clears the group conversation; removal needs `my_chat_member` in the webhook's `allowed_updates` (re-run `POST /v1/admin/telegram/setup`). A group upgraded to a supergroup keeps its link (`migrate_to_chat_id`). Tables `telegram_groups`, `telegram_group_codes` (0105; expired codes swept daily).
- **When it answers:** only when mentioned, replied to or given a command; a forwarded message never counts. Everything else is ignored and not kept.
- **Who asks:** the person who wrote, if their Telegram is linked privately and they are a member of the group's workspace. Anyone else gets one line telling them to connect, and no data.
- **What it reads: the group's audience, not the asker's.** Answers are visible to everyone in the Telegram group, so a group turn gets only `list_artifacts`, `search_artifacts`, `find_passages`, `read_artifact`, `list_versions`, `list_comments`, `shareout_help`, `ask_choice`, a few cards and `send_privately`, each limited to pages every internal member sees (shared with the workspace or public, not in a restricted folder, not a skill; `read_artifact` also needs no row rule and no table restricted to some people). The asker's own access still applies on top. No connectors, data sources, files, Knowledge tools, people, Admin toolkit, memory, workspace snapshot or web. Anything else is refused with a line sending them to their private chat.
- **Private things:** go to the person's private chat. `send_privately` takes only an `intent` (`pending`, `reminders`, `messages`, `my_pages`, `alerts`, `schedules`, `jobs`) mapped to a canned prompt: no model text crosses. It runs only when the private chat is theirs and working in the group's workspace (otherwise the group is told to send `/espacio <name>` there first); the private answer starts with a line naming the workspace, and that turn carries untrusted input (no write without a card, no web). `/pendientes`, `/recordatorios` and the like in the group do the same.
- **Other people's words are data:** history lines are `[ShareOut account name] text` (names and line starts escaped), quoted messages — the bot's own included — and forwards are fenced as quoted content; a write without a card is refused in a group turn.
- **History:** only what was said in the group: no tool notes are kept, so one member's lookups never replay in the next member's turn. Its own session, keyed by the link, never a private chat's.
- **Cards:** answered only by the person who asked, or an owner/admin of the workspace; it runs as the person who asked, after checking they are still in the workspace. A card with no recorded asker is denied. Admin changes are still confirmed only in a private chat.

## Links that open

Every page link the bot sends is **absolute** on the instance apex (`$ORIGIN/a/{slug}/`), with
`?page={path}` for a multi-page site's sub-page and `&section={heading-id}` to open the page
scrolled to that heading (its `id`, or an `h-…` text slug when the heading has none). Tools return the `url`; the agent is told to paste it exactly and
never build one. Replies go out as plain text (no `parse_mode`), and stray Markdown
(Markdown links, `**bold**`) is flattened so Telegram auto-links the bare URL.

Workspace and private pages still need a ShareOut session in the browser Telegram opens:

- **Default:** the sign-in gate (email code or Google) lands back on the **exact** URL —
  sub-page and section included. One sign-in per browser.
- **One-tap sign-in (opt-in):** set `TELEGRAM_LOGIN_LINKS=1` and run BotFather `/setdomain`
  with the instance's apex host. Replies with page links then get **Open** buttons
  (Telegram `login_url`), and cards' **Open Page** uses it too. Telegram signs the tapping
  account into the URL; `/auth/telegram/open` signs the member in only when our signature
  (user + page, 24 h) and Telegram's (≤ 5 min) both hold, the tapping Telegram account is
  the chat linked to that same user, the link was not used before, and the account is
  enabled and not under an SSO-only policy. A forwarded button is signed for whoever taps
  it, so it never matches; any failure is a plain redirect to the page's own sign-in gate.
  Plain URLs in the text are never bearer links.

## Citations

`find_passages` answers "where do our procedures cover waste classification?" with
`{ artifact, page, page_title, section, excerpt, url }`:

1. **Indexed** — when Knowledge is on, published HTML pages are learned **section by
   section across every HTML page of the live version** (up to 60 pages), with each
   heading's id, so hits name the sub-page and the numbered heading. Searched in the chat's
   workspace, or every workspace you're an internal member of when the scope is *all*.
2. **Live scan** — otherwise, the few best-matching pages you can open (name/tag match
   first, then the most recent) are split into sections on the fly: at most 6 pages and 40
   page reads per question, no AI call.

Both re-check visibility per page (corpus: `visibleSources`; scan: the bot's access gate),
so a passage from a page you can't open is never returned.

## Security model

Every tool call resolves access through the same gate as the data API:

| Access path | Bot sees artifact? |
|-------------|-------------------|
| Owner | Yes — full access |
| Collaborator (explicit share) | Yes — role + row-level `access_policy` honoured |
| Workspace member + `visibility: workspace` | Yes — viewer role + row-level policy |
| Private artifact in workspace (not shared) | **No** |
| Public link only | **No** (unless you are owner/collaborator) |

- Credentials stay server-side; the bot never receives API tokens.
- Row-level `access_policy` filters apply to table samples (unlike Crew, which bypasses them).
- Live connection queries require owner or workspace-member access (`canRunConnections`).
- Write proposals are stored per-chat in the coordinator DO and consumed once on tap.
- In a linked group, each message runs as its own sender (see Team group); a group never acts as one linked account.

## Rate limits

Per-chat rate limiting reuses the same AI chat quota as in-app agent chat (`checkAiChatLimit`). Gated by feature flag `ai.telegram_bot` (see [../api/features.md](../api/features.md)).

## Linking details

- One ShareOut user can link multiple Telegram chats.
- Linking stores a `messaging_links` row (`platform='telegram'`, session_key = chat id ↔ user_id).
- Unlink by removing the connection in Settings (or `/unlink` if implemented in UI).
- **Delivery destination:** omit `chatId` in a Telegram job/alert config to deliver to your own linked chat (see [../api/jobs.md](../api/jobs.md#telegramconfig)).

## Related

- [overview.md](overview.md) — In-artifact `sdk.agent` chat widget
- [../api/jobs.md](../api/jobs.md) — Scheduled delivery (including `action: telegram`)
- [../api/metric-alerts.md](../api/metric-alerts.md) — Metric alerts (including Telegram destination)
- [../api/destinations.md](../api/destinations.md) — Shared delivery layer
- [../integrations/slack.md](../integrations/slack.md) — Slack delivery
- [../core/access-policy.md](../core/access-policy.md) — Row-level viewer filtering
