# Workspace Shared Tables

Workspace shared tables let one artifact expose a table to **every artifact in the same workspace** — so a form collects data in one artifact and a dashboard reads it in another. The table stays **owned by, and stored in, the artifact that created it**; sharing is an opt-in grant, not a copy.

Load [SKILL.md](SKILL.md) first. For the base (artifact-private) table API, read [../sdk/table.md](../sdk/table.md) — the shared API mirrors it exactly.

## Mental Model

| | Private table | Shared table |
| --- | --- | --- |
| SDK | `so.table('leads')` | `so.workspace.table('leads')` |
| Visible to | Only this artifact | Every artifact in the workspace |
| Stored in | This artifact's mini-store | The **owner** artifact's mini-store (unchanged) |
| Default | — | **Private** until the owner shares it |
| Who can write | This artifact | Owner always; others only if shared **read/write** |

A table is **private by default**, even inside a workspace. Nothing is shared until the owning artifact opts in. Sharing is reversible — unshare and the table is invisible to the workspace again.

## Access Levels

| Access | Other artifacts can read | Other artifacts can write | Use for |
| --- | --- | --- | --- |
| `read` (default) | ✓ | | A form/intake artifact owns the data; dashboards read it |
| `readwrite` | ✓ | ✓ | A shared pool several artifacts contribute to (e.g. `tasks`) |

The **owner artifact always has full read/write** to its own table — the access level only governs what *other* artifacts get.

## Share A Table (owner action)

Only the **artifact owner** can share one of its tables. The shared name is unique per workspace (defaults to the table name; pick another with `as` if it collides). Shared names follow the table-name rule: letter first, then letters, digits, or `_` (max 64) — hyphens return `400 Invalid shared name`.

```js
const so = await ShareOut.create();

// Expose this artifact's "leads" table to the workspace, read-only.
await so.workspace.shareTable('leads', { access: 'read' });

// Or share under a different workspace-wide name, read/write.
await so.workspace.shareTable('tasks', { as: 'team_tasks', access: 'readwrite' });
```

REST equivalent (owner token):

```http
POST /v1/data/{artifactId}/workspace/_share
Authorization: Bearer {token}
Content-Type: application/json

{ "table": "leads", "as": "leads", "access": "read" }
```

Stop sharing:

```js
await so.workspace.unshareTable('leads');
```

## Read / Write A Shared Table (any member artifact)

Any artifact in the same workspace reaches a shared table by its shared name. Same methods as `so.table()` — `insert`, `find`, `findOne`, `update`, `count`, `distinct`:

```js
const so = await ShareOut.create();
const leads = so.workspace.table('leads');

// Read (allowed for read and readwrite grants)
const recent = await leads.find({ status: 'new' }).sort('createdAt', 'desc').limit(20).exec();
const total  = await leads.count();

// Write (only when the owner shared it as readwrite; otherwise 403 FORBIDDEN)
await leads.insert({ name: 'Ana', email: 'ana@example.com', status: 'new' });
```

Writing to a `read`-only shared table returns `403 FORBIDDEN`. Writes land in the **owner artifact's** store, exactly as if the owner wrote them.

## Who Can Use A Table

Each shared table has the same "Who has access" settings as any shared object (Data → **Tables** → **Who has access**):

