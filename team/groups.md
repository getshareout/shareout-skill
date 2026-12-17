# Groups of people

A **group** is a named set of people in one workspace ("Finance", "HR", "Sales"). Owners and
admins make them in **Admin → Groups**, members in **Groups** in the sidebar; then a folder, a page or a file is shared with the whole
group at once, and everyone in it — now and later — can open it. Take someone out of the group and
they stop seeing what the group was given (they stay in the workspace).

Spanish UI: **Grupos**, "Compartir con personas o grupos".

A **data source** can be shared with a group too (Data → the source → **Who can use this**, or
`POST /v1/workspaces/{id}/connections/{connId}/access/grants` with `group_id`): everyone in the
group can use it at the level given. See [data-source-access.md](data-source-access.md).

## Who makes and changes groups

- **Owners and admins**: every group of the workspace.
- **Members**: make groups and change (rename, delete, add or take out people, see who is in it and
  what is shared with it) only the ones they made (`created_by`). They list every group's name, to
  share with it.
- **External members**: the same only when their member type has `people` ("See the workspace's
  people"); without it, `403 LIMITED_ACCESS`.
- A group with no creator (made before members could make groups, or its creator left) stays with
  owners and admins.
- Why: adding someone to a group gives them everything shared with it, so nobody but its creator or
  an admin changes a group (`403 GROUP_NOT_YOURS`).

## Who can be in a group

- **Members** (internal) and **External members** of the workspace. Groups are how a team of
  External members gets the same folders without sharing one by one.
- Never clients, client people, guests or anyone outside the workspace: they are skipped with why
  (`not_member`, or `not_found` for an email with no ShareOut account).
- Removing someone from the workspace, or cancelling their invite, takes them out of every group of
  that workspace. Deleting a group stops every share with it.

## What a group share opens

| Shared with the group | Everyone in the group |
| --- | --- |
| A folder | Opens every page and file in it and in its subfolders except **private** pages (as a share with one person in the workspace does), finds them in Home, search, the assistant and MCP, and is told: email, a "shared with you" row on Home, Telegram if linked (only people who signed in before, once a day at most for the same folder, page or file) |
| A page | Opens it, even when it is private, and finds it in Home |
| A file | Opens it |

- Levels: `view` (default) or `comment` from the share dialogs and `share_with_person`; the admin
  grants API also takes `create` (folders) and `edit`.
- Optional end date (`expires_in_days` or `expires_at`), like a share with one person.
- Allow-only: a group never takes access away from anyone.
- A private page opens only for its owner, its collaborators and grants on the page itself: a
  folder share to someone in the workspace (a `member` grant) or to a group never opens the private
  pages filed in it. To give one to a group, share the page itself.
- Nobody shares with themselves: `share-person` and `POST /grants` answer `400 SELF_SHARE` for the
  caller's own email or account (any linked account).
- The client portal (`/shared`) never lists a group share: group members open it inside the workspace.
- A folder shared with a group of members is not "Shared externally"; one shared with a group that
  has an External member in it is (as a share with an External member).

## In the app

- **Admin → Groups** (owners and admins), **Groups** in the sidebar (members, and External members
  with People: the groups they made can be changed, the rest show as "Made by someone else"): list with how many people each group has, **New group**
  (name + pick people), open a group to see its people and what is shared with it, **Add people**,
  take one person out (Undo for a few seconds), **Rename**, **Delete group** (asks first).
- **A folder → Who has access**: whoever manages the folder and may see the workspace's people picks a group in **Share with** instead of an
  email. Shares show as "Group of N".
- **A page → Share**: anyone who can share the page (owner, editors, workspace owners and admins)
  and may see the workspace's people types a group's name in "Add people or groups"; the groups a
  page is shared with show under its people, with × to stop sharing.

## REST

Owners and admins: every group. Members (and External members with `people`): `GET` the list and
`POST` a new group; the per-group routes only on groups they made, `403 GROUP_NOT_YOURS` otherwise
(checked before `404`, so an id says nothing). An External member without `people` gets
`403 LIMITED_ACCESS`, anyone outside the workspace `403 FORBIDDEN`. At most 50 groups per member
(`409 GROUP_LIMIT`; admins have no cap). Errors use the standard envelope
(`success: false, error, code, hint`).

| Method | Path | Body / answer |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/groups` | `{ groups: [{ id, name, description, source, member_count, created_by, can_manage, created_at, updated_at }] }` (`can_manage`: the caller may change it and see its people) |
| `POST` | `/v1/workspaces/{id}/groups` | `{ name, description?, user_ids?, emails? }` → `201 { group, added, skipped }`. `409 GROUP_NAME_TAKEN` (names are unique per workspace, any case) |
| `GET` | `/v1/workspaces/{id}/groups/{groupId}` | `{ group, members: [{ user_id, email, name, role, access_type, added_at }], shares: [{ grant_id, resource_type, resource_id, name, capability, expires_at }] }` |
| `PATCH` | `/v1/workspaces/{id}/groups/{groupId}` | `{ name?, description? }` → `{ group, changed }` |
| `DELETE` | `/v1/workspaces/{id}/groups/{groupId}` | Deletes the group and its shares → `{ success, deleted, shares_removed }` |
| `POST` | `/v1/workspaces/{id}/groups/{groupId}/members` | `{ user_id?, user_ids?, email?, emails? }` (up to 100) → `{ group, added, already, skipped }`; nobody valid → `400 NOT_WORKSPACE_MEMBERS` |
| `DELETE` | `/v1/workspaces/{id}/groups/{groupId}/members/{userId}` | Take one person out → `{ group, removed, not_in_group }` |
| `POST` | `/v1/workspaces/{id}/groups/{groupId}/members/remove` | `{ user_ids?, emails? }` → `{ group, removed, not_in_group, skipped }` |

Share with a group:

```http
POST $ORIGIN/v1/workspaces/{id}/share-person
{ "group_id": "Finance", "resource_type": "folder", "resource_id": "fld_…", "capability": "view" }
```

`group_id` takes the group's id or its name. `resource_type`: `folder`, `file` or `artifact`.
Admins; for a folder whoever manages it; for a page (`artifact`) its owner and editors when they may
see the workspace's people (any group, theirs or not). No external-sharing entitlement is needed (everyone in a
group is in the workspace). `404 GROUP_NOT_FOUND` names no group of this workspace. The admin grants
API takes `subject_type: "group"` too (`POST /v1/workspaces/{id}/grants`).

`share-person` with the email of someone **already in the workspace** (a member or an External
member) gives them a member grant (`member: true` in the answer) — a private page, file or folder
shared with one colleague. It used to answer `409 ALREADY_MEMBER` for members. They are told by email,
a Home row and Telegram if linked: `notified: true|false` in the answer (false: already shared, told in
the last day, or never signed in). A group share answers `notified: <people told>`.

Who has access: `GET /v1/workspaces/{id}/grants?resource_type=folder&resource_id=…` labels a group
share with the group's name (`subject_type: "group"`); a page's `GET /v1/artifacts/{id}/collaborators`
carries `groups: [{ grant_id, group_id, name, member_count, capability }]` when it is shared with any —
only for its owner, its editors and workspace owners/admins (a viewer never sees the groups).
Revoke any share with `DELETE /v1/workspaces/{id}/grants/{grantId}` (a page's group share: the same
people who may give it).

## By chat

MCP (owners and admins on every group; members, and External members with People, on the groups
they made — another's answers `GROUP_NOT_YOURS`, say so and offer to make their own):

- `list_groups` — the groups and their size; with `group`, its people and what is shared with it
  (with the grant ids `revoke_share` takes).
- `edit_group` — `action`: `create` (`name`, optional `people`), `rename` (`group`, `new_name`),
  `add_people` / `remove_people` (`group`, `people`: emails), `delete` (`group`). Taking people out
  runs in two steps with a `confirm_token`; show the person what the first call returns and confirm
  before the second. Deleting is a request only the person can approve, within 24 hours.
- `share_with_person` takes `group` instead of `email` (and `artifact_id` for one page); `folder_access`
  names group shares ("Finance (group · 6 people, can view)").

The workspace assistant has `list_groups` and `edit_group` in its **groups** toolkit, and its
`share_artifact` / `unshare_artifact` take `group` (a name or id) instead of `emails`: a page of the
workspace shared with the group (view, nobody is emailed), or no longer. Owners and admins of the
page's workspace, and the page's owner or editor when they may see the workspace's people, as
`share_with_person`; anyone else gets the answer they would get without groups, so the groups stay
private. `list_groups` marks the groups a member did not make (`mine: false`): they can share with
them, not change them. Every change shows
a card to confirm first (taking people out, deleting and stopping a share in red).

Ask one question at a time: which group (or a new one, and its name), then who is in it, then what
to share with it.

## Audit

Every change is in Admin → Activity log and `read_activity_log`: `group.create`, `group.update`,
`group.delete`, `group.member.add`, `group.member.remove` (with the group and the people), and
`grant.create` / `grant.revoke` carry who the share was for (`subject_type`, `subject_id`).
Removing someone from the workspace records the groups they left.
