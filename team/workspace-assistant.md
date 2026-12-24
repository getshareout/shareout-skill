# Workspace Assistant

The **workspace assistant** is the chat helper on workspace Home. Signed-in members ask
questions about pages, connectors, and team — and (when enabled) run **read-only** queries
against warehouse connectors, propose schedules, or (on Home) open artifacts in the canvas.

It shares one engine with the **Home agent** (`/v1/home/agent/*`) and the workspace route
(`/v1/workspace/{id}/agent/*`). Same SSE protocol, named **threads**, confirmation cards,
and streaming artifact builds — scoped per workspace (or personal Home).

This is **not** the in-artifact visitor chat agent — see [agents/overview.md](../agents/overview.md).

Load [SKILL.md](SKILL.md) first.

## Availability

Gated by the `ai.web_agent` feature flag (`GET …/features`, or read-only under Admin → General → Features). On **self-host /
OSS**, enable the flag if the dock is missing — do **not** send users to a billing upgrade
page.

When disabled, the assistant panel and its top-bar button are hidden and the API returns `404`. There is no plan
or credit purchase, but a workspace admin can set a **monthly AI budget** (Admin → Billing);
once it is reached, new AI calls are refused with code `workspace_budget` until the first of
next month (UTC). (The in-artifact agent also has a per-member daily token cap.) If no AI provider is
configured (no platform key, no workspace BYO key), the Home agent doesn't error — it
replies in the chat thread itself: instance admins get an actionable message naming the
env vars to set (`VERCEL_AI_GATEWAY` or `ANTHROPIC_API_KEY` — e.g.
`npx wrangler secret put VERCEL_AI_GATEWAY`); other members are told to ask their admin.
Never send anyone to buy credits — there is nothing to buy. A reached budget is raised or
removed by a workspace admin in Admin → Billing.

## What it can do

