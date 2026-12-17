---
name: "shareout-workspace-skill"
description: "Workspace administration overlay for ShareOut. Load after the base skill when the user asks to manage workspace members and roles, internal workspace visibility, subdomains, membership policy, publish governance, workspace connectors, the Home assistant, activity feed, admin portal and Run Inspector, skill marketplace, support workbench, file inbox, Workspace Knowledge, direct messages between members, or external sharing with clients. On self-host / OSS there are no paid plan gates — use workspace roles, not Pro/Teams language."
---

# ShareOut Workspace Skill

Workspace administration on top of the base artifact system. Always load
[../SKILL.md](../SKILL.md) first.

Every workspace capability below is available once the instance is up and the caller
has the right **workspace role** (`owner` / `admin` / `member`). There are no plans in
this build: do **not** ask “are you on Teams?”, offer an upgrade, or invent a checkout.

## Loading protocol

1. Confirm the task is workspace admin / multi-user (members, subdomain, governance, …).
2. Resolve `$ORIGIN` from credentials (see base skill).
3. If workspace slug/id and token are available:

   ```http
   GET $ORIGIN/v1/skill?workspace={workspaceSlugOrId}
   Authorization: Bearer {token}
   ```

   Returns the base skill plus house-style `workspace-context.md` when present.
4. Load [INDEX.md](INDEX.md) for the workspace file router.
5. Before writes, confirm the caller has the required workspace role.

## No plan gates

Personal / Pro / Teams are not behavior switches. Decide from role and features:

| Check | How |
| --- | --- |
| Can they admin this workspace? | Role `owner` or `admin` on the workspace |
| Is a feature on? | `GET $ORIGIN/v1/workspaces/{id}/features` if unsure |
| Subdomain allowed? | `GET $ORIGIN/v1/workspaces/{id}/subdomain` → `can_manage` |

If something is locked that should be open, it is instance config or a feature flag —
never an upgrade.

## Workspace roles

| Role | Use |
| --- | --- |
| `owner` | Full workspace control. Can edit **any** workspace artifact in Live Studio and Edit-Lite. |
| `admin` | Manage members, membership policy, subdomain, workspace settings, schedules, automations. Can edit **any** workspace artifact in Live Studio and Edit-Lite. |
| `member` | Create/edit own artifacts and view workspace-visible artifacts. Needs explicit **editor** collaborator invite to edit others' pages. |