- **General access**: everyone in the team — at **Can use** (read it from their pages) or **Can edit** (also write to it) — or **only the people and groups chosen**. A table starts as everyone in the team at the mode its page shared it with (`read` = Can use, `readwrite` = Can edit), as before.
- **People and groups** at Can use, Can edit or **Can manage** (also choose who has it). The owner of the page that shares it, and workspace owners and admins, always manage it. Writes also need the page to share it `readwrite`: a `read` share is read-only for everyone (`read_only: true` on its access).
- **External members never read shared tables** (nor a page they wrote), and a table is never shared with one (`400`).
- **A page reads a table only when the person viewing *and* everyone who wrote the page can** (its owner and every version's author). Otherwise the table is missing for that viewer — `404` like a table that doesn't exist, missing from `_shares` — or, when the viewer could read it but someone who wrote the page can't, `403 FORBIDDEN` saying so. Writing needs Can edit for both, else `403`.
- The Tables list (`GET …/shared-tables`), the search palette and a catalog metric over the table follow the same rule; a metric over a table you can't read is missing from your catalog, and running one answers `403 SHARED_TABLE_FORBIDDEN`.
- **The page that shares a restricted table follows it too.** Its own table routes (`/v1/data/{id}/tables/{name}*`, batches, exports, the table list), what its viewer gets up front, its visitor AI, the assistant's `read_artifact`, the visual table editor and alert/watch values need the table: the page's owner and workspace owners/admins always, anyone else only when it is shared with them (`404` like a missing table), and the page reads it only while everyone who wrote it can (`403`). Writing needs Can edit: someone who only reads it gets `403` saying so.
- **Everything that acts for someone follows the same rule, for that person.** A page's AI task reads and writes as its owner (`table_query`, `table_schema`, `table_insert`, `table_update`, `workspace_data_read`); the assistant's `add_table_row`, `update_table_row`, `delete_table_row` check the person asking before proposing and again when the change runs, and name only the tables they may read (a collaborator whose role on the page is owner is checked as themselves: only the page's owner, under any linked account, counts as its owner; `ask_crew` is the page owner's only); materializing into a page table checks the person asking (page code: also every author), and `materialize` / `query_snapshot` jobs check their creator when saved and on every run. Nothing is written or counted before the check.
- **Alert and watch values** over such a table show only to people who may read it (and open the page); everyone else sees the alert's name and settings, marked restricted, and not whether it triggered. Creating or changing one, and defining or changing a metric (`PUT /v1/metric-alerts/definitions`, a publish's `shareout/metrics` block), needs every such table the metric reads, before and after the change; pointing a metric other people's alerts follow at such a table is the page owner's or an admin's. Every value an alert stores is judged by the tables it was read from, whatever its metric reads later. When such an alert fires, only recipient people who may see its values hear of it (a Slack DM only through a Slack connection); every other address, channel, group or webhook receives nothing, and the alert's reads name them in `withheld` to admins and to a creator who owns the page (any other creator gets `restricted_data: true`, whoever it sends to). Running it for someone its values aren't for answers at once; the metric list and the page's sources name a metric over such a table to them, nothing more ([metric alerts](../api/metric-alerts.md)).
- **Its row count and checks** follow the same rule: the visual editor's binding preview reads it like a missing table for someone it isn't shared with, and the page's test results show its contract checks to them as `restricted`, with the run's counts and status taken from its other checks ([tests](../api/tests.md#api)).
- **Capture renders never read a restricted table** — scheduled PDFs, CSVs, email HTML and Slack snapshots, `send_pdf`/`send_snapshot`, thumbnails — on any page. A reader, or an admin with no role on the page, can't schedule a rendered report of a page that shares one (`403`, "This page shares a table only some people can read…"), and only the page's owner and the people added to it as editors (collaborators) send its HTML or other content to other people, by report or by alert: edit access through a share, a group or a folder isn't enough; plain emails and links still work.
- **A capture reads shared tables as its page's widest audience would.** A page anyone outside the team can open — anyone with the link on a public page, a collaborator from outside the workspace, a share on the page or its folders to a client, a guest, someone outside or an External member, or External members who see every team page — captures with no shared table (`403`, as those visitors get). A page only the team opens reads the tables everyone in the team may.
- **A thumbnail keeps the audience it was captured for.** One captured while only the team could open the page (it may show tables everyone in the team reads) is served at `/t/{id}` only to members of the workspace's team and the page's owner — privately, never cached — and is missing (`404`) for anyone else, however the page later opens outside the team. Its next capture (a publish, `POST /v1/artifacts/{id}/screenshot`, a verify run) is made for the wider audience, and the first time someone outside the team asks for it the page is captured again in the background (once an hour at most per page). A thumbnail captured before this mark counts as the team's. Uploaded images are marked as uploads and served as before, and never captured over. On a page with an `access_policy`, `/t/{id}` (captured or uploaded) answers only people the policy doesn't limit, never cached, and `404` to anyone else.
- **Unsharing a table restricted to chosen people** answers `409 CONFLICT` (`404` to someone who can't read it): someone who manages it first sets Who has access to everyone in the team — the panel's confirm, `set_access`'s preview and the assistant's card list the people who gain it (`gains_if_team` on its access, for managers), and the activity log records them — then it can be unshared. Pointing its shared name at another of the page's tables (`POST …/_share` with another `table`) waits the same way. Unsharing never drops a restricted setting on its own; unsharing a table for everyone in the team forgets its shares. From any page, unsharing a name you can't read answers `404`, like a name nobody shares; one you can read that another page shares answers `403`.
- **A table whose page was deleted for good** (30 days after deleting it) stays, with the same rules, while the workspace has live pages. A workspace owner or admin removes it with `DELETE /v1/workspaces/{workspaceId}/shared-tables/{name}` (`409 PAGE_EXISTS` while its page exists; not callable with `unshareTable`): its rows are deleted within the hour and can't be brought back.
- **One name per restricted table.** While a table is shared with chosen people only, sharing the same table again under another name (`POST …/_share` with a new `as`, or another of the page's names pointed at it) answers `409 CONFLICT` — naming the existing share to someone who can read it, otherwise the answer a name already in use gets — and setting a table to chosen people only while its page also shares the same table under another name answers `409` (stop sharing the other name first). Tables everyone in the team uses can have several names, as before.
- **API.** `GET/PUT /v1/workspaces/{id}/access/shared_table/{tableIdOrName}` (`general`, `general_level` `use` | `edit`), `POST …/grants`, `PATCH/DELETE …/grants/{grantId}`. MCP and the assistant: `get_access`, `set_access`, `share_access` with `kind: "shared_table"` and the table's shared name (changes take a `confirm_token`). Every change is in the activity log (`shared_table.access.*`).

## Discover What's Shared

List the tables shared into the workspace that you can read (any member):

```http
GET /v1/workspaces/{workspaceId}/shared-tables
Authorization: Bearer {token}
```

```json
{
  "viewerRole": "member",
  "sharedTables": [
    { "id": "wst_…", "sharedName": "leads", "access": "read", "ownerArtifactId": "art_…", "ownerName": "Lead Form", "ownerSlug": "lead-form", "sourceTable": "leads",
      "general": "team", "generalLevel": "use", "myLevel": "use", "canManage": false }
  ]
}
```

In the workspace **Home**, members see these under **Data → Tables**, each with its **Who has access**.

## Roles

| Action | Owner of the source artifact | Other workspace member |
| --- | --- | --- |
| Share a table | ✓ (its own tables) | |
| Unshare a table | ✓ (its own tables; also an editor of that artifact, or a workspace owner/admin — a table restricted to chosen people goes back to the team first) | |
| Read a shared table from an artifact | ✓ | ✓ (Can use: everyone in the team unless the table is restricted) |
| Write a `readwrite` shared table from an artifact | ✓ | ✓ (Can edit) |
| List the workspace's shared tables | ✓ | ✓ (the ones they can read) |
| Choose who can use a table | ✓ | with Can manage (and workspace owners/admins) |

## Limits & Notes

- **Workspace required.** Personal artifacts (no workspace) cannot share or read shared tables — the call returns `403`.
- **Row-level access policy is not applied** to a shared table: it is exposed to the workspace as a unit, not filtered per viewer. Don't share a table whose rows are meant to be viewer-scoped.
- **Same-workspace only.** Artifacts in other workspaces never see a workspace's shared tables.
