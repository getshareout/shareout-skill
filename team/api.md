# Workspace API Reference

REST endpoints for ShareOut **workspace** capabilities. Load [SKILL.md](SKILL.md) first.
Prefix every path with `$ORIGIN` (see base skill).

There is no checkout and no plan API. Gate on **workspace role**
(`owner` / `admin` / `member`) and `GET $ORIGIN/v1/workspaces/{id}/features`.

## Authentication

All write/admin endpoints require:

```http
Authorization: Bearer {token}
```

Some workspace reads also accept a logged-in browser session.

Use a personal (`so_`) token for the routes on this page. Workspace Agent tokens and
external `sot_` tokens are accepted only by the artifact, publish, data and support
routes (which enforce their workspace boundary and scopes); every other route answers
them `403 INSUFFICIENT_SCOPE`.

## Features

```http
GET $ORIGIN/v1/workspaces/{id}/features
Authorization: Bearer {token}
```

If a needed feature is off, fix instance config or the feature flag — there is no
paid upgrade to sell.

## Members And Roles

Workspace roles:

| Role | Capability |
| --- | --- |
| `owner` | Full workspace control. |
| `admin` | Manage members, policy, subdomain, settings, workspace admin tasks. |
| `member` | Create/edit own artifacts; view workspace-visible artifacts. Create Team Space folders and rename/delete the ones they created, unless an admin turned [`members_can_create_folders`](#workspace-settings) off. |

Endpoints:

| Method | Endpoint | Notes |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/members` | List members. |
| `POST` | `/v1/workspaces/{id}/members` | Add member; policy-gated. Re-posting an existing member also updates their role, but it is an invite (domain check, re-sends the email to people who never signed in) — change roles with `PATCH` below. |
| `PATCH` | `/v1/workspaces/{id}/members/{userId}` | Change a member's role — see [Change a role](#change-a-role). Admin+. |
| `DELETE` | `/v1/workspaces/{id}/members/{userId}` | Remove member. Admin+; never the owner (`400 CANNOT_REMOVE_OWNER`). Also drops their Client (Sharee) links, their grants and their workspace tokens in this workspace — the membership edge alone does not gate grant access. Their pages stay, still theirs. MCP and assistant: `remove_member` (confirms first). Every page they own in the workspace moves to the caller (restricted-folder pages, skills and pages holding a chosen-tables copy go to someone who may take them), and their page shares by email on the workspace's pages are removed. |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/transfer` | Give up to 200 pages to one internal member: `{ artifact_ids, email }`. Admin+. Each page by the single-page rules; returns `{ moved, refused: [{ id, name, code, reason }] }`; `400 NOT_A_MEMBER`. Audited `artifact.transfer_bulk`. |
| `GET` | `/v1/workspaces/{id}/admin/outside-shares?offset=` | Admin+. Pages shared by email with an address outside the join domains (and not a member), from before page shares followed them: `{ shares: [{ artifact_id, artifact_name (null inside a restricted folder you don't own), email, role, shared_by, shared_at, pending }], total, limit: 100, offset }`. Empty when the workspace has no join domains. To keep one, add the address to `allowed_emails` (`PUT /access-policy`). |
| `DELETE` | `/v1/workspaces/{id}/admin/outside-shares` | Admin+. `{ artifact_id, email }`: stop one of those shares (`404 NOT_FOUND` when it isn't one). Audited `artifact.outside_share.remove`. |
| `GET` | `/v1/workspaces/{id}/admin/handover?from={userId}` | Admin+. The pages that moved to the caller when they removed that person and are still theirs, and the members to give them to. |
| `POST` | `/v1/workspaces/{id}/members/invite` | Invite many people at once — see [Invite people](#invite-people). Existing members keep their role. |
| `GET` | `/v1/workspaces/{id}/members/metrics` | Each person's activity, AI use and cost, and last sign-in. Admin+ (a member gets `403 INSUFFICIENT_ROLE`). MCP and assistant: `list_members` with `include_activity`. |
| `GET` | `/v1/workspaces/{id}/people` | Workspace people picker/list. |
| `POST` | `/v1/workspaces/{id}/logo` | Upload workspace logo (image). Admin+. |
| `DELETE` | `/v1/workspaces/{id}/logo` | Remove workspace logo. Admin+. |

### Invite people

In the app: an owner who is alone sees **Invite your team** on Home; otherwise Admin → Members → **Invite people**. Over the API: admin/owner only. Pass the addresses however the user gave them: an array, or **one
string** of pasted text (commas, newlines, `Name <email>`, a spreadsheet column).

```bash
curl -sS -X POST "$ORIGIN/v1/workspaces/$WS/members/invite" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"emails":"Ana <ana@example.com>, luis@example.com\nbad@","role":"member","message":"Te sumo al equipo"}'
```

```json
{
  "results": [
    { "email": "bad@", "code": "invalid_email", "status": "skipped" },
    { "email": "ana@example.com", "code": "invited", "status": "invited", "email_sent": true },
    { "email": "luis@example.com", "code": "already_member", "status": "updated" }
  ],
  "summary": { "invited": 1, "added": 0, "already_member": 1, "invalid_email": 1, "domain_not_allowed": 0 }
}
```

- `code`: `invited` (got a 7-day join link) · `added` (had an account; added + notified) ·
  `already_member` (nothing changed) · `invalid_email` · `domain_not_allowed` (outside the
  [membership policy](#workspace-membership-policy)).
- `invite_url` appears only when the invite email did **not** go out (e.g. no email on the
  instance) — hand that link to the person.
- Max 100 valid addresses per call (`400 TOO_MANY_EMAILS`); split bigger lists.
- To change someone's role use `PATCH /v1/workspaces/{id}/members/{userId}` — see [Change a role](#change-a-role). Re-inviting does not change a role.
- Whole company domain instead of a list: set `allowed_domains` in the
  [membership policy](#workspace-membership-policy) — anyone signing in with that domain
  joins as a member, and `$ORIGIN/auth/login?redirect=/home?workspace={id}` is a link you
  can share with the team.

### Change a role

Admin/owner only. Confirm the person and the new role with the user first.

```http
PATCH /v1/workspaces/{id}/members/{userId}
Content-Type: application/json

{ "role": "admin" }
```

- `role`: `admin` or `member`. `userId` comes from `GET /members` (`user_id`).
- Only the role changes: **no email** is sent, the domain policy is not checked, and it
  works for a pending invitee (they join with the new role).
- `200 { member, changed }` — `member` has the list endpoint's shape; `changed: false`
  when the role was already that.
- Refused: the owner (`400 CANNOT_CHANGE_OWNER` — use `POST /transfer-ownership`), an agent
  (`400 CANNOT_CHANGE_AGENT`), someone not in the workspace (`404 NOT_MEMBER`), a caller who
  is not an admin (`403`).
- Audited as `member.role_change` with `{ from, to }`.
- MCP: `set_member_role` (`email`, `role`). Home assistant: same tool name, asks the user
  to confirm.

### External members

A member type for people who must see only part of the workspace. An External member sees only
their own pages and the ones shared with them (by email, or a folder/page an admin shared with
them as a member), plus what **Admin → Member types** allows. Never an admin. Not a client
(clients use the folder portal).

```http
PATCH /v1/workspaces/{id}/members/{userId}
Content-Type: application/json

{ "access_type": "limited" }
```

- `access_type`: `limited` (External member) or `full` (Member). With `role` in the same call:
  `{ "role": "member", "access_type": "limited" }` demotes and restricts an admin at once;
  `{ "role": "admin" }` on an External member makes them a full admin. `limited` with
  `role: "admin"` → `400 ADMIN_NOT_RESTRICTABLE`; a bad value → `400 INVALID_ACCESS_TYPE`.
- Invite: `POST /members/invite` `{ "emails": [...], "access_type": "limited" }` (role `member`).
  An existing member keeps their type — change it with the `PATCH` above.
- Applies on their next request (their menu changes the next time they open or reload ShareOut).
  Audited as `member.access_type` with `{ from, to }`.
- What they can see: `GET /v1/workspaces/{id}/access-types` → `types[].permissions`
  (`artifacts` `own|all`, `publish`, `folders`, `people`, `knowledge`, `connections`
  `none|selected|all` + `connection_ids`, `add_connections`, `sections` ⊂ `messages|skills|automations|catalog`).
  Change it (owner/admin): `PUT /v1/workspaces/{id}/access-types/limited`
  `{ "permissions": { "people": true } }` (any subset; unknown field → `VALIDATION_ERROR` + `param`).
  Admins also get `options.sections_off`: menu sections turned off in the workspace (e.g.
  `messages` when Messages is off) — don't offer those. `messages` does not need `people`: without it they write only to people who already messaged them or shared a page with them.
- **Extra permissions for one person** (owner/admin): `PATCH /v1/workspaces/{id}/members/{userId}`
  `{ "extra_permissions": { "people": true } }` turns on more for that External member only, on
  top of their type — same fields as `permissions` above; the fields you name change, the rest
  stay; `null` clears them all. They only add: what the type allows can't be taken away here.
  Not an External member → `400 EXTRAS_ONLY_FOR_EXTERNAL`; a bad field → `400
  INVALID_EXTRA_PERMISSIONS` + `param`. Cleared when the person becomes a Member or an admin.
  Applies on their next click; audited as `member.extra_permissions` with `{ from, to }`. The
  member list shows each person's `extra_permissions` (only what is on, or `null`). MCP:
  `set_member_role` with `extra_permissions` (two steps, `confirm_token`); `list_members` and
  `get_member_types` name who has extras. In the app: Admin → Members → "Extra permissions" on
  their row. The Home assistant doesn't set extras yet: send the person there.
- Denials because of their type say `403 LIMITED_ACCESS` with a hint: ask a workspace admin. That
  includes a workspace page their type keeps from them (`GET /v1/artifacts/{id}`), schedules,
  automations and the publish-approvals queue. Someone's private page stays `403 FORBIDDEN`, a
  missing one `404`.
- Their data sources: `GET /v1/workspaces/{id}/connections` and `…/connections/catalog` list only
  the ones their type includes (never a private one).
- MCP: `invite_members` and `set_member_role` take `access_type`; `get_member_types` reads the
  settings and `set_member_types` changes them (plain names, two steps with a `confirm_token`).
  Home assistant: the same tools; every change confirms first. See
  [admin-portal.md → Admin by chat](admin-portal.md#admin-by-chat).

Seat usage: `GET /v1/workspaces/{id}` may include `seats: { used, limit, remaining }`.
On self-host, `limit` is typically unlimited / unset — do not invent seat paywalls.

### Groups

Named sets of members and External members, to share folders, pages and files with a team at
once. Owners and admins run every group; members (External members only with `people`) list every
group's name, make groups and run the ones they made — `403 GROUP_NOT_YOURS` on another's, at most 50
each (`409 GROUP_LIMIT`).

| Method | Endpoint | Notes |
| --- | --- | --- |
| `GET`, `POST` | `/v1/workspaces/{id}/groups` | List (with `member_count`, `created_by`, `can_manage`); create `{ name, description?, user_ids?, emails? }` → `201 { group, added, skipped }`, `409 GROUP_NAME_TAKEN` |
| `GET`, `PATCH`, `DELETE` | `/v1/workspaces/{id}/groups/{groupId}` | Read (people + what it can open), rename, delete (its shares go too) |
| `POST` | `/v1/workspaces/{id}/groups/{groupId}/members` | Add `{ user_ids?, emails? }` (≤ 100) → `{ added, already, skipped }` |
| `DELETE` | `/v1/workspaces/{id}/groups/{groupId}/members/{userId}` | Take one person out |
| `POST` | `/v1/workspaces/{id}/groups/{groupId}/members/remove` | Take several out `{ user_ids?, emails? }` |

Share with a group: `POST /v1/workspaces/{id}/share-person` `{ group_id, resource_type: "folder"|"file"|"artifact", resource_id, capability }` (a page: also its owner and editors who may see the workspace's people).
Full guide: [groups.md](groups.md).

`POST /v1/workspaces` creates a workspace. Each person gets one free one: a second answers
`403 FREE_SPACE_LIMIT` (deleting the first does not free it).

## Workspace Settings

```http
GET   /v1/workspaces/{workspaceId}
PATCH /v1/workspaces/{workspaceId}
Authorization: Bearer {token}
Content-Type: application/json

{ "members_can_create_folders": false }
```

- `PATCH` requires `admin` or `owner` (`403 INSUFFICIENT_ROLE` otherwise); `GET` requires membership.
  It also takes `name`, `description` and `slug`; omit a field to leave it unchanged.
- `members_can_create_folders` (boolean, default `true`): when on, members create
  [Team Space folders](folders.md) and rename/delete the ones they created; folders made
  by someone else stay admin/owner-only. When off, only admins/owners create, rename or
  delete folders and members get `403 ADMIN_REQUIRED`. A non-boolean value is
  `400 VALIDATION_ERROR`. In the app: **Admin → General → Team Space folders**.

## Workspace Membership Policy

This controls who may join a workspace. It is not row-level artifact `access_policy`.

```http
GET /v1/workspaces/{workspaceId}/access-policy
Authorization: Bearer {token}
```

```json
{
  "allowed_domains": ["example.com"],
  "allowed_emails": ["audit@partner.com"]
}
```

Set policy:

```http
PUT /v1/workspaces/{workspaceId}/access-policy
Authorization: Bearer {token}
Content-Type: application/json

{
  "allowed_domains": ["example.com"],
  "allowed_emails": ["audit@partner.com"]
}
```

Rules:

- `GET` requires workspace membership.
- `PUT`/`PATCH` requires `admin` or `owner`.
- Omit a field to leave it unchanged.
- Send `[]` to clear a list.
- Invalid domains return `400 INVALID_DOMAIN`.
- Invalid emails return `400 INVALID_EMAIL`.
- Inviting an email outside policy returns `403 DOMAIN_NOT_ALLOWED` (bulk invite: per-email `code: "domain_not_allowed"`).
- Anyone who signs in with an email in `allowed_domains` auto-joins as `member`, so public
  mail providers (gmail.com, outlook.com, …) are refused with `400 PUBLIC_EMAIL_DOMAIN` —
  put individual addresses in `allowed_emails` instead.
- A newly added domain must be your own email's domain or the workspace owner's; any other
  returns `403 DOMAIN_NOT_VERIFIED`.
- Someone removed from the workspace does not auto-join again; invite them to bring them back.

## Subdomain

```http
GET /v1/workspaces/{workspaceId}/subdomain
POST /v1/workspaces/{workspaceId}/subdomain
DELETE /v1/workspaces/{workspaceId}/subdomain
```

Enable:

```http
POST /v1/workspaces/{workspaceId}/subdomain
Authorization: Bearer {token}
Content-Type: application/json

{ "enabled": true }
```

Requirements:

- Workspace role: `admin` or `owner`.
- Prefer `GET …/subdomain` → `eligible` / `can_manage` before enabling.
- On self-host, if not eligible, fix DNS / `SHAREOUT_BASE_URL` — do **not** offer a paid plan.
- If the API returns `402 TIER_REQUIRED` on self-host, treat as misconfiguration / bug.

## Session Policy

Per-workspace session lifetime.

```http
GET /v1/workspaces/{workspaceId}/session-policy
PUT /v1/workspaces/{workspaceId}/session-policy
```

```http
PUT /v1/workspaces/{workspaceId}/session-policy
Authorization: Bearer {token}
Content-Type: application/json

{ "session_max_days": 7 }
```

- `session_max_days`: integer `1`–`30`, or `null` to inherit the 30-day default.
- `GET` returns `{ session_max_days, platform_default_days: 30, eligible }`; requires membership.
- `PUT` requires `admin`/`owner`. On self-host, ignore plan/tier upgrade URLs if returned.
- A session is per-user and spans every subdomain, so login applies the **strictest** policy across the user's workspaces; you can only tighten below 30 days, never extend.

## Audit Log

Append-only governance trail. Admin/owner read only.

```http
GET /v1/workspaces/{workspaceId}/audit?limit=100&lang=en
Authorization: Bearer {token}
```

```json
{
  "entries": [
    { "ts": "...", "actor_email": "admin@acme.co", "action": "member.remove",
      "target_type": "user", "target_id": "usr_123", "detail": { "removed_role": "member" },
      "actor": "admin@acme.co", "summary": "removed jane@acme.co from the workspace" }
  ]
}
```

`actor` and `summary` are the plain words Admin → Activity log shows and `read_activity_log`
(MCP and assistant) gives; `lang` (`en`/`es`) picks the language, default the caller's.

Records member add/remove, bulk invite, ownership transfer, subdomain enable/disable, membership-policy changes, connection create/delete, session-policy changes, `members_can_create_folders` and language changes, branding (`branding.update`, `branding.logo_upload`, `branding.logo_remove`), the WhatsApp assistant (`whatsapp.enable` / `whatsapp.disable`), the AI budget (`ai_budget.update`), every confirmation step (`confirmation.requested`, `.approved`, `.rejected`, `.executed`, `.failed`, `.cancelled`, `.expired`), autonomy changes (`action_policy.set`) and a page's calls through a secret (`secret.call`). Retained one year.

Every entry also carries `actor_kind` (`user`, `crew`, `process`, `system`, `guest`, `visitor`), `via`
(`app`, `api`, `mcp`, `assistant`, `email_link`, `whatsapp_link`, `telegram`, `slack`, `agent_link`,
`policy`, `proxy`, `system`), `confirmation_id`, and its place in the workspace's hash chain (`prev_hash`,
`hash`: an HMAC with the instance's key). An entry about a page the reader can't open has no
`target_id` and no `detail`.

Filters: `object_type` + `object_id` (an entry's `target_type` / `target_id`: one page, folder or
person), `actor` (user id or email), `confirmation_id`, `action` (exact, or a family ending in `.`),
`since` / `until` (ISO or `YYYY-MM-DD`; until excluded), `limit` 1–500. `secret.call` entries are left
out unless an object or action filter asks for them. `format=csv` returns `text/csv` (header
`time,actor,actor_kind,action,summary,object_type,object_id,via,confirmation_id,hash,prev_hash`, up to
10,000 entries, the same filters, every cell quoted, formula starts neutralized at the start and after a
`;`). `verify=1` adds `chain` (`{ ok, checked, first_seq, last_seq, broken_at, unchained, complete,
next_from_seq, checkpoint, keyed }`), checked from the oldest kept entry, 20,000 per call
(`verify_from=<next_from_seq>` goes on): an entry edited, added or removed afterwards, or the newest cut
off past the checkpoint kept outside the database, is a `broken_at`
`{ seq, id, reason: changed | unlinked | missing | truncated }`. MCP and assistant: `list_audit_events`.

ShareOut's daily cleanup writes one entry per workspace, with no actor (`actor` is "ShareOut"):
`access.grants_swept` (`detail`: `expired`, `orphaned`, `kinds`) — shares past their end date, and
shares on a deleted page, folder, file, data source or table, for a group that's gone or a member who
left, are deleted once a day.

### Workspace health

What is wrong in the workspace, most urgent first, each with why it matters, the fix and where (a path
on this ShareOut). Read only. Owners and admins get the whole workspace (`scope: "workspace"`); any
other internal member their own pages and syncs (`scope: "mine"`, no connector or data-source checks).
Not a member: `403`. `lang` is `en` or `es` (default: the reader's language). MCP and the assistant:
`workspace_health`.

```http
GET /v1/workspaces/{workspaceId}/health?lang=es
```

```json
{
  "workspace_id": "wsp_…", "scope": "workspace", "language": "en",
  "checks": ["automations", "sheet_syncs", "email_syncs", "knowledge_sources", "data_sources", "slow_pages", "unopened_pages"],
  "failed_checks": [],
  "counts": { "urgent": 1, "soon": 1, "fyi": 0 },
  "items": [
    { "kind": "sheet_sync_failed", "severity": "urgent", "title": "“Sales board” could not bring in its spreadsheet",
      "why": "The page still shows the data from the last time it worked, …", "fix": "Open the page and check its spreadsheet sync: …",
      "where": "/a/sales-board/", "subject": { "type": "page", "id": "art_…", "name": "Sales board" } },
    { "kind": "shared_unopened", "severity": "soon", "title": "Nobody has opened “Q3 report”", "why": "…", "fix": "…",
      "where": "/a/q3-report/", "subject": { "type": "page", "id": "art_…", "name": "Q3 report" } }
  ],
  "checked_at": "2026-11-28T14:00:00.000Z"
}
```

`kind`: `automation_failed`, `sheet_sync_failed`, `sheet_sync_late` (next run 3 h past due),
`email_sync_failed`, `email_sync_inbox_off` (the page's address is off: files bounce),
`knowledge_source_failed`, `data_source_errors` (3+ failed reads this week, none good since, and most
reads failed or none worked in the last day),
`slow_page` (75th percentile LCP over 4 s this week, 10+ visits measured), `shared_unopened` (others can
see it and nobody else opened it in the 7+ days since it was last published; skills and library modules
left out). A page the reader can't open (someone's private page, a restricted folder) is never named:
an automation or sync on it has `subject.id` null and a neutral `name`; a slow or unread one is left out. `failed_checks` names any
check that could not run; the rest still answer.

### Data-access log

Who read each data source, from where, and what was refused. Owners and admins only (`403` otherwise).

```http
GET /v1/workspaces/{workspaceId}/data-access-log?connection_id=&user=&surface=&allowed=false&since=2026-11-01&limit=100
GET /v1/workspaces/{workspaceId}/data-access-log?format=csv
```

```json
{
  "entries": [
    { "id": "dal_…", "created_at": "...", "actor_kind": "person", "user_id": "usr_…", "user_email": "mia@acme.co", "user_name": "Mia",
      "ran_as_user_id": null, "ran_as_email": null, "ran_as_name": null,
      "connection_id": "conn_…", "connection_name": "warehouse", "tables": ["public.sales"], "object_ids": ["cob_…"],
      "surface": "page", "artifact_id": "art_…", "artifact_name": "Sales", "rows": 42, "duration_ms": 180,
      "allowed": true, "outcome": "allowed", "refusal_code": null, "tables_unknown": false, "tables_unknown_why": null, "count": 1 }
  ],
  "next": "2026-11-27T10:00:00.000Z|dal_…",
  "retention_days": 90
}
```

`actor_kind`: `person` (who asked; `user_id` null later = an account deleted since), `visitor` (someone
signed out), `system` (ShareOut itself, a Knowledge sync) or `unknown` (ShareOut couldn't look up who
asked); `ran_as_*`: whose access it ran with when
not the person's (a page's declared query runs as whoever saved it). `surface`: `page`, `direct` (a
source's key handed to a page's own code: the hand-out is logged), `assistant`, `mcp`, `automation`,
`knowledge`, `metric`, `api`. A page's call to a remote MCP tool is logged with the tool in `tables`.
`outcome`: `allowed`, `refused`, `rate_limited` (allowed, stopped before it read) or `error` (allowed,
the read failed); `allowed` is the access decision. Every refusal, and every read by someone who isn't
a member (signed out, or an account from outside reading a page), is counted (`count`) per minute — per
person, page, surface and outcome, its `rows` and `duration_ms` the totals of its reads; a member's read
is an entry of its own. `tables` are the tables it
read on a source with chosen tables — owners' and admins' queries included (their text runs unchecked;
the tables are worked out after it runs); a counted entry lists those of every read it counts; at most
200 tables and 200 tools. `tables_unknown: true` when ShareOut can't be sure, with
`tables_unknown_why`: `unreadable` (`tables` are then the listed tables named in the query — a name in a
string counts, so one may never have been read), `runs_sql_text` (it runs SQL written as text, such as
`query_to_xml`, `dblink` or `EXECUTE`: its tables exist only when it runs) or `truncated` (more than 200:
200 of them are listed). `refusal_code`: `TABLE_FORBIDDEN`,
`QUERY_TOO_COMPLEX`, `READ_ONLY_REQUIRED`, `DATA_SOURCE_FORBIDDEN`, `LIMITED_ACCESS`, `FORBIDDEN`,
`NOT_READ_ONLY`. Never the query text or its parameters. `user` takes an id or an email; `until` is excluded; `before`
is the previous page's `next`; `format=csv` downloads up to 10,000 entries with the same filters. A
wrong filter is `400 VALIDATION_ERROR` with `param`. Kept 90 days. MCP/assistant: `data_access_log`.

### Access review

Who has one thing, and why; what one person can use. Read-only.

```http
GET /v1/workspaces/{workspaceId}/access/{kind}/{objectId}/review   # owners/admins, or a member who manages it (404 otherwise)
GET /v1/workspaces/{workspaceId}/access/review?user={id|email}     # owners/admins (403 otherwise)
```

`kind`: `connection`, `connection_object` (a table), `skill`, `page`, `folder`, `file`, `catalog_entry`,
`shared_table`. The object review: `{ review: { resource: { kind, id, name }, general, everyone, groups,
people, outside, managers, notes, truncated? } }` — `people[].sources[].via` is `owner`, `admin`,
`everyone`, `group`, `direct`, `invite`, `folder`, `member_type` or `data_source` (with `id`, `name`,
`group`, `level`, `expires_at`); at most 300 people. The person review: `{ review: { person,
data_sources (with tables), folders, skills, automations, hidden, notes } }`.

Names follow the caller, owners and admins included: what they can't open (someone else's private page
and its automations, a skill not shared with them, a file they can't open) never comes back by name —
`resource.name: null` on a review of one, `hidden: true` (no `id`/`name`) on a folder or data source a
level comes through (`folder_hidden` on groups/outside), and counts in the person review's `hidden`
(`{ data_sources, folders, skills, automations }`, `tables.hidden` per source). MCP/assistant:
`who_has_access` (a name finds only what the caller may review and can open) and `what_can_access`.

## Workspace Context

```http
GET    /v1/workspaces/{workspaceId}/context
PUT    /v1/workspaces/{workspaceId}/context
GET    /v1/workspaces/{workspaceId}/context/{name}
PUT    /v1/workspaces/{workspaceId}/context/{name}
DELETE /v1/workspaces/{workspaceId}/context/{name}
```

See [workspace-context.md](workspace-context.md).

## Workspace Connections

Full guide: [workspace-connections.md](workspace-connections.md) (shared vs **per-user** credentials, GraphQL, agent checklist).

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/connections` | Member+ | List the connectors you may use (a restricted one is not listed to anyone else). Includes `credentialScope`, `hasMyCredentials` (per-user), `access: { general, general_level, my_level }`. No secrets. |
| `POST` | `/v1/workspaces/{id}/connections` | Admin+ | Create connector. `credentialScope`: `shared` (default) or `per_user`. Optional `access: { general: team\|restricted, general_level: use\|edit\|manage }` (default team · use). |
| `GET` | `/v1/workspaces/{id}/connections/{connectionId}/access` | Can use it | Who can use it: `general`, `general_level`, `declared_queries_for_all`, `my_level`, `can_manage`, `can_change_general`; `grants` and `external_members` for managers. 404 for anyone who can't use it. [data-source-access.md](data-source-access.md) |
| `PUT` | `/v1/workspaces/{id}/connections/{connectionId}/access` | Manage / Admin+ | `{ general?, general_level?: use\|edit, declared_queries_for_all?, table_access?: all\|restricted, remove_copies?, copies_token? }` — owners/admins only. `DATA_SOURCE_FORBIDDEN` otherwise; `TABLE_ACCESS_UNSUPPORTED` (not a SQL source); `503 TRY_AGAIN` (nothing changed). Choosing the tables of a source pages copied: `409 COPIES_TO_REMOVE` (`copies` with what goes from each, `copies_token`); resend with `remove_copies: true` and the token to delete exactly those copies ([data-source-access.md](data-source-access.md#copies-of-its-rows)). Audit-logged. |
| `POST` | `/v1/workspaces/{id}/connections/{connectionId}/access/grants` | Manage / Admin+ | `{ email \| user_id \| group_id, level?, expires_at? }` — members, External members (never `manage`), groups. `SELF_SHARE` (also a share that includes the caller, unless admin), `PERSON_NOT_FOUND` (anyone who isn't a member). Sharing again changes the share. |
| `PATCH` | `/v1/workspaces/{id}/connections/{connectionId}/access/grants/{grantId}` | Manage / Admin+ | `{ level?, expires_at? }` (null = no end date). Not a share that includes the caller (unless admin). |
| `DELETE` | `/v1/workspaces/{id}/connections/{connectionId}/access/grants/{grantId}` | Manage / Admin+ | Stop sharing it with that person or group. |
| `GET` | `/v1/workspaces/{id}/connections/{connectionId}/objects` | Can use it | Its tables (`tables`: `id`, `kind`, `name`, `columns?`, `missing?`): the ones you may use; managers get every table and `subjects` (who may use which). [data-source-access.md](data-source-access.md#tables-chosen-per-person) |
| `POST` | `/v1/workspaces/{id}/connections/{connectionId}/objects/refresh` | Manage / Admin+ | List its tables again (`refreshed: { added, missing, total }`); `TABLE_LIST_FAILED` (502) when the source can't be read. |
| `PUT` | `/v1/workspaces/{id}/connections/{connectionId}/objects/grants` | Manage / Admin+ | `{ email \| user_id \| group_id, object_ids }` — exactly the tables that person or group may use (`[]`: none). Audit-logged. |
| `GET` | `/v1/artifacts/{id}/copies` | Page owner / Admin+ | What the page copied from data sources: `copies` (`id`, `source`, `target`, `path`, `holds`, `writing`, `stale`). 404 for anyone else. |
| `DELETE` | `/v1/artifacts/{id}/copies/{copyId}` | Page owner / Admin+ | Release a copy whose data is gone from the page (audit `connection.copy.release`); `409 COPY_DATA_PRESENT` while its data is there, `409 COPY_WRITING` while it is being written. |
| `POST` | `/v1/workspaces/{id}/connections/{connectionId}/access/requests` | Member+ (External members too) | Ask for it, or some of its tables: `{ tables?: ["schema.table" \| id], level?: use\|edit, note? }` (`connectionId` = id or name). `202 { requested: true }` whether or not the source — or a table named — exists or is hidden; `200 { requested: false }` only when they already use it and every table named. Owners, admins and its managers decide: `GET /v1/access-requests/incoming` (`kind: "data_source"`), `POST /v1/access-requests/{id}` `{ action }`. After a denial the same person can't ask for it again for 7 days. Audit: `connection.access.request`, `.request_approve`, `.request_deny`. [data-source-access.md](data-source-access.md#ask-for-access) |
| `GET` | `/v1/workspaces/{id}/connections/{connectionId}` | Admin+ | Detail + non-secret credential summary. |
| `DELETE` | `/v1/workspaces/{id}/connections/{connectionId}` | Admin+ | Delete connector (cascades member credentials). |
| `GET` | `/v1/workspaces/{id}/connections/{connectionId}/artifacts` | Member+ | Artifacts that have queried this connector. |
| `GET` | `/v1/workspaces/{id}/connections/{connectionId}/my-credentials` | Member+ | Per-user only: `{ configured, authType, updatedAt }`. |
| `PUT` | `/v1/workspaces/{id}/connections/{connectionId}/my-credentials` | Member+ | Save/update **your** token for a `per_user` connector. |
| `DELETE` | `/v1/workspaces/{id}/connections/{connectionId}/my-credentials` | Member+ | Remove **your** saved token. |
| `POST` | `/v1/workspaces/{id}/connections/test` | Admin+ | Verify pasted credentials before saving. |
| `PATCH` | `/v1/workspaces/{id}/connections/{connectionId}` | Admin+ | Toggle `agent_query_enabled` for workspace assistant; set `freshness` (`live`/`5m`/`1h`/`1d`, or `cacheTtl` 0..86400) on generic sources. |
| `POST` | `/v1/home/agent/chat` | Member+ | Home agent chat (SSE). Body `{ text, threadId?, context? }`. Requires `ai.web_agent`. `context` (from an editor: `artifactId`, `surface` `edit`\|`editor`, `path?`, `selection? { selector \| editorId, tagName, textPreview }`, `html`, `htmlMode?`) needs edit rights on the page and internal membership of its workspace (the chat runs in that workspace); the assistant then proposes page changes on the draft as SSE `page_patch { artifactId, changeId, response }` and never publishes them. |
| `POST` | `/v1/home/agent/transcribe?seconds=` | Member+ | Transcribe mic audio (raw body). Returns `{ text }`. Requires `ai.web_agent`. |
| `POST` | `/v1/home/agent/confirm` | Member+ | Confirm a pending Home agent action (JSON or SSE for builds). |
| `GET` | `/v1/home/agent/threads` | Member+ | List named chat threads. |
| `GET` | `/v1/home/agent/threads/{id}` | Member+ | Thread messages (`?before=` for pagination). |
| `POST` | `/v1/home/agent/threads/{id}/rename` | Member+ | `{ "title": "…" }`. |
| `DELETE` | `/v1/home/agent/threads/{id}` | Member+ | Delete a thread. |
| `GET` | `/v1/home/agent/media/{token}` | Member+ | Fetch assistant-attached media. |
| `POST` | `/v1/workspace/{id}/agent/chat` | Member+ | Workspace-scoped assistant chat (SSE, same as Home without canvas tools). |
| `POST` | `/v1/workspace/{id}/agent/confirm` | Member+ | Confirm a pending assistant action. |
| `GET` | `/v1/workspace/{id}/agent/threads` | Member+ | List threads (workspace scope). |
| `GET` | `/v1/workspace/{id}/agent/threads/{id}` | Member+ | Thread messages. |
| `POST` | `/v1/workspace/{id}/agent/threads/{id}/rename` | Member+ | Rename thread. |
| `DELETE` | `/v1/workspace/{id}/agent/threads/{id}` | Member+ | Delete thread. |
| `GET` | `/v1/workspace/{id}/agent/media/{token}` | Member+ | Fetch assistant-attached media. |
| `GET` | `/v1/workspaces/{id}/connections/{provider}/auth-url` | Admin+ | OAuth start URL. `?access=team\|restricted&access_level=use\|edit\|manage` picks who can use the new source. |
| `GET` | `/v1/oauth/{provider}/callback` | — | OAuth callback (one address for every workspace; the workspace travels in the signed state). |
| `GET` | `/v1/workspaces/{id}/connections/{connection}/slack/channels` | Member+ | Slack channel list. |
| `GET` | `/v1/oauth/slack/callback` | — | Slack OAuth callback. |

### Create shared generic connector

```json
POST /v1/workspaces/{id}/connections
{
  "name": "team_api",
  "type": "rest_api",
  "credentialScope": "shared",
  "config": { "baseUrl": "https://api.example.com" },
  "credentials": { "type": "api_key", "data": { "apiKey": "…" } }
}
```

### Create per-user connector (GraphQL, personal API keys)

Admin defines endpoint; **do not** send `credentials.data`:

```json
POST /v1/workspaces/{id}/connections
{
  "name": "acme_graphql",
  "type": "rest_api",
  "credentialScope": "per_user",
  "authType": "api_key",
  "config": {
    "baseUrl": "https://api.example.com/graphql",
    "apiKeyHeader": "Authorization",
    "apiKeyPrefix": "Bearer "
  }
}
```

Each member saves their token:

```json
PUT /v1/workspaces/{id}/connections/{connectionId}/my-credentials
{
  "credentials": { "type": "api_key", "data": { "apiKey": "member-token" } }
}
```

Artifacts query with `sdk.connection('acme_graphql')` — see [../sdk/live-data.md](../sdk/live-data.md).

**Errors:** `403 CREDENTIALS_REQUIRED` when a member queries before saving `my-credentials`. `400 NOT_PER_USER` when calling `my-credentials` on a shared connector.

## Workspace Schedules And Automations

Workspace admins can manage jobs/crew triggers across artifacts:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/schedules` | List all workspace schedules. |
| `GET` | `/v1/workspaces/{id}/schedules/{jobId}/logs` | Recent schedule logs. |
| `POST` | `/v1/workspaces/{id}/schedules/{jobId}/run` | Run now. |
| `PATCH` | `/v1/workspaces/{id}/schedules/{jobId}` | Enable/disable. |
| `DELETE` | `/v1/workspaces/{id}/schedules/{jobId}` | Delete schedule. |
| `GET` | `/v1/workspaces/{id}/automations` | List crew triggers. Each row has `last_run_status` (its latest finished run on the page) and `failing` (on, crew active, that run not `done`), the rule behind the Automations badge. |
| `GET` | `/v1/workspaces/{id}/automations/{triggerId}/runs` | Run history. |
| `POST` | `/v1/workspaces/{id}/automations/{triggerId}/run` | Dispatch now. |
| `PATCH` | `/v1/workspaces/{id}/automations/{triggerId}` | Any of `enabled`, `cron` (the trigger) and `name` (1–120 chars), `instructions` (1–20000), `model` (a crew model id), `maxIterations`, `runBudgetMicroUsd` (the task; caps bounded as on `PATCH /crew`) and `flow` (what it reads, does and delivers — [below](#an-agents-flow); `null` = ShareOut writes it again). Only sent fields change; a bad `cron` saves nothing. `400 INVALID_REQUEST` on a bad field (`param` names it, e.g. `flow.steps[0].verb`). Admin+. Changed instructions: send their new `flow` too. |
| `DELETE` | `/v1/workspaces/{id}/automations/{triggerId}` | Delete trigger. |

Job payloads are documented in [../api/jobs.md](../api/jobs.md).

## Run Inspector

Unified run detail across crew, scheduled job, and metric-alert surfaces. Admin+ only. Full guide: [admin-portal.md](admin-portal.md#run-inspector).

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/runs?surface=&status=&limit=` | List recent runs (`surface`: `crew` \| `job` \| `alert`; `status`: `success` \| `failed` \| `running` — open now, each with its `agentId`); each run's `note` says how it ended (a crew's summary or stop reason, a job's or an alert's error). |
| `GET` | `/v1/workspaces/{id}/runs/{surface}/{runId}?since=<seq>` | Run detail — steps, tokens, cost, delivery, `rerunPath` when re-runnable. With the agents preview also `words`, `lastSeq`, `agentId`, `page` (below). |

## Agents (preview)

Only in a workspace with the agents preview (feature `agents.v1`: new workspaces start with it on;
for an existing one the instance operator turns it on; otherwise `403 FEATURE_DISABLED`). One list over AI tasks (`crew:{triggerId}`),
scheduled sends (`job:{jobId}`) and metric alerts (`alert:{ruleId}`) — read only; change an agent
through the routes of its kind (schedules, automations, metric alerts above). Any member reads it:
owners and admins get the full agent, everyone else a trimmed one (no `owner`, `instructions`,
`model`, `last_cost_micro_usd`, `error` or `page_name`; a page only when they can open it). An
External member needs the Automations section (`403 LIMITED_ACCESS`) and sees only the agents of
pages they can see. Tell the person what an agent does and its state in plain words — never the id.

**A run in words.** With the preview on, a run's detail (`GET …/runs/{surface}/{runId}`) has `words`:
each step as `{ seq, key, object?, count?, state }` — `key` a tool (`file_read`, `email_send`, …),
`start`, `finish…`, `job.…` or `alert.…`; `object` a name the reader can open (else none); `count`
how many people or rows; `state` `now`, `done`, `waiting` (for an OK) or `failed`. Never a tool's
input or output. Follow an open run with `?since=<lastSeq>`. Any member reads runs of agents they can
see (trimmed: no steps, model, tokens, cost or summary) and `GET …/runs?status=running`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/agents?tz=` | → `{ agents, can_edit, truncated }`, needs-you first. Each: `name`, `does`, `when` (`type` `cron`/`event`/`condition`, `cron`, `event`, `next_at` — the scheduler runs on the hour), `paused`, `state` (`needs-you`, `working`, `failed`, `done` — ended well today in `tz`, an IANA zone, default UTC — or `sleeping`), `waiting`, `started_at`, `last` (`at`, `ok`), `delivers` (`via`, `page`, `page_hidden`), `mine`, `by`, `favorite` (your own star). `?page={ids}` (or `unused`): only the agents on live pages you can delete, for a delete warning; those you can't see are `{ name: null }`. A deleted page: `delivers.page_deleted` (with `page_gone`, `can_restore`), runs `page_deleted`, no cost. |
| `GET` | `/v1/workspaces/{id}/agents/{kind:id}?tz=` | One agent and its last 10 runs (`status` `working`/`done`/`failed`; alerts' `outcome` `checked`/`told`; owners/admins also `note`, `cost_micro_usd`) → `{ agent, runs, can_edit, works_with, usage? }`. `works_with` says what the agent works with, from what ShareOut already knows (the Agents page uses it until an AI task has its own outline, and lays `touched` over that outline): `tools` (an AI task's enabled tool names, e.g. `table_query`, `email_send`; `[]` for sends and alerts), `touched` (what its last 10 runs used: `{ kind: page|table|connection|file, name }`, at most 12, named only when the caller may see that name — the same rule as a run's steps) and `touched_more` (how many more it used, unnamed), and `access` — who opens the page it delivers: `{ visibility: private|workspace|public }`, plus `people`, `groups`, `guests` counts for owners and admins; `null` when the caller can't open that page. Owners and admins, for an AI task only: each run has `usage` `{ input_tokens, output_tokens, cost_usd, byo? }` (summed from that run's own model calls; absent when it made none) and `usage` carries the totals `{ all, month, month_start }` (month = UTC). `cost_usd` is what the workspace pays (cost × its AI markup); calls on the workspace's own key count in tokens, not money (`cost_usd: null`, `byo: true`). Members, sends and alerts get no usage. An AI task also has `flow` ([below](#an-agents-flow)), `null` until one exists. |
| `PUT` · `DELETE` | `/v1/workspaces/{id}/agents/{kind:id}/favorite` | Star or unstar an agent for yourself (the Agents page's Favorites chip; private, safe to repeat) → `{ favorite }`. `PUT`: any member who can see the agent (`404` otherwise); `DELETE`: any member. Not for agent tokens. |
| `GET` | `/v1/workspaces/{id}/agents?tz=&today=1` | Home's "Your team today": adds `today.approvals` — what waits for an OK (`id`, `agent_id`, `agent`, `action` one of `email`/`notify`/`table`/`comment`/`task`/`send`/`refresh`/`other`, `at`, `can_decide`, `waiting_on`: the owner's name for someone who can't decide and may see people) — and `today.delivered` (pages a run finished today that the caller can open: `page`, `agent_id`, `agent`, `at`). Never what the action was given. |
| `GET` | `/v1/workspaces/{id}/agents/new` | What **New agent** offers: `{ people, groups, slack, timezone: "UTC", blocked, blocked_reason? }` — this workspace's members (`id`, `name`, `email`), groups (`id`, `name`, `members`) and Slack connection; `blocked` `off` (AI tasks turned off) or `plan` (the plan has no agents). Owners/admins (`403` members, `404` outside). |
| `POST` | `/v1/workspaces/{id}/agents` | **New agent**: `{ name (≤60), task (≤2000, the person's words), lang? "en"\|"es", schedule: { hour 0–23 UTC, days? [0–6] }, recipients: { people?: [member id], groups?: [group id], channel?: { connection, id, name } }, flow? }` — at least one recipient, all of this workspace. Makes the private page it delivers to (its recipients can open it), the AI task and its on-the-hour schedule at once (all or nothing) → `201 { agent: { id: "crew:…", name }, page, schedule: { cron, timezone, next_run_at } }`; open it at `/home#l/agents/{agent.id}`. Send `flow` ([below](#an-agents-flow)); without it ShareOut writes one. `400 VALIDATION_ERROR` + `param`; `403 FEATURE_DISABLED` / `PLAN_LIMIT`; rate-limited like publishing. Owners/admins. |
| `POST` | `/v1/workspaces/{id}/agents/approvals/{approvalId}/approve` · `…/reject` | Decide an ask. The agent's owner or any workspace owner/admin (`403` otherwise; `404` outside this workspace; `409` already decided). Approving runs the action as the agent's owner → `{ status }`; the decision and the Activity log record who decided. With an API token, approving answers `409 NEEDS_TAP` with the person's one-tap link in `redirect_url` (they tap it, signed in); rejecting works. Ask the person first. |
| `GET` | `/v1/workspaces/{id}/agent-ideas` | The Agents page's "Ideas for your team": up to five ideas for new agents, best first → `{ ideas, blocked }`. Each: `id`, `rank`, `title`, `why`, `trigger` (`kind` `cron`, `words`, `value`), `delivers`, `draft` (the body of `POST …/agents` without `recipients`; `schedule.hour` is on the team's clock — convert to UTC), `status`, `week_key`. Made every Monday from the last 7 days, and once on a workspace's first visit; the AI budget applies. Owners/admins only (`403` members, `404` outside). |
| `POST` | `/v1/workspaces/{id}/agent-ideas/{ideaId}/dismiss` · `…/created` | Answer an idea: `dismiss` (never proposed again) or `created` with `{ "agent_id": "crew:…" }` after creating it — an agent of this workspace. → `{ status }`; `404` not this workspace's, `409` already answered. Owners/admins; not for agent tokens. |

### An agent's flow

What an AI task reads, does and delivers, drawn on its page in Agents so people understand it at a
glance. **Always send it** when you create an agent or change its instructions (`POST …/agents`,
`PATCH …/automations/{triggerId}`, `POST|PATCH /v1/data/{id}/crew/define`), naming the real pages,
tables, data sources, teams and channels:

```json
{ "sources": [{ "kind": "table", "label": "Open orders", "ref": "orders" }],
  "steps":   [{ "verb": "read" }, { "verb": "verify", "label": "Orders late by more than two days" }],
  "outputs": [{ "kind": "email", "label": "Logistics" }, { "kind": "page_update", "label": "Late orders" }] }
```

- `sources[].kind`: `page`, `table`, `file`, `folder`, `connection`, `knowledge`, `web`, `email_in`, `people`.
- `steps[].verb`: `investigate`, `search`, `read`, `analyze`, `compare`, `verify`, `summarize`, `write`, `decide`, `notify` (in order).
- `outputs[].kind`: `page_update`, `rows`, `file`, `email`, `slack`, `message`, `task`, `comment`, `alert`.
- At most 8 items a list; `steps` and `outputs` need one each. Labels 1–80 characters, plain words, no email
  addresses (sources and outputs need one; a step's is optional). `ref` (optional): an id or name it points at,
  no spaces. Anything else is `400` with `param` naming the field.

A flow you send is kept as yours (`by: "author"`) until you send another. Without one — or after
`flow: null` — ShareOut writes it with a small model from the instructions, the tools and the page name
(`by: "ai"`), after the answer (the first read may say `flow: null`) and again when the instructions
change; it counts toward the workspace's AI budget (`agent_flow` in the AI report). Owners and admins
read the labels; other members only the kinds and verbs.

## Admin Artifact Governance

| Method | Endpoint | Who | Description |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/admin/artifacts` | Admin+ | Governance table (owner, visibility, views, size, perf, paused). |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/{artifactId}/pause` | Admin+ | `{ "paused": true \| false }`. |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/{artifactId}/visibility` | Admin+ | `{ "visibility": "…" }`. |
| `POST` | `/v1/workspaces/{id}/admin/artifacts/{artifactId}/transfer` | Admin+ | `{ "email": "…" }` — reassign owner (must be workspace member). |

## Pending Invites

| Method | Endpoint | Who | Description |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/invites` | Admin+ | List unclaimed invites. |
| `DELETE` | `/v1/workspaces/{id}/invites/{inviteId}` | Admin+ | Revoke pending invite and the pending membership. `409 ALREADY_JOINED` when the person already joined (signed in since they were added — remove them instead); `400 CANNOT_REVOKE_OWNER` for the owner. |
| `POST` | `/v1/workspaces/{id}/invites/{inviteId}/resend` | Admin+ | New join link → `{ ok, inviteUrl }`. Default emails it and expires older links; `{ "notify": false }` only returns the link (copy/paste, older links stay valid). |

## Workspace Shared Tables

Share one artifact's table with the workspace so other artifacts read/write it. Full guide: [workspace-tables.md](workspace-tables.md).

| Method | Endpoint | Who | Description |
| --- | --- | --- | --- |
| `POST` | `/v1/data/{artifactId}/workspace/_share` | Artifact owner | Share `{ table, as?, access: read\|readwrite }`. |
| `DELETE` | `/v1/data/{artifactId}/workspace/_share/{sharedName}` | Artifact owner or editor, or workspace owner/admin | Stop sharing (through the owning artifact). |
| `GET` | `/v1/data/{artifactId}/workspace/_shares` | Any member artifact | Shares visible in the workspace. |
| `GET\|POST\|PATCH\|DELETE` | `/v1/data/{artifactId}/workspace/tables/{sharedName}/…` | Member artifact | Read (always) / write (only if `readwrite`) a shared table. |
| `GET` | `/v1/workspaces/{id}/shared-tables` | Any member | Workspace-wide shared-table catalog (Datasets tab). |
| `DELETE` | `/v1/workspaces/{id}/shared-tables/{tableIdOrName}` | Owner/admin | Removes a table left of a page deleted for good; its rows go within the hour and can't be brought back. `409 PAGE_EXISTS` while the page exists. |

## Workspace Publish Governance

Gate when **members** take workspace artifacts to public visibility. Full guide: [publish-governance.md](publish-governance.md).

| Method | Endpoint | Who | Description |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/publish-policy` | Any member | Current `policy` + `approvalsRequired`. |
| `PATCH` | `/v1/workspaces/{id}/publish-policy` | `admin`/`owner` | Set `allow`, `prohibit`, or `require_approval` (+ `approvals_required`, 1–10; omitted = 1). Audit-logged (`publish_policy.update`). By chat: `set_publishing_policy`. |
| `GET` | `/v1/workspaces/{id}/publish-approvals` | Any member | List approval requests (`?status=pending`); rows include `approvals_required`, `approved_count`, `artifact_slug`, `viewer_can_decide`. |
| `POST` | `/v1/artifacts/{id}/publish-approval` | Member requester | Nominate approvers; `visibility` + `approver_ids`. |
| `POST` | `/v1/artifacts/{id}/publish-approval/{requestId}/decision` | Nominated approver | `{ "decision": "approve" \| "reject" }`. By chat: `decide_publish_approval` (owners/admins who are approvers). |

Publish/PATCH responses may include `notice` and `approval_required: { required, artifact_id, visibility?, workspace_id? }` when the gate holds visibility at `workspace`. `PATCH /v1/artifacts/{id}` with open visibility returns **202** with the same `approval_required` shape.

## Skill Marketplace

Per-workspace catalog of `artifact_type: "skill"` markdown playbooks. Full guide: [skill-marketplace.md](skill-marketplace.md). On self-host, available when the instance exposes the marketplace (no paid plan required).

| Method | Endpoint | Who | Description |
| --- | --- | --- | --- |
| `GET` | `/v1/skills/recommended` | Signed-in user | Official **Recommended by ShareOut** strip (workspace-agnostic). |
| `GET` | `/v1/workspaces/{id}/skills` | Member | Browse/rank (`?sort=top\|trending\|new`, `category`, `q`). Each card has `source` (`mine` / `team`) and `author` (the maker's name, or null for your own and when your member type may not see people). |
| `GET` | `/v1/workspaces/{id}/skills/categories` | Member | Category list. |
| `GET` | `/v1/workspaces/{id}/skills/installed` | Member | Saved "My Skills" list. |
| `POST` | `/v1/artifacts/{skillId}/skill/vote` | Member | Upvote (idempotent). |
| `DELETE` | `/v1/artifacts/{skillId}/skill/vote` | Member | Remove vote. |
| `POST` | `/v1/artifacts/{skillId}/skill/install` | Member | Save to My Skills. |
| `DELETE` | `/v1/artifacts/{skillId}/skill/install` | Member | Unsave. |
| `GET` | `/v1/artifacts/{artifactId}/skills` | `editor`+ | List attached skills. |
| `POST` | `/v1/artifacts/{artifactId}/skills` | `editor`+ | Attach `{ skill_artifact_id, position }` (max 5). |
| `POST` | `/v1/artifacts/{artifactId}/skills/{skillId}` | `editor`+ | Bump attachment to latest skill version. |
| `DELETE` | `/v1/artifacts/{artifactId}/skills/{skillId}` | `editor`+ | Detach. |
| `PATCH` | `/v1/artifacts/{skillId}/skill/admin` | `admin`/`owner` | `{ featured }` or `{ blocked }`. |
| `GET` | `/v1/skills/{skillId}/markdown` | Signed-in | Raw `SKILL.md` for in-Studio viewer (official or visible skill). |
| `GET` | `/v1/workspaces/{scope}/agent-skills` | Member | Skills attached to caller's assistant (`scope` = workspace id or `__personal`). |
| `POST` | `/v1/workspaces/{scope}/agent-skills` | Member | Attach skill to caller's agent (max 8): ShareOut's Assistant loads it from the next message; MCP clients read it with `get_my_skills`. |
| `DELETE` | `/v1/workspaces/{scope}/agent-skills/{skillId}` | Member | Detach from caller's assistant. |
| `GET` | `/v1/workspaces/{ws}/ai-limits` | Member | Today's in-artifact agent usage: yours, the workspace automation total and daily cap, and (owner/admin) every member. Also the monthly AI budget: `month_spend_usd`, `budget_usd`, `pct`, `budget_state` (`none`/`ok`/`near`/`reached`), `budget_resets_at`, and (owner/admin) `spend_by_kind`, plus `budget_cap_usd` when the workspace's budget is capped. Money is at the workspace's price (cost × its AI markup); platform admins also get `operator: { cost_usd, margin_usd, markup }`. |
| `PUT` | `/v1/workspaces/{ws}/llm/budget` | Owner/admin | Set the monthly AI budget `{"monthlyBudgetUsd": 100}` (above 0, up to 100000) or `null` to remove it. A space someone created themselves is capped (US$5 by default): more than the cap, or `null`, is `403 BUDGET_CAPPED`; only the platform admin can lift it. It caps every metered AI call of the workspace (chat, automations, Knowledge, summaries); once reached, new calls are refused with code `workspace_budget` until `budget_resets_at` (first of next month, UTC). Embeddings, search, transcription and publish checks are never blocked. Measured at the workspace's price (cost × AI markup). |
| `GET` | `/v1/workspaces/{ws}/invoices` | Owner/admin | Invoices the instance operator issued to this workspace (drafts only for platform admins), with `can_manage`. Each has `number`, `status` (`draft`/`open`/`paid`/`void`), `total_cents`, `currency`, `lines` (a usage line carries its `usage` breakdown by kind, model and member at `price_micro_usd`; platform admins also get `cost_micro_usd` and `markup_bps`, plus `markup` on the list), `notes` (how to pay), `due_at`, `receipt` (the invoice document), `proof`, `paid_source` (`operator`/`proof`/`email`), `emailed_at`, `emailed_to`, `po_number`, `po_requested_at`, `po_received_at`, `documents` (`[{ id, name, type, size_bytes, created_at }]`, extra documents such as a signed delivery note). Platform admins also get `delivery` — `{ to, cc, source: "ap_email"\|"billing_email"\|"admins", suppressed, email_enabled }`: exactly who issuing emails. |
| `POST` | `/v1/workspaces/{ws}/invoices` | Platform admin | `{ "lines": [{"description","unit_cents","quantity"?}], "usage_month"?: "YYYY-MM", "status"?: "draft"\|"open", "currency"?, "due_at"?: "YYYY-MM-DD", "notes"?, "number"? }`. `usage_month` must be a closed month and adds its metered AI usage (USD) as a line, at cost × the workspace's AI markup; 409 if that month is already on a non-void invoice. Number defaults to `INV-YYYY-NNNN`, or takes the one your tax system printed (letters, digits, spaces, `. _ / - #`). `"po_number"?` sets the customer's purchase order. With `"status": "open"` it is emailed unless `"send_email": false`; the response then has `email` `{ sent, to, cc?, suppressed, code?, error? }`. `409 PO_REQUIRED` when the billing profile has `requires_po` and there is no `po_number`, unless `"allow_without_po": true`. |
| `POST` | `/v1/workspaces/{ws}/invoices/from-document?number=…&total_cents=…&description=…` | Platform admin | One step from the invoice you issued in your own tax system: raw PDF/PNG/JPG/WEBP body (≤10 MB, bytes checked) becomes the `receipt`. Query: `number` (as printed), `total_cents` and `description` (the one line) required; `currency`, `period_month`, `due_at`, `notes`, `status`, `send_email`, `name`, `po_number`, `allow_without_po` optional. 409 when the number is taken; `409 PO_REQUIRED` as on create. |
| `GET` | `/v1/workspaces/{ws}/invoices/usage?month=YYYY-MM` | Platform admin | Preview a closed month's AI usage line and breakdown before billing it. |
| `PATCH` | `/v1/workspaces/{ws}/invoices/{id}` | Platform admin | `{ "status": "open"\|"paid"\|"void", "payment_reference"?, "paid_at"?: "YYYY-MM-DD", "notes"?, "due_at"?, "po_number"?: string\|null, "allow_without_po"? }`. draft→open issues it and emails it unless `"send_email": false` (`409 PO_REQUIRED` as on create); open→paid (`paid_source: "operator"`); paid→open undoes; draft/open→void. `po_number` sets (and stamps `po_received_at`) or clears the PO. `DELETE` removes a draft. |
| `POST` | `/v1/workspaces/{ws}/invoices/{id}/send` | Platform admin | Email an unpaid invoice again (body `{ "allow_without_po"? }`). 409 when nobody can receive it (no billing email or owner/admin, or all suppressed) or `PO_REQUIRED`, 503 without an `EMAIL` binding. |
| `POST` | `/v1/workspaces/{ws}/invoices/{id}/documents?name=…` | Platform admin | An extra document (signed delivery note, conformity): raw PDF/PNG/JPG/WEBP body (≤10 MB, bytes checked), up to 10 per invoice (`409 TOO_MANY_DOCUMENTS`). The PO request and the invoice email attach every one. `GET …/documents/{docId}` downloads (owner/admin once issued), `DELETE` removes (platform admin). |
| `POST` | `/v1/workspaces/{ws}/invoices/{id}/request-po` | Platform admin | `{ "cc"?: ["a@x.example"], "message"? }`. Emails the billing profile's `procurement_email` (`409 NO_PROCUREMENT_EMAIL` when unset) in the workspace's language: who asks, amount, period, lines, the extra documents attached, "reply with the PO number". Reply-To is the invoice's `invoice+<token>@` address. Draft or open invoices without a PO (`409 PO_ALREADY_SET`); records `po_requested_at`; response `{ invoice, email }`. |
| `PUT` | `/v1/workspaces/{ws}/invoices/{id}/receipt` · `/proof` | Platform admin · owner/admin | Raw PDF/PNG/JPG/WEBP body (≤10 MB, bytes checked), `?name=` for the file name. Proof only while the invoice is `open`; a proof from an owner/admin marks it paid (`paid_source: "proof"`) and emails the platform admins with it. `GET` the same path downloads it. |
| `GET` · `PUT` | `/v1/workspaces/{ws}/ai-markup` | Platform admin | The workspace's AI resale markup: `{ markup, workspace_markup, instance_default }`. PUT `{ "markup": 1.5 }` (1–10) or `{ "markup": null }` for the instance default (`PUT /v1/admin/ai-settings {"defaultMarkup": 1.5}`). Every AI amount the workspace sees — budget, Usage, invoices, crew and Knowledge costs — is cost × this; it never sees cost or the markup. |
| `GET` | `/v1/workspaces/{ws}/spend?month=YYYY-MM[&format=csv]` | Owner/admin | Admin → Billing spend: per day and per metric (storage, serving, automations, AI, email, browser), month-end pace and last month's total; `format=csv` downloads it. AI metrics at the workspace's price, live from the AI meter; infra metrics from the nightly ledger. `400 INVALID_MONTH`. |
| `GET` | `/v1/workspaces/{ws}/ai-report?month=YYYY-MM[&format=csv]` | Owner/admin | Admin → Billing → AI report: one month of AI at the workspace's price, by category, kind, model (input/output tokens), automation, page, person and day. Same total as the budget and the invoice. `400 INVALID_MONTH`. Agent tokens refused. |
| `GET` | `/v1/workspaces/{ws}/summary?month=YYYY-MM` | Owner, listed admins | Admin → Summary: one month's usage (visits, pages, knowledge, AI, per member, readers outside the team) plus `can_manage`. Default: this month. `400 INVALID_MONTH`; `403` for admins the owner did not list. Agent tokens refused. |
| `GET` | `/v1/workspaces/{ws}/summary/access` | Member | `{ can_view, can_manage }` — drives whether the Summary entry shows. |
| `GET` · `PUT` | `/v1/workspaces/{ws}/summary/viewers` | Owner | GET: owner + admins, each with `can_view`, and `max` (50). PUT `{ "user_ids": ["usr_…"] }` replaces who besides the owner may view; only admins of the workspace; written to the audit log (`summary.viewers_update`). |
| `GET` · `PUT` | `/v1/workspaces/{ws}/billing-profile` | Owner/admin | Who invoices are made out to: `{ profile \| null, can_edit, tax_conditions }`. PUT the whole profile — `country`, `legal_name`, `tax_id` (CUIT checked for `AR`), `tax_condition` (`responsable_inscripto`/`monotributo`/`exento`/`consumidor_final`), `address`, `city`, `province`, `postal_code`, `phone`, `billing_email`, `ap_email` (accounts payable: issued invoices go here, `billing_email` in Cc), `procurement_email` (purchasing: where PO requests go), `requires_po` (boolean: issuing without a PO is refused); `400 VALIDATION_ERROR` with `fields` per refused field. Audited (`billing_profile.update`). Agent tokens refused. |
| `GET` | `/v1/workspaces/{ws}/default-skills` | Member | Skills attached to every member's assistant in this workspace. |
| `POST` | `/v1/workspaces/{ws}/default-skills` | Admin | `{ "skill_artifact_id" }`: attach a workspace-visible Library skill to every member's assistant (max 5; injected only for turns scoped to this workspace; re-POST re-pins to the latest version). |
| `DELETE` | `/v1/workspaces/{ws}/default-skills/{skillId}` | Admin | Remove it. |

Publish a skill via `POST /v1/publish` with `artifact_type: "skill"` and `workspace_id`. Attach at publish with `attached_skill_ids` on non-skill artifacts.

**Invoice email.** Issuing sends the invoice to the billing profile's `billing_email`, else to the workspace's internal owners and admins — never to a suppressed address — with the document attached, its total, due date and how to pay, and a link to Admin → Billing. It replies to `invoice+<token>@<inbox domain>`: a reply that passes DMARC, comes from the billing email or an owner/admin and carries a PDF/PNG/JPG/WEBP (≤10 MB) becomes the proof and marks the invoice paid (`paid_source: "email"`). Anything else changes nothing and the platform admins get a note to review it. Agent tokens can never issue, send or mark an invoice paid.

**Purchase orders.** With `ap_email` on the billing profile, the invoice goes there with `billing_email` in Cc (a suppressed AP address falls back to the billing email), the subject carries `PO No. <po_number>` / `OC N° <po_number>` when set, and the invoice document plus every extra document are attached. A reply to the invoice address while a PO was requested and none is set yet is read for the PO instead of a transfer proof: from a sender that passes DMARC, exactly one number after `OC`, `OC N°`, `Orden de compra`, `PO #` or `purchase order` (3–12 digits, quoted history ignored) sets `po_number` and `po_received_at`, emails the platform admins and emits the workspace event `invoice.po_received` (`{ invoice_id, number, po_number, from }`); none or several go to the platform admins to review. The billing email's and `ap_email`'s replies can carry the transfer proof.

## External Sharing

Share folders and artifacts **outside** the workspace with typed Client orgs (clients, suppliers, partners, investors). External members are free. Full guide: [external-sharing.md](external-sharing.md). On self-host, available when the instance enables external sharing — do not treat as a paid upsell.

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/sharees` | Admin+ | List Clients. |
| `POST` | `/v1/workspaces/{id}/sharees` | Admin+ | Create Client `{ name, type }`. |
| `GET/PATCH/DELETE` | `/v1/workspaces/{id}/sharees/{sid}` | Admin+ | Read/update/delete Client (branding, properties). |
| `GET/POST/DELETE` | `/v1/workspaces/{id}/sharees/{sid}/members[/{uid}]` | Admin+ | Invite/remove external members. |
| `GET/POST/DELETE` | `/v1/workspaces/{id}/grants[/{gid}]` | Admin+ | Folder/artifact/**file** grants (`view`/`comment`/`create`/`edit`). A folder's manager (its creator, while members manage their folders) may also `GET ?resource_type=folder&resource_id=…` and `DELETE` grants on that folder. `POST` needs the external-sharing entitlement; `GET` and `DELETE` do not. |
| `POST` | `/v1/workspaces/{id}/share-person` | Admin+ (or the folder's manager) | Share one file/folder with one outside email — `{ email, resource_type, resource_id, capability, expires_in_days?, expires_at? }`; re-share replaces the expiry. Admins and managers alike need the entitlement (`403 EXTERNAL_SHARING_NOT_ENTITLED`) and an email the workspace's allowed domains accept (`403 DOMAIN_NOT_ALLOWED`). Someone already in the workspace (member or External member) gets a member grant instead (`member: true`, no entitlement; a page too). `{ group_id }` (a group's id or name) shares with a workspace group — folder, file or page, no entitlement: [groups.md](groups.md). |
| `GET/POST/DELETE` | `/v1/workspaces/{id}/sharees/{sid}/members/{uid}/tokens[/{tid}]` | Admin+ | Scoped external `sot_` tokens (never `artifacts:publish`). |
| `GET` | `/v1/workspaces/{id}/sharees/{sid}/activity` | Admin+ | Read receipts for one Client. |
| `GET` | `/v1/workspaces/{id}/sharee-activity` | Admin+ | Read receipts across all Clients. |
| `GET` | `/v1/workspaces/{id}/folders/{fid}/activity` | Folder manager | Who opened what across one folder's subtree (max 100). |
| `GET/PUT/DELETE` | `/v1/workspaces/{id}/sharees/{sid}/context[/{name}]` | Member read / admin write | Per-client private notes (AI memory). |

External members browse granted pages and files at **`GET /shared`** (branded portal); **`/shared?folder=<id>`** is one folder's client portal, where a folder invite's join link lands. If create returns `403 EXTERNAL_SHARING_NOT_ENTITLED` on self-host, treat as feature/config — not a plan to buy: the **External sharing** feature (`collab.external_sharing`) is off for that workspace.

## Workspace Library

Private, versioned JS modules imported like a CDN lib. Full guide: [libraries.md](libraries.md).

| Method | Endpoint | Who | Description |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/libraries` | Member | Workspace module catalog. |
| `GET` | `/v1/me/libraries` | Owner | Personal module catalog. |
| `POST` | `/v1/me/libraries` | Owner | Publish a module (session): `{ name, version, scope, workspace_id?, main, exports, js, readme }`. |
| `GET` | `/v1/artifacts/{id}/lib/{name}` | public | Resolve a module name → pinned-or-latest import URL for this artifact. |
| `GET` | `/v1/artifacts/{id}/libs` | `viewer`+ | List the artifact's version pins. |
| `POST` | `/v1/artifacts/{id}/libs` | `editor`+ | Pin `{ name, version? }` (defaults to latest). |
| `DELETE` | `/v1/artifacts/{id}/libs/{name}` | `editor`+ | Remove a pin. |

Publish via the token API with `POST /v1/publish`, `artifact_type: "library"`, `entrypoint: "README.md"`, and a `library: { version, main, exports }` block (omit `workspace_id` for a personal module). Versions are immutable — re-publishing a semver returns `409 LIBRARY_VERSION_EXISTS`. Modules serve at `/lib/<workspace-slug>/<name>@<semver>.js` (workspace) or `/lib/@u/<user-handle>/<name>@<semver>.js` (personal). Import with `await so.lib('<name>')`.

## Metric Alerts In Workspaces

Metric alert endpoints stay under `/v1/metric-alerts`; workspace role changes permissions.

| Role | Capability |
| --- | --- |
| Artifact owner/editor or workspace `owner`/`admin` | Define metrics, create alerts to any destination, manage every alert on the artifact. |
| Workspace `member` or viewer collaborator | Self-subscribe only to personal destinations. |

Full reference: [../api/metric-alerts.md](../api/metric-alerts.md).

## Direct Messages

One-to-one messages between internal members of a workspace (Home's Messages menu, the assistant, MCP and this API share the rules). Workspace agent tokens are refused.

| Method | Endpoint | Notes |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/messages` | Your conversations, most recent first, with unread counts (`?unread=1`, `?limit`). |
| `POST` | `/v1/workspaces/{id}/messages` | Send `{to, text, artifact_id?}`; `to` = name, email or user id (409 `RECIPIENT_AMBIGUOUS` lists `candidates`). |
| `GET` | `/v1/workspaces/{id}/messages/unread` | `{ unread }` for a badge. |
| `GET` | `/v1/workspaces/{id}/messages/people` | Who you can write to. |
| `GET` | `/v1/workspaces/{id}/messages/with/{userId}` | One conversation, newest first (`?before`, `?limit`). |
| `POST` | `/v1/workspaces/{id}/messages/with/{userId}/read` | Mark it read up to `{up_to}` (the newest `createdAt` shown; optional). |

Turned off for the workspace (feature `collab.messages`): every route answers `403 FEATURE_DISABLED`. Full reference: [messages.md](messages.md).

## Home Activity

Activity feed and visibility settings for the redesigned workspace Home. Full guide: [activity-feed.md](activity-feed.md).

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/home/activity-feed?workspace=&window=&limit=` | Member+ | Needs You + Pulse (`window`: `today`, `7d`, `30d`). Returns `needs`, `agent_needs` (agents preview: asks to decide and runs to fix; `[]` otherwise), `seen` (dismissed/opened needs still in window), `pulse`, `actionItems`, `requestedOpen`. |
| `GET` | `/v1/home/agent/brief?workspace=` | Member+ | Proactive daily AI catch-up (`ai.web_agent` required). |
| `GET` | `/v1/home/event-visibility?workspace=` | Member+ | Per-kind audience config; `canManage` for admins. |
| `PUT` | `/v1/home/event-visibility?workspace=` | Admin+ | `{ "kind", "audience" }` — `self`, `members`, `admins`, or `off`. |
| `GET` | `/v1/home/onboarding?workspace=` | Member+ | Setup checklist status (`track`, `tasks`, `pct`, `eligible`, `dismissed`, `celebrated`) or `{ "track": null }` for externals / ineligible. |
| `POST` | `/v1/home/onboarding/dismiss` | Member+ | Hide the checklist for this user+workspace. |
| `POST` | `/v1/home/onboarding/skill-ack` | Member+ | Mark the "Get the skill" task done (not server-observable otherwise). |
| `POST` | `/v1/home/onboarding/celebrate` | Member+ | One-shot 100% celebration marker (client fires when showing the moment). |
| `POST` | `/v1/home/dismiss-event` | Member+ | Hide Needs You events for the signed-in user (`{ "eventId" }` or `{ "eventIds": [] }`). Used by the notifications panel (dismiss, mark-all-read, or opening a card). |
| `GET` | `/v1/artifacts/{id}/presence` | Owner/collaborator+ | Live concurrent viewer count (best-effort). |

## Search

Ranked, typo-tolerant workspace search — same engine as the Home **⌘K** palette and the workspace assistant's **`search_workspace`** tool. Full reference: [../api/search.md](../api/search.md).

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/discovery/similar?q=` or `?artifact_id=` | Token/session | Pages like an idea or a page. [Details](../api/search.md#discovery-popular-and-similar-pages) |
| `GET` | `/v1/discovery/popular?workspace_id=&days=` | Token/session | Pages the most different people opened (7 or 30 days) |
| `GET` | `/v1/search?q=&groups=&limit=&workspace=` | Token/session | Pages, folders, datasets, connectors, people, schedules, crew, alerts. `sot_` tokens auto-scope to their workspace. |
| `GET` | `/v1/home/search-index?workspace=` | Session | Compact index the palette ranks locally; `ETag` / `If-None-Match` → `304`. |
| `GET` | `/v1/home/deep-search?q=&workspace=&only=content` | Session | Page text, Knowledge passages and the groups the index does not carry; `only=content` = page text alone. |
| `GET` | `/v1/home/suggested?workspace=` | Session | `{ team }`: ids of pages teammates opened lately that you can open (Artifacts → Suggested). |
| `GET` `POST` `DELETE` | `/v1/home/recent-searches?workspace=` | Session | Your recent palette searches (max 20 per workspace); `POST { q }` records, `DELETE ?q=` removes one, `DELETE` clears. |

## Features

```http
GET /v1/workspaces/{workspaceId}/features
Authorization: Bearer {token}
```

Any member may view enabled/disabled workspace features. Workspace feature flags are read-only to normal users.

## Assets

Per-scope asset library: upload reusable files, group into versioned **deliverables**, bundle **collections**, and share WeTransfer-style download pages at `/d/<token>`. Personal scope uses `/v1/assets`; workspace scope uses `/v1/workspaces/{id}/assets` (any member). Full guide: [assets.md](assets.md).

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/assets` or `…/workspaces/{id}/assets` | Member | List deliverables, loose blobs, bucket usage. |
| `POST` | `…/assets/upload` → `PUT …/_upload/{token}` | Member | Two-step upload. |
| `POST` | `…/assets/deliverables` | Member | `{ blobId, name, visibility? }` → versioned deliverable. `visibility`: `team` (default — workspace members only; bytes need a signed-in member), `private` (owner + direct shares), `workspace` (anyone with the link — use this for files embedded in artifacts). |
| `POST` | `…/assets/deliverables/{id}/version` | Member | Add a new version. |
| `PATCH` | `…/assets/deliverables/{id}` | Owner / admin | `{ name?, visibility?, folderId? }` — rename, change who can see it, or move it (Files in Home). |

Both take a `blobId` from an upload of your own (`POST …/assets/upload`, then `PUT` the bytes) that isn't part of a file yet; anything else answers `400 UPLOAD_REQUIRED`.
| `POST` | `…/assets/collections` | Member | Bundle deliverables. |
| `POST` | `…/assets/collections/{id}/share` | Member | `{ expiresAt?, gate?, password?, domains? }` → `/d/<token>`. |
| `POST` | `…/assets/collections/{id}/send` | Member | Email the link to a recipient. |
| `GET` | `…/assets/links` | Member | List sent links (gate, expiry, views, revoked). |
| `POST` | `…/assets/links/{linkId}/revoke` | Member | Revoke a link (page + bytes 404). |
| `GET` | `/v1/files/{deliverableId}/content` | Session/token | Latest file bytes; owner, member (workspace files), or sharee grant. |
| `POST` | `/v1/workspaces/{id}/share-person` | Admin+ | `{ email, resource_type: "file"\|"folder", resource_id, capability: "view"\|"comment" }`; someone already in the workspace gets a member grant (`member: true`). `{ group_id }` shares with a group ([groups.md](groups.md)). |

**Gate values:** `none` (default), `password` (+ `password`), `domain` (+ `domains[]`). Gated bytes stream via `/d/<token>/file/<blobId>` after the viewer clears the gate. First open notifies the sender by email (deduped on 0→1 views).

SDK: [../sdk/files.md](../sdk/files.md) — `sdk.files.getUrl('dlv_…')`.

## Workspace Knowledge

Opt-in learned library. Full guide: [knowledge.md](knowledge.md). On self-host, `enable` / `backfill` follow admin role + feature flags — not a paid plan.

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/knowledge` | Member+ | Settings + counts. |
| `GET` | `/v1/workspaces/{id}/knowledge/status` | Member+ | Training progress (24h window) + `corpus`: per-source `status` (`queued`/`ready`/`failed`/`unsupported`), `version`, `chunker_version`, `chunks`, `chunks_with_page`, `chunks_with_anchor`, `error` (members: only sources they may open). Instance admins too. |
| `GET` | `/v1/workspaces/{id}/knowledge/tree` | Member+ | Note summaries by kind. |
| `GET` | `/v1/workspaces/{id}/knowledge/files/{path}` | Member+ | One note (full body) + `source_artifacts` `[{ id, slug, title, url, available }]`. `node.incomplete: true` only when its summary was cut off. |
| `GET` | `/v1/workspaces/{id}/knowledge/from/{artifactId}` | Member+ | Notes learned from one artifact `{ enabled, notes: [{ path, kind, id, title }] }`; empty when you can't open it. |
| `PUT` | `/v1/workspaces/{id}/knowledge/files/{path}` | Member+ (`index.md`: Admin+) | Upsert note markdown. |
| `DELETE` | `/v1/workspaces/{id}/knowledge/files/{path}?forget=1` | Admin+ | Delete; `forget=1` stops re-learn. |
| `POST` | `/v1/workspaces/{id}/knowledge/enable` | Admin+ | `{ "enabled": true }`. |
| `POST` | `/v1/workspaces/{id}/knowledge/reindex` | Admin+ | Re-learn every page/File (or `{ "artifactIds": [...] }`) even at an unchanged version → `202 { queued, remaining, skipped, reasons, replaced }`. 300 per call; without ids the next call carries on until `remaining` is 0. Once per workspace per 10 min (`429` + `Retry-After`). Instance admins too. |
| `POST` | `/v1/workspaces/{id}/knowledge/backfill` | Admin+ | Queue up to 200 pages for notes + every page and File for search → `{ queued, kicked, corpus, corpusRemaining }`. |
| `GET` | `/v1/workspaces/{id}/knowledge/search?q=&limit=&full=1&format=md` | Member+ | Cited passages from Files and pages. `full=1` returns whole passages instead of 700-char snippets. |
| `GET` | `/v1/workspaces/{id}/knowledge/sources?limit=` | Member+ | Learned sources: counts by status and kind, recent list, and `connectors` (each connector that teaches Knowledge, with its state). |
| `GET` / `PUT` | `/v1/workspaces/{id}/knowledge/sources/connectors/{connectionId}` | Member+ / Admin+ | A connector as a Knowledge source: state; `PUT` `{ enabled, instructions, schedule }` ([knowledge.md](knowledge.md#learn-from-a-connector-owners-and-admins)). |
| `POST` | `/v1/workspaces/{id}/knowledge/sources/connectors/{connectionId}/plan` · `/approve` · `/sync` | Admin+ | Preview what it would learn (one model call), approve the version shown (learns right away), update now. |
| `GET` | `/v1/workspaces/{id}/knowledge/entities?type=&q=&status=&limit=&offset=` | Member+ | Entities (clients, people, products…) by mentions; `status=confirmed\|draft`; `next_offset` is the next page's `offset` (`null` at the end). |
| `GET` | `/v1/workspaces/{id}/knowledge/entities/{entityId}?format=md` | Member+ | One entity: facts, relations, quoted mentions; `origin` names the connected systems' lists it comes from (`[{ title, updated_at }]`, else `null`). |
| `POST` | `/v1/workspaces/{id}/knowledge/entities` | Admin+ | Add an entity `{ name, type, description?, aliases? }`, confirmed by the team → `201 { id }`. A name another entity goes by → `409 CONFLICT` + merge `suggestion`. |
| `PATCH` | `/v1/workspaces/{id}/knowledge/entities/{entityId}` | Admin+ | Rename (old name stays an alias), retype, `description`, `aliases`, or `{ "confirm": true }`. With the new look (preview) on, add `"show": false` to ask first: when more people would read it, `409` `shows_more` with what they would read in `shows`, nothing saved. |
| `DELETE` | `/v1/workspaces/{id}/knowledge/entities/{entityId}?reason=` | Admin+ | Discard: gone, and never learned again until restored. `reason`: `noint`, `wrong`, `notent`, `dup`. |
| `POST` | `/v1/workspaces/{id}/knowledge/entities/{entityId}/merge` | Admin+ | `{ into }`: fold this entity into the one kept. |
| `POST` | `/v1/workspaces/{id}/knowledge/entities/{entityId}/facts` | Admin+ | The team states a fact `{ predicate, value, unit? }` → `201 { id }`. |
| `POST` | `/v1/workspaces/{id}/knowledge/relations` | Admin+ | Connect `{ from, type, to }` (entity ids) → `201 { id }`. |
| `POST` / `DELETE` | `/v1/workspaces/{id}/knowledge/relations/{relationId}[/confirm]` | Admin+ | Confirm a learned connection, or discard it (`?reason=`). |
| `POST` | `/v1/workspaces/{id}/knowledge/relations/{relationId}/replace` | Admin+ | `{ to: id \| null }`: point it elsewhere in one go → `{ id, undo }`; the old one is kept for `history/{undo}/undo` (7 days). Neither end is confirmed by it; `POST …/relations`, `PATCH …/entities/{id}` and `POST …/entities/{id}/facts` take `confirm: false` for the same. |
| `POST` / `DELETE` | `/v1/workspaces/{id}/knowledge/facts/{factId}[/confirm]` | Admin+ | Confirm a learned fact (it becomes the team's value), or discard it. |
| `GET` / `PUT` | `/v1/workspaces/{id}/knowledge/schema` | Member+ / Admin+ | The team's types and `teamOnly`; `PUT { teamOnly }`. Admins also get learned types with counts and `relationTypes`. |
| `PUT` / `DELETE` | `/v1/workspaces/{id}/knowledge/schema/types/{type}` | Admin+ | Set `{ description?, ignored? }` on one of the team's types, or remove it. |
| `GET` / `POST` | `/v1/workspaces/{id}/knowledge/rules` | Member+ / Admin+ | Glossary and rules the learner reads first; `POST { kind: rule\|glossary, term?, text }`. |
| `DELETE` | `/v1/workspaces/{id}/knowledge/rules/{ruleId}` | Admin+ | Remove a rule or glossary term. |
| `GET` | `/v1/workspaces/{id}/knowledge/checks` | Admin+ | Knowledge checks: `{ checks, suggestions, score: { passed, total, not_run, to_set, got_worse }, history, schedule, next_run_at, cost: { per_run_micro_usd, per_month_micro_usd: { daily, weekly, monthly } }, limits }`. Each check: `{ id, question, expected: { id, kind, title } \| null, expected_hidden, must_say, status: pass\|fail\|gone\|null, rank, cause, detail, got_worse, checked_at, auto }`. `cause`: `not_read`, `words`, `outranked`, `says_missing`, `says_elsewhere`. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks` | Admin+ | `{ "question", "expected"?: { "id", "kind": page\|asset\|connector }, "must_say"? }` or `{ "questions": [ … ] }` (strings or the same objects, at most 50). `201 { added, score }`. At most 100 checks (`409 LIMIT_REACHED`). |
| `PUT` / `DELETE` | `/v1/workspaces/{id}/knowledge/checks/{checkId}` | Admin+ | Change `question`, `expected` or `must_say`; remove one. Removing a suggested one keeps it from being suggested again. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/run` | Admin+ | `{ "ids"?: [ … ] }`; at most 20 per call, so send `{ "since": "<started ISO time>" }` again until `remaining` is 0. Searches as the caller. `{ results, score, remaining }`. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/suggest` | Admin+ | Write suggested checks from the titles and headings of sources no check names yet (no AI model). `{ added, suggestions }`. At most 20 waiting. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/accept` | Admin+ | `{ "ids"?: [ … ] }` (none = all). Suggested checks become checks. `{ added, suggestions, score }`. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/{checkId}/reread` | Admin+ | Have Knowledge read the check's page or file again. `{ queued: true, next }`; run the check again about a minute later. |
| `PUT` | `/v1/workspaces/{id}/knowledge/checks/schedule` | Admin+ | `{ "schedule": off\|daily\|weekly\|monthly }`. Scheduled runs search as the person who set it. |
| `GET` | `/v1/workspaces/{id}/knowledge/discarded?limit=` | Admin+ | What the team discarded, each with `kind` + `key`. |
| `POST` | `/v1/workspaces/{id}/knowledge/discarded/restore` | Admin+ | `{ kind, key }`: Knowledge may learn it again. |
| `GET` | `/v1/workspaces/{id}/knowledge/history?entity=&limit=` | Admin+ | The team's changes to the graph, newest first; `undoable` on each. |
| `POST` | `/v1/workspaces/{id}/knowledge/history/{entryId}/undo` | Admin+ | Take back an `undoable` change (a replaced connection: the old one returns, the new one goes). |
| `GET` | `/v1/workspaces/{id}/knowledge/graph?focus=&depth=&limit=&lean=` | Member+ | Knowledge graph nodes + edges (up to 300); `lean=1` returns only what drawing needs, and without `focus` the company network (`limit` up to 2000, with `shown`/`capped`/`total`; `asOf=YYYY-MM` for a past month, with `asOfCapped` when only part of its changes fit; this week's team-made edges carry `since`). The company network carries an `ETag`: send `If-None-Match` for a `304` when nothing you see changed. |
| `GET` | `/v1/workspaces/{id}/knowledge/usage?days=30` | Admin+ | Metered Knowledge cost (AI, storage, vectors), micro-USD, tracking only. |

## Artifact delivery (one-shot)

One-shot send from the Home Inspector's **Automate** tab → **Send now** (editors) or the API — email, Slack, or Telegram. Uses the same `config` shapes as [jobs](../api/jobs.md). Full UI flow: [../core/workspace-home.md](../core/workspace-home.md#inspector-right-rail).

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `GET` | `/v1/artifacts/{id}/deliver` | Collaborator+ | Per-channel status (`telegram.linked`, `slack.connected` + `connectUrl`, `email.available`). |
| `GET` | `/v1/artifacts/{id}/deliver/slack-channels` | Collaborator+ | Searchable channel list for the workspace Slack connection. |
| `POST` | `/v1/artifacts/{id}/deliver` | Collaborator+ | `{ "action": "email" \| "slack" \| "telegram", "config": {…} }`. Viewers may only deliver to themselves on Slack/Telegram. |

See also [../integrations/slack.md](../integrations/slack.md) and [../api/destinations.md](../api/destinations.md).

## Support tickets

Customer support tickets for the workspace. Full guide: [../api/support.md](../api/support.md) and [admin-portal.md](admin-portal.md#support-tickets).

| Method | Endpoint | Who | Notes |
| --- | --- | --- | --- |
| `POST` | `/v1/support/tickets` | Authenticated user | Open a ticket (`channel: skill` with Bearer token). |
| `GET` | `/v1/support/tickets?scope=mine` | Requester | Own tickets. |
| `GET` | `/v1/support/tickets?scope=workspace&workspace={id}` | Admin/owner | Workspace ticket list. |
| `GET` | `/v1/support/tickets/{id}` | Requester, workspace admin, super-admin | Ticket + thread. |
| `POST` | `/v1/support/tickets/{id}/message` | Requester | Add a follow-up (reopens if resolved). |
| `POST` | `/v1/support/tickets/{id}/reply` | Staff | Send reply on origin channel. |
| `POST` | `/v1/support/tickets/{id}/status` | Staff | e.g. `{ "status": "resolved" }`. |
| `POST` | `/v1/support/tickets/{id}/assign` | Staff | Assign to a workspace member. |
| `POST` | `/v1/support/tickets/{id}/triage` | Staff | Re-run AI triage draft. |