Change someone's role (admin ↔ member) with `PATCH /v1/workspaces/{id}/members/{userId}`
`{ "role" }` or the MCP tool `set_member_role` — confirm the person and the role with the
user first; nobody is emailed. Details: [api.md → Change a role](api.md#change-a-role).

For people outside the team (a consultant, an agency) use **External members**
(`access_type: "limited"` on invite or on `PATCH /members/{userId}`; MCP `invite_members` /
`set_member_role` take it too). They see only their own pages and what is shared with them,
plus what the admin turns on in **Admin → Member types** (`GET`/`PUT /access-types`, MCP
`get_member_types` / `set_member_types`). Ask one question at a time: are they part of the team or outside it?
To turn on more for ONE External member only (e.g. seeing the workspace's people), use
`extra_permissions` on `PATCH /members/{userId}` or `set_member_role` — it only adds to their type.
Details: [api.md → External members](api.md#external-members).

To share with a whole team at once, owners and admins make **groups** of members and External
members (**Admin → Groups**, `/v1/workspaces/{id}/groups`, MCP `list_groups` / `edit_group`) and
share a folder, page or file with a group (`share-person` with `group_id`, MCP `share_with_person`
with `group`). Everyone in the group gets it, now and later. Details: [groups.md](groups.md).

**Who can use a data source:** each connector is everyone in the team (at **Can use** or **Can use
and write**) or only the people and groups chosen, with **Can manage** for those who share it
(`GET/PUT /v1/workspaces/{id}/connections/{connId}/access`, `…/access/grants`; MCP and assistant
`data_source_access` / `set_data_source_access` / `share_data_source`). Owners and admins always
manage; a restricted source is not shown to anyone else, and a page runs with the viewer's and its
authors' access. On a SQL source an admin can also choose **which tables** each person or group uses
(`table_access`, `…/objects`; MCP and assistant `data_source_tables` / `share_tables` /
`refresh_data_source_tables`), and which tables **nobody** reads, themselves included
(`…/protected-tables`, `protect_tables`): every query there is checked first. Details:
[data-source-access.md](data-source-access.md).

**Synced tables and Contacts:** a page table, a shared table or the workspace Contacts kept up to
date from a data source query, a spreadsheet, a file, a signed push, an HTTP address or another
table — mapping, key columns, `replace` / `upsert` / `append`, a cron schedule
(`/v1/workspaces/{id}/table-sources`, MCP and assistant `list_table_sources` / `create_table_source`
/ `run_table_source` / `get_table_source_secret`). Contacts carry consent per channel, are restricted by default and every read
is audited (`/v1/workspaces/{id}/contacts`, MCP and assistant `list_contacts` / `upsert_contacts`).
Details: [synced-tables.md](synced-tables.md).

**Sends:** a message to Contacts or members on email, WhatsApp or Telegram — now, at a time, on a
cron or from a trigger — every firing sealed with each recipient's exact message and sent only after
a person's tap (`/v1/workspaces/{id}/sends`, MCP and assistant `create_send` / `preview_send` /
`list_sends` / `get_send`; approving from a token or MCP answers `409 NEEDS_TAP`). Replies come back
as `send.replied`. Details: [sends.md](sends.md).

**Firmas (electronic signature):** send a ShareOut page or a PDF from Files for electronic signature
(never call it a digital signature) to people inside or outside the workspace, with tamper-evident
proof: `POST /v1/workspaces/{id}/envelopes` prepares it (the document is frozen as a PDF + SHA-256),
`POST /v1/envelopes/{id}/send` asks the sender to confirm, then each signer gets a personal link,
confirms their email with a 6-digit code and signs. MCP and assistant `create_envelope` /
`send_envelope` / `envelope_status` / `list_envelopes` / `remind_envelope` / `void_envelope`.
The signing page, the signed PDF with its certificate and `/verificar` are not built yet.
Details: [signing.md](signing.md).

**Matching a message to a table:** a message (text, a photo of a list, a PDF, a voice note) → rows of a
configured table with quantity, the row's price and a confidence per line; anything doubtful becomes a
`match_review` confirmation for a person, and "lo de siempre" repeats the sender's last confirmed one
for a person to check
(`/v1/workspaces/{id}/match`, `…/match/config`, MCP, assistant and crew tool `match_items`). Details:
[synced-tables.md](synced-tables.md#matching-a-message-to-a-table).

**Who has a skill, a catalog entry or a shared table:** the same panel and one API for every kind
(`GET/PUT /v1/workspaces/{id}/access/{kind}/{objectId}`, `…/grants`; `kind` `skill`,
`catalog_entry`, `shared_table` or `connection`; MCP and assistant `get_access` / `set_access` /
`share_access`). Can manage on a catalog entry makes someone its data steward (they certify it); a
restricted entry, and what is built on it, is missing for everyone else
([catalog.md](catalog.md#who-has-an-entry)). A page reads a shared table with its own setting only when
the viewer and everyone who wrote the page can; AI tasks, the assistant and jobs read and write it as
the person they act for; alert and watch values over it are for the people who may read it; such a
table goes back to everyone in the team before it can stop being shared
([workspace-tables.md](workspace-tables.md#who-can-use-a-table)).
Automations (schedules, alerts) follow their page: their creator, and admins who can open the page,
change them; the page's editors pause, resume, run or delete them; an admin on a private page they
can't open pauses, runs or deletes; someone outside the workspace (a client's or guest's share, an
email invite) never manages them. A page's AI task
(it reads with the owner's data access): only its owner and workspace admins. A restricted skill is
its author's and the people and groups it is shared with: never attached to pages or loaded as a
workspace default. A private page or file shows in Knowledge (and a private file in Files) for the
people it is shared with; a folder share never opens a private page. Details:
[skill-marketplace.md](skill-marketplace.md#who-has-a-skill).

**Who used the data (owners and admins):** Admin → Data access, `GET /v1/workspaces/{id}/data-access-log`
(JSON or `format=csv`) and MCP/assistant `data_access_log` list every query or read on a data source —
who, the source and tables, from where, rows, allowed or refused and why — never the query text; kept
90 days. Shares past their end date or that open nothing any more are removed daily (Activity log
`access.grants_swept`, by ShareOut). Details: [api.md](api.md#data-access-log).

**Who has access, and why:** Admin → Access review, `GET /v1/workspaces/{id}/access/{kind}/{objectId}/review`
and `…/access/review?user=`, MCP/assistant `who_has_access` / `what_can_access` — where each person's
access comes from, and what one person can use. Never names what the reader can't open (admins
included): counted instead. Anyone can ask for a data source or its tables (`request_data_access`);
owners, admins and its managers decide. Details: [api.md](api.md#access-review),
[data-source-access.md](data-source-access.md#ask-for-access).

Owners and admins can also remove someone, resend or cancel an invite and change what External
members see by chat (MCP and the workspace assistant), and handle public links and every page of
the workspace (policy, publish requests, pause, owner, who can open it): [admin-portal.md → Admin by chat](admin-portal.md#admin-by-chat).
Join domains, sign-in length, requests to open a page and clients (add, invite, share a folder, take
someone out, activity, notes) too: [admin-portal.md → Access and clients](admin-portal.md#access-and-clients).

## Workspace visibility

| Visibility | Who can view |
| --- | --- |
| `private` | Owner plus explicit collaborators/share credentials. Default. |
| `workspace` | Every member of the artifact's workspace, still subject to row-level `access_policy`. |
| `public` | Anyone on the internet with the link; when open visibility is enabled. |

Use `visibility: "workspace"` only when `workspace_id` is set.

## Workspace membership policy

Who may join a workspace by email/domain — not the same as artifact row-level
`access_policy`.

```http
GET $ORIGIN/v1/workspaces/{workspaceId}/access-policy
Authorization: Bearer {token}
```

```http
PUT $ORIGIN/v1/workspaces/{workspaceId}/access-policy
Authorization: Bearer {token}
Content-Type: application/json

{
  "allowed_domains": ["example.com"],
  "allowed_emails": ["contractor@example.net"]
}
```

Rules:

- `allowed_domains` auto-joins matching users as `member` on login.
- `allowed_emails` permits individual invites outside those domains.
- Empty/unset lists mean no domain restriction.
- Writes require `admin` or `owner`.

## Let people open a page and enter data

Coworkers, a field team (technicians, inspectors) or a client should fill in a page: a form,
a checklist, a log built on `sdk.table` / `sdk.json`. Entering data follows opening the page,
and the URL alone opens nothing unless the page is public. Pick one:

| Who fills it in | Do this | What they do |
| --- | --- | --- |
| A few people by email, with or without a ShareOut account | **Share** → add their emails. **Can view** is enough to fill it in; **Can edit** also lets them change the page (assistant `share_artifact`, `POST /v1/artifacts/{id}/collaborators`) | Open the emailed link and sign in with that email: a 6-digit code (or Google / Microsoft where offered). No password, nothing to set up |
| Everyone in the workspace | **Share** → *Everyone in* the workspace (`visibility: "workspace"`) | Full members sign in and open it. An External member only when their member type sees every page |
| Anyone with the link, no sign-in | Make it public | They can look but not save: a public page takes entries only from its owner and editors, unless the owner turns on anonymous writes (`allow_anon_write`, `PATCH /v1/artifacts/{id}`) |

What else decides it:

- **Everyone who can open a page that is not public can write its data** (add, change and
  delete rows), viewers included, unless the page limits a table (`write: "owner"` or
  `"collaborator"` in its manifest; `write: "own"` lets everyone add rows but each person change
  or delete only the rows they added — a requests list; or separate rules per action, e.g. a public
  form that needs a confirmed email, or a supplier portal with page usernames where each supplier
  edits only its own rows. The page's owner and editors change this without republishing
  (`set_table_permissions`), and workspace owners and admins can cap it for every page — no rows
  from people without an account, or only with a confirmed email; no page logins (`PUT
  /v1/workspaces/{id}/table-permissions`). See
  [Table Sources](../core/html-spec/manifest.md#table-sources)). Two exceptions: someone whose
  only way in is a folder or client share writes only with an `edit` share (**Can edit**), and
  a folder guest (no account) only reads.
- **Everyone who can open a page reads every row of its tables, unless the table says otherwise.**
  For a table people fill in but must not read (a public sign-up form, a suggestion box, a survey
  with other people's answers), set the table's `read` rule: `"editors"` — only the page's owner
  and the people who can edit it see the rows; everyone else still adds theirs — or `"own"` —
  each person sees only the rows they added. In the manifest (`sources.tables.<name>.read`), in
  Home (the page's details → More → Data → **Who can see what was added**) or by chat
  (`set_table_permissions` with `{"tables": {"signups": {"read": "editors"}}}`), without
  republishing. The server enforces it on every way of reading: the page, exports, the
  assistant, AI tasks, alerts and MCP. See
  [Table Sources](../core/html-spec/manifest.md#table-sources).
- **Join domains** (Admin → Access, or `set_join_domains` by chat): whoever signs in with one of
  those email domains joins the workspace as a **full member**, also when they only came to
  open a page shared with them. To keep someone on that domain limited, an admin invites them
  as an **External member** first; joining by domain then leaves them as they are.
- **With join domains set**, inviting other addresses (as members, External members or a
  client's people) and sharing a folder or file with them is refused unless the address is in
  `allowed_emails` (`set_allowed_emails` adds one; `domain_not_allowed`, `403 DOMAIN_NOT_ALLOWED`). Sharing **one page** by
  email follows the same rule (share dialog, `POST /v1/artifacts/{id}/collaborators` and `/share`,
  the assistant, approving an access request), except for people already in the workspace: the
  others come back in `refused` with code `domain_not_allowed`, and `403 DOMAIN_NOT_ALLOWED` when
  nobody could be added. Each person added to a workspace page is in the Activity log
  (`artifact.share`, with who is outside the workspace). Shares made before the rule stay; owners
  and admins see them in Admin → Access, **Pages shared with addresses outside your domains**
  (`GET /v1/workspaces/{id}/admin/outside-shares`, MCP `outside_shares`), and remove one
  (`DELETE` the same path with `{ artifact_id, email }`, MCP `remove_outside_share`, audited
  `artifact.outside_share.remove`) or allow the address (`PUT /access-policy` `allowed_emails`).
- **Removing someone** (`DELETE /v1/workspaces/{id}/members/{userId}`, MCP `remove_member`) moves
  every page they own in the workspace to the admin removing them, and drops the page shares by
  email to their address on the workspace's pages, so they can't open any of them anymore. The
  admin gets an email and a Home notice (`pages_handed`) listing the pages; its link opens the
  hand-over view (`#l/admin/handover/<userId>`), where the admin gives them to a member in one step
  (`POST /v1/workspaces/{id}/admin/artifacts/transfer`, MCP `hand_over_pages`). Restricted-folder
  pages and skills go to someone who may take them; pages holding a chosen-tables copy go to the
  workspace owner. Audited in `member.remove` (`pages_moved`, `pages_to`, `pages_elsewhere`).

## Subdomains

Workspaces can serve artifacts at `{workspace}.{your-apex}` when DNS is configured
(see [../deploy/cloudflare.md](../deploy/cloudflare.md)).

```http
POST $ORIGIN/v1/workspaces/{workspaceId}/subdomain
Authorization: Bearer {token}
Content-Type: application/json

{ "enabled": true }
```

Requirements:

- Workspace role: `admin` or `owner`.
- Check `GET …/subdomain` → `eligible` and `can_manage` before offering the control.
  See [subdomain.md](subdomain.md).

On self-host, if `eligible` is false, fix DNS/`SHAREOUT_BASE_URL` — do not suggest a paid plan.

A workspace can also serve on a hostname the customer owns (`portal.acme.example`):
`GET/POST $ORIGIN/v1/workspaces/{id}/domains`. See [custom-domain.md](custom-domain.md).

A workspace can keep its pages' code in a private GitHub **team repo**, with ShareOut checking that
only the team can read it: Admin → GitHub, or `get_github_settings` and follow `next_step`. See
[github.md](github.md).

## Workspace context files

Optional house rules for agents: style, voice, structure, data notes.

```http
GET $ORIGIN/v1/workspaces/{workspaceId}/context
GET $ORIGIN/v1/workspaces/{workspaceId}/context/{name}
PUT $ORIGIN/v1/workspaces/{workspaceId}/context/{name}
DELETE $ORIGIN/v1/workspaces/{workspaceId}/context/{name}
```

Bootstrap only when an admin/owner asks. Keep `index.md` short; details in `style.md`,
`voice.md`, `conventions.md`, `data.md`.

## Workspace connectors

Reusable team data sources. Artifacts reference connectors **by name**.

| Need | Pattern | Doc |
| --- | --- | --- |
| One token for the whole team | `credentialScope: "shared"` | [workspace-connections.md](workspace-connections.md) |
| Each member brings their own token | `credentialScope: "per_user"` | [workspace-connections.md](workspace-connections.md) |
| OAuth warehouse / SaaS | `kind: "platform"` | [../integrations/overview.md](../integrations/overview.md) |

Never embed tokens in published HTML.

## Workspace shared tables

One artifact owns a table and opts it into the workspace; others read/write with
`so.workspace.table(name)`. See [workspace-tables.md](workspace-tables.md).

## Workspace admin surfaces

| Task | Endpoint / reference |
| --- | --- |
| Members | `GET/POST /v1/workspaces/{id}/members` · [admin-portal.md](admin-portal.md) |
| Bulk invites | `POST /v1/workspaces/{id}/members/invite` |
| Direct messages between members | `GET/POST /v1/workspaces/{id}/messages` · [messages.md](messages.md) |
| Pending invites | `GET/DELETE /v1/workspaces/{id}/invites` |
| Artifact governance | `GET /v1/workspaces/{id}/admin/artifacts` · [admin-portal.md](admin-portal.md) |
| Run Inspector | `GET /v1/workspaces/{id}/runs` · [admin-portal.md](admin-portal.md#run-inspector) |
| Workspace logo | `POST/DELETE /v1/workspaces/{id}/logo` |
| Session policy | `GET/PUT /v1/workspaces/{id}/session-policy` · [api.md](api.md#session-policy) |
| Audit log | `GET /v1/workspaces/{id}/audit` · [api.md](api.md#audit-log) |
| Features | `GET /v1/workspaces/{id}/features` |
| Schedules / automations | `GET /v1/workspaces/{id}/schedules` · `…/automations` |
| Connections | `GET/POST /v1/workspaces/{id}/connections` · [workspace-connections.md](workspace-connections.md) |
| Workspace assistant | Home chat · [workspace-assistant.md](workspace-assistant.md) |
| Admin portal | Ten-tab governance UI · [admin-portal.md](admin-portal.md) |
| Support tickets | [../api/support.md](../api/support.md) |
| Home lenses | [../core/workspace-home.md](../core/workspace-home.md#workspace-lenses) |
| Assets | [assets.md](assets.md) |
| Knowledge | [knowledge.md](knowledge.md) |
| Activity feed | [activity-feed.md](activity-feed.md) |
| Search | [../api/search.md](../api/search.md) |
| Publish governance | [publish-governance.md](publish-governance.md) |
| Skill marketplace | [skill-marketplace.md](skill-marketplace.md) |
| Data catalog | [catalog.md](catalog.md) |
| Shared tables | [workspace-tables.md](workspace-tables.md) |
| External sharing | [external-sharing.md](external-sharing.md) |
| Drive / SharePoint folder import | [file-imports.md](file-imports.md) |
| Folders | [folders.md](folders.md) |

Metric alerts: base skill [../api/metric-alerts.md](../api/metric-alerts.md).


## References

- [INDEX.md](INDEX.md) — intent router  
- [api.md](api.md) — workspace REST details (skip billing section on self-host)  
- [admin-portal.md](admin-portal.md)  
- [subdomain.md](subdomain.md)  
- [custom-domain.md](custom-domain.md)  
- [github.md](github.md)  
- [workspace-context.md](workspace-context.md)  
- [workspace-connections.md](workspace-connections.md)  
- [workspace-tables.md](workspace-tables.md)  
- [folders.md](folders.md) · [assets.md](assets.md) · [knowledge.md](knowledge.md)  
- [external-sharing.md](external-sharing.md) · [publish-governance.md](publish-governance.md)  
- [skill-marketplace.md](skill-marketplace.md)  
- [../modules/_shared/permissions.md](../modules/_shared/permissions.md)  
- [../core/access-policy.md](../core/access-policy.md)  