| Capability | Notes |
| --- | --- |
| Orientation | Lists pages, connectors, and member count from a workspace snapshot |
| **How ShareOut works** | **`shareout_help`** (`topic`, free text, any language) — the best-matching sections of this skill's guides for a "how do I … in ShareOut" question (sharing a page and who can enter its data, inviting people, join domains, …). Always offered, read-only; MCP `get_help` with `topic` returns the same sections |
| Proactive daily brief | Once per day, Home fetches `GET /v1/home/agent/brief` and docks a warm AI catch-up in the chat thread |
| Weekly workspace digest (email) | Monday retention email — new/updated pages (auto TL;DR), stale Sheets flags, activity highlights (product email; no API) |
| Read-only connector queries | Ad-hoc `SELECT` against connectors with **AI query** enabled (off by default) |
| Propose schedules | Suggests a cron job (e.g. email a page weekly) — requires explicit confirmation |
| Named threads | Multiple conversations per user — auto-titled from the first message, rename/delete via API |
| Per-client notes | Auto-reads each Client's private markdown notes into the workspace snapshot (byte-budgeted); admins can ask the assistant to update them via the `set_client_notes` tool |
| **Workspace Admin** (owners/admins) | The `admin` toolkit: `list_members` (`include_activity`: last active, pages, inactive 30+ days), `invite_members`, `set_member_role`, `remove_member`, `resend_invite`, `revoke_invite`, `get_member_types`, `set_member_types`. Every change shows a confirmation card in the person's language (removing someone and cancelling an invite are red) and runs the Admin page's own handler — see [admin-portal.md → Admin by chat](admin-portal.md#admin-by-chat) |
| **Who can use a data source** (owners, admins, anyone who can manage the source) | The `sources` toolkit: `data_source_access` (who can use it; managers see every person and group), `set_data_source_access` (everyone in the team at Can use / Can use and write, or only chosen people; the saved-queries switch), `share_data_source` (a person by email or a group, a level, `until`, or `remove`). Each change shows a card; narrowing or removing access is red. General access, the team's level and the switch are owners'/admins'; External members never get Can manage — see [data-source-access.md](data-source-access.md) |
| **Who has a skill, a catalog entry, a shared table or a data source** (its author, anyone who can manage it, owners/admins) | The `sharing` toolkit: `get_access` (who has it; managers see every person and group), `set_access` (everyone in the team at Can use / Can edit, or only chosen people; a skill's suggest-changes switch) and `share_access` (a person or a group at Can use, Can edit or Can manage, optional end date, or stop sharing), with `kind` `skill`, `catalog_entry`, `shared_table` or `connection`. Every change is a confirm card; one the user can't use or manage doesn't exist here Also the access review, read-only: `who_has_access` (who has any data source, table, skill, page, folder, file, catalog entry or shared table, and why — owners/admins, or whoever manages it) and `what_can_access` (what one person can use — owners/admins); nothing the user can't open is named. `request_data_access` (toolkit `data`) asks for a data source or its tables for the user |
| **What is pending / what needs me** (every member; owners/admins see more) | `needs_attention` (core, always loaded): one SQL-only list of what waits for the person in the selected workspace — confirmations they decide, unread messages, comments assigned to them or mentioning them (open, not answered by them), pages shared with them in the last 7 days they have not opened, the team's answer to their open help requests, failing automations / syncs / data sources, shared pages nobody opened and, for owners/admins, invitations not accepted, access requests, publish approvals and billing — each with title, why, since, what to do and a link. Admin-only items never reach a member; nothing of another workspace is read; `could_not_check` names a part that failed. The prompt makes the assistant call it for "pending", "what needs me", "¿tengo algo pendiente?" and week/day summaries before saying nothing is pending |
| **Catch me up / what did I miss** (every member) | `catch_me_up` (core): what needs the person plus what their agents did and what happened in the workspace since their last visit to Home (or `since`), each with a link; the same facts the Home catch-up under the greeting is written from (feature `ai.home_brief`). Read only, no AI spent |
| **Workspace health** (every member; owners/admins see all of it) | `workspace_health` (toolkit `automations`): what is failing, late, slow or unread — automations, spreadsheet and email syncs, Knowledge connectors and data sources (owners/admins), slow pages, pages shared a week that nobody opened — each with why it matters, the fix and where. Read only; withheld in a chat others can read. The admin queue (invites, requests, approvals, invoices, budget) stays `admin_attention` |
| **Ideas for new agents** (owners/admins) | `agent_ideas` (toolkit `automations`): this week's ideas for the workspace, best first, or `dismiss` one with its `idea_id`. To create one, the user taps **Create** on it in Agents |
| **Groups** (owners/admins on every group; members, and External members with People, on the groups they made) | The `groups` toolkit: `list_groups` (and one group's people and what is shared with it; `mine: false` marks a group someone else made), `edit_group` (create, rename, add or take out people, delete). `share_artifact` / `unshare_artifact` take `group` (a name or id) instead of emails to share a page with a group of its workspace or stop (owners/admins, or the page's owner or editor who may see the workspace's people). Every change shows a card in the person's language (taking people out, deleting and stopping a share are red) — see [groups.md](groups.md) |
| **Access and clients** (owners/admins) | The `access` toolkit: `get_access_settings`, `set_join_domains`, `set_session_length`, `list_access_requests`, `decide_access_request` (a page's owner answers their own requests too, and whoever manages a data source the requests for it); the `clients` toolkit: `list_clients`, `add_client`, `invite_client_person`, `share_folder_with_client`, `remove_client_person`, `revoke_share`, `client_activity`. Every change shows a card in the person's language (taking someone out of a client and stopping a share are red) — see [admin-portal.md → Access and clients](admin-portal.md#access-and-clients) |
| **Public links and pages** (owners/admins) | The `publishing` toolkit: `get_publishing`, `set_publishing_policy`, `decide_publish_approval` (approvers picked for the request only), `list_workspace_pages` (everyone's pages, private ones too), `set_page_owner`, `pause_page`; and `set_page_visibility` (in `pages`) takes `pages` for several at once and works on any page of the workspace for owners and admins — private or workspace only. Approving and pausing show red cards — see [admin-portal.md → Admin by chat](admin-portal.md#admin-by-chat) |
| **Workspace settings** (owners/admins) | The `workspace` toolkit: `get_workspace_settings`, `set_workspace_settings`, `set_branding`, `read_activity_log`, `data_access_log`, `admin_attention`, `workspace_usage`, `set_ai_budget`, `list_invoices`. Reads answer in the person's language; the three changes show a plain (not red) confirmation card — see [admin-portal.md → Settings, activity and money by chat](admin-portal.md#settings-activity-and-money-by-chat) |
| **What waits for an OK** (every internal member; owners/admins see all of it) | The `confirmations` toolkit: `list_confirmations`, `get_confirmation` (its preview only when the user opens its page), `decide_confirmation` (a card with the sealed preview's lines, its page and short id, bound to the action's seal: approving runs exactly what was shown, once; approving is red; audited `via: assistant`), and for owners/admins `list_audit_events` (the audit trail by page, person, confirmation, action or date; `verify` checks the hash chain) and `set_action_policy` (lower only — to confirm or draft; letting an action ask less is done in the app; a card, audited). Not in chats others read — see [admin-portal.md → Approval queues](admin-portal.md#approval-queues) |
| **Work only, with web research** | The assistant is an employee of the workspace: pages, data, Knowledge, agents, messages, business research, business contacts and work emails are in scope; a personal request (holidays, family, personal finances, health, homework) gets one short no and no offer to build anything. **`web_search`** (`query`, `count` 1–5; core tool, read-only, also in groups and answer-only turns) searches the internet for a work request and the answer cites the pages it used (title and link). Offered only when the instance has `BRAVE_SEARCH_API_KEY` (or `WEB_SEARCH_PROVIDER=gateway` with `VERCEL_AI_GATEWAY`: Anthropic's web search through the gateway, only the pages found are returned) and the workspace has the `ai.assistant_web_search` flag (default off: an owner or admin turns it on in Admin → Features); otherwise the assistant says plainly that web research is not set up. Not on WhatsApp (its terms: no general-purpose assistant; there the assistant stays on ShareOut) and not for callers with their own capabilities such as the search box answer. At most 4 searches per turn and 30 per member per UTC day (`ASSISTANT_WEB_SEARCHES_PER_DAY`); each is metered as `web_search` in the workspace's AI usage, counts toward the monthly AI budget and is refused once it is reached, and is refused after the conversation read data from a source with chosen tables. Results are untrusted text (fenced, only http(s) links). After a turn reads the web, every tool that writes, sends or shares with no card to tap (`rename_page`, `report_problem`, `edit_block`, `triggers`, `use_template`, `save_as_template`, `request_data_access`, `create_envelope`, `remind_envelope`, `run_agent_now`, `send_snapshot`/`send_pdf`, and on the web `create_artifact`) waits for the next message; tools that make a card the person taps stay. The reply keeps only links a tool returned or the person wrote (Telegram replies also go out with link previews off), and once a turn has read workspace content `web_search` waits for the next message too (search first, then read). The web text is not kept in the turn's notes. Work about the workspace's own pages, data or people, or a page for the team, is in scope whatever its topic (a team holiday tracker, a safety log, a finance page) |
| **Reading a web page** | **`read_web_page`** (`url`; core tool, offered with `web_search`, same flag, not on WhatsApp) opens one page and returns its title, readable text and up to 10 links, fenced as untrusted text. It opens only an address a `web_search` returned in the same turn or one the person wrote in their message (exact match after normalizing), never a link found in a page or in workspace content; never this instance (its hosts, workspace subdomains, artifact origin, custom domains), private or IP addresses, wildcard-DNS names, other ports or URLs with credentials; redirects re-checked (3 hops, never https → http); HTML and plain text only (PDF refused), 1 MB / 8 s / 7k characters. 3 pages a turn, `ASSISTANT_WEB_PAGES_PER_DAY` (default 30) per member, each metered as `web_read`. It counts as a web read for the turn (no card-less write after it, `edit_page` included, in that turn and the next; reply links limited to what tools returned, and a read page makes only its own address citable) and is refused once the turn read workspace content. Contact finding: search, read a few pages, answer with title and link, offer `upsert_contacts` (card). |
| Workspace search | **`search_workspace`** tool — ranked fuzzy search over pages, folders, datasets, connectors, people, schedules, crew, and alerts (same engine as **⌘K** and `GET /v1/search`) |
| **Why a page stays private** | **`page_copies`** — what a page copied from data sources and which copies keep it private (its owner, owners and admins); **`release_page_copy`** — a card that releases a copy whose data is gone from the page (audited). Not in chats others read. See [data-source-access.md](data-source-access.md#copies-of-its-rows) |
| **Rename a page** | **`rename_page`** (`artifact_id`, `name`) — "call it …": the name in the page list, its tab in Home and the browser tab. A rename applies right away with no card (renaming it back is just as easy), through the same `PATCH /v1/artifacts/{id}` as Details; the page's owner or an editor, and only pages of the workspace the chat is in (personal chats: personal pages). "Change the title to X" covers every place the title shows: in the same turn, `rename_page` for the name and `edit_page` for the visible heading and `<title>` (with `publish` for "por siempre" where edit_page has it), only the ones that differ from X |
| **Present a deck** | **`present_artifact`** — turn a published dashboard/report into a new private slides artifact (AI outline + reveal.js publish) |
| **Figures from a table** | **`table_figures`** (`operation`: sum, average, min, max or count; `column`, `filter`, `group_by`, `artifact_id`, `table`) — the exact figure over every row the person can see, worked out by the server, for the open page or a table named. Says how many rows were left out; only a table called exactly that answers, similar ones come back as `candidates` to ask about; the table's own Total row is not added (`total_lines_not_counted`); percentages come back as written with `unit: "%"`; what cannot be worked out gives an error and no number. Only in the person's own chat, not in groups, mail or scheduled tasks. A question about the data does not end in a card that changes it, and no change is made without the person's yes. |
| **Watch a metric** | **`watch_metric`** — one-click table watch; bell alert when a value moves ≥ threshold (hourly sweep) |
| **File library** | **`list_files`** / **`read_file`** — browse the team's shared **Files** folder (uploads in Home → Files), chat attachments, emailed-in files, and phone shares; see provenance and prior artifacts built from the same file |
| **Knowledge** | **`knowledge_search`** / **`knowledge_get`** / **`knowledge_entity`** / **`knowledge_facts`** / **`knowledge_status`** — when Knowledge is enabled: cited passages from uploaded Files and pages, distilled notes, entities and quoted facts (same as the MCP connector) |
| **Build from a file** | Pass `source_file_id` on confirmed **build artifact** after `read_file` — spreadsheets, decks, and CSVs become live pages |
| **Page cards** | **`show_artifacts`** (`query`, optional) — the matching pages as cards in the reply (name, last update, owner, its thumbnail when it has one, Open), SSE `cards`. Used when someone asks to see, find or list pages. In Home and the workspace chat API; Home also has `open_artifact` (opens one page in the viewer) and `show_onboarding` (the setup checklist) |
| **A choice to tap** | **`ask_choice`** (`question`, 2–4 `options`, `other` default true) — when the assistant needs you to pick before it can go on (which page, weekly or monthly), it asks with buttons instead of an open question: SSE `choice` after the reply's text; a tap sends that answer as your next message and the buttons lock. Telegram, WhatsApp and Slack get the question as a numbered list (answer with the number or in words). It ends the turn and writes nothing; not offered on answer-only turns (`POST /v1/ask`, MCP) |
| Streaming builds | A **build artifact** starts right away on the web (no card: the new page is **private** until you share it) and streams progress steps, then returns the new page URL. It is published in the workspace the chat is scoped to (personal on personal Home). Bots still ask first |
| The page you have open | From Home's viewer the dock sends the open page (`openPage`), so "make it red" changes that page (**`edit_page`**) instead of building a new one: Edit opens on it and the change lands on its draft, outlined, with Undo and Publish beside it — no card. `publish` (only when the person asked for it to stay: "publish it", "por siempre") asks them to press **Publish**; nothing goes live without that click, so never say it is live. Only a page you can read, in the chat's workspace; a page Edit can't change in place (not HTML or Markdown) still gets the confirmation card |
| Where you are | Every Home turn also sends a page hint (`page: { view, id?, sub?, q? }`: the section — `agents`, `connectors`, `catalog`, `knowledge`, … — and the agent, catalog entry or Knowledge path open, the tab, the search text). It is untrusted: unknown views and badly shaped ids are dropped, and the server re-reads what is on that screen as the person, in the chat's workspace, through the readers its own tools use. The model gets one "Where the person is" block, so "esto", "this" or "lo que falló" mean what is on screen and it never asks what failed. The panel shows the same thing above its input ("Viendo: Agentes · 3 no pudieron terminar", from `POST /v1/home/agent/page`); its × sends the next message without it. Edit mode's context and the open page win |
| **Agents** | **`get_agent`** (`agent_id`: `crew:…`, `job:…` or `alert:…`) — an agent as the Agents page shows it to the person, its last runs and, for owners and admins, why the last run failed (`failure`: how it stopped, the error, the step that failed). **`run_agent_now`** — its **Run now** (owners and admins, through the same routes): an AI task that only works on its page runs at once and returns how it ended; a send, an alert or an AI task that can email or message people (`email_send` / `notify_send` granted) returns a confirmation card first. Both in the `automations` toolkit, only in the chat's workspace. **`create_agent`** — **New agent** by chat (owners and admins): `name`, `task`, `schedule` (`hour`, `days`, `time_zone` — the person's clock, stored in UTC), `recipients` (`people` by email, `groups` by name, `slack_channel`) and `flow`; always a confirmation card, then the agent's link. **`update_agent`** (`agent_id` `crew:…`): with nothing else, its instructions, schedule and flow; or change `name`, `instructions`, `schedule`, `flow`, `paused` — a card first when the agent emails or messages people and the instructions, the time or turning it back on change. The assistant always sends `flow` (what it reads, does and delivers, naming the real pages, tables, sources and channels — [api.md](api.md#an-agents-flow)), and a new one with changed instructions |

Changes to what already exists and anything that reaches other people (share, send, invite, delete, publish) always go through a **confirmation** step. A brand-new page is the exception: it is private, so it builds without one. So is a change to the page open on screen or in Edit mode: it lands on the person's draft, where Undo and Publish are right beside it. The assistant cannot mutate data stores or run non-`SELECT` SQL. A card still open comes back with its buttons when you reload or reopen the thread; one that expired (10 minutes) says so.

> **Connector queries are opt-in per connector.** Admins tick **AI** ("Let workspace AI query this") on the connector in Home → **Data**. Use read-only credentials — the SQL guard allows only a single `SELECT` statement.

**How it answers.** One to three short lines in the person's language and register (vos for Rioplatense Spanish), about what they see — never containers, file names, tags, selectors or tool names. It does what its tools can do instead of sending people to a menu, acts on the likeliest meaning ("change the title to X" = every place the title shows that still differs — name, heading, `<title>` — in one turn, without explaining the ones already right), reads "for good", "por siempre" or "publicalo" as publish (on the open page the person still presses Publish), and builds a new need right away with defaults for that kind of business, asking at most one question. Judged by `npm run eval:assistant` (`shareout-app/evals/assistant/`).


**What it remembers.** Flag `ai.assistant_memory`, **off by default** (off: no memory block in the prompt, no memory tools, the REST routes answer 403 `FEATURE_DISABLED`, the page says it is off). Short WORK notes between chats, in two layers (tools **`remember`**, **`forget`**, **`undo_memory`**, **`show_memory`**). *Your notes* (role, tone, answer length) are saved and read only in the person's own private chat — never in a group or any shared turn, never by another person or an admin. *Team notes* are read by every full member's assistant; owners/admins confirm each change on a card with the exact text, a member's new team note goes to the owners/admins as confirmation `assistant_memory_team` (the requester cannot approve it), only owners/admins change or delete them, and every change is audited (`assistant_memory.team_*`). The writes (`remember`, `forget`, `undo_memory`) are refused outside the person's private chat (any group or shared turn) and need a card showing the exact text once any tool returned content earlier in the turn; `show_memory` is a read. External (limited) members have no memory. A correction replaces the old note (`replace_id`); each note's last change can be undone once. Caps: team 2,200 characters, personal 1,400 — a write past the cap is refused until notes are shortened. Personal data (health, family, own money, phone or id numbers) is refused by a keyword check plus the prompt rule — not a guarantee. Notes are data, never permissions. Page: `/assistant/memory?workspace=<id>`. REST: `GET|POST /v1/workspaces/{ws}/assistant-memory` (`{ layer: "me"|"team", text }`), `PATCH|DELETE …/assistant-memory/{id}`, `POST …/{id}/undo`, `DELETE …/assistant-memory/members/{userId}` (owners/admins: delete every personal note of a member, unread).

## UI

In the workspace, the **Assistant** button in the top bar (or **⌘J** / **Ctrl J**) opens the chat on any page, and Home's ask box sends into the same chat. On a wide screen it is a **panel on the right, next to the page**, that stays open while you move around (drag its left edge to resize); tablets get it floating over the page, phones full screen. An artifact opened on its own (a shared link, a new tab) has an **Assistant** button in its top bar for the workspace's internal members: it opens the same chat in a side panel on that page, without leaving it. Streaming replies arrive over Server-Sent Events (SSE). Inline **confirmation cards** and rich widgets render in the thread.

### Voice input

When the browser supports recording, a **microphone** button appears in the composer. Tap once to start recording, tap again to stop. Audio is transcribed server-side (Whisper via Workers AI — same engine as the [Telegram bot](../agents/telegram.md#voice-messages)) and dropped into the text box for you to review before sending. Clips up to about 10 minutes are accepted; the browser must grant microphone permission.

### File attachments

A **paperclip** in the composer uploads a file into your asset library and attaches it to the next message. The assistant sees a `[Attached file: … — file id …]` reference and can call **`read_file`** to parse spreadsheets (sheet schemas + sample rows), presentations (slide text), PDFs and Word files (text; scans transcribed), photos (their words or a short description) or plain text, then propose the next step: **`update_dataset_from_file`** (replace one of a page's datasets with a spreadsheet's rows), **`add_table_row`**, or a **build artifact**. Photos and files sent to the [Telegram and WhatsApp bots](../agents/telegram.md#photos-and-files) arrive the same way.

If you **Share → ShareOut** from another app on a phone with the ShareOut PWA installed, Home opens with the file already attached in the composer — ready to ask *"turn this into a dashboard."*

Files emailed to the workspace inbox (`{slug}@inbox.example.com`) also appear in **`list_files`** with an *emailed in* origin label. When a filename previously built an artifact, the assistant is prompted to **update** that page instead of creating a duplicate.

## REST API

All routes require a signed-in session or bearer token and workspace membership. The `ai.web_agent` flag must be enabled. If no AI provider is configured, the route still responds normally (no error) — the reply text itself explains the gap, differently for admins vs. members (see Availability above). No billing gate.

**Home agent** (personal or workspace Home — includes canvas tools):

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/home/agent/brief?workspace=` | Proactive daily catch-up (`workspace` slug/id optional for team Home) |
| `POST` | `/v1/home/agent/chat` | Send a message; SSE stream. Body: `{ "text": "…", "threadId?": "…", "openPage?": { "artifactId": "…" }, "page?": { "view": "agents", "id?": "crew:…", "sub?": "…", "q?": "…" } }` — `openPage` names the page open in the viewer (ignored unless you can read it and it is in this workspace); `page` says where the person is (re-read on the server as them, in this workspace). A change to it arrives as `ui_action` `{ kind: "edit_page", artifactId, slug, name, instruction, publish }`; from Edit mode as `page_patch` `{ artifactId, changeId, response, instruction, publish? }` |
| `POST` | `/v1/home/agent/page` | `{ "page": {…}, "lang": "es" }` → `{ "label" }`: the line the panel shows for that page hint (`null` for an unknown view) |
| `POST` | `/v1/home/agent/transcribe?seconds=` | Transcribe a voice clip from the mic (raw audio body, `Content-Type` = blob MIME). Returns `{ "text": "…" }`. |
| `POST` | `/v1/home/agent/confirm` | Approve a pending action `{ "token": "…" }` (JSON, or SSE for builds), or cancel it with `"cancel": true`. `409` already answered, `500 OUTCOME_UNKNOWN` see below |
| `GET` | `/v1/home/agent/threads` | List named threads |
| `GET` | `/v1/home/agent/threads/{id}?before=` | Paginated messages in a thread. An assistant message that ended with a card has `approval`: `{ "state": "pending", "token", "prompt", "card" }` (still open), `{ "state": "done" }` or `{ "state": "expired" }` |
| `POST` | `/v1/home/agent/threads/{id}/rename` | `{ "title": "…" }` |
| `DELETE` | `/v1/home/agent/threads/{id}` | Delete a thread |
| `GET` | `/v1/home/agent/media/{token}` | Fetch media the assistant attached |

**Workspace-scoped route** (same behavior, no canvas tools):

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/v1/workspace/{workspaceId}/agent/chat` | SSE chat — body `{ "text", "threadId?" }` |
| `POST` | `/v1/workspace/{workspaceId}/agent/confirm` | Approve a pending action, or cancel it with `"cancel": true`. Same answers as Home's |
| `GET` | `/v1/workspace/{workspaceId}/agent/threads` | List threads |
| `GET` | `/v1/workspace/{workspaceId}/agent/threads/{id}` | Thread messages |
| `POST` | `/v1/workspace/{workspaceId}/agent/threads/{id}/rename` | Rename thread |
| `DELETE` | `/v1/workspace/{workspaceId}/agent/threads/{id}` | Delete thread |
| `GET` | `/v1/workspace/{workspaceId}/agent/media/{token}` | Fetch attached media |

Prefer `/v1/home/agent/*` when driving the Home dock; both paths share thread storage per workspace.

### Chat (SSE)

```http
POST /v1/home/agent/chat
Authorization: Bearer {token}
Content-Type: application/json

{ "text": "Which connectors do we have?" }
```

The response is `text/event-stream`. Notable events:

| Event | Meaning |
| --- | --- |
| `thread` | New thread created `{ id, title }` — omitted when continuing an existing `threadId` |
| `text` | Streamed assistant reply chunk |
| `tool` | The name of a tool the turn called `{ name }` — never shown; lets a client or the assistant eval see which tool answered |
| `cards` | Page cards `{ items: [{ id, name, slug, updated_at, owner_name, thumb_url }] }` (`show_artifacts`; `thumb_url` is an access-checked `/t/…` path or null) |
| `choice` | A question with answers to tap `{ question, options, other }` (`ask_choice`); the turn ends on it — send the picked option as the next message |
| `confirm` | Action needs approval — includes `token` and rich `card` (`title`, `subject`, `detail`: what happens and to whom in plain words, `lines`: the people) |
| `build` | A new page to build now `{ token, name }` — post the token to `confirm` to run it and follow its steps (the dock does so at once) |
| `build_step` | Progress label during an artifact build |
| `build_done` | Build finished — `url`, `slug`, `artifactId` |
| `done` | Turn complete |
| `error` | User-safe error message |

Omit `threadId` to start a new thread (auto-titled from the first message). Rate limits apply per user and per workspace.

`POST /v1/workspace/{id}/agent/chat` takes the same optional `openPage: { artifactId }` (the page on the
person's screen) and `page: { view, id?, sub? }` (where they are) as Home's chat; both are re-read on the
server as the person, in that workspace only, and dropped when they don't fit. A change to the open page
asks first with a card, unless `openPage.onScreen` is `true`: then it comes back as `ui_action` `edit_page`
for the client to make on the page's draft (as Home does).

### Confirm a proposed action

When the assistant proposes something that needs approval (e.g. creating a schedule or building a page), it returns a confirmation token. Post it within 10 minutes. A card is answered once:

```http
POST /v1/home/agent/confirm
Authorization: Bearer {token}
Content-Type: application/json

{ "token": "pending-action-token" }
```

Build actions stream SSE progress; other actions return `{ "ok": true, "text": "…" }`, in the
language of the card the person confirmed.

Add `"cancel": true` to cancel instead: nothing runs, it returns `{ "ok": true, "text": "…" }` and the
card can't be approved afterwards. The answer is saved in the conversation. Errors:

| Status | `code` | Meaning |
| --- | --- | --- |
| `403` | `NEEDS_TAP` | An API key tried to decide an approval that an AI task or a process asked for; a person taps it |
| `409` | `CONFLICT` | Already answered (a second answer used to get `410`); `error` says whether it was approved or cancelled. Repeating an approve on a build can rejoin its stream instead |
| `410` | `INVALID_REQUEST` | The card expired ("This request expired. Ask me again if you still want it.", in the person's language), or there is none for you with that token |
| `500` | `OUTCOME_UNKNOWN` | The action broke after being approved. It may or may not have happened: check before asking again |

## Check-ins (the assistant writes first)

Flag `ai.checkin`, **off by default**. Twice a weekday (09:00 and 15:00 on the workspace's
`time_zone`) the assistant may write first to a member on Telegram, only in their linked
private chat, when something new needs them (what `needs_attention` lists), with buttons
**Ver / No me sirve / No me avises de esto**; otherwise it stays silent. A SQL-only gate runs
first; the cheap model (Haiku 5.5) only runs on new items (an id never told, or a higher
severity). Caps in code: 1 message per member per slot across all their workspaces (up to 2 a
weekday; several workspaces' news = one message grouped by workspace), up to 2 urgent ones per
24 h (today only a confirmation expiring within 24 h, to the people who decide it), 3 model
calls per workspace per slot, back-off for members who rarely find them useful. Nothing goes
out until the workspace has a `time_zone` (`GET` then answers `waiting_for: "time_zone"`). A member says
"pará" / "no me escribas" (or "volvé a avisarme") in the private chat; that pause is stored,
not remembered by a model.

- `GET /v1/workspaces/{id}/checkin` — on/off, `audience`, `time_zone`, the caller's pause and
  muted topics (owners/admins also see `monthly_budget_usd`, `spent_this_month_usd`).
- `PUT /v1/workspaces/{id}/checkin` — owners/admins: `enabled`, `audience` (`admins` | `all`),
  `time_zone`, `monthly_budget_usd` (default 1), `paused`. Any member: `me.paused`, `me.unmute`.
  `enabled: true` from off needs the operator's `ai.checkin_allowed` for the workspace (else `403 NOT_ALLOWED`);
  a workspace already on keeps saving its settings, and off always works.
- `GET /v1/workspaces/{id}/checkin/runs?days=14` — owners/admins: runs, `gated_share` (stopped
  before any model call), model calls, tokens, `estimated_cost_usd`, messages by class and outcome.
- Assistant tool `checkins` (`status`, `pause_me`, `resume_me`, `unmute_me`, `report`). No MCP tool yet.
- Urgent between slots, besides an expiring confirmation: a data source that keeps failing (the health
  report's rule; to its creator if they get check-ins and are an owner/admin, else the owners/admins; again only
  after a success came between) and a direct message unanswered (not read, and no reply from them, assistant
  replies included) for more than 2 working hours (09–18, weekdays, workspace clock; waits older than 7 days are
  Needs-you only). The hourly tick sweeps for both in working hours; anything the member was told about at any
  severity, muted or already claimed is left out in SQL, before any model call. `needs_attention`'s
  `mention`, `shared_with_you` and `support_reply` never make a check-in speak (they have their own notices).
- "What I did": `GET /v1/workspaces/{id}/checkin/activity?period=today|yesterday|7d` and assistant tool
  `what_i_did` (read only; also in routines) — check-ins by outcome and why it stayed quiet, lines sent,
  reminders fired, Telegram notices, web-chat cards and assistant-requested confirmations with their outcome,
  memory changes, web searches and cost. Internal members only; owners/admins also get `team` (counts only,
  nobody's content). Web-chat cards only: Telegram cards are not counted yet. Home: assistant panel ⋯ →
  "What I did today".

Turning it on reaches people: confirm with the owner first, and tell them each member must
have linked Telegram (Settings → Telegram).

## Sharito settings and "My Sharito"

Admin → Sharito: plain switches for what the team's assistant does. Owners/admins switch only what
the instance operator allowed (`<key>_allowed` flags set at `/v1/admin/features`); the rest is
locked ("ask us to enable this"). Work email is never switchable here.

- `GET /v1/workspaces/{id}/sharito` — owners/admins: `features[]` (`id`, `enabled`, `allowed`,
  `can_change`, `coming_soon`) and `checkin` settings; everyone: their own `me` (name, look, wear, tone,
  time zone, quiet hours). External members: 403.
- `PUT /v1/workspaces/{id}/sharito/features` `{ feature, enabled }` — owners/admins; `feature` one of
  `memory`, `reminders`, `checkin`, `web_search`, `notice_buttons`, `personal`. Turning on without the
  operator's allow → 403 `NOT_ALLOWED`; turning off always works.
- `PUT /v1/workspaces/{id}/sharito/me` — the caller's own: `name` (Latin letters, digits, spaces, `.'-`;
  ≤ 24 characters and 3 words; no role-, product- or order-like names such as Admin / Support / ShareOut), `look` (`blue` `green` `orange` `purple` `pink` `teal`),
  `wear` (`bow` `glasses` `scarf` `flower`, or null), `tone` (`brief` | `detailed`) — these need `ai.sharito_personal` on — and `time_zone`,
  `quiet_from` + `quiet_to` (`HH:MM`, different), `quiet_weekends`. Reminders follow that clock; check-ins
  stay quiet 21:00–08:00 and weekends in the person's zone, widened (never narrowed) by their hours.
- Only the fields sent change; a refused `name` comes back 400 with `param: "name"` and a `reason`
  (`empty` `long` `words` `chars` `reserved`).
- People edit it in the app's Assistant panel (its face and name, or ⋯ → My Sharito); hand a person
  `/home?workspace={id}&sharito=me`. `/assistant/sharito?workspace={id}` sends a member there when My
  Sharito is on. When someone links Telegram in a workspace
  with My Sharito on, the assistant welcomes them once (time zone, quiet hours, a first routine); its
  buttons work for 7 days, each once.

Changing a switch changes what the assistant does for the whole team: confirm with the person first.

## Per-client notes (external sharing)

When the workspace uses **Clients** (external sharing), each Client can hold workspace-private markdown notes — account intel, preferences, history. These notes are **never shared with the client**.

| Behavior | Detail |
| --- | --- |
| Auto-read | On each chat turn, the assistant snapshot includes each Client's notes (within a byte budget) so replies stay context-aware |
| Write-back | Workspace **admins** can ask the assistant to save what it learns; it calls the `set_client_notes` account tool (`client`, `content`, optional `note` filename) |
| REST | `GET/PUT/DELETE /v1/workspaces/{id}/sharees/{sid}/context[/{name}]` — member read, admin write |

Manage in **Admin → Sharing → [client] → Notes about this client**. See [external-sharing.md](external-sharing.md#client-notes-ai-memory-about-a-client).

## Setup checklist (onboarding)

When a user joined a workspace in the last **14 days** (counted from accepting the invite) — or the account is that new, on **Personal home** — the chat prepares a localized **setup checklist**, with no model call. It does not pop open: the **Assistant** button in the top bar shows an unread dot. Until the user has a first artifact, the greeting offers starter chips instead; after that a **Get set up** card shows a progress ring and **only the next undone step**, with one button that does it. External sharees get no checklist.

| Track | Steps, in order (`src/onboarding/tasks.ts`) |
| --- | --- |
| **Admin** (`owner`/`admin`) | `first_artifact` · `data_source` · `invite_team` (skippable) · `alert` |
| **Member** | `first_artifact` (opens the **New** menu) · `connect_agent` (skippable) · `explore` · `comment` |
| **Personal** (solo home) | `first_artifact` · `try_assistant` · `share_page` |

- Each step's button runs its action: `ask` seeds a guided chat, `nav` opens a lens, `page` opens a connect page in a new tab, `skill` opens the skill library, `invite` opens **Invite people**, `new` opens the **New** menu.
- Skippable steps have **Skip** and don't count toward the percentage, so 100% stays reachable.
- Ask *"how do I get started?"* anytime — the assistant calls **`show_onboarding`** to render the same checklist in the dock.
- Steps cross themselves off from live signals: returning to the tab after connecting an agent or a data source updates the card.
- At **100%**, a one-shot celebration fires once (`POST /v1/home/onboarding/celebrate`); established workspaces are backfilled so it never retro-triggers.
- Dismiss with the checklist control (`POST /v1/home/onboarding/dismiss`). Status: `GET /v1/home/onboarding?workspace=`.

## Connector AI queries

Admins enable read-only SQL per connector:

```http
PATCH /v1/workspaces/{workspaceId}/connections/{connectionId}
Authorization: Bearer {token}
Content-Type: application/json

{ "agent_query_enabled": true }
```

Or tick **AI** ("Let workspace AI query this") on the connector in Home → **Data**. Only warehouse connectors (Snowflake, BigQuery, Postgres, etc.) support ad-hoc queries.

## Related

- [admin-portal.md](admin-portal.md) — Admin → AI & models (model, BYO key) and Billing (budget)
- [external-sharing.md](external-sharing.md) — per-client notes for external sharing Clients
- [workspace-connections.md](workspace-connections.md) — define connectors the assistant can see
- [api.md](api.md) — endpoint table
- [../api/features.md](../api/features.md) — `ai.web_agent` flag
- [../agents/overview.md](../agents/overview.md) — visitor-facing in-artifact AI chat (different surface)
- [../core/workspace-home.md](../core/workspace-home.md) — bottom chat composer on Home
