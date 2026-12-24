# Workspace Admin Portal

Workspace **owners and admins** manage the workspace from Home → **Admin** lens —
governance, members, automations, support, AI, billing.

Load [SKILL.md](SKILL.md) first.

## Who can access

| Role | Admin lens |
| --- | --- |
| `owner` | Every page |
| `admin` | Every page except **Summary**, unless the owner lists them under **Who can see this** |
| `member` | Admin lens hidden |

## Instance owner (`/admin`) — different thing

`/admin` is the **instance** portal, not the workspace one. Access comes from
`INSTANCE_ADMIN_EMAILS`, `SETUP_ADMIN_EMAIL`, or the roster file. From there an
instance owner acts across every workspace without being a member of any:

| Method | Endpoint | Does |
| --- | --- | --- |
| `POST` | `/v1/admin/workspaces/provision` | **New customer in one step** — workspace + slug/subdomain + locale, branding, policy and feature flags, starter folders, admin invites, connectors. Idempotent by `slug`; `207` when a step failed. See below. |
| `POST` | `/v1/admin/workspaces` | Create a bare workspace: `{name, owner_email, slug?, description?}`. The owner need not have signed in yet. |
| `POST` | `/v1/admin/workspaces/{id}/members` | Set a role: `{email, role}` where role is `owner`/`admin`/`member`. |

All of them write to the workspace audit log with the acting admin's email. Use these
when the task is "stand up a workspace for a team and hand it over" — not the
workspace-scoped member endpoints, which require you to already be in it.

### Provisioning a customer workspace

Prefer `provision` for any new customer account. Minimal body:

```json
{
  "name": "Acme", "slug": "acme", "locale": "es",
  "admins": ["ana@acme.example.com"],
  "members": ["carla@acme.example.com", "dario@acme.example.com"],
  "subdomain": true,
  "branding": { "accent_color": "#1a73e8", "logo": { "url": "https://cdn.acme.example.com/logo.png" } },
  "policy": { "allowed_domains": ["acme.example.com"], "external_sharing": true, "guest_comments": false, "knowledge": true, "features": { "ai.crew": false } },
  "folders": ["Clientes", "Proveedores", "Reportes"],
  "connectors": [{ "name": "acme_api", "type": "rest_api", "config": { "base_url": "https://api.acme.example.com" }, "credentials": { "type": "api_key", "data": { "api_key": "<from the operator>" } } }]
}
```

- The first admin owns the workspace. Everyone else goes in `members` (invited as regular
  members, up to 100) — do not list the whole team under `admins`. Someone in both lists
  is an admin; a re-run never demotes anyone. `slug` is required (it is the subdomain) and
  reserved names are refused. A slug held by a differently named workspace is `409
  SLUG_TAKEN` unless `if_exists: "update"`.
- Re-running is the fix for anything: it fills in what is missing, reports the rest
  `unchanged`, never resends a live invite (`resend_invites: true` does), and never
  overwrites a stored connector credential.
- Read `steps[]` (`created` / `updated` / `unchanged` / `skipped` / `pending` /
  `failed`), `admins[]` and `members[]` (`invite_url` appears only when the email did not go out) and
  `next_steps[]`. `custom_domain` attaches the hostname and stays `pending`
  until its DNS records verify, or while custom domains are off on the instance.
- Never put credential values in chat output or files you write; the response never
  echoes them. Operators can use `scripts/provision-workspace.mjs` with a YAML spec and
  `${ENV_VAR}` placeholders for secrets.

## Pages

Admin is a sidebar of pages grouped by topic; it opens on **Members**. Keys are what
`#l/admin/<key>` takes.

