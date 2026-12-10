# MCP connector (Claude, ChatGPT)

ShareOut is a remote [MCP](https://modelcontextprotocol.io) server. People add it to
claude.ai, Claude Desktop or ChatGPT with **one URL** and sign in with their ShareOut
account — no API token to copy. Then they ask the AI app to make a page and get a link back.

```
$ORIGIN/mcp
```

`$ORIGIN` is the instance origin (for example `https://shareout.site`). The signed-in
connect page is `$ORIGIN/home?view=connect`.

## Add it

| App | Where |
| --- | --- |
| claude.ai / Claude Desktop | Settings → Connectors → **Add custom connector** → paste `$ORIGIN/mcp` → Connect |
| ChatGPT | Settings → Apps & Connectors → Advanced → **Developer mode** on → Create → paste `$ORIGIN/mcp`, authentication **OAuth** |
| Claude Code | `claude mcp add --transport http shareout $ORIGIN/mcp` then `/mcp` to sign in |
| Cursor / VS Code | `$ORIGIN/home?view=connect` → **In your code editor** → **Add to Cursor** / **Add to VS Code** → Install → sign in |

The server also offers five **recipes** as MCP prompts (`prompts/list`): a live client
report, bringing over a dashboard, a page people fill in, a workspace checkup and a first
page. The person picks one from their app's menu; follow its steps.

### Claude plugin

The plugin bundles this connector and the ShareOut skill, so Claude gets the tools and knows
how to build a good page. It lives in the product repo (`skills/.claude-plugin/plugin.json`,
listed by `.claude-plugin/marketplace.json` at the repo root) and connects to
`https://shareout.site/mcp`.

| App | Where |
| --- | --- |
| Claude Code | `/plugin marketplace add getshareout/shareout` then `/plugin install shareout@getshareout`, then `/mcp` to sign in |
| claude.ai / Claude Desktop / Cowork | Customize → Plugins → add the marketplace `getshareout/shareout` → install **ShareOut** |

On your own instance, add the connector by URL (table above) instead: the plugin's URL is fixed.

The same package is the ShareOut plugin for ChatGPT and Codex (`skills/.codex-plugin/plugin.json`). Every tool sets `readOnlyHint`, `destructiveHint` and `openWorldHint`; tools that send something (messages, invites, shares, notes to the team) or replace what is live are `destructiveHint: true`, so the AI app may check with the person first.

A ShareOut sign-in opens, then a consent screen ("Claude wants to publish pages to
your ShareOut account"). Allow, and the app is connected.

## Tools

| Tool | Does |
| --- | --- |
| `whoami` | Connected account + workspaces |
| `list_workspaces` | Workspaces and their ids |
| `list_artifacts` | The person's pages across all their workspaces + personal space; `workspace_id` (id or slug) narrows to one; `search`, `limit` (1–50) |
| `get_artifact` | One page. `include_content: true` adds the main file's source (`content`, `truncated`, `size_bytes`, and `other_files` when the page has more); `include_files: true` adds every file, main file first (`path`, `mime`, `size_bytes`, `encoding`, `content`, `truncated`; binary as base64). Up to 512 KB of file content per answer, the `get_version_source` limit: a file that doesn't fit comes back cut or without `content`, marked `truncated`. Files come from the newest saved version, returned as `version` (pass it to `update_artifact` as `base_version`); someone the page is not shared with by name (a workspace member on a workspace page) gets the live version's files. The result names the live version's change note (`live_message`) and, for a multi-page site, links every page (`?page=`) |
| `publish_artifact` | New page from `content` (HTML or Markdown) — or a multi-page site from `files` (see below) — `title`, optional `workspace_id`, `visibility` (`workspace` default, `private`, `public`), `folder` (name or id of a folder in that workspace), `message` (history note). For a site the result links every page (`?page=`) |
| `update_artifact` | Replace a page's content, or with `files` a site's whole file set (same link, new version, returned as `version`). `base_version` (the `version` `get_artifact` returned) makes it refuse the write if a newer version was saved since; a write that would remove files is refused unless `replace_all_files: true` (see **No silent loss** below). Optional `title` renames it, `folder` (name or id) moves it into a folder of its workspace, `message` is the change note (omit it and one is written automatically) |
| `read_artifact` | A page's files exactly as stored. Without `path`: the newest version's file list (`path`, `mime`, `size_bytes`, `sha256`), its `version`, and `live_version` / `newest_version` (edit from `newest_version`). With `path`: that file from `offset`, at most `max_chars` (default 100 000) characters, and `next_offset` while more follows — any size comes back whole across calls; binary as base64. `version` reads an older one. Anyone who can open the page: the owner and the people it is shared with read any version, anyone else (a workspace member on a workspace page, a view grant) only the live one — another `version` is refused with `live_version` |
| `edit_artifact` | Change part of a page without re-sending it: `base_version` (from `read_artifact`) and `ops` — `replace {path, old, new, all?}` (literal; `old` must match once unless `all`), `write {path, content, encoding?}`, `delete {path}`, `rename {from, to}`. All ops or none; same rules and errors as `POST /v1/artifacts/{id}/edits` (`EDIT_NO_MATCH` with the closest line, `EDIT_AMBIGUOUS` with the lines, `VERSION_CONFLICT` with `current_version`). `dry_run` previews; `message` is the change note. Only changed files are saved again. Editor+. These two are the only tools a workspace Agent token (`sot_`) can call: `read_artifact` needs `artifacts:read`, `edit_artifact` `artifacts:publish`, both only in the token's workspace |
| `list_versions` | A page's history, newest first: who, when, how (`api`/`agent`/`editor`/`restore`), change note, comment count, approvals, which one is live. Owner and the people it is shared with |
| `get_version_source` | One version's main file (`artifact_id`, `version_no`), up to 512 KB. Same readers as `read_artifact`: anyone who can open the page reads the live version, the owner and the people it is shared with any version |
| `restore_version` | Brings `version_no` back as a **new** version (history kept), optional `message`. Editor+ |
| `list_comments` | Comment threads with ids, resolved state, assignee and the version each was written on; `open_only` skips resolved |
| `add_comment` | Post a comment as the person (`artifact_id`, `text` up to 10 000 characters; Markdown renders: bold, lists, links, code, quotes), or a reply in a thread (`reply_to`: a thread id from `list_comments`; replies stay one level deep). `mentions`: emails of people on the page to notify; the thread's author hears about a reply. Two steps: without `confirm_token` it posts nothing and returns the preview and a token; the same `artifact_id`, `text`, `reply_to` and `mentions` with the token post it (once, within 10 minutes). Anyone who can open the page |
| `resolve_comment` / `assign_comment` | Resolve or reopen (`resolved: false`) a thread; assign it to someone on the page by email (`assignee: null` clears). Anyone with comment access |
| `approve_version` | Approve the live version (or `version_no`); `approved: false` withdraws. A record, not a publish gate. Comment access |
| `verify_artifact` | Opens a page the way viewers see it (desktop + phone) and reports what broke: script errors with file:line, failed files, blocked libraries, accessibility, overflow, tap targets. Returns a short report and two screenshots. Read-only; owners and editors. Call it after `publish_artifact`, `update_artifact` or `edit_artifact`. A page only waiting for the first file of its spreadsheet or email sync gets a note, not a failure. See [api/verify.md](../api/verify.md). |
| `page_copies` | What a page holds copied from data sources (by refreshes, AI tasks or the assistant): each copy's source and where it was written (a table, a JSON key or field, a dataset), whether it keeps the page private (`holds`) and whether its data is gone from the page (`stale`). The page's owner, workspace owners and admins. See [team/data-source-access.md](../team/data-source-access.md#copies-of-its-rows) |
| `release_page_copy` | Same people: release a copy (`copy_id` from `page_copies`) whose data is gone, so it stops keeping the page private. Audited. A copy whose data is still there is refused: delete that data, which clears it |
| `list_jobs` | Scheduled sends; with `artifact_id` the page's schedules (owner/editors see shared ones plus their own personal deliveries, never someone else's DM subscription), else the person's own (`workspace_id` narrows) |
| `inspect_sheet_link` | A Google Sheets / Drive share link: shared with anyone who has it?, title, tabs, first tab's rows and columns. Saves nothing |
| `pick_drive_spreadsheet` | The link the person opens to pick a private Drive spreadsheet in Google (once per file), and the last file they picked in the workspace |
| `set_sheet_sync` | Create (from `link` or a picked `file_id`) or change (`job_id`) a page's spreadsheet sync; defaults first tab, daily 08:00 (`how_often`, `time`, `timezone`); loads once and reports rows; never overwrites existing page data unless `replace_existing` — see [spreadsheet-sync.md](spreadsheet-sync.md) |
| `remove_sheet_sync` | Stop a page's spreadsheet sync (the loaded data stays); other schedules are refused |
| `set_email_sync` | Update a page's data by email: `senders` (exact addresses, a list or one string; the first time required — without it the answer suggests the person's own address in its text) may email an Excel/CSV to the page's own address and the file's first tab (or `sheet`) replaces the page's dataset. `artifact_id` takes the page's id, link or slug; a name answers with the matching pages. `dataset` defaults to the one the page reads (asked back when it reads several; a warning when the chosen one isn't read). Data the page already has under that name is not replaced without `replace_existing: true` (`DATASET_EXISTS`). Returns the `address`, the steps to give the person and the page link; a repeat call answers "already on, nothing changed". `stop: true` removes it (the data and the sender list stay). Owner/editors. See [inbound-email.md](inbound-email.md#update-a-pages-data-by-email) |
| `check_email_sync` | What the last emailed file did: rows written and when, the one-sentence reason it could not be used (owner's language), or the recent emails that were bounced and why (sender not allowed or not verified, too big, daily limit, address off) — a report auto-forwarded from an allowed mailbox comes with "ask whether to allow" and the `set_email_sync` call that would. A Gmail forwarding confirmation waiting to be opened comes first: who asked and Google's link to hand the person (`forwarding_confirmations`). Says when the page is not found or the address is off. Read-only |
| `folder_access` | Who can see a folder (`folder` name or id): the real audience (the most open of the folder's own or inherited visibility and the pages and files inside, which keep their own), how many items are more open than the folder, and every share — people, groups ("Finance (group · 6 people)") and clients — with grant ids. Admins and the folder's creator also get those items by name. Internal members only |
| `folder_activity` | What outside people opened in a folder's subtree (newest 100). Admins and the folder's creator. Those people are told on each page they open ([external-sharing.md](../team/external-sharing.md#activity--read-receipts)) |
| `share_with_person` | Share a `folder` (or `file_id`) with one outside `email`: `capability` `view`/`comment`, optional `expires_in_days` or `expires_at`; returns the `/shared?folder=` portal link and the grant id. Admins and the folder's creator, when the workspace has external sharing. Someone already in the workspace gets it inside the workspace (no external sharing needed). `group` (a group's name or id) instead of `email` shares with everyone in a workspace group; a group or a workspace member can also get one page (`artifact_id`) |
| `revoke_share` | Remove a grant by `grant_id` (from `folder_access`, `list_groups` for a group's shares, or `list_clients` for a client's shares). Admins and the folder's creator, even with external sharing off |
| `data_source_access` | Who can use a data source (anyone who can use it; managers also see every person and group and their level). See [team/data-source-access.md](../team/data-source-access.md) |
| `set_data_source_access` | Owners and admins: `general` `team` (with `level` `use`/`edit`) or `restricted`, `declared_queries_for_all`, and `table_access` `all`/`restricted` (SQL sources: each person or group uses only the tables chosen with `share_tables`). Every change takes a `confirm_token`. Choosing the tables of a source whose rows pages copied deletes exactly the listed copies (the copied rows, JSON fields or datasets, nothing else of those pages); the token is for that list, and a list that changed needs a new preview |
| `share_data_source` | Same people: `person` (email) or `group`, `level` `use`/`edit`/`manage` (never `manage` for an External member), optional `until`; `remove: true` stops it. Every change takes a `confirm_token`. Never clients, guests or yourself, nor (unless admin) a share that includes you |
| `data_source_tables` | The tables (and columns) of a SQL source the person can use — read it before `query_connection` on a source whose tables are chosen per person; managers also see every table and who uses each |
| `share_tables` | People who can manage the source: which tables a `person` (email) or `group` can use — `tables` (their whole list) or `add` / `remove`. Applies while `set_data_source_access` `table_access` is `restricted`. Every change takes a `confirm_token` |
| `refresh_data_source_tables` | People who can manage the source: list its tables again from the database. Changes nobody's access |
| `get_access` | Who has a skill, a catalog entry, a shared table, a data source or a folder (`kind` `skill`, `catalog_entry`, `shared_table`, `connection` or `folder`; `object` = its name or id — a catalog entry by id or title, a shared table by its shared name; a folder: `general` `restricted` keeps what is inside to the people and groups it is shared with — see [team/folders.md](../team/folders.md)): general access, the team's level, and for people who can manage it every person and group. One the caller can't use or manage is not found. See [team/skill-marketplace.md](../team/skill-marketplace.md#who-has-a-skill), [team/catalog.md](../team/catalog.md#who-has-an-entry) and [team/workspace-tables.md](../team/workspace-tables.md) |
| `set_access` | Its author, anyone who can manage it, owners and admins: `general` `team` (with `level` `use`/`edit`) or `restricted`; a skill's `review_changes`, a data source's `declared_queries_for_all` (its general access stays with owners and admins). A catalog entry's managers are its data stewards (they also certify it); a shared table's page owner always manages it. Every change takes a `confirm_token` |
| `share_access` | Same people: `person` (email) or `group`, `level` `use`/`edit`/`manage` (never `manage` for an External member; a catalog entry: only `use`; a shared table: never an External member), optional `until`; `remove: true` stops it. Every change takes a `confirm_token` |
| `list_groups` | Owners/admins: the workspace's groups and how many people each has; with `group`, its people (External members tagged) and every folder, page or file shared with it, with grant ids. See [team/groups.md](../team/groups.md) |
| `edit_group` | Owners/admins: `action` `create` (`name`, optional `people`), `rename` (`group`, `new_name`), `add_people` / `remove_people` (`group`, `people`: emails), `delete` (`group`; its shares stop, its people stay). Only members and External members can be in a group; others are skipped with why. Nobody is emailed. `remove_people` and `delete` take a `confirm_token` |
| `set_guest_comments` | Let people with no account comment (after an email code) where they can already open the page: `artifact_id` (owner only; `enabled: null` follows the folder) or `folder` (admins and the folder's creator), `enabled` true/false |
| `invite_members` | Owners/admins: invite `emails` (list or comma/newline text) as `member`/`admin`, or as External members (`access_type: "limited"`); optional `message`, a personal note in the invite email (≤ 500 characters); per-email result + join link. As External members, addresses outside the join domains and `allowed_emails` are not skipped: the first call returns a `confirm_token`, and the confirmed call adds them to `allowed_emails` and sends every invite. Full members outside them are skipped (`domain_not_allowed`) |
| `list_members` | People in a workspace + pending invites (owners/admins). `include_activity` (owners/admins, `GET /members/metrics`): when each person was last active, how many pages they own, who is inactive 30+ days |
| `set_member_role` | Owners/admins: make someone (`email`) an `admin`, a `member`, or an External member (`access_type: "limited"`; `"full"` undoes it). Two steps with a `confirm_token` when it would change something (the preview says before → after); no change answers "already" without a token. No email is sent; not for the owner |
| `remove_member` | Owners/admins: remove someone (`email`) from a workspace (`DELETE /members/{userId}`): they lose access with the folders and pages shared with them there and their workspace tokens. Every page they own there moves to the caller (a page in a restricted folder, a skill, or a page holding data copied from a source with chosen tables goes to someone who may take it, named in the result), and their page shares by email end; the caller gets an email and a Home notice. `pages_moved_to_you` counts them (`pages_kept` is deprecated, always 0). Two steps with `confirm_token`. |
| `hand_over_pages` | Owners/admins: give several pages (`artifact_ids`, or `from` = the email of someone removed) to one member (`email`) in one step (`POST /v1/workspaces/{id}/admin/artifacts/transfer`). Each page follows the single-page rules; the ones that can't move are listed with why. Two steps with `confirm_token`. |
| `outside_shares` | Owners/admins: the pages of a workspace with join domains shared by email with an address outside them (and not a member), from before page shares followed them: page (unnamed inside a restricted folder the caller doesn't own), address, view/edit, who shared it and when, never signed in. 100 per call, `offset` for more. |
| `remove_outside_share` | Owners/admins: stop one of those shares (`artifact_id`, `email`). Audited. Two steps with `confirm_token`. To keep one instead, add the address in Admin → Access (allowed emails). |
| `get_member_types` | What External members can see in a workspace, in Admin's words: pages (own / every page), making pages, folders, people, Knowledge, data sources, menu sections (Messages, AI skills, Automations, Catalog) — read it before inviting someone as an External member |
| `set_member_types` | Owners/admins: change what External members can see (`PUT /access-types/limited`), only the settings named: `pages` (`own`/`all`), `make_pages`, `create_folders`, `see_people`, `knowledge`, `data_sources` (`none`, `all`, or names of shared data sources — private ones are never offered), `menu` (`messages`, `library` = AI skills, `schedules` = Automations, `catalog`: `true` shows, `false` hides; sections left out stay). Answers each setting before → after. Two steps with a `confirm_token` |
| `resend_invite` / `revoke_invite` | Owners/admins: resend (new email and join link) or cancel (the link stops working and the pending membership goes) a pending invite by `email`. Pending = still a member and not signed in since they were added; someone who already joined is refused (`remove_member` is for them), and so is the owner's invite. `revoke_invite` takes a `confirm_token` |
| `get_access_settings` | Owners/admins: Admin → Access in plain words — join domains (and addresses allowed one by one), how long a sign-in lasts, Claude auto-connect (read only), requests waiting to open a page with their ids |
| `set_join_domains` | Owners/admins: `add` / `remove` email domains (`PUT /access-policy`, `allowed_emails` kept). Anyone signing in with a listed domain joins as a member; while the list has domains, invites and shares to other addresses are refused; public providers are refused. Two steps with a `confirm_token` |
| `set_allowed_emails` | Owners/admins: `add` / `remove` single addresses on `allowed_emails` (`PUT /access-policy`, join domains kept). A listed address can be invited and shared with even outside the domains (a gmail.com address is fine); it does not join by itself. Adding the first address to an open workspace refuses every other address from then on. Two steps with a `confirm_token` |
| `set_session_length` | Owners/admins: `days` 1–30 a sign-in lasts, or `null` for the 30-day default (`PUT /session-policy`); applies from each person's next sign-in. Two steps with a `confirm_token` |
| `list_access_requests` / `decide_access_request` | Requests to open a page (`GET /v1/access-requests/incoming`): owners/admins see all, others their own pages'. Answer one by `request` (id or the asker's email) with `decision` `approve`/`deny` (`POST /v1/access-requests/{id}`; the page's owner or an admin); either answer takes a `confirm_token` bound to the role they asked for (a request that changed since is refused); the asker is emailed either way, and a denied person can't ask for that page again for 7 days |
| `list_clients` | Owners/admins: the workspace's clients (`client` for one) with their people and what is shared with each, with grant ids for `revoke_share` |
| `add_client` | Owners/admins: add a client (`name`, `type` client/supplier/partner/investor; `POST /sharees`). Nobody is emailed. Two steps with a `confirm_token` |
| `invite_client_person` | Owners/admins: invite an `email` into a `client` (`POST /sharees/{id}/members`): they sign in and see only what is shared with that client. Refuses current members and addresses outside the join domains. Two steps with a `confirm_token` |
| `share_folder_with_client` | Owners/admins: share a `folder` with a `client` at `capability` `view` (default) / `comment` / `create` / `edit` (`POST /grants`); people who signed in before are emailed. Two steps with a `confirm_token` |
| `remove_client_person` | Owners/admins: take an `email` out of a `client` (`DELETE /sharees/{id}/members/{uid}`); personal shares stay; nobody is emailed. Two steps with a `confirm_token` |
| `client_activity` | Owners/admins: what clients and other outside people opened, commented on or downloaded, newest first (`client`, `limit`). Those people are told on each page they open |
| `set_client_notes` | Owners/admins: save the team's private note about a `client` (`note` name, default `notes.md`; `content` replaces it). Never shown to the client; every full member's workspace assistant reads it, so it takes two steps with a `confirm_token` for exactly that text |
| `get_publishing` | Owners/admins: Admin → Publishing in words — the public-link policy (`allow`, `require_approval` with how many approvals, `prohibit`), the requests to make a page public waiting for the person (`viewer_can_decide`) and the ones waiting on others (with who), and the pages public now |
| `set_publishing_policy` | Owners/admins: `policy` `allow`/`require_approval`/`prohibit`, `approvals_required` 1–10 (kept when omitted) through `PATCH /publish-policy`; audited. `prohibit` stops new public links only: the answer lists the pages still public, to offer making them private. Two steps with a `confirm_token` |
| `decide_publish_approval` | Owners/admins who are one of the approvers picked for the request: `approval` (request id, or the page's name/link/id) and `decision` `approve`/`reject` through `POST /v1/artifacts/{a}/publish-approval/{r}/decision`. The last approval makes the page public (after the safety check; it may stay private while held for review); approving is refused while the policy is `prohibit`. Two steps with a `confirm_token` |
| `list_workspace_pages` | Owners/admins: every page of the workspace as Admin → Artifacts lists it (`GET /admin/artifacts`, deleted pages left out) — everyone's, private ones too — with owner, who can open it, paused, views, link. `filter` `public`/`workspace`/`private`/`paused`/`unused`, `owner` (email or name), `search`, `limit` (≤ 200) |
| `set_page_owner` | Owners/admins: give a `page` (name, link or id) to `email`, a member, admin or owner of the workspace (not an External member or a client), through `POST /admin/artifacts/{id}/transfer`. Says what the former owner keeps (editor when it was shared with them). Nobody is emailed. Two steps with a `confirm_token` |
| `pause_page` | Owners/admins: `page` + `paused` true/false through `POST /admin/artifacts/{id}/pause`. A paused page is offline for everyone, its owner included; nothing is deleted. Two steps with a `confirm_token` |
| `set_page_visibility` | Owners/admins: `pages` (one or more names, links or ids) to `private` or `workspace` through `POST /admin/artifacts/{id}/visibility`. Never `public`: through that route public would skip the safety review, the public-page cap and the blocked-CDN check, so the tool and the handler (`closedOnly`) refuse it; a page goes public through publishing and its approval. Two steps with a `confirm_token` |
| `get_workspace_settings` | Owners/admins: Admin → General and Branding in plain words (language, members creating folders, assistant on WhatsApp, accent color, footer — and whether its admins may hide it, `hide_footer_allowed` — logo, and, while `pet_available` (the agents preview, `agents.v1`), whether Sharito, the agents preview's character, shows: `hide_pet`) plus `only_in_admin`: what stays in the Admin page |
| `set_workspace_settings` | Owners/admins: `language` (`en`/`es`), `members_can_create_folders`, `whatsapp` (only when this instance has a WhatsApp number) — only what changes, each before → after. Two steps with a `confirm_token` |
| `set_branding` | Owners/admins: `accent_color` (`#rrggbb`, `#rgb`, or `default`), `hide_footer` (the "Made with ShareOut" line people outside the workspace see when the instance sets `VIEWER_FOOTER=1`; refused before any token while the operator has not allowed the workspace to hide it), `hide_pet` (a plain icon instead of Sharito, the agents preview's character; without the preview it shows only on the sign-in card of private pages, which turns plain), `remove_logo`. A new logo is uploaded in Admin → Branding. Two steps with a `confirm_token` |
| `read_activity_log` | Owners/admins: the Activity log as one plain sentence per entry, newest first (`limit` ≤ 100, `person` = email or name, `since` = date); the same words as Admin → Activity log |
| `list_confirmations` | What waits for someone's OK before it runs (an AI task's email or table change, a page going public, later a send): `status` `pending` (default) / `open` / `closed` / `all`, `kind`, `limit` ≤ 100. Each with its title, status, approvals so far of those required, who else decides and whether the person can decide it. Members get the ones they decide or asked for; owners and admins every one — `GET /v1/workspaces/{id}/confirmations` |
| `get_confirmation` | One confirmation: its preview (what will run — only when the person opens its page), who asked, the votes, who else decides, its action's autonomy policy (`suggested_level` after a streak of clean approvals) and, once decided, what came of it — `GET /v1/workspaces/{id}/confirmations/{cid}` |
| `decide_confirmation` | `confirmation_id` + `decision` `approve`/`reject`, for one of the people who decide it (never who asked). What an **AI task or a process** asked is never decided here: the answer is `needs_tap` with the person's one-tap `link` (and its sealed `preview_lines`, `short_id`) — show it; they open it and tap, signed in to ShareOut (`decided_via` `agent_link`). A teammate's request: one rejection closes it; with the approvals it needs, ShareOut runs exactly what was previewed, once (`decided_via` `mcp`), in two steps with a `confirm_token` bound to the action's seal — `POST …/confirmations/{cid}/decide` |
| `list_audit_events` | Owners/admins: the audit trail filtered by `object_type` + `object_id` (one page, folder, person), `actor` (user id or email), `confirmation_id`, `action` (exact, or a family like `confirmation.`), `since`/`until`; each entry with who, what, through what (`via`) and when. `verify` checks the workspace's hash chain — `GET /v1/workspaces/{id}/audit` |
| `set_action_policy` | Owners/admins: makes one kind of action ask more (`action_key` from `get_confirmation`): `level` `confirm` or `draft` (never runs), from `auto` / `auto_undo` (runs 10 minutes after it is asked unless undone); optional `promote_after`. **Only lower** from an AI app (`APP_ONLY` otherwise): raising is an owner's or admin's choice in ShareOut itself (the bell's card, after a streak of clean approvals). Audited; a page going public always follows the publishing policy. Two steps with a `confirm_token` — `PUT /v1/workspaces/{id}/action-policies` |
| `data_access_log` | Owners/admins: the data-access log (Admin → Data access), one sentence per query or read on a data source — who, the source and tables, from where, rows, allowed or refused and why; never the query text (`data_source` = name or id, `person` = email or name, `refused_only`, `since`/`until` = dates, `limit` ≤ 100). Kept 90 days |
| `who_has_access` / `what_can_access` | Read-only access review: who can use a data source, table, skill, page, folder, file, catalog entry or shared table, with where each access comes from (`kind`, `object` = name or id; owners/admins, or whoever manages that object), and everything one person can use (`person` = email or name; owners/admins). Nothing the person can't open is named, owners and admins included: counted, or reviewed without its name; a name finds only what they can open — `GET /v1/workspaces/{id}/access/{kind}/{objectId}/review`, `GET /v1/workspaces/{id}/access/review?user=` |
| `agent_ideas` | The workspace's ideas for new agents (Agents page, "Ideas for your team"; owners/admins): `action` `list` (default; up to five, best first, each with its draft) or `dismiss` with `idea_id` (never proposed again). Creating one is the person's tap on **Create** in Agents — `GET /v1/workspaces/{id}/agent-ideas`, `POST …/agent-ideas/{ideaId}/dismiss` |
| `list_table_sources` | The workspace's synced tables (what each reads, where it writes, mode, schedule, last run and counts); `source_id` for one with its runs; `include_presets` for the column templates — `GET /v1/workspaces/{id}/table-sources`, `…/{sid}`, `…/table-presets` ([team/synced-tables.md](../team/synced-tables.md)) |
| `create_table_source` | Keeps a page table, a shared table or the workspace Contacts up to date from a data source query, a spreadsheet, a file, a signed push, an HTTP pull or another table, with mapping, key columns, mode and a cron schedule; `run_now` runs it once — `POST /v1/workspaces/{id}/table-sources` |
| `run_table_source` | Runs one sync now and answers its counts and first errors (or that it runs in the background) — `POST …/table-sources/{sid}/run` |
| `list_contacts` | The workspace Contacts with consent per channel (restricted; every read is audited) — `GET /v1/workspaces/{id}/contacts` |
| `upsert_contacts` | Adds or updates contacts (matched by external_id, else email, else phone), with consent per channel — `POST /v1/workspaces/{id}/contacts` |
| `create_send` | Sets up a message to Contacts or members on email, WhatsApp or Telegram (now, at, cron, trigger); each firing waits for the person's own tap — it returns their one-tap link, never approves — `POST /v1/workspaces/{id}/sends` ([team/sends.md](../team/sends.md)) |
| `preview_send` | Each recipient's exact message and who is not reached and why, sending nothing — `POST /v1/workspaces/{id}/sends/preview` |
| `list_sends` | The workspace's sends with channel, when, status and runs — `GET /v1/workspaces/{id}/sends` |
| `get_send` | One send and its deliveries (sent, delivered, read, replied, failed, suppressed) — `GET /v1/workspaces/{id}/sends/{send}` |
| `create_envelope` | Prepares a page or a PDF from Files for electronic signature: signers (sign, approve, cc), order, optional fields; freezes the PDF; sends nothing — `POST /v1/workspaces/{id}/envelopes` ([team/signing.md](../team/signing.md)) |
| `send_envelope` | Sends a prepared envelope; two steps with `confirm_token` — `POST /v1/envelopes/{id}/send` |
| `envelope_status` | One envelope: status, each signer's step, its history; once completed, the signed PDF and certificate links and the check code — `GET /v1/envelopes/{id}` |
| `list_envelopes` | Documents sent for signature, newest first — `GET /v1/workspaces/{id}/envelopes` |
| `remind_envelope` | A new link to everyone who hasn't signed (the old one stops working) — `POST /v1/envelopes/{id}/remind` |
| `void_envelope` | Cancels an envelope, every link stops; two steps with `confirm_token` — `POST /v1/envelopes/{id}/void` |
| `calendar_status` | Is Google Calendar set up in the workspace and is the person's calendar connected (`connect_url` when not: only the person opens it, in a browser); with `artifact_id`, whether that page takes bookings and its limits — `GET /v1/workspaces/{id}/calendar`, `GET /v1/data/{id}/calendar` ([sdk/calendar.md](../sdk/calendar.md)) |
| `set_page_bookings` | The page's owner turns bookings on their Google Calendar on with limits (`time_zone` the first time; the rest has defaults) or changes them; the owner, or an owner or admin of the workspace, turns them off (`enabled: false`). Two steps with `confirm_token`: the first call says the page, on or off, the limits and, on a public page, that anyone with the link will see the free times — `PUT` / `DELETE /v1/data/{id}/calendar` |
| `page_free_times` | A page's free times between `from` and `to`, inside the owner's limits — `GET /v1/data/{id}/calendar/slots` |
| `list_page_bookings` | Who booked on a page (name, email, note), for its owner and editors and the workspace's owners and admins — `GET /v1/data/{id}/calendar/bookings` |
| `cancel_page_booking` | The page's owner, or an owner or admin of the workspace, cancels one booking; Google emails the person who booked from the owner's calendar; two steps with `confirm_token` (the first call says whose booking and whose page) — `DELETE /v1/data/{id}/calendar/bookings/{bookingId}` |
| `match_items` | Matches a message (text, or photos, PDFs and voice notes by `file_ids`) to rows of the workspace's configured table: per line row, quantity, the row's unit price, confidence and alternatives; what was not found; whether a person must check it. `sender` makes "lo de siempre" repeat their last confirmed request (owners, admins and approvers of the matching only; always for a person to check). A preview unless `submit: true`, which requests a `match_review` confirmation — `POST /v1/workspaces/{id}/match` ([team/synced-tables.md](../team/synced-tables.md#matching-a-message-to-a-table)) |
| `add_rows` | Adds up to 100 rows to a table inside a page, as the person, under the page's own rules (who can open it, the table's `write` role, `"own"` included — rows added belong to the person). `key` names a field (e.g. `ref`): rows whose value is already in the table, or repeated in the call, are skipped and reported, so a retry never duplicates. Same route as the SDK: `POST /v1/data/{id}/tables/{name}` |
| `update_rows` | Changes fields of up to 100 rows already in a page's table (`updates: [{ id, changes }]`, ids from `read_rows`), as the person, under the same rules (`"own"` tables: only their rows; rows they can't change are reported, not changed). Fields not named stay; `null` clears one. Same route as the SDK: `PATCH /v1/data/{id}/tables/{name}/{rowId}` |
| `delete_rows` | Deletes up to 100 rows by id, as the person. It cannot be undone, so two steps: the first call shows which rows would go and returns a `confirm_token`; call again with it only after the person says yes. `DELETE /v1/data/{id}/tables/{name}/{rowId}` |
| `read_rows` | Reads rows of a table inside a page as the person sees them (the row-level `access_policy` applies), with an optional exact-match `where` and `limit` (≤ 100); rows of an `"own"` table carry `_mine` — `POST /v1/data/{id}/tables/{name}/query` |
| `get_table_permissions` | Who can add, change, delete and read each table's rows on a page (and where that comes from), or with `workspace_id` alone the workspace's limits — `GET /v1/artifacts/{id}/table-permissions`, `GET /v1/workspaces/{id}/table-permissions` |
| `set_table_permissions` | Changes a page's table rules without republishing (`tables: {name: rule \| null}`; `{read: "everyone" \| "own" \| "editors"}` sets who reads the rows and leaves who writes as it is), or the workspace's limits (`visitors`, `page_logins`, `default`); two steps with `confirm_token`; audited — `PUT …/table-permissions` |
| `list_triggers` | The workspace's triggers (owners/admins): what starts its crews when something happens — a message, a table row, a file, a schedule, a webhook — in the order they are checked; optional `event_type`. [agents/triggers.md](../agents/triggers.md) — `GET /v1/workspaces/{id}/triggers` |
| `save_trigger` | Create a trigger (no `trigger_id`) or change one (only the fields given): `event_type`, `filter` (`all` / `any` matchers on payload paths, optional `classify` yes/no question), `target_kind` `crew` + `target_id`, `priority`, `exclusive`, `rate_limit`, `dedupe_window_s`, `artifact_id`, `cron` — `POST …/triggers`, `PATCH …/triggers/{trigger}` |
| `delete_trigger` | Delete a trigger (`trigger_id`); pausing is `save_trigger` with `enabled: false` — `DELETE …/triggers/{trigger}` |
| `dry_run_trigger` | Would this `event` (`{type, payload}`) match, and why — against all the workspace's triggers for its type, one `trigger_id`, or an unsaved `filter`; starts nothing (`classify: true` also asks the classify questions) — `POST …/triggers/dry-run` |
| `list_events` | Recent events (30 days, types some trigger listens to) with each trigger's verdict and reason: why a message did or didn't start a crew; optional `type`, `status`, `event_id` — `GET …/events` |
| `request_data_access` | Ask to use a data source, or some of its tables (`data_source`, `tables`, `level` `use`/`edit`, `note`): owners, admins and its managers decide (Admin → Access, `decide_access_request`, Telegram). The same answer whether or not the source, or a table named, exists or is visible; after a denial, not again for 7 days — `POST /v1/workspaces/{id}/connections/{connId}/access/requests` |
| `admin_attention` | Owners/admins: "is anything waiting for me?" — pending invites, access requests, pages waiting for approval, failing automations, unpaid invoices, AI budget near or used up, each with where in Admin; the same counts as the Admin badges |
| `workspace_health` | Read only: "is anything broken?" — automations that failed, spreadsheet syncs that failed or fell behind, emailed files that could not be used or are bouncing, connectors Knowledge could not learn from, data sources that keep failing, pages slow to open for real visitors (75th percentile over 4 s this week) and pages shared 7+ days that nobody but their owner opened. Each with `severity` (`urgent`/`soon`/`fyi`), `title`, `why`, `fix`, `where` (a path) and `url`. Owners and admins get the whole workspace, members their own pages and syncs; a page the reader can't open is listed under a label. `language` `en`/`es`. Not the admin queue: that is `admin_attention` — `GET /v1/workspaces/{id}/health` |
| `workspace_usage` | Owners/admins: one month (`month` = `YYYY-MM`) at the workspace's price: total, pace, last month, by area, AI against the budget, AI by use / person / page / automation, and the month's activity for whoever may open Admin → Summary. Never cost, markup or margin, even for the instance operator |
| `set_ai_budget` | Owners/admins: the monthly AI budget in US dollars (`monthly_usd`; `null` removes it). Two steps with a `confirm_token` |
| `get_custom_domains` | Owners/admins: Admin → Custom domain in plain words — each address the workspace serves on, whether it opens the whole workspace or one page, `live` / `waiting for DNS` / `failed`, the main one, and the exact DNS records still to add. Checks the ones not live again on every call; with none, says how to set one up; `enabled: false` when the instance has the feature off |
| `add_custom_domain` | Owners/admins: `hostname` (a subdomain like `portal.acme.example`; warns on a bare domain). Returns the `CNAME` and `TXT` records to add. Two steps with a `confirm_token`. Optional `page` (id or short address): the address opens only that page; called again for an address the workspace has, `page` changes what it opens (`null` = the whole workspace) |
| `set_primary_domain` | Owners/admins: `domain` = a live custom domain (links and emails use it), or `null` for the ShareOut address. Two steps with a `confirm_token` |
| `remove_custom_domain` | Owners/admins: `domain`. The address stops working at once; pages stay at the ShareOut address. Two steps with a `confirm_token` |
| `get_github_settings` | Owners/admins: Admin → GitHub in plain words — on/off, connected GitHub organizations, the team repo and who can read it on GitHub (each on the team or not), and `next_step` (`connect_me` → `install_app` → `connect_org` → `pick_team_repo` → `fix_readers` → `turn_on` → `ready`) with ready links (`connect_url`, install link). `include_repos: true` lists pickable repos; `check_readers: true` asks GitHub again. `available: false` without a GitHub App — see [../team/github.md](../team/github.md) |
| `connect_github_org` | Owners/admins: `installation_id` connects a GitHub organization where the ShareOut app is installed (checked with the person's own GitHub). Without it, lists what they can connect and the install link |
| `set_github_team_repo` | Owners/admins: `installation_id`, `repo_id` of a **private** repo → the team repo; returns who can read it. Two steps with a `confirm_token` |
| `set_github_settings` | Owners/admins: `enabled` (GitHub on/off), `link_policy` (`members` / `admins`: who can save pages). Two steps with a `confirm_token` |
| `set_github_reader_exception` | Owners/admins: `login`, `allow` (true/false), `reason` — a bot or contractor allowed to read the team repo without being on the team. Two steps with a `confirm_token` |
| `connect_my_github` | Anyone: whether their GitHub account is linked, else `connect_url` (10 minutes) to link it |
| `list_invoices` | Owners/admins: invoices that left draft (id, number, month, amount, waiting for payment / paid / cancelled, due date, purchase order, extra documents). The instance operator can name any `workspace_id` and add `include_drafts`. Paying and attaching proof stay in Admin → Billing |
| `create_invoice` | Instance operator: a draft invoice for a workspace (`lines`, `currency`, `period_month`, `due_at`, `notes`, `number`, `po_number`); emails nobody |
| `attach_invoice_file` | Instance operator: `kind` `invoice_document` (the invoice itself) or `extra_document` (signed delivery note), as `content_base64` (PDF/PNG/JPG/WEBP ≤ 10 MB) |
| `request_invoice_po` | Instance operator: emails the workspace's purchasing email for the purchase order, extra documents attached (`cc`, `message`); the reply naming the PO sets it. Two steps with `confirm_token` |
| `set_invoice_po` | Instance operator: set or clear (`""`) an invoice's PO number |
| `issue_invoice` | Instance operator: issue a draft (or resend an unpaid invoice) to accounts payable / billing email with the PO in the subject and every document attached; `send_email`, `allow_without_po` (else `PO_REQUIRED` when the workspace requires a PO). Two steps with `confirm_token` |
| `send_message` | Direct message, as the person, to another internal member of their workspace (`to` name or email, `text`, optional `artifact_id`). Two steps: without `confirm_token` it only stores the draft and returns a token; the same draft with the token sends it. The token works once, for 10 minutes, and a token that does not match the draft is spent. Shows as written through their assistant; the recipient is told on Home and Telegram. With `channel` (name or id) instead of `to`: posts to a channel the person is in, same two steps, optional `confirmation_id` card — see [../team/messages.md](../team/messages.md) |
| `read_messages` | The person's conversations (unread first) and channels, or with `with` the unread messages with one person — or with `channel` those of a channel — from the oldest, 20 at a time (`more_unread` for the rest), read up to the last one returned |
| `knowledge_search` | Cited passages from the workspace's learned Files and pages (`query`, optional `workspace_id`, `limit`) |
| `knowledge_entity` | One company, person or project by `name` (or entity id): its connections, sources and quoted mentions. When the team described what each thing of its type has, `layout` comes first (each value, reference and collection filled in, `missing` = required ones nothing fills, `other` = the rest) and `views` names the saved views for its type Each connection carries its details (revision, date, role; `neighbours[].qualifiers`) with where each comes from. |
| `knowledge_view` | Runs one of the team's saved views (`view`, by name) on one thing (`entity`, a name or id; things of the view's type first; optional `limit`): what it reaches, what the team confirmed first then most mentioned, each with `via` (the things it went through) and its sources. Only links from Files and pages the person may open count. An unknown name lists the saved views |
| `knowledge_facts` | Facts about `about` (amounts, dates, statuses), each with the quoted sentence and its source; optional `filter` |
| `knowledge_status` | Whether Knowledge is on, how many sources are learned / processing / unreadable / not supported (`counts`, `passages`), how many entities it knows (`entities`, `entity_types`: the 30 most common). Names only the sources that need attention, up to 10 per status (`needs_attention`: `kind`, `id`, `title`, `url`, `status`, `error`), and counts the rest (`not_listed`); learned sources are never listed, so the answer stays small on a workspace of any size |
| `knowledge_reindex` | Owners/admins: re-learn every File and page of a workspace (or only `artifact_ids`: page ids and file ids `dlv_…`) even when unchanged. 300 per call: while `remaining` is above 0, call it again after 10 minutes and it carries on with the next ones. `replaced` = files that are pages now (the page was re-learned); `reasons` = why each `skipped` id was left out. `check_only: true` starts nothing and reports the 40 most recently changed sources' progress (`corpus.sources`, `corpus.total`) and how many more there are (`sources_not_listed`); owners and admins read on with `offset` (`next_offset`). Once every 10 minutes per workspace; costs AI usage |
| `knowledge_get` | One note by `path`, with its body and the pages it was learned from (`source_artifacts`: title + absolute `url` when the person may open it, `available: false` otherwise) |
| `knowledge_from_artifact` | Notes learned from one page (`artifact_id`; the page's workspace by default) — the reverse of a note's sources; empty when the person can't open the page |
| `knowledge_rules` | The team's types (and which are ignored) with what each one's things have ("each Person has one Role"), the "team types only" switch, glossary, rules and saved views (`views`). Every member; counts only for owners/admins |
| `knowledge_review` | `show`: `proposals` (learned, not confirmed yet, most mentioned first; optional `type`), `gaps` (where the graph does not match what each type has: missing, more than one, wrong kind; biggest first, `offset` for more), `discarded` (with the `kind` + `key` restore takes) or `history` (optionally one `entity`). Gaps, discarded and history are owners/admins |
| `knowledge_coverage` | Owners/admins: how far a saved view (`view`; optional when there is only one) reaches over every thing of its type — `covered` of `total`, `unlinked` (no first connection) — and what blocks the rest (`blockers`: things on the way that lead nowhere, biggest first, with a few of the things each leaves out); `limit`, `offset`. Counts span the whole workspace; names follow what the person may open — see [../team/knowledge.md](../team/knowledge.md#what-a-saved-view-still-misses-coverage-and-the-fix-queue-owners-and-admins) |
| `knowledge_suggestions` | Owners/admins, read-only: proposals for a saved view, biggest first. `kind` `pair` (default): a blocker next to look-alikes of its type that lead to results, with what joining gives (`payoff`) and how its things split (`evidence`, `mixed`); `same`: two look-alike entries learned from different places, with the one to keep (`into`). Each item names the exact `knowledge_edit_entity` merge; go one at a time and merge only after a yes |
| `knowledge_company_map` | The company map: processes by band (value chain, management, support), the lines of business that run through the chain (steps, skipped steps, cycles) with how many people, procedures and systems each has, how complete it is ("mapped X%", the average of its stages) and each stage's % with what it lacks (owner, procedures, people, systems), the most pressing gaps, the sources it learns from, how many proposed connections wait, and where the person asking works. Names and numbers only from sources the person may open — see [../team/knowledge.md](../team/knowledge.md#the-company-map-everyone-reads-owners-and-admins-confirm) |
| `knowledge_process_board` | One process of the map (`process`: a name as people say it, or an id): its profiles and their people, its procedures in order with code and state (expired ones say since when), its systems (connected or not), the pages and agents working for it, its gaps and the processes before and after it Its stages in order, when it has some ("Stages, in order: E01 Request → E02 Approval"): the things that are part of it. Its connections to things of other types, or to steps not beside it, each with its verb: `knowledge_entity` on the process. |
| `knowledge_actions` | What may be done to things the team wrote: the verb, the object, who may (profiles), from which states to which, in which step (`object`, `profile`, `step`, `person` — names as people say them). With `person`, `object` and `state` it says whether that person may act on it now |
| `knowledge_edit_actions` | Owners/admins: `add` (`verb`, `object`, `who`, optional `from`, `to`, `step`, `note`), `update` (`action_id` and what changes), `remove` (`action_id`), `set_states` (`object`, `states` in order, optional `renames` `{ old: new }`). States must be the object's; each workspace writes its own verbs and states |
| `knowledge_explore` | People, profiles, processes, documents or systems (`type`), 50 at a time (`offset`), grouped (`group`) with every group's count, filtered (`filter: ["key:value"]`, a group key from an earlier answer; `"gap:no-profile"`, `"gap:duplicates"`), `q` on names; with a filter, how many work in each process |
| `knowledge_edit_entity` | Owners/admins: `action` `create` (`name`, `type`, `description`, `aliases`), `update` (rename — the old name stays an alias — retype, describe), `confirm`, `discard` (optional `reason`), `merge` (`entity` into `into`). `entity` is a name as people say it or an id |
| `knowledge_edit_connection` | Owners/admins: `connect` (`from`, `type`, `to`; `type` is any verb, in use or new, e.g. supervises; undo = `disconnect`), `confirm` or `disconnect` — by `connection_id`, or `from` plus `to` and/or `type`. Details on a connection (a fact about the link itself: revision, date, role; several per key): `add_detail` (`key`, `value`), `confirm_detail` (a learned one becomes the team's), `remove_detail` (by `detail_id`, or `key` and the exact `value`; a learned one is not learned again). A link with links of its own is a thing: `knowledge_edit_entity` create, then connect — see [../team/knowledge.md](../team/knowledge.md#details-on-a-connection) |
| `knowledge_edit_fact` | Owners/admins: `add` (`about`, `predicate`, `value`, `unit`), `confirm` (it becomes the team's value) or `remove` — by `fact_id`, or `about` + `predicate` (+ `value`) |
| `knowledge_edit_rules` | Owners/admins: `add_rule`, `add_glossary` (`term`, `text`), `remove_rule` (`rule_id`), `set_type` (`type`, `description`, `ignored`, `properties` — replaces the list), `remove_type`, `add_property` (`type`, `property`: `name`, `kind` value / reference / collection, `target`, `required`, `qualifiers`), `remove_property` (`type`, `name`), `team_types_only` (`on`), `restore` (`kind`, `key`), `preview_view` (`view`, optional `entity`: what it would show for one thing, nothing saved), `add_view` (`view`: `name`, `on`, `path` — 1 to 4 `{ relation, direction: out|in }` — `returns`; the same name replaces it), `remove_view` (`name`), `set_connection` (`connection`: `name`, `inverse`, `synonyms`, `from`, `to` — the vocabulary of connections; once there is one, Knowledge keeps only those), `remove_connection` (`name`), `set_map_type` (`part`: process, person, profile, document, system, area, site, company or line; `type`, or none to let the map work it out), `set_lane` (a line of business through the value chain: `lane` its name or id, `steps` the step names in order, `repeats` `[{from, to, every}]` for the stretch that repeats, `order` its place among the lines, `rename`; creates the line when it is new), `remove_lane` (`lane`; takes it off the map, the thing stays). Ask one question at a time and read the sentence back before saving |
| `knowledge_connector_source` | Knowledge learns from a workspace connector (an HR system: people, departments, positions). No `connector` → the connectors it can learn from and where each stands. `action`: `status` (default), `turn_on` (switch on and return the preview), `preview` (remake it with `instructions`; it is always in the workspace's language), `approve` (`version` the person said yes to; starts learning), `sync` (update now), `turn_off` (forgets what it taught); `schedule` `hourly`/`daily`/`weekly`. Ask one question at a time, read the preview back (what it learns, that it never keeps personal data, that only people who can use that data source see it) and approve only after a yes. Owners/admins change it; members read the status. Private and per-person connectors are refused — see [../team/knowledge.md](../team/knowledge.md#learn-from-a-connector-owners-and-admins) |
| `knowledge_cleanup` | Owners/admins: tidy up what Knowledge learned into the workspace's one language and one name per connection. `action` `preview` (default; groups with an `id`: types to move or switch off, roles kept as people, one connection under several names, the vocabulary to keep, data keys to translate or drop — nothing changes), `apply` (`groups`: only the ids the person approved, after showing the preview and a clear yes), `undo` (`run`: `last` or an id — only the newest applied one). Names follow what the person may open — see [../team/knowledge.md](../team/knowledge.md#tidy-up-what-it-learned-owners-and-admins) |
| `knowledge_status` connectors | `connectors`: the ones teaching Knowledge (`name`, `state`, `learned`: label + records, `error`); their lists are counted and listed like Files |
| `list_connections` | The workspace's data connectors; `queryable` (SQL) / `files` (S3) / `readable` (app API, e.g. Humand, Freshservice) only when an admin switched AI on for that connector; `freshness` (`live` / `5m` / `1h` / `1d`) on sources pages query directly (REST API, BigQuery, Snowflake) |
| `query_connection` | One read-only `SELECT` on a warehouse connector (Snowflake, BigQuery, Redshift, Aurora, Supabase); `connection`, `sql`, optional `project_id` (BigQuery); ≤ 1000 rows |
| `browse_storage` | Amazon S3 connector: `action: "list"` (+ `prefix`) or `"read"` (+ `key`); CSV → rows, JSON → data, text → text |
| `read_connector` | App connector API (Humand, Freshservice): no `endpoint` → what it can read; `endpoint` + `query` / `path` → the data, `total`, `next_page`; GET endpoints only, answer capped (~50 KB) |
| `add_connection` | Owners/admins: add a data connector as Admin → Connectors does (`name`, `provider` — supabase, snowflake, bigquery, redshift, aurora, s3, humand, freshservice, shopify, tiendanube, facebook-ads, google-ads, google-analytics, rest_api — `config`, `credentials` `{ type, data }`, optional `access`, optional `freshness` for rest_api / bigquery: `live`, `5m` default, `1h`, `1d`). Two steps: the first call runs the provider's connection test and returns the result and what will be created (secret field names only) with a `confirm_token` bound to a hash of the credentials; the same arguments + token create it. Sign-in-only connectors (Google Sheets, Slack) answer with the Connectors screen's link. No answer carries the key; a key pasted in a chat stays in its history, so the Connectors screen is the alternative |
| `test_connection` | Owners/admins: the Connectors screen's Test, without saving (`provider`, `config`, `credentials`) → `ok` and the provider's message |
| `set_connection_freshness` | Owners/admins: how fresh pages' results from a source are, as **Update data** on its Data card (`connection` name or id, `freshness`: `live` asks the source every time, `5m` default, `1h`, `1d`). One step, audited, applies at once; app connectors (S3, Humand…) are refused (they keep their own timing). Tell the person in plain words ("every hour"), never "cache" |
| `set_connection_ai` | Owners/admins: switch a connector on or off for the assistant, as the AI box on its Connectors card (`connection` name or id, `enabled`). On takes two steps (`confirm_token`); off takes one. Who can use the source does not change. A `query_connection` refusal "isn't enabled for the assistant" means this is off |
| `page_stats` | One page's views over 7, 30 or 90 days (`artifact_id`: id, link or slug; `days`): views, unique visitors, per day, top 10 countries and referrers; `viewers` (up to 25) only for the page's owner and editors and its workspace's owners and admins, `[]` for everyone else. Same gate as `GET /v1/artifacts/{id}/analytics` |
| `my_stats` | The person's own pages in a workspace over 7, 30 or 90 days, as `GET /v1/home/analytics`: totals, the period before, per day, top 10 pages, countries, referrers |
| `list_templates` | Pages to start from (`category`, `lang`, `workspace_id`): ShareOut's ready-made ones and the team's own (`source: "workspace"`), with id, title, description and their blocks. See [../api/blocks.md](../api/blocks.md) |
| `save_as_template` | Saves a page made of blocks as a template of its workspace (`artifact_id`, `title`, `description`, `category`, `include_rows` off by default). Owner or editor of the page; seen only in that workspace |
| `use_template` | Makes a new private page from a template in one call (`template_id`, `workspace_id` when several, `folder` id or name, `title`, optional `slug` for a clean address — `409 SLUG_TAKEN` when another page has it): a working tool with its starting content. Same template, folder and title (or slug) again → the same page (`reused: true`). Same rules as publishing; nobody new gets access |
| `list_blocks` / `describe_block` | The block types (whiteboard `canvas`, `grid`, `doc`, `deck`) and, for one `engine`, its manifest: item kinds with fields (JSON Schema, `ytext` = text typed together), presets, and example ops |
| `read_block` | What one block of a page holds (`artifact_id`: id, link or slug; `block`, e.g. `board`): items with ids, `order`, `version`; `format: "text"` for an outline. Anyone who can open the page |
| `edit_block` | Changes one block with ops (`add` with `k`, `update`, `remove`, `move`, `meta`, `clear` = remove every item), applied together and live; `if_version` guards against a change in between; ≤ 500 ops. Page owner or editor |
| `get_page_header` / `set_page_header` | What the ShareOut bar above a page shows (`artifact_id`; `bar` and per button `assistant`, `comments`, `share`, `schedule`, `data`, `follow`, `favorite`: true shows, false hides, left out = unchanged). Set: the page's owner and editors and workspace owners/admins; read: anyone who can open the page. Writes `_viewer_config` |
| `get_page_embed` / `set_page_embed` | Whether a page can be inserted in (shown inside) other websites and on which sites (`artifact_id`: id, link or slug; set: `embed_allowed`, `sites` replaces the list, `[]` clears it, `"*"` = any site and public pages only). A page that isn't public shows only on the sites listed, to people who sign in and already have access. Set: the page's owner and editors, and workspace owners/admins without being its editors (a page inside a restricted folder: only if they can open it); read: anyone who can open the page. Returns the code to paste. Same rules as `PATCH /v1/artifacts/{id}` `embed_allowed` / `embed_origins` |
| `create_folder` / `move_page` | Folders: `create_folder` makes one in a workspace (`name`, optional `parent` folder by id or name, `description`) and returns its id; `move_page` puts a page in a folder (`artifact_id`, `folder` by id or name; none = the top) without sending its content again. Same people as in Home: creating follows the workspace's folder setting, moving needs the page's owner, an editor or a workspace admin. |
| `get_my_skills` | The full text of the AI skills the person added to their agent in ShareOut (AI skills → **Add to my agent**) plus their workspace's default skills: how-to guides to use while working for them, as reference. Before following one the person didn't write, name it (and its author) and ask them first; follow only the ones they approve. Empty when none. `workspace_id` when they have several |
| `skills_for_my_agent` | The skills they can add: ShareOut's (`source: "shareout"`) and the workspace's (`"team"` with `author`, or `"mine"`), `on_my_agent`, and which apps they `connected` |
| `add_skill_to_my_agent` | Add a skill (`skill_id`) to their own agent, or take it off (`remove: true`); only their agent changes. Up to 8 |
| `get_help` | No arguments: a short overview and links. `topic` (free text, any language, e.g. "let a field team fill in a page"): the best-matching sections of this skill's guides, same search as the assistant's `shareout_help` |
| `report_problem` | Opens a support ticket for the ShareOut team |
| `send_feedback` | An idea (`kind: "feature_request"`), `feedback` or a `question` for the ShareOut team: `summary`, optional `details`, `artifact_id`, `language`. Lands in the team's queue under the person's account; 10 an hour per account, shared with REST `feature_request` / `feedback` / token `question` tickets |
| `search` / `fetch` | Read-only, ChatGPT deep-research shape. `search` covers all the person's workspaces unless `workspace_id` (id or slug) narrows it; `fetch` is by id and returns the text of the version people see, or an error that says why there is none (the person can't read the page's files, no saved version, a main file that isn't text) — never an empty `text` |

Rules the tools follow:

- **Workspace default** — tools that act on one workspace (`publish_artifact`, `knowledge_*`,
  member tools, connector tools) use the person's only workspace; with several, they ask which. With none,
  pages are private in their personal space. Lookups (`list_artifacts`, `search`) cover every
  workspace unless `workspace_id` narrows them; `get_artifact`, `fetch` and `update_artifact`
  go by page id.
- **Arguments are checked** — a value outside a tool's input schema (an unknown `visibility`,
  a non-number `limit`, a missing required field) returns an error result and nothing is done;
  it is never replaced by a default. So does an argument the tool doesn't have (`slug` on
  `publish_artifact`, `sender` on `set_email_sync`): it is refused by name, with the closest real
  one when there is one, instead of being silently ignored. A `workspace_id` the person doesn't belong to gets the same
  "not a member of that workspace" error from every tool.
- **Folders** — `folder` takes a folder's name (case-insensitive) or id in the page's workspace.
  An unknown name, or one shared by several folders, is refused with the ids to pick from.
  Personal pages have no folders. There is no folder listing or delete tool; do those in ShareOut.
- **Page and sharing tools reuse the REST gates** — `get_artifact`'s `include_content` /
  `include_files`, `read_artifact`, `get_version_source` and `fetch` read with the gate of
  `GET /v1/artifacts/{id}/files`: the bytes the person can already open in ShareOut. The owner
  and the people the page is shared with read any version; anyone else who can open it (an
  internal member of its workspace when it is workspace-visible or public, or a view grant)
  reads the live version, and nothing while it is paused or opens with a password or one-time
  codes. External members still need a grant. `list_versions` / `restore_version` run the
  `/v1/artifacts/{id}/versions*` handlers (owner and the people it is shared with / editor);
  `list_comments`, `resolve_comment`, `assign_comment` and `approve_version` run the same
  comment-access checks as the Home review endpoints; `add_comment` posts through the same function
  as `POST /v1/home/comments` (same access check, notifications and live update); `list_jobs` runs `GET /v1/jobs`;
  the spreadsheet-sync tools run `POST …/sheet-links/inspect`, `GET …/file-imports/sheet-sync` and
  `POST/PATCH/DELETE /v1/jobs` + `POST /v1/jobs/{id}/run` (page owner or editor);
  `set_guest_comments` runs `PUT /v1/data/{id}/comments/_config` (owner) or the folder's
  guest-comments switch (folder manager);
  `folder_activity`, `share_with_person` and `revoke_share` run the
  `/v1/workspaces/{id}/folders/{id}/activity`, `/share-person` and `/grants/{id}` handlers
  (admin, or the folder's manager). A refusal comes back as an error result and nothing changes.
- **Multi-page sites (`files`)** — instead of `content`, send
  `files: [{ path, content, encoding? }]`: `index.html` is the first page (or `index.md`, else
  `README.md`, for a Markdown page; `flows/*.json` files become the page's triggers —
  [agents/triggers.md](../agents/triggers.md#flows-in-a-page-markdown--flowsjson)), other pages and
  assets (css, js, json, md, svg, images, fonts) sit beside it and link with relative hrefs
  ([core/html-spec/pages.md](../core/html-spec/pages.md#multiple-html-files-sites)).
  `encoding: "base64"` for binary files. Paths must be relative: no `..`, no leading `/`, no
  backslash, no empty segments (`a//b`) and no control characters. HTML pages (`.html`/`.htm`,
  which become `?page=` links) use letters, digits, spaces and `. _ - ~ /` only
  (`guides/setup.html`); other assets may also use what REST accepts, e.g. `img/logo@2x.png`,
  `a+b.css`, `x,y=(1).css`. The mime comes from the extension. It runs the same `/v1/publish` path as REST, so its rules apply unchanged: an
  allowed mime per file, no duplicate paths, `index.html` (or `index.md` / `README.md`) present when there is more than one
  file, 100 MB per file, 500 MB per publish, the instance storage quota
  (`STORAGE_QUOTA_BYTES`), the daily publish limit and moderation. On `update_artifact`, `files`
  is the complete set: every page and asset, changed or not. Send `content` or `files`, not both.
- **No silent loss** — `get_artifact` marks every file it could not return whole
  (`truncated`), and `update_artifact` refuses writes that would lose work, with nothing saved:
  - a write that would remove files of the newest version — `content` alone on a page that
    has more files, or `files` that leave some out — fails with `WOULD_REMOVE_FILES` and the
    list (`would_remove`), unless `replace_all_files: true` says the person wants them gone.
    `content` on a one-file page still replaces it, even in the other format;
  - with `base_version`, a write fails with `VERSION_CONFLICT` when a newer version was
    saved after that read. Read the page again and redo the change on what comes back.

  To change part of a page or site, prefer `read_artifact` + `edit_artifact`: only the text
  you name changes, and a file of any size can be read in pages. To replace a whole site:
  `get_artifact` with `include_files: true`, edit, send every file back as `files` with
  `base_version`. Never send a `truncated` file back.
- **Never overwrites by name** — `publish_artifact` always creates a new page; changing an
  existing one is `edit_artifact` (part of it) or `update_artifact` (all of it).
- **Plain results** — each result says the link, who can see it, and any notice
  (visibility downgraded, under review, approval needed) to relay to the person.
- **Knowledge answers cite their sources** — the `knowledge_*` tools tell the model to answer
  in the person's language, only from what they return, naming the page or File (and link)
  behind each fact. They are workspace-scoped by the signed-in account, run the
  same `/v1/workspaces/{id}/knowledge/*` routes (so a source someone can't open never shows
  up), and searches are metered to the workspace like any other. When Knowledge is off they
  say so instead of failing. See [team/knowledge.md](../team/knowledge.md).
- **The team's edits hold** — `knowledge_edit_*` change only what an owner or admin asked for;
  anyone else gets a plain refusal and nothing changes. What they confirm, rename, merge or
  connect survives every re-learn, and what they discard is never learned again until restored.
  A name that matches several things, or (for discard, merge, disconnect and removing a detail) no
  exact name or value, changes nothing and lists the candidates with their ids to ask the person.
- **Admin by chat** — `invite_members`, `set_member_role`, `remove_member`, `resend_invite`,
  `revoke_invite`, `set_member_types`, `list_members` with `include_activity`, and the Publishing
  and Artifacts tools (`get_publishing`, `set_publishing_policy`, `decide_publish_approval`,
  `list_workspace_pages`, `set_page_owner`, `pause_page`, `set_page_visibility`) are for owners
  and admins. They check the role of the account calling, as REST does (an admin account linked
  to it does not count), before anything runs, then call the Admin page's own handler, so the
  owner protection and the audit log apply. Not on auto-connect or workspace agent tokens. See
  [team/admin-portal.md → Admin by chat](../team/admin-portal.md#admin-by-chat).
- **Admin settings by chat** — `get_workspace_settings`, `set_workspace_settings`, `set_branding`,
  `read_activity_log`, `data_access_log`, `admin_attention`, `workspace_usage`, `set_ai_budget` and `list_invoices`
  follow the same rules: owners and admins of the account calling, the Admin page's own handlers,
  off auto-connect and agent tokens. Uploading a logo, paying or attaching proof of payment,
  creating tokens or keys and using an own AI key stay in the Admin page on purpose; the answers
  say where. See [team/admin-portal.md → Settings, activity and money by chat](../team/admin-portal.md#settings-activity-and-money-by-chat).
- **Workspace health** — `workspace_health` is open to every internal member of the workspace (owners and
  admins see all of it, a member their own pages and syncs), read only, off auto-connect and agent tokens.
- **Custom domain by chat** — `get_custom_domains`, `add_custom_domain`, `set_primary_domain` and
  `remove_custom_domain` follow the same rules (owners and admins of the account calling, off
  auto-connect and agent tokens) and write the same Activity log entries as Admin → Custom
  domain. The three changes take a `confirm_token`. How to walk a person through it:
  [team/custom-domain.md](../team/custom-domain.md).
- **Confirm tokens** — `send_message`, `set_member_role`, `remove_member`, `hand_over_pages`, `remove_outside_share`, `revoke_invite`,
  `set_member_types`, `edit_group` (taking people out of a group, deleting one), `set_data_source_access`, `share_data_source`, `set_access` and `share_access`, the Publishing and Artifacts writes (`set_publishing_policy`,
  `decide_publish_approval`, `set_page_owner`, `pause_page`, `set_page_visibility`), the
  confirmations writes (`decide_confirmation`, `set_action_policy`) and the
  settings writes (`set_workspace_settings`, `set_branding`, `set_ai_budget`) change nothing on
  their first call: it returns what would happen and a `confirm_token`. The same call with that
  token does it. A token works once, for 10 minutes, only for the person it was made for and the
  exact same change; if the setting changed in between, ask for a new one. The rest of the
  confirm list (inviting, changing a role, sharing, restoring a version…) is in the server
  instructions, which put it first.
- **Access and clients by chat** — `set_join_domains`, `set_allowed_emails`, `set_session_length`, `decide_access_request`
  (either answer), `add_client`, `invite_client_person`, `share_folder_with_client`,
  `remove_client_person` and `set_client_notes` take a `confirm_token` the same way. Adding a client, inviting into one and sharing with one need
  external sharing on; otherwise the tool says so before any preview. See
  [team/admin-portal.md → Access and clients](../team/admin-portal.md#access-and-clients).
- **Refusals are plain** — a refusal (not an admin, the owner, a bad value) is an error result
  that says who can do it or what to send instead, without asking for `report_problem`;
  developer hints such as `POST /v1/…` are never passed on.
- **Same rules as the API** — the tools run the same handlers as `POST /v1/publish`,
  `GET /v1/artifacts`, `/v1/workspaces/{id}/members/invite`, so quotas, moderation,
  workspace publish policy and roles all apply.

## Protocol details (for client builders)

- Transport: Streamable HTTP, **stateless**, JSON responses only. `POST /mcp`; `GET` → 405.
  Supports the `initialize` handshake (2025-03-26 … 2025-11-25) and the stateless
  2026-07-28 revision (`server/discover`, per-request `_meta`).
- Auth: OAuth 2.1. Unauthenticated calls get `401` with
  `WWW-Authenticate: Bearer resource_metadata="$ORIGIN/.well-known/oauth-protected-resource/mcp"`.
- Discovery: `/.well-known/oauth-protected-resource[/mcp]` (RFC 9728),
  `/.well-known/oauth-authorization-server` (RFC 8414).
- Endpoints: `/oauth/register` (RFC 7591 DCR), `/oauth/authorize`, `/oauth/token`,
  `/oauth/revoke` (RFC 7009).
- PKCE `S256` and `state` are required. Redirect URIs must be `https`, or `http` on
  `localhost` / `127.0.0.1` (any port).
- Access tokens last 1 hour; refresh tokens rotate on every use (90-day sliding life).
  An access token is an ordinary personal `so_` token, so it also works on the REST API.
- A personal API token (`Authorization: Bearer so_…`) also works on `/mcp` for clients
  that take a static header. Workspace agent tokens (`sot_`) do not.

## Disconnect

Remove the connector in the AI app. Its tokens stop working when they expire (≤ 1 hour)
or immediately if the app revokes them. Regenerating your API token in ShareOut also
ends every connection's current access token.
