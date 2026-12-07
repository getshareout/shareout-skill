# Team Space Folders

**Team Space folders** are the shared folder structure inside a Teams workspace. Every workspace member can see them and organize artifacts within them. Workspace **admins** and **owners** create, rename, and delete any folder. **Members** create folders and rename/delete the ones they created, while the workspace setting `members_can_create_folders` is on (the default — see [api.md](api.md#workspace-settings)).

> **Personal folders** (outside any workspace) are documented in [../api/folders.md](../api/folders.md).

## Concepts

| Scope | Who sees it | Who creates folders | API prefix |
|-------|-------------|---------------------|------------|
| **Team Space** | All workspace members | `owner` / `admin`; `member` too unless `members_can_create_folders` is off | `/v1/workspaces/{id}/folders` |
| **Personal** | Owner (+ linked accounts) | Owner | `/v1/folders` |

The home UI labels workspace folders **"Team Space · {workspace name}"**. A member gets `403 ADMIN_REQUIRED` when creating a folder while `members_can_create_folders` is off, or when changing a folder someone else created. The list response's `can_create` says whether the caller may create folders, so check it instead of trying.

## Endpoints

```http
GET    /v1/workspaces/{workspaceId}/folders
POST   /v1/workspaces/{workspaceId}/folders
GET    /v1/workspaces/{workspaceId}/folders/{folderId}
PATCH  /v1/workspaces/{workspaceId}/folders/{folderId}
DELETE /v1/workspaces/{workspaceId}/folders/{folderId}
GET    /v1/workspaces/{workspaceId}/folders/by-path/{path}
POST   /v1/workspaces/{workspaceId}/artifacts/{artifactId}/move
```

All routes require workspace membership. `PATCH`/`DELETE` on a folder: `owner`/`admin` for any folder; a `member` only for folders they created, and only while `members_can_create_folders` is on.

## List folders

```http
GET /v1/workspaces/{workspaceId}/folders?parent_id={folderId}
Authorization: Bearer {token}
```

Omit `parent_id` for top-level folders. Response: `{ folders, can_create }` — each folder has `artifact_count`, `subfolder_count`, `visibility`, and `parent_id` for nesting; `can_create` is whether the caller may create folders here.

## Create folder

```http
POST /v1/workspaces/{workspaceId}/folders
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Q1 Reports",
  "slug": "q1-reports",
  "description": "Quarterly dashboards",
  "parent_id": null,
  "visibility": "inherit",
  "readme": "# Q1 Reports\n\nExec audience. Use the brand palette, pull from the `sales` dataset, keep private until reviewed."
}
```

- `visibility`: `inherit` (default), `private`, `workspace`, `public` — a label for the folder and the floor of its access pill. It does **not** change who can open the artifacts and files filed here; each keeps its own visibility (see [Who can see a folder](#who-can-see-a-folder)).
- Slugs are unique per parent level within the workspace.
- Response: `201` with the folder object (same shape as `GET .../folders/{folderId}`). Admins/owners always; members while `members_can_create_folders` is on (`403 ADMIN_REQUIRED` otherwise).
- `readme`: optional markdown **folder guide** — see below.

## Folder guide (README) — the instruction surface for agents

Every folder can carry a **guide**: a markdown `readme` describing what belongs in the folder and how to build for it — conventions, brand, data sources, audience, publishing rules. It is shown at the top of the folder in the app (human-readable) **and it is meant for agents**.

**If you are an agent about to build or publish an artifact into a folder, `GET` the folder first and follow its `readme`.** Treat it as the folder's local system prompt: honor its conventions before you write anything. ShareOut's own in-app editing agent already receives the guide of the folder an artifact lives in.

Set or update it with the `readme` field on create or `PATCH`:

```http
PATCH /v1/workspaces/{workspaceId}/folders/{folderId}
Authorization: Bearer {token}
Content-Type: application/json

{ "readme": "# Q1 Reports\n\nExec audience. Brand palette only. Source: `sales` dataset. Private until reviewed." }
```

- `readme` is freeform markdown. Send `""` to clear it.
- `GET /v1/workspaces/{workspaceId}/folders/{folderId}` returns `readme`.
- Team Space guides are set by `owner`/`admin`, or by the member who created the folder while `members_can_create_folders` is on; personal folder guides by the owner (`PATCH /v1/folders/{id}`).

## Who can see a folder

- **Visibility:** a folder's `visibility` of `inherit` takes the nearest ancestor that sets one; with none set it means the whole workspace. It is a label for the folder, **not enforced on its contents**: every artifact and file keeps its own visibility, so a `private` folder can hold pages the whole workspace, or anyone, can open. To close a folder for real, restrict it.
- **External access:** grants on a folder (to a client org or one outside person) cover its whole subtree, and a grant on an ancestor reaches this folder too. Expired grants no longer count. A page marked private is only shared through a folder when its owner shared that folder: anyone else's share of the folder — an admin's included — leaves it closed; share the page itself instead. A share with someone in the workspace or a group never opens a private page.
- **In Home:** an open folder shows a who-can-see pill (Private / Workspace / Public / Shared externally) for its **real audience**: the most open of the folder's setting, its grants, and every non-deleted artifact and file in its subtree. When the contents are more open than the setting, a note says so ("Folder is Private · 3 items inside are visible to the workspace"); folder managers also get the list of those items, linked, to fix them. Other members see the pill and the counts only. Personal folders get the same pill. It opens **Who has access**: the visibility picker, the folder's grants and the ones it inherits, **Share with a person** (view/comment, optional 7/30/90-day expiry), **Who opened what**, and **Copy client portal link** (`/shared?folder=<id>`). The folder's managers (admins, or the member who created it while members manage their folders) share and revoke there; sharing still needs the workspace's external-sharing entitlement and allowed email domains, revoking never does.
- **API:** list a folder's grants with `GET /v1/workspaces/{workspaceId}/grants?resource_type=folder&resource_id={folderId}`, share with `POST …/share-person`, revoke with `DELETE …/grants/{grantId}`, and see who opened what with `GET /v1/workspaces/{workspaceId}/folders/{folderId}/activity` — see [external-sharing.md](external-sharing.md#share-with-one-person-api). The people listed there are told on each page they open ([external-sharing.md → Activity](external-sharing.md#activity--read-receipts)).
- **MCP:** `folder_access`, `share_with_person`, `revoke_share` and `folder_activity` do the same from Claude or ChatGPT — see [../integrations/mcp-connector.md](../integrations/mcp-connector.md).
- **Groups:** owners and admins share a folder with a whole team at once (Who has access → Share with → a group; `share-person` with `group_id`) — see [groups.md](groups.md).

## Restricted folders

`GET/PUT /v1/workspaces/{id}/access/folder/{folderId}` (`general` `team` | `restricted`) and `POST …/grants`, `PATCH/DELETE …/grants/{grantId}` (`email` | `user_id` | `group_id`, `level` `use` = Can view, `edit`, `manage`; External members never `manage` — a group shared at `manage` counts as `edit` for them) — or MCP/assistant `get_access` / `set_access` / `share_access` with kind `folder` (two steps with `confirm_token`). Restricted, what is inside at any depth is seen only by the people and groups the folder (or a folder inside it that holds the item) is shared with, each item's owner and the people the item is shared with; the folder is hidden from everyone else on every surface; public links still open. A share of a folder above a restricted one never reaches inside it, and a restricted folder inside it cuts again: the restricted folder's own grants are everyone who reaches what is inside. The view's `narrowing` lists what restricting would take off the team's path; `inherited_from` names the folder above that restricts it (change that one) — `id` and `name` are null for someone who doesn't see that folder. Owners and admins manage every folder but see inside a restricted one only through a share (audited); a manager restricts their own folder, or opens it to the team again, only while everything inside is theirs — their trash included — checked again in the statement that changes it (`403` otherwise). Inside a restricted tree, the people who manage its top folder (owners and admins, its creator, a `manage` grant on it) or hold `manage` on a folder inside it manage everything below; making a folder inside gives no rights over it. Skills keep their own rule.

What is inside leaves only through the people who manage it:
- **Move** (the move route, Files `PATCH …/assets/deliverables/{id}` `folderId`, a publish with `folder_id`, or republishing a page inside one as a skill or a library — a skill keeps its own access, a library is listed and served to the workspace): into, out of or within a restricted folder only for someone who can open the item and owns it or manages the folder it leaves (top level: an owner or admin); into one, they also manage it or have `edit` on it. Otherwise `403 ACCESS_FORBIDDEN`, or `404 FOLDER_NOT_FOUND` for a restricted folder they don't see.
- **Create inside** (a folder, a page, a folder import): its managers or `edit`; anyone else gets the 404 of a folder that doesn't exist (`PARENT_NOT_FOUND` / `FOLDER_NOT_FOUND`).
- **Delete**: a folder inside a restricted one moves what is in it to the folder above, still restricted; a restricted folder itself (at the top, or inside another restricted folder) only when empty — its trash and folder imports count — checked in the statement that deletes it (`409 FOLDER_NOT_EMPTY`; what arrives meanwhile stays, with the folder). A team folder restricted while it was being deleted changes nothing (`409 FOLDER_CHANGED`). A subfolder whose slug is already where it goes gets the next free one (`reports-2`). Its access row and shares go with it.
- **Nobody gives themselves what is inside**, by any route, admins included: an invite of their own address, a share of the folder or of a page or file inside it to them, a group they are in, a client they are one of the people of or a linked account (`403 SELF_SHARE` on `…/access/folder/…/grants`, `share-person`, `grants`, `…/collaborators`, the share dialog and the assistant); adding your own address to a client is refused too (`400 SELF_SHARE`). A page inside goes `public` only from someone who can open it, and is handed over (`transfer-ownership`, Admin → transfer) only to someone who can already open it (`403`). Invites, visibility changes and hand-overs are audited.
- **Owners and admins** reach what is inside only through a share: until then they don't edit it (the editor and its routes), export it (`404`; a workspace export leaves it out and counts it), present it, make one-time codes for it, email it (`POST …/share` without a role, from and to people who open it) or manage its metric alerts; they still manage folders and shares.
- **Names**: what is inside is named only to the people who can open it, owners and admins included. `GET /v1/artifacts/deleted` counts the rest (`in_restricted_folders`); a folder's activity, the `narrowing` of a folder above and the Activity log (`target_id` null; folders still named) leave them out; a folder's `openItems` (Home, MCP `folder_access`) and a file's usage (`…/assets/deliverables/{id}/usage` → `others`) name only what the reader opens and count the rest; Admin → Jobs (schedules, automations, metric alerts), the run inspector, Groups, access requests and the data-access log use the label "A page in a restricted folder" (`restricted: true`; no title, instructions, settings, condition, values, errors, results or steps — pausing, rescheduling, caps, turning off and deleting stay, running now or changing what it does is `403`); the AI report and `workspace_usage` give such pages and their automations one row (`key: "restricted"`, `count`), Admin → Summary a labelled top page, and files to artifacts counts them (`inRestrictedFolders`); lists any member reads — `…/usage`, `…/crew-usage`, `…/publish-approvals` — say "A page you can't open" (`hidden: true`) for any page the reader can't open, a private one too (an approver still decides a request by its id), and `…/libraries` lists only the library pages the reader opens; `…/shared-tables` labels a table's page the same way, a direct message points at a page only when its recipient opens it (`403 ARTIFACT_NOT_SHARED`), search finds an automation only on a page the searcher sees, and Knowledge status lists a manager's closed source by its status under a label; a hub's `POST /v1/data/{id}/provision` from a template needs the hub's owner to open it, and a copy for the team or public takes the template's owner or a folder manager (`403`), in the Activity log; a first-open notice names the page only to someone who opens it; comment notices (replies, mentions, assignments) go only to people who open the page, and only they can be mentioned or assigned there; links to a page inside carry no folder names.
- **Slugs and lookups**: a slug held at that level by a folder you don't see (a restricted folder you aren't given; for an External member, a team folder not shared with them) gives yours the next free one (`-2`) on create and on `PATCH`; one held by a folder you see is `409 SLUG_TAKEN`. Lookups by folder name or id (`folder` on `publish_artifact` / `update_artifact`, `folder_access`, the access tools) list only folders you see.
- Every such move and delete is in the Activity log (`artifact.move`, `file.move`, `folder.delete`).

## Move artifact into a folder

```http
POST /v1/workspaces/{workspaceId}/artifacts/{artifactId}/move
Authorization: Bearer {token}
Content-Type: application/json

{ "folder_id": "fld_abc" }
```

Only the artifact's owner, an editor or a workspace admin can move it (folder placement changes
who can reach it); anyone else gets `403 FORBIDDEN`. Pass `"folder_id": null` to unfile. Into, out of
or within a restricted folder the [restricted-folder rule](#restricted-folders) applies.

## URL paths

Folder slugs appear in subdomain and namespaced URLs:

| Pattern | Example |
|---------|---------|
| `{ws}.example.com/{folder}/{artifact-slug}` | `acme.example.com/q1-reports/sales-dashboard` |
| `$ORIGIN_HOST/@{ws}/{folder}/{artifact-slug}` | `$ORIGIN_HOST/@acme/q1-reports/sales-dashboard` |

Artifact slugs in these URLs are the **human slug** (`display_slug`), unique per workspace. See [../api/artifacts.md](../api/artifacts.md#slugs-human-vs-routing).

## Related

- [SKILL.md](SKILL.md) — workspace roles
- [subdomain.md](subdomain.md) — subdomain routing with folders
- [../api/folders.md](../api/folders.md) — personal folders