| Group | Page (key) | What you do there |
| --- | --- | --- |
| Reports | **Summary** (`summary`) | Month-by-month usage report: active people, page views, publishes, AI questions, reading, pages & knowledge, AI & automations, per member, readers outside the team. Owner, the admins the owner lists (max 50) and platform admins only — hidden for everyone else |
| Reports | **Health** (`health`) | What is broken, late, slow or unread, most urgent first: failing automations, spreadsheet and email syncs, Knowledge connectors and data sources that fail, slow pages, pages shared a week that nobody opened. Each with why it matters and a **Fix it** button to where it is fixed. Loads only when opened (`GET /health`); also `workspace_health` by chat |
| People | **Members** (`members`) | Member analytics table (join date, last active, role, agent tokens; `GET /members/metrics`, owners and admins only) — **Invite people**, change roles and types (Admin / Member / External member dropdown, `PATCH /members/{userId}`, no email), remove members, manage **pending invites** (resend / copy link / revoke). Also by chat: [Admin by chat](#admin-by-chat) |
| People | **Member types** (`membertypes`) | What External members can see: own pages or all, making pages, folders, people, Knowledge, data sources, menu sections (`GET`/`PUT /access-types`). Making pages + AI skills together let them add skills for the team. Each choice saves on its own |
| People | **Groups** (`groups`) | Named sets of members and External members to share folders and pages with at once: list with how many people each has, **New group** (name + people), a group's people and what is shared with it, add or take out people, rename, delete (asks first). `/v1/workspaces/{id}/groups` — see [groups.md](groups.md) |
| People | **Sharing** (`clients`) | External sharing — guided **Add client or partner** flow, invite external members, share folders/artifacts at a capability, see read receipts (the people they list are told on each page they open), mint scoped API tokens. See [external-sharing.md](external-sharing.md). Also by chat: [Access and clients](#access-and-clients) |
| People | **Support** (`support`) | Customer ticket workbench for this workspace — list, open thread, edit AI draft, **Approve & send** reply on the origin channel, assign, resolve. Super-admins also use the global `/admin?view=support` view for cross-workspace tickets |
| Content | **Artifacts** (`artifacts`) | Sortable governance table: owner, visibility, views, visitors, size, performance (LCP), paused state — row actions to pause/unpause, make a public page private (never public: `POST …/admin/artifacts/{id}/visibility` takes `private` / `workspace` only and answers `400 PUBLIC_NOT_HERE`; a page goes public from its own Share button), **transfer ownership** to another workspace member. Also by chat: [Admin by chat](#admin-by-chat) |
| Content | **Automations** (`automation`) | Scheduled jobs, AI task (crew) automations and the connectors they use, as read-only tables (status, last run). Run now and enable/disable live in the **Automations** (schedules) and **AI tasks** lenses |
| AI & billing | **Billing** (`billing`) | Spend this/last month by category and day (+ CSV), the **monthly AI budget**, AI by kind, today's per-member caps, the **AI report** (+ CSV), **invoices** (download, attach transfer proof → paid) and **billing details**. All amounts at the workspace's price |
| AI & billing | **AI & models** (`ai`) | The workspace's Vercel AI Gateway model (GLM or Claude only; other ids answer `400`), BYO provider key (Vercel AI Gateway), spend / requests / tokens per model |
| Security | **Access** (`access`) | **Access requests** (approve/deny), membership domain allowlist, session policy. Also by chat: [Access and clients](#access-and-clients) |
| Security | **Publishing** (`publishing`) | **Publish approvals** waiting for you, publish governance policy (`allow` / `require_approval` / `prohibit`, `approvals_required`; changes are audit-logged as `publish_policy.update`). Also by chat: [Admin by chat](#admin-by-chat) |
| Security | **Agent tokens** (`tokens`) | Workspace Agent tokens (`sot_`) — see [agent-tokens.md](agent-tokens.md) |
| Security | **Activity log** (`audit`) | Workspace audit log, one plain sentence per entry (`summary` from `GET /audit`, the words `read_activity_log` uses) |
| Security | **Data access** (`dataaccess`) | Who read each data source and table, from where, rows, allowed or refused and why (`GET /data-access-log`, the entries `data_access_log` reads); filter by source, person, refused only; **Download CSV**. Never the query text; kept 90 days |
| Security | **Access review** (`accessreview`) | **By person**: everything one member or External member can use — data sources (and their chosen tables), folders shared with them, skills, automations that run as them (`GET /access/review?user=`); **By item**: who can use one data source, table, skill or folder, and why (`GET /access/{kind}/{id}/review`). Read-only; what the admin can't open is counted, never named |
| Workspace | **General** (`general`) | Language, whether members can create Team Space folders (`members_can_create_folders`), **file inbox** address (`{slug}@inbox.example.com`), read-only feature flags; instance admins also get a link to `/admin?view=instance` |
| Workspace | **Branding** (`branding`) | Logo, accent color, hide the "Made with ShareOut" footer, hide Sharito (see below) |
| Workspace | **Custom domain** (`domains`) | Serve the workspace, or just one page, from its own hostname — see [custom-domain.md](custom-domain.md) |

**"Made with ShareOut" footer.** Off unless the instance sets `VIEWER_FOOTER=1`. Then people
outside the workspace (public visitors, guests, client people, External members) see one line
at the bottom of shared pages, linking to the instance's home page; signed-in members never do. Hiding it
(`hide_footer`) needs the operator's leave for that workspace (Instance admin → Features →
`branding.remove_footer`, off by default): until then `PATCH /v1/workspaces/{id}/branding`
answers `403 FOOTER_LOCKED`, `GET …/branding` and `get_workspace_settings` show
`hide_footer_allowed: false`, and the agent tells the person who decides instead of retrying.
With the footer off, `hide_footer` only affects the one-time code page.

**Sharito, the agents preview's character.** Workspaces with the agents preview (feature `agents.v1`,
on in new workspaces; in one that already existed only the instance admin turns it on; not listed in `GET /v1/features`) show
Sharito as the Assistant's face, in the workspace accent (ShareOut blue when the accent is under 3:1
against white). `hide_pet: true` (Admin → Branding checkbox, shown only with the preview) is the
white-label switch: the Assistant button keeps its ✦ and the chat shows a plain icon in the accent
(darkened to 3:1 when needed, never ShareOut blue). `GET …/branding` returns `hide_pet` and
`pet_available` (the preview is on); `get_workspace_settings` lists Sharito only while
`pet_available`. With or without the preview, Sharitos also sit on the sign-in card a signed-out person
meets on a private page; `hide_pet` or `hide_footer` makes that card plain. The change is audited (`branding.update`).

Sidebar badges count what waits: pending invites (Members), access requests (Access),
publish approvals (Publishing), failing automations (Automations), unpaid invoices and a
monthly AI budget near/at its limit (Billing). Billing and Summary routes are in
[api.md](api.md).

Deep-link a page: `#l/admin/<page>` (e.g. `#l/admin/billing`) or `/home?view=admin&tab=<page>`.
Old tab keys still resolve: `overview`/`people` → `members`, `usage` → `billing`,
`security` → `access`, `settings` → `general`. Anything else opens Members.

## Admin by chat

Owners and admins can do the Members, Member types, Publishing and Artifacts work from a chat: the workspace
assistant in ShareOut ([workspace-assistant.md](workspace-assistant.md)) or their own AI app
over MCP ([../integrations/mcp-connector.md](../integrations/mcp-connector.md)). Every tool calls
the same handler as the Admin page, as the person, so the role check, the owner protection and
the audit log are the same. The role checked is the one of the account calling (an admin
account linked to it does not count).

| The admin asks | Tool (same name on both) | Before it changes anything |
| --- | --- | --- |
| "Who is in the workspace? Who hasn't been active?" | `list_members`, `include_activity`: last active, pages owned, inactive 30+ days | — (a read) |
| "Invite ana@acme.test as an External member" | `invite_members` (`emails`, `role`, `access_type`, `message`) | MCP: the agent confirms (server instructions) · assistant: a card |
| "Make Ana an admin" | `set_member_role` (`email`, `role`, `access_type`) | MCP: `confirm_token` · assistant: a card |
| "Remove Pedro" | `remove_member` (`email`) — their pages move to you | MCP: the person approves it · assistant: a red card |
| "Give Pedro's old pages to Ana" | `hand_over_pages` (`email`, `from` or `artifact_ids`) | MCP: the person approves it · Admin: the hand-over view (link in the email and Home) |
| "Which pages are shared with people outside our domains?" / "stop that one" | `outside_shares` / `remove_outside_share` (`artifact_id`, `email`) | MCP: `confirm_token` · Admin → Access: Remove or Allow this address |
| "Resend Pedro's invite" / "cancel it" | `resend_invite` / `revoke_invite` (`email`) | MCP: the agent confirms / `confirm_token` · assistant: a card (cancel is red) |
| "What can External members see?" | `get_member_types` | — (a read) |
| "Let External members see every page" | `set_member_types` | MCP: `confirm_token` · assistant: a card with each setting before → after |
| "Let only Ana see the workspace's people" (one External member, not all) | `set_member_role` (`email`, `extra_permissions`: `{ "people": true }`; `null` clears) — MCP only; the assistant points to Admin → Members → Extra permissions | MCP: `confirm_token`, with each setting before → after for that person only |
| "What is public? Is anything waiting for my approval?" | `get_publishing`: the policy, requests waiting for the person and on others, pages public now | — (a read) |
| "Turn off public links" / "Require 2 approvals" | `set_publishing_policy` (`policy`, `approvals_required`) | MCP: `confirm_token` · assistant: a card |
| "Approve the request for the price list" / "Reject it" | `decide_publish_approval` (`approval`, `decision`) | MCP: `confirm_token` · assistant: a card (approve is red) |
| "Show me Pedro's pages" / "What is unused?" | `list_workspace_pages` (`filter`, `owner`, `search`) — everyone's pages, private ones too | — (a read) |
| "Give Pedro's pages to Ana" | `set_page_owner` (`page`, `email`) | MCP: the person approves it · assistant: a card |
| "Pause the old offer page" | `pause_page` (`page`, `paused`) | MCP: `confirm_token` · assistant: a card (pause is red) |
| "Make these pages private" | `set_page_visibility` (MCP: `pages`; assistant: `artifact_id` or `pages`) — `private` or `workspace` | MCP: `confirm_token` · assistant: a card |

- **Removing someone** (`DELETE /members/{userId}`): they lose access right away, with their
  grants, client links and workspace tokens there; their own pages stay in the workspace, still
  theirs, until an admin reassigns them (**Artifacts** → reassign owner). Nobody is emailed. The
  owner is never removed, and nobody removes themselves by chat.
- **Member types by chat** take plain names, mapped onto `PUT /access-types/limited`:

  | Chat field | Permission |
  | --- | --- |
  | `pages`: `own` \| `all` | `artifacts` |
  | `make_pages`, `create_folders`, `see_people`, `knowledge` | `publish`, `folders`, `people`, `knowledge` |
  | `data_sources`: `none` \| `all` \| names | `connections` (+ `connection_ids`; names of the workspace's shared data sources, from `GET /access-types` → `options.connections`) |
  | `add_data_sources`: `true`/`false` | `add_connections`: they add their own sources with a key (powerbi, supabase, postgresql, google-analytics, google-ads, facebook-ads, humand, freshservice), shared only with them until an admin shares it |
  | `menu`: `messages`, `library`, `schedules`, `catalog` → `true`/`false` | `sections`: `messages`, `skills` (AI skills), `automations` (Automations), `catalog`. Only the sections named change |

- **Invites**: one rule decides what is pending — still a member, code unused, not signed in since
  they were added — for the Members list, resend, cancel and the chat tools. Someone who joined
  another way (Google, an email code, an expired link) keeps an unused code but is not pending:
  cancelling is refused (`409 ALREADY_JOINED`) and the tools point to `remove_member`. The owner's
  invite can't be cancelled (`400 CANNOT_REVOKE_OWNER`).
- **Bots** (Telegram, WhatsApp, Slack): an admin card is confirmed only from the linked person's own
  private chat (a tap in a Telegram group is refused) and within 15 minutes. In a Telegram group the
  turn gets no Admin toolkit at all, reads included (`Capabilities.sharedChat`), and the assistant says
  Admin works in the private chat. Web cards last 10 minutes and run once (`agent_pending_actions`,
  migration 0056).
- **Delete and transfer** (MCP `remove_member`, `set_page_owner`, `hand_over_pages`, `delete_rows`,
  `delete_trigger`, deleting a group) only ask: the person approves within 24 hours.
- **`confirm_token`** (MCP, `set_member_role`, `revoke_invite`,
  `set_member_types`): the first call changes nothing and returns what would happen and a
  token; the same call with the token does it. One use, 10 minutes, the same person and the same
  change (stored in `mcp_confirmations`, migration 0055). A setting changed in between needs a
  new token.
- **Public links by chat.** `prohibit` stops new public links only: the pages already public stay
  public, so the answer lists them and the agent offers `set_page_visibility` to make them private
  (several at once). `approvals_required` is kept when not given. Only the approvers the requester
  picked can decide a request (`viewer_can_decide`), and by chat they must also be an owner or
  admin; approving is refused while the policy is `prohibit` (the REST decision route does not
  check the policy). The last approval publishes after the automatic safety check, which can hold
  the page private for review.
- **Pages by chat** run Admin → Artifacts' handlers (`src/workspaces/admin-artifacts.ts`) and list
  only live pages. `set_page_visibility` sets `private` or `workspace` only (`closedOnly`): the
  route itself also takes `public`, which skips moderation, the public-page cap and the blocked-CDN
  check, so no chat tool ever sends it — a page goes public through publishing and its approval.
  `set_page_owner` says what the former owner keeps: they stay as an editor when the page was
  shared with them by name; otherwise they lose edit rights, and a private page closes to them.
- Everything else in Admin stays on the page for now. Creating tokens or keys, attaching proof
  of payment, and deleting or handing over the workspace stay there on purpose.

### Access and clients

The **Access** and **Sharing** pages by chat, with the same rules: the page's own handlers, as the
person, owners and admins only — except requests to open a page, which the page's owner can answer
too (`decideAccessRequest` lets them).

| The admin asks | Tool (same name on both) | Before it changes anything |
| --- | --- | --- |
| "Who can get into the workspace?" | `get_access_settings`: join domains (and addresses allowed one by one), sign-in length, Claude auto-connect (read only), requests waiting | — (a read) |
| "Let everyone @acme.com join" / "take it off" | `set_join_domains` (`add`, `remove`) → `PUT /access-policy`, keeping `allowed_emails` | MCP: `confirm_token` · assistant: a card with the list before → after and what it means |
| "Let lee@studio.com in" / "take her off" | `set_allowed_emails` (`add`, `remove`) → `PUT /access-policy`, keeping the join domains. MCP only; `invite_members` with `access_type: "limited"` offers it in the same step | MCP: `confirm_token`, with the list before → after and what it means |
| "Make sign-ins last 7 days" | `set_session_length` (`days` 1–30, `null` = the 30-day default) → `PUT /session-policy` | MCP: `confirm_token` · assistant: a card |
| "Who is asking for access?" / "approve Rita" | `list_access_requests`, `decide_access_request` (`request`: id or email, `decision`: `approve`/`deny`) | MCP: `confirm_token` for either answer, bound to the role asked for · assistant: a card |
| "Which clients do we have?" | `list_clients` (`client` for one): people, shares with their grant ids | — (a read) |
| "Add Globex as a client" | `add_client` (`name`, `type` client/supplier/partner/investor) → `POST /sharees` | MCP: `confirm_token` (nobody is emailed) · assistant: a card |
| "Invite ana@globex.test to Globex" | `invite_client_person` (`client`, `email`) → `POST /sharees/{id}/members` | MCP: `confirm_token` · assistant: a card listing what they will see |
| "Share Reports with Globex, comment" | `share_folder_with_client` (`client`, `folder`, `capability` view/comment/create/edit) → `POST /grants` | MCP: `confirm_token` · assistant: a card |
| "Remove Ana from Globex" | `remove_client_person` (`client`, `email`) → `DELETE /sharees/{id}/members/{uid}` | MCP: `confirm_token` · assistant: a red card |
| "Stop sharing Reports with Globex" | `revoke_share` (`grant_id` from `list_clients`) → `DELETE /grants/{id}` | MCP: the agent confirms · assistant: a red card |
| "What did Globex open?" | `client_activity` (`client`, `limit`) | — (a read) |
| "Note that Globex prefers Monday calls" | `set_client_notes` (`client`, `note`, `content`) → `PUT /sharees/{id}/context/{name}` | MCP: `confirm_token` for exactly that text (every member's assistant reads the notes) · assistant: a card |

- **Join domains:** anyone who signs in with a listed domain joins as a member with no invite,
  and while the list has domains, invites and shares (members, clients, outside people) to other
  addresses are refused. Public mail providers can't be added. The preview says both.
- **Clients:** adding one, inviting into one and sharing with one need external sharing on
  (`collab.external_sharing`); otherwise the tools say so in plain words before any preview
  (`EXTERNAL_SHARING_NOT_ENTITLED`). Taking someone out and stopping a share always work.
  Inviting refuses current workspace members and addresses the join domains keep out.
- Claude auto-connect and client API tokens stay on the page; addresses allowed one by one are
  only kept as they are.

## Settings, activity and money by chat

General, Branding, the Activity log and Billing work by chat the same way (same tool names in the
assistant and over MCP, owners and admins only, the Admin page's own handlers as the person):

| The admin asks | Tool | Before it changes anything |
| --- | --- | --- |
| "What are our settings?" | `get_workspace_settings` | — (a read) |
| "Switch the workspace to Spanish" / "only admins make folders" / "turn on WhatsApp" | `set_workspace_settings` (`language`, `members_can_create_folders`, `whatsapp`) | MCP: `confirm_token` · assistant: a plain card, before → after |
| "Make the accent our blue, #1d4ed8" / "hide the ShareOut footer" / "hide Sharito" / "remove the logo" | `set_branding` (`accent_color`, `hide_footer`, `hide_pet`, `remove_logo`) | MCP: `confirm_token` · assistant: a plain card. A locked footer is refused before any card: say who decides |
| "Who changed what this week?" | `read_activity_log` (`limit`, `person`, `since`) | — (a read) |
| "Who used the warehouse this week?" / "what was refused?" | `data_access_log` (`data_source`, `person`, `refused_only`, `since`, `until`, `limit`) | — (a read; never the query text) |
| "Who has access to the warehouse, and why?" / "what can Ana access?" | `who_has_access` (`kind`, `object`, `data_source`) / `what_can_access` (`person`) | — (a read; anyone who manages the object may ask `who_has_access`) |
| "Is anything waiting for me?" | `admin_attention` | — (a read) |
| "Are we sending too many emails?" / "does anyone open them?" | `email_stats` (owners/admins; `days`, default 30) | — (a read: emails per kind and per person, busiest day, opens, clicks and click rate where measured) |
| "Is anything broken?" / "check my workspace" | `workspace_health` (members too: their own pages and syncs) | — (a read: failing automations and syncs, connectors and data sources that fail, slow pages, shared pages nobody opened, each with why and the fix; Admin → Health shows the same) |
| "How much did we spend this month?" | `workspace_usage` (`month`) | — (a read) |
| "Set the AI budget to 50 dollars" / "remove it" | `set_ai_budget` (`monthly_usd`, `null`) | MCP: `confirm_token` · assistant: a plain card |
| "Show me our invoices" | `list_invoices` | — (a read) |
| "We want ShareOut on our own domain" / "is our domain working yet?" (MCP only for now) | `get_custom_domains` → `add_custom_domain` (`hostname`) → `set_primary_domain` (`domain`) · `remove_custom_domain` | MCP: `confirm_token` on the three changes — see [custom-domain.md](custom-domain.md) |

- **Activity log words** come from `src/workspaces/audit-words.ts` (`auditSentence()`), shared by
  the tools and Admin → Activity log, in English and Spanish. Branding, WhatsApp and the AI
  budget now write audit entries too (`branding.update`, `branding.logo_upload`,
  `branding.logo_remove`, `whatsapp.enable` / `whatsapp.disable`, `ai_budget.update`).
- **Usage** is always at the workspace's price: the tools never pass on cost, markup or margin,
  even when the person asking is the instance operator. The month's activity (people active,
  views, pages made) comes only for whoever may open **Summary**.
- **Stays in the Admin page**: uploading a logo (**Branding**), paying an invoice or attaching
  proof of payment (**Billing**), creating agent tokens (**Agent tokens**) or client API keys
  (**Sharing**), and using an own AI provider key (**AI & models**). Asked for one of these, the
  tools say where to do it.

## Artifact governance API

Workspace admins can list and act on any artifact in the workspace:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/admin/artifacts` | Governance table (owner, visibility, views, size, perf, paused) |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/{artifactId}/pause` | `{ "paused": true \| false }`. `409 PAGE_TAKEN_DOWN` on resuming a page a ShareOut review blocked |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/{artifactId}/visibility` | `{ "visibility": "private" \| "workspace" \| "public" }` (`unlisted` is a retired legacy alias, still accepted and treated as `public`) |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/{artifactId}/transfer` | `{ "email": "member@company.com" }` — new owner must already be a workspace member |

Actions are audit-logged. Transfer keeps the artifact in the workspace; only `owner_id` changes.
The list includes deleted pages; the chat tools leave them out. `visibility` here sets `public`
without the safety review, the public-page cap or the blocked-CDN check — the chat tools only
ever send `private` or `workspace`.

## Pending invites

Beyond `POST /v1/workspaces/{id}/members/invite`:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/invites` | List unclaimed invites (expired flag, invited-by) |
| `DELETE` | `/v1/workspaces/{id}/invites/{inviteId}` | Revoke a pending invite (`409 ALREADY_JOINED` for someone who joined, `400 CANNOT_REVOKE_OWNER` for the owner) |
| `POST` | `/v1/workspaces/{id}/invites/{inviteId}/resend` | Resend invite email |

## Run Inspector

One normalized run detail shape across **crew**, **scheduled job**, and **metric alert** surfaces — steps, tokens, cost, delivery status, errors. Admins open runs from the Automations page, Brief **Runs** widget, or Needs You failed-run rows.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/runs?surface=&status=&limit=` | List recent runs (`surface`: `crew` \| `job` \| `alert`; `status`: `success` \| `failed`) |
| `GET` | `/v1/workspaces/{id}/runs/{surface}/{runId}` | Full run detail + steps |

Job and alert runs may include a `rerunPath` for **Run again** from the drawer. Crew runs are read-only in the inspector.

## Approval queues

Two approval queues live in Admin, each with a sidebar badge while something waits:

- **Access requests** (Admin → **Access**) — `GET /v1/access-requests/incoming` (owners) and `POST /v1/access-requests/{id}` with `{ "action": "approve" \| "deny", "role"?: "viewer" \| "editor" }` (with `role`, a request that changed since answers `409 REQUEST_CHANGED`)
- **Publish approvals** (Admin → **Publishing**) — `GET /v1/workspaces/{id}/publish-approvals?status=pending` and `POST /v1/artifacts/{id}/publish-approval/{requestId}/decision`. The last approval re-checks the page, the public-page cap, blocked CDN hosts and the workspace policy: with Prohibit set since, it refuses and the request closes

Both sit on **confirmations** (`src/confirmations`): an action with an outside effect — an AI task's
tool call, a page going public, later a send or a write-back — sealed when it is asked (what it shows
and what runs, together: `payload_hash`), run once (a compare-and-swap claim) and audited:

- **Read and decide** — `GET /v1/workspaces/{id}/confirmations?status=pending|open|closed|all&kind=&limit=`
  (members: the ones they decide or asked for; owners/admins: all), `GET …/confirmations/{cid}` (votes,
  who else decides, the action's policy), `POST …/confirmations/{cid}/decide` `{ "decision": "approve" | "reject", "payload_hash"? }`
  (`409 NOT_PENDING` / `ALREADY_VOTED` / `CHANGED` / `PAGE_MOVED`, `410 EXPIRED`, `403 FORBIDDEN`), `POST …/confirmations/{cid}/cancel`
  (also undoes one in its undo window, or dismisses a draft). One rejection closes it (the requester is
  told); `required` approvals from different people run it (linked accounts count once; whoever asked
  never decides, under any account). With an API token, what an AI task or a process asked answers
  `409 NEEDS_TAP` with the person's one-tap link in `redirect_url` on approve (a person approves it; rejecting works). A preview is
  shown only to people who open its page; titles never name a page; each view has `short_id` and
  `preview_lines`. The bell shows each one the person decides (`confirmations` in
  `GET /v1/home/activity-feed`: `mode` ask / undo / draft). A page moved to another workspace cancels
  what waited on it. Publish requests expire after 30 days; one whose approvers can no longer reach the
  count is flagged (`stuck` on `GET …/publish-approvals`, requester and admins emailed) and owners or
  admins pick others: `POST …/confirmations/{cid}/approvers` `{ "users": [...] }`.
- **One-tap links** — the page's owner gets each AI task ask on their own WhatsApp or private Telegram
  chat (never a group): `/auth/confirm#<token>`, signed, one hour, bound to (confirmation, approver,
  seal, channel), token in the URL fragment (never logged, never in a Referer). It is a bearer link for
  its person — not to be forwarded. The page posts it to `POST /v1/auth/confirm/preview` and
  `POST /v1/auth/confirm/decide` (same-origin JSON; `decision` `approve` / `reject` / `undo`); signed in
  as someone else it refuses (`OTHER_ACCOUNT`); signed out, every refusal is `LINK_UNUSABLE`. A link
  handed over by an AI app (`agent_link`) decides only signed in. One vote per person makes it
  single-use. Each person can mute them (email preference `approval_links`).
- **Autonomy** — `GET /v1/workspaces/{id}/action-policies`, `PUT …/action-policies`
  `{ "action_key", "level": "draft" | "confirm" | "auto_undo" | "auto", "promote_after"? }` (owners/admins;
  audited as `action_policy.set`; raising only from the app — a token, MCP or the assistant get
  `403 APP_ONLY`). The streak of clean approvals only suggests a higher level (`suggested_level`, offered
  on the bell's card). `auto_undo` runs when its 10 minutes end (the `CONFIRMATION_CLOCK` Durable Object)
  unless undone; right before any unattended run ShareOut checks the level again (lowered → back to the
  people) and the AI task (paused, the tool revoked, its page paused → cancelled). Page publishing always
  follows the publish policy (`409 NOT_ALLOWED`).
- **By chat** — MCP and the assistant: `list_confirmations`, `get_confirmation`, `decide_confirmation`,
  `list_audit_events`, `set_action_policy` (the writes take a `confirm_token` on MCP, a card in the
  assistant; on MCP an AI task's ask returns the person's link instead; `set_action_policy` only lowers).

See [publish-governance.md](publish-governance.md) and [../modules/_shared/permissions.md](../modules/_shared/permissions.md#access-requests-private--workspace-artifacts).

## Support tickets

Workspace owners/admins triage tickets raised by members (or tagged to the workspace) from
Admin → **Support**. Flow: open ticket → review AI draft → edit if needed → **Approve &
send** (delivers on the ticket's origin channel: in-app, email, Slack, Telegram, or
skill API) → mark **resolved** when done. A reply that did not go out, or may not have, says so and
why, and stays saved in the ticket: don't write it again (`retry` / `arrived` in the API).

Agents and apps open tickets via [../api/support.md](../api/support.md). Customers can
also use the in-app **Help & support** widget, email `support@<inbox-domain>`, or the
linked Telegram/Slack bots.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/support/tickets?scope=workspace&workspace={id}` | List workspace tickets (admin/owner) |
| `GET` | `/v1/support/tickets/{id}` | Ticket + thread (requester, workspace admin, or super-admin) |
| `POST` | `/v1/support/tickets/{id}/reply` | Staff reply — delivers on origin channel |
| `POST` | `/v1/support/tickets/{id}/retry` | Send a saved reply that did not go out again (see [support](../api/support.md)) |
| `POST` | `/v1/support/tickets/{id}/status` | `{ "status": "resolved" }` (etc.) |
| `POST` | `/v1/support/tickets/{id}/assign` | `{ "assigneeUserId": "usr_…" }` |
| `POST` | `/v1/support/tickets/{id}/triage` | Re-run AI triage |

## Related

- [../core/workspace-home.md](../core/workspace-home.md#workspace-lenses) — Admin lens entry from Home rail
- [api.md](api.md) — workspace endpoint tables
- [workspace-context.md](workspace-context.md) — REST context files (Knowledge → Guidance)
- [workspace-assistant.md](workspace-assistant.md) — home agent
- [activity-feed.md](activity-feed.md) — Needs You rows that link to admin queues
- [../api/jobs.md](../api/jobs.md) — schedule payloads behind job runs
