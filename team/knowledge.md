# Workspace Knowledge

**Knowledge** is a per-workspace library of what your workspace knows. It reads your published pages and distills each one into a short markdown note — the key facts, numbers, topics and names a teammate would want — so the knowledge spread across hundreds of pages becomes something you can browse and search in one place.

Load [SKILL.md](SKILL.md) first.

## Overview

- **Opt-in and off by default.** A workspace without Knowledge works exactly as before.
- **Owner/admin only to turn on.** No tier requirement — `POST …/knowledge/enable` and `…/backfill` are gated on workspace role (owner/admin), returning `403 FORBIDDEN` for members without that role.
- **Members only.** External sharees get no Knowledge surface.
- **Your own content only.** Notes and search come from your workspace's published pages and Files — nothing from other workspaces, and only pages approved by moderation.

## Turn it on

Open a workspace and select **Knowledge** in the left navigation. An owner or admin sees **Turn on knowledge**. Members without admin rights see a note asking an admin to turn it on.

Once on, the lens is empty until pages are learned:

- **Learn from existing pages** — owner/admin queues up to the **200 most recent** live pages in one click, then one durable background run (a `KNOWLEDGE_INGEST` Workflow in `distill` mode, `startDistillDrain`) learns the whole queue in retried steps; a progress bar tracks it (`GET …/knowledge/status`). Clicking again while it runs joins the same run. An instance without Workflows falls back to one bounded pass (≤10 pages) and leaves the rest to the hourly cycle.
- **Let it grow** — every page you publish from now on is learned automatically.

```http
POST /v1/workspaces/{workspaceId}/knowledge/enable
Authorization: Bearer {token}
Content-Type: application/json

{ "enabled": true }
```

```http
POST /v1/workspaces/{workspaceId}/knowledge/backfill
Authorization: Bearer {token}
```

## How learning works

Learning runs in the background on an hourly cycle:

1. **You publish a page.** The page is queued for learning. Queuing is content-aware — editing and re-publishing the same page many times still results in one learn task, and re-publishing identical content does not re-learn.
2. **The learner digests it, usually within the hour.** It reads the page's text, name, description and tags, and writes a short digest note with a title, topics, named entities and concrete facts.
3. **The digest is indexed for search.** Each note is embedded so agents can find it by meaning, not just exact words.

Pages that are not approved by moderation, and pages that have been **forgotten**, are skipped.

### Nightly consolidation

After digests land, a **nightly consolidator** merges them into richer notes:

- **Overview** (`index.md`) — auto-written trunk summarizing how many pages are learned and the top topics.
- **Topic pages** — facts gathered by subject under `topics/`.
- **Entity pages** — clients, products, and people under `entities/` (with alias dedup so "Acme" and "Acme Corp" collapse).

The consolidator reuses the same caps and tombstones as the learner — hand-edited or pinned notes are never overwritten.

### Guidance (house rules)

The **Guidance** branch in the Knowledge tree holds your team's manual context files — voice, style, conventions — the same markdown that used to live under Admin → Intelligence. Members read; admins write. The workspace assistant and `GET /v1/skill` both inject the entry guidance file as ambient context.

Manage Guidance from the Knowledge lens (not a separate admin tab). REST routes stay at `/v1/workspaces/{id}/context*` — see [workspace-context.md](workspace-context.md).

### Your controls

On any note's detail view:

- **Edit** — rewrite by hand; the learner will **never overwrite** a hand-edited note.
- **Pin** — mark a note to keep (same protection as editing).
- **Forget** (owner/admin) — remove a note and stop that page from being re-learned.

## Browsing Knowledge

The **Knowledge** lens opens in a **tree** view by default — Overview, Topics, Entities, Pages (digests), Decisions, and Guidance. Select a node to read it in the detail pane. Switch to **Table** for a dense sortable list (KPI strip, search, kind filter).

**Learn from existing pages** shows a progress bar while the on-demand distill run works (`GET /knowledge/status` — `queued`, `processed`, `total`, `running`).

| Hash | Opens |
| --- | --- |
| `#l/knowledge` | Knowledge list |
| `#l/knowledge/{path}` | A specific note (e.g. `#l/knowledge/artifacts/art_5d2e74a1.md`) |

## Search what the workspace knows (agents)

Once Knowledge is on, every **File** in the workspace (Assets: PDF, DOCX, legacy Word DOC, XLSX, PPTX, CSV, TXT/MD, images) and every **published page** is read in the background and split into cited passages. Nobody has to do anything — new uploads, new file versions and re-publishes are picked up automatically, and deleted files drop out.

One call returns the passages that answer a question, each with a citation:

```http
GET /v1/workspaces/{workspaceId}/knowledge/search?q=renewal+date+for+Acme&limit=5
Authorization: Bearer {token}
```

```json
{
  "query": "renewal date for Acme",
  "mode": "hybrid",
  "hits": [
    {
      "id": "dlv_8f2c…:3",
      "text": "The agreement renews on 1 May 2027 unless…",
      "locator": "Term and renewal",
      "score": 0.0325,
      "source": { "kind": "asset", "id": "dlv_8f2c…", "title": "Acme MSA.pdf", "url": null },
      "cite": "Acme MSA.pdf — Term and renewal"
    }
  ]
}
```

- Passages are cut at 700 characters; add `&full=1` for whole passages. `limit` defaults to 10 (max 30).
- Add `&format=md` to get compact markdown (`[1] cite (kind id, url)` + passage) ready to drop into an LLM prompt.
- **Quote `cite` when you answer** so the reader can find the source. Pages include a `url`; Files are identified by `source.id`.
- `mode` is `hybrid` (meaning + keywords) when the instance has embeddings configured, else `keyword`.
- Results only include what the caller may see: another member's private page or File never appears.
- `409 KNOWLEDGE_DISABLED` means Knowledge is off — the `hint` says how an admin turns it on.

Check coverage — what has been learned and what couldn't be read:

```http
GET /v1/workspaces/{workspaceId}/knowledge/sources?limit=50
```

Returns `counts` by status (`ready`, `processing`, `unsupported`, `failed`), the total `chunks`, and the most recently updated `sources` with their `error` when one couldn't be read. `POST …/knowledge/backfill` also queues every existing page and File not yet learned at its current version — `corpus` is how many started, `corpusRemaining` how many are left (call it again to continue; up to 300 per call).

## Explore the knowledge graph (agents)

While learning, Knowledge also reads every passage for the **things the workspace is about**: clients, people, products, projects, campaigns, contracts, and more. It records them as **entities**, how they connect as **relations** (`client_of`, `works_for`, `part_of`…), and concrete values as **facts** (budgets, dates, statuses). Every item keeps the exact quote and source it came from.

- The same thing named differently across files is merged: "Acme Inc.", "ACME" and "Acme, S.A." become one entity.
- When a file changes, its old evidence is replaced. When it's deleted, its evidence goes away.

The calls, from broad to specific:

```http
GET /v1/workspaces/{workspaceId}/knowledge/entities?type=Organization&q=acme&limit=20
```

Returns `types` (each entity type with its count) and `entities`, most-mentioned first. Each entity has `id`, `type`, `name`, `aliases`, `status`, `mentions` and up to five `sources`. `status` is `confirmed` when the workspace team confirmed or added it, else `draft`; `&status=confirmed|draft` filters by it. `type`, `q` and `status` all narrow the list on the server, and it pages: `next_offset` is where the next page starts (`&offset=`, `null` at the end), so every thing of a type can be listed, not only the first `limit` (1–100, default 50). `name` and `aliases` are only names that appear in a source you can open, and `q` matches only those — the same holds for the `other` entity in `relations` and for `graph` nodes.

```http
GET /v1/workspaces/{workspaceId}/knowledge/entities/{entityId}?format=md
```

Returns one entity: its `facts` (each with a `quote` and `source`; a fact the team stated has `source: null` and `status: confirmed`), its `relations` (`direction` `out`/`in`, plus the `other` entity, and `qualifiers`: the details on that connection itself — `revision`, `date`, a role — each with its `quote` and `source`, [below](#details-on-a-connection)), and quoted `mentions` with a `cite`. `format=md` gives a compact briefing ready for an LLM prompt.

When the team described what each thing of the entity's type has ([below](#describe-your-types-what-each-thing-has)), it also returns `layout`: `properties` in the team's order, each with `name`, `key`, `kind`, `target`, `required`, `count`, `missing` and its `facts` (a value) or `connections` (a reference or collection, out of this entity; a reference with two has `too_many: true`); `missing` (the required names nothing fills); and `other` (`facts` and `connections` the type does not describe). `layout` is `null` for a type with no properties. `views` lists the saved views for its type ([saved views](#saved-views-owners-and-admins-define-everyone-runs)). Everything follows what you can open: a value or link learned only from a source hidden from you counts as missing.

`origin` names the connected systems' lists the entity comes from — `[{ title, updated_at }]`, e.g. `{ "title": "hr-system · People", "updated_at": "2026-11-26T04:01:00Z" }` (when what that list taught last changed) — and is `null` when only files, pages or the team say so. Such an entity stays `status: draft` (nobody on the team confirmed it, and it goes away when the connector stops teaching it), but it is the system's record, not something Knowledge proposed: say where it comes from ("from hr-system · People") rather than asking the team to confirm it. `format=md` says the same in one line.

```http
GET /v1/workspaces/{workspaceId}/knowledge/graph?focus={entityId}&depth=1&limit=100
```

Returns `nodes` and `edges` for drawing or walking the graph: the neighbourhood around `focus` (`depth` 1–3), or what the team confirmed and then the workspace's most-mentioned entities when no focus is given (`limit` up to 300). Add `lean=1` for only what drawing needs — nodes `{ id, type, name, status, mentions }`, edges `{ from, to, type, status }`; without `focus` that is the whole company as one network (the canvas's Red): `limit` things (1000 by default, up to 2000), picked in this order: what the team confirmed, both ends of the connections it confirmed that the caller may see, the most mentioned. It also returns `shown`, `capped` and `total` (how many the caller could see in all; `null` for External members). `asOf=YYYY-MM` draws it as it was at the end of that month (`asOfCapped: true` when more changed since than one read holds); an edge the team made in the last 7 days carries `since`. Same visibility as every other read. The Red opens this network grouped — each process (or hub) one bubble with how many things it holds, one line between two groups; a click, a search pick, a link to a thing or going to a process opens its group, **Expandir todo / Expand all** opens them all — all in the browser: the read is the same, and so are its counts (only what the caller may see).

How to use it:

- **Answering about a client or project:** find it with `entities?q=`, then read `entities/{id}?format=md` and cite the quotes.
- **Need passages, not structure:** use `search`.
- **Visibility:** the graph follows the same rule as search. A learned entity, fact or connection only appears if you can see at least one source behind it — a File or page you can open, or a connector list from a data source you can use. What the team confirmed is the workspace's own: every member sees it, under the name and aliases the team gave it — except what came from a data source you can't use. That stays with the people who can use the data source, even after Knowledge stops learning from it: you see such a thing only through files and pages you can open, under the names they use, without the team's description or aliases. The team's own words on a thing (name, aliases, description, facts it typed, connections it made or confirmed) need every data source they came from — a second data source listing the same record later doesn't widen them. A data source that was deleted still counts for owners and admins, so they can find and discard what came from it. Counts and pages (`types`, `counts`, `next_offset`) cover only what you can see — never someone else's private pages or files.
- **Gaps:** extraction needs Workers AI on the instance. Without it, Knowledge still searches but the graph stays empty.

## Shape what Knowledge learns (owners and admins)

The team can correct the graph and teach the learner. Whatever an owner or admin confirms, creates, renames, merges or connects becomes the team's (`status: confirmed`) and **survives every re-learn**: a re-learn only adds evidence to it. An edit by hand keeps who sees each thing: one everybody already sees becomes the team's with it, any other stays `draft` for the people who saw it, with its new text. That goes for facts, names, details, connections and a page's list turned into a section. Confirming a thing (`"confirm": true`, or the review of several) is what shows it to everyone: say so first. One everyone already reads keeps the name and text they read. What they discard is **never learned again** until restored. Before every file, the learner reads the team's types, glossary, rules, discards and confirmed names, team decisions first.

On the **Conocimiento / Knowledge** map: confirmed items are solid, proposals dashed. Admins confirm or discard in the side panel, drag a node's **+** onto another to connect, drop a node on another to merge, and double-click empty space to create. The **Rules** view holds the team's types, glossary, rules and the discarded list.

The same from the API (all under `/v1/workspaces/{workspaceId}/knowledge/`; writes are owner/admin, `403` for members):

```http
POST   entities                  {"name": "Hivoltely", "type": "Organization", "aliases": ["HV"]}
PATCH  entities/{id}             {"name": "Hivoltely Lab", "type": "Laboratory"}   or   {"confirm": true}
DELETE entities/{id}?reason=noint                     # noint | wrong | notent | dup
POST   entities/{id}/merge       {"into": "{keptId}"}
POST   entities/{id}/facts       {"predicate": "revision", "value": "Rev. 06"}
POST   relations                 {"from": "{id}", "type": "client of", "to": "{id}"}
POST   relations/{id}/confirm    ·  DELETE relations/{id}?reason=wrong
POST   relations/{id}/replace    {"to": "{id}"}   # or null; one change, answer's "undo" takes it back
GET    relations/{id}/qualifiers                  # the connection with its details (every member)
POST   relations/{id}/qualifiers {"key": "revision", "value": "2"}
POST   relations/{id}/qualifiers/{qid}/confirm    ·  DELETE relations/{id}/qualifiers/{qid}
POST   facts/{id}/confirm        {"show": true}?   ·  DELETE facts/{id}
GET    schema                    ·  PUT schema {"teamOnly": true}
PUT    schema/types/{type}       {"description": "…", "ignored": false, "properties": [ … ]}   ·  DELETE schema/types/{type}
PUT    schema/connections/{name} {"inverse": "elaborado por", "synonyms": ["redactó"], "from": ["Persona"], "to": ["Documento"]}   ·  DELETE schema/connections/{name}
GET    gaps?type=&property=&problem=&limit=&offset=
GET    rules                     ·  POST rules {"kind": "rule", "text": "…"} or {"kind": "glossary", "term": "SSA", "text": "…"}
DELETE rules/{id}
GET    discarded                 ·  POST discarded/restore {"kind": "entity", "key": "…"}     # kind: entity | relation | fact | qualifier
GET    history?entity={id}       ·  POST history/{entryId}/undo                # an entry with "undoable": true
DELETE history/{entryId}/text                     # erase for good the text that entry keeps: ask the person first
```

- **Text is never cut.** One over its limit (name 120, description 2000, fact value 200, rule 500) is `400` with `reason: "too_long"`, `param`, `limit` and `length`, and nothing is saved: shorten it with the person, don't trim it yourself.
- **Editing a description someone wrote:** read `entities/{id}`, send `descriptionVersion` (its `entity.descriptionVersion`) with your `description`. If it changed since, `409` with `reason: "description_changed"` and `current: { description, descriptionVersion }`: show both texts, ask which one stays, send again with the new version.
- **Confirming a thing:** send `{"confirm": true, "show": false}` first. `409` with `reason: "shows_more"` lists in `shows` what everyone (`to: everyone`) or whoever can use its data source (`to: source`) would read (only where Knowledge's new look is on; elsewhere it confirms at once): tell the person that, and after a yes send `{"confirm": true, "show": true}`. MCP `knowledge_edit_entity` confirm sends `show: false` by itself.
- **More people would read it:** confirming a fact, a connection or a connection's detail only some people read is `409` with `reason: "shows_more"`, nothing changed: tell the person that everyone who sees the thing (or both ends), now or later, will read it, and after a yes send `{"show": true}` with the same call (MCP and assistant: `show`). The same goes for connecting, `replace`, lanes, places, the map's proposals and an ask's answer when they keep such a connection. A detail added to a connection is read by whoever reads the connection. A merge that would do the same is `409` too, and changes nothing: merge into the one everyone sees, or confirm it first.
- **Bringing text back:** a `history` entry with `before` keeps the description, facts and other names an update, merge or discard replaced; `POST history/{id}/undo` puts them back. On a discard (its id is `history` in `GET discarded`) the thing itself returns, without its connections, confirmed or not as it was. `back_for` on the entry says who will read it: `workspace` (everyone who uses Knowledge, External members included) or `same_readers`. Tell the person that and bring it back after a yes. `409` with `reason: "cannot_come_back"`: it can't return there, whatever the cause; offer them the text to copy. An entry `text.aside` is text from a thing nobody had confirmed, moved to the history when its sources changed. `409` with `reason: "name_unusable"` on a create or rename: pick another name; `discarded/restore` only lets Knowledge learn it again.
- **Erasing a kept text:** `DELETE history/{id}/text` removes it for good (what the thing says now stays). It can't be undone: say which text goes and do it only after a yes.
- A rename keeps the old name as an alias, so files that still use it land on the same entity.
- Creating or renaming onto a name another entity already goes by is `409 CONFLICT`, with a `suggestion` to merge instead.
- A learned fact that disagrees with the team's value is shown next to it, never in its place. Confirming a learned fact makes it the team's value.
- `GET schema` and `GET rules` are for every member; members get only the team's own types, the ones they can open. Counts, `discarded` and `history` are owner/admin.
- New rules apply to files learned from then on; `POST …/knowledge/reindex` re-learns older ones (owner/admin, costs AI usage).

### One language, one name per connection

Knowledge writes what it learns in the workspace's language (`GET /v1/workspaces/{id}/locale`;
admins set it): types, connections and data keys. Until an admin sets it, Knowledge uses the
language the workspace's people chose for themselves (the owner's first) or, if none did, its files'
(`GET cleanup` → `language.from`: `workspace`, `people`, `files` or `default`); a language set in
Settings always wins. A generic type (Person, Organization, Document,
Team, Location…) lands on the team's type for that kind of thing (Person → Persona, Document →
Documento SGI); with `teamOnly`, what none of the team's types fits is not kept. Every spelling and
language of one connection lands on one name (uses / usa / utiliza → `usa`; a link said from the
other end, "elaborado por", is kept the other way round as `elaboró`), and Knowledge reuses the
connection the workspace already has instead of adding a second name. Data keys are translated
when known (`effective_date` → `fecha_de_vigencia`, `client` → `cliente`) and otherwise kept as
said — never dropped for their language, never renamed into one the company map reads differently
(`job_title` stays `job_title`, not `position`); contact details and ids are never kept. A connector's plan is made in the workspace's language too.

**The vocabulary of connections** (owners and admins: `GET schema` → `connections`, `[]` for
members — its names come from every source, some a member may not open; `PUT|DELETE
schema/connections/{name}`): each connection's one name, its `inverse` (how it
reads from the other end), its `synonyms`, and optionally the types it goes `from` and `to`. While a
workspace has none, Knowledge learns new connections (in its language). Once it has one, Knowledge
keeps only those connections and counts what it found and could not keep (`connectionsNotKept`,
owners and admins): offer to add one only when the team wants it. A word that already belongs to
another connection is `409`: add it to that one instead. New words apply to what Knowledge learns
from then on; the tidy-up below joins the links already learned.

### Tidy up what it learned (owners and admins)

`GET cleanup` previews, in the workspace's language and changing nothing, what tidying up would do,
as `groups`, each with a stable `id`: `type` (things whose type is another language's, or another
name for one of the team's types, move to it — same-name entries are joined), `move` (a role kept as
a person moves to the team's role type and stays there on re-learns), `hide` (with `teamOnly`, a
kind none of the team's types fits is switched off), `connection` (one connection under several
names; `flip` when read the other way round), `vocabulary` (the connections left become the
vocabulary: from then on Knowledge drops every other connection it finds — apply it only when the
person asks for that, with `"keepOnlyListed": true` (MCP `keep_only_listed: true`); without it the
apply is refused. Cómo aprende leaves it unticked) and `key` (data keys translated, or learned ids and
personal data dropped — the team's own stay; a key in another language is never dropped). `language.mismatch` means most of what Knowledge learned
(`other` of the `total` kinds and connections it recognises) is in another language than the
workspace's: tell the person first — the groups put all of it in the workspace's language, which is
usually right (earlier learning defaulted to English); if the team works in the other language, an
admin changes Settings → Language and then previews again.

```http
GET  cleanup
POST cleanup  {"action": "apply", "groups": ["type:Person>Persona", "connection:utiliza>usa", "vocabulary"]}
POST cleanup  {"action": "undo", "run": "cln_…"}          # only the newest applied run
```

**With a person** (MCP `knowledge_cleanup`): show the preview in their words, ask which groups to
apply, apply only those after a clear yes, and say it can be undone. Counts span the whole
workspace; the things named — and the things a `move` takes — are only those the caller may open.
It runs in batches and keeps a log of every change; undo puts back what is still as it left it —
only the latest run, for 7 days and until a newer one is applied (`runs[].undo_until`); then its
log, with what it dropped, is deleted. What came from a file or data source deleted or learned
again since never comes back, and what the team changed since (a link it confirmed, a vocabulary
entry or type it edited) stays as the team left it (`changed.kept`; say how many to the person).
A change that can't be made is left as it was (`changed.failed`, `error`) and the rest goes on; a
run that stopped moving for 15 minutes shows as `stopped` and can be undone like an applied one.
Every apply and undo is in `history` and the workspace's activity log.

### Describe your types (what each thing has)

A team type can say what each of its things has. Add it when the team keeps asking the same
questions about one kind of thing ("who has which role", "which procedures did someone write"):
Knowledge then names those connections and facts the same way in every file, and the team sees
who is missing something.

```http
PUT schema/types/Person
{"properties": [
  {"name": "cost center", "kind": "value"},
  {"name": "has role", "kind": "reference", "target": "Role", "required": true},
  {"name": "authored", "kind": "collection", "target": "Procedure", "qualifiers": ["revision", "date"]}
]}
```

- **value** = a fact (a code, a date, an amount). **reference** = a connection to exactly one thing
  of another team type. **collection** = a connection to many. `target` must be one of the team's
  types that is on (the type itself is fine: "reports to" → Person). No `name` on a reference or
  collection = `has <target>`. `required: true` = every thing of the type should have it.
  `qualifiers` name the details its connections keep (`revision`, `date`): Knowledge files what it
  learns about those connections under exactly those keys ([details on a connection](#details-on-a-connection)).
- Up to 30 per type. `properties` replaces the list; `[]` clears it; leaving it out keeps it. A
  bad one is `400 VALIDATION_ERROR` (`param: "properties"`) with a message that says what to change,
  and nothing is saved. Removing a type another type points at is `409 CONFLICT`.
- `GET schema` returns them (every member), each with `key` (the connection type or fact name in
  the graph) and `cardinality` (`one` / `many`). They survive every re-learn. The learner uses them
  for files learned from then on; `POST …/knowledge/reindex` re-learns older ones.
- `GET gaps` (owner/admin) lists where the graph does not match: `missing` (a required one is
  absent), `too_many` (two connections where there is one), `wrong_type` (a connection to another
  kind of thing). Biggest group first, most mentioned first, `limit` per group and `next_offset`
  for more; computed on every call. Names follow what you can open; `count` spans every source.

**With a person, one question at a time:** which kind of thing ("People"), what each one has ("a
role"), one or many, required or not — read the sentence back ("Each Person has one Role,
required") and save only when they agree. Then offer to look at what does not match yet.

**Connect two things with a verb of the team's own** ("Field supervisor supervises Crew"): owners and admins open either card and tap **Connect to…**, pick a verb the workspace uses or type a new one, find the other thing and **Swap sides** if it reads the wrong way. Both cards show it, each from its own end ("Supervised by Field supervisor" when Knowledge knows the inverse, else the whole sentence). Over MCP: `knowledge_edit_connection` `connect` with any `type`; the undo is `disconnect` with the id it returned. Connecting keeps each thing's own visibility: one everybody already sees becomes the team's with it; any other stays with the people who could see it, and so does the connection, until someone confirms it with `knowledge_review_batch`, which asks first. Read the sentence back before you connect.

**Put a profile (role) in an area**: owners and admins open the profile's card and tap **Put in an area** (**Change its area** when it has one), or drag the profile onto the area; it moves, with **Undo**. Over MCP: `knowledge_edit_connection` `connect` from the profile to the area with `belongs_to` (`pertenece_a` in Spanish), then `disconnect` the area it had, if it should leave it.

Over MCP, the same edits are `knowledge_edit_entity`, `knowledge_edit_connection` (also the details on a connection: `add_detail`, `confirm_detail`, `remove_detail`), `knowledge_edit_fact` and `knowledge_edit_rules` (`add_property`, `remove_property`, or `set_type` with `properties`); `knowledge_rules` reads the team's rules and types with what each one has, and `knowledge_review` lists proposals, gaps (`show: "gaps"`), the discarded list and the history. They take names as people say them; discard, merge, disconnect and removing a detail need an exact name or an id ([mcp-connector.md](../integrations/mcp-connector.md)).

**What can be done (actions).** A team can write what may be done to a thing, by which profiles, while it is in which states, what it becomes and in which step: an object's `states` in order, and actions `{ verb, object, who[], from[], to, step, note }`. Each workspace writes its own verbs, states and profiles; with none, nothing changes. Read them with `knowledge_actions` (MCP and the assistant) or `GET …/knowledge/actions?object=|profile=|step=|person=|about=`; to answer "may this person do X now?", pass `person`, `object` and `state` and read the answer, never guess it from job titles. `knowledge_entity` lists a thing's states and actions, `knowledge_search` adds the actions a question names, `knowledge_process_board` a step's, `knowledge_explore` what each profile may do. Owners and admins write them with `knowledge_edit_actions` (`add`, `update`, `remove`, `set_states` with `renames` to rename a state in place) or `POST/PUT/DELETE …/knowledge/actions`, `PUT …/actions/states/{object}`; `hidden` (what was left out of an action) is counted for owners and admins only; an action read without who may do it is still one to describe as it comes. Ask one question at a time (what is done, who, from which state to which) and read the action back before saving. Discarding a thing removes its actions; merging moves them.

### Details on a connection

A connection can carry facts about itself — **details** (the API calls them `qualifiers`):
*Ana Gómez → reviewed → Procedure P-10* with `revision: 0`, `revision: 1` and `date: 2025-03-02`.
Each detail has its own quote and source, a connection keeps several per key (two revisions stay
two details on one connection), and the connection itself stays one per (from, type, to).

**Detail or a thing of its own?** A detail says something about the link and nothing else: a
revision, a date, a role in it, a share. When the link has links of its own — a contract with its
parties, amendments and amounts; an assignment with its own tasks; a review with its findings —
it is a thing: create it (`POST entities`) and connect both sides to it. If anyone would want to
connect something *to* the link, it is a thing.

- **Learned from files** like every other item: the extraction model may return
  `qualifiers: [{key, value}]` on a relation, kept only when the value is in the quote behind it.
  A team type whose property declares `qualifiers` gets its details under exactly those keys.
- **Learned from connectors:** a plan can map a record's field to a detail of a connection
  ("position" with "since"); the preview lists it with what the connector keeps, and the record's
  card line ("position: Field supervisor (since: 2021-05-03)") is its quote.
- **The team's hand:** `POST relations/{id}/qualifiers` adds one as the team's (the same key and
  value again is the same detail; at most 20 of the team's per connection); `…/{qid}/confirm` copies
  a learned one into the team's (other values with the key stay); `DELETE …/{qid}` discards a learned
  one from every file that says it and keeps it out until restored (`kind: "qualifier"`), or
  removes one of the team's. Adding or confirming a detail keeps who reads the connection and its ends
  (confirming one more people would read asks first: `409` `shows_more`), and it survives every re-learn; re-learning a file replaces only that file's details.
- **Who sees it:** a learned detail only with a source the reader can open; the team's to whoever
  reads the connection, with the quote of a file that says the same when there is one. `GET relations/{id}/qualifiers`
  reads one connection with both ends by the same rule (`404` when the reader cannot see it).

**With a person:** say what you will add in their words ("Ana reviewed P-10: revision 2, on 2 March
2025") and add it when they agree. Over MCP: `knowledge_edit_connection` with `add_detail`
(`key`, `value`), `confirm_detail` or `remove_detail` (`detail_id`, or `key` and the exact `value`);
`knowledge_entity` shows each connection's details with their sources.

## Saved views (owners and admins define, everyone runs)

A saved view is a named path through the graph, for a question the team asks about every thing of a type: *the procedures each Person is responsible for* = for each **Person**, the **Procedures** reached through **has role → responsible in**. Defined once; every page of that type shows it (dashed, on the Map's panel), and agents and pages run it by name instead of re-deriving it.

```http
POST   views          {"name": "tasks", "on": "Person", "path": [{"relation": "has role"}, {"relation": "responsible in"}], "returns": "Procedure"}
POST   views/preview  {"on": "Person", "path": [...], "returns": "Procedure", "entity": "{entityId}"}   # try it, nothing saved
GET    views          # every saved view (members)
GET    views/{name}?entity={entityId}&limit=20   # run it on one entity (members); &confirmed_only=1 = only what the team confirmed
PUT    views/{name}   {...}   # change it (a body `name` renames), or save it
DELETE views/{name}
```

- `on` and `returns` are team types that are on. `path` is 1–4 steps; `relation` is a connection in use (`GET schema` → `relationTypes`) or a reference/collection one of the team's types has; `direction` is `out` (default: follow it) or `in` (go back along it — from a Role to the people who have it). Up to 30 views per workspace; names up to 40 characters, matched without case ("Tasks" = "tasks"). Errors are `400 VALIDATION_ERROR` with `param` (`name`, `on`, `returns`, `path`, `entity`) and a message that says what to change; a name in use on `POST` is `409`.
- A run returns `{ view, entity, results, count, truncated }`. Each result has `id`, `name`, `type`, `status`, `mentions`, `via` (the things one path goes through) and `sources` (where that path's links come from; empty = the team made them). Order: what the team confirmed first, then most mentioned. It walks the graph like the Map (bounded per step, never through a switched-off type) and keeps only the paths you may see: a link learned only from a file or page you can't open is not followed. Computed on every call; nothing is stored.
- Running a view on an entity of another type is `400` (`param: entity`). Removing a type a view uses is `409` until the view is removed. Removing a view changes nothing Knowledge learned.

**With a person, one question at a time:** which type it is for ("People"), what it should show ("their procedures"), through which connections ("through their role") — read the sentence back ("For each Person, show Procedure reached through has role → responsible in"), run it on one example first (`views/preview`, or MCP `knowledge_edit_rules` `preview_view`) and save it only when they agree. To answer such a question later, run the view (`GET views/{name}?entity=`, MCP `knowledge_view`, `sdk.knowledge.view`) instead of walking the connections yourself.

## Show a thing on a Markdown page (Knowledge sections)

Off until the operator turns on the feature `knowledge.page_sections` for the workspace (otherwise `403 FEATURE_DISABLED`). Turned off later, the ways back still work (stop showing, `restore-text`, a run's `undo`), the line stays protected, and each section reads "This part can't be shown right now" (`status` `sections_off`); previewing, applying and showing again are refused. A Markdown page shows one thing's saved view, or its connections, live for each reader; the page holds one line, never the rows. A section made from a page's list without a view shows the kinds of connection the list was about (`scope`), never every connection.

```http
POST   /v1/workspaces/{id}/knowledge/entities/{entityId}/pages {"mode":"preview","artifact_id":"…","view":"Who works on it"}   # changes nothing
POST   /v1/workspaces/{id}/knowledge/entities/{entityId}/pages {"mode":"apply","artifact_id":"…","preview_id":"pv_…","decisions":{}}
POST   /v1/workspaces/{id}/knowledge/entities/{entityId}/pages/runs/{runId}/undo                       # 7 days
GET    /v1/workspaces/{id}/knowledge/entities/{entityId}/pages                                         # where it is shown
DELETE /v1/artifacts/{pageId}/knowledge-sections/{sectionId}             # stop showing (any page editor)
POST   /v1/artifacts/{pageId}/knowledge-sections/{sectionId}/show-again  # undo
POST   /v1/artifacts/{pageId}/knowledge-sections/{sectionId}/restore-text  # stop it and put the page's own list back
```

**Adding one = turning the page's own list into a section, with the person's yes.** Owners and admins who can edit the page; a Markdown page of the workspace, not one a Drive/OneDrive folder keeps in sync (`422 SYNCED_FROM_FILE`), whose newest version is the one people see (`409 NOT_PRODUCTION`), with at most 200 rows in the list (`422 TOO_LONG`: split it under two headings). Use this instead of editing the page's text when the person wants the list kept current. To find the page: `GET …/knowledge/entities/{id}/pages?eligible=1&q=<name>` lists the Markdown pages they own or edit as a collaborator (newest 30, matched without accents; `more: true`: narrow with `q`). Editing is the page's own rule: a workspace admin who isn't its owner or editor gets `403 NOT_EDITOR` — they ask the owner to add them as an editor.
1. **Preview** (MCP `knowledge_edit_entity` `show_on_page` mode `preview`; assistant `show_knowledge_on_page`, which makes a card). Give `view` (a heading named like it is picked) or `heading`; the page's only list is picked by itself. With several lists and none named, the answer is `next: "heading"` with `headings` (not an error): ask which one and preview again with `heading` (headings with the same name come numbered, `Team (2)`: send it back as it is) (`422 HEADING_NEEDED` only when the page has no list under a heading). Follow `next`: `apply` (ask for a yes), `decide` (rows need decisions), `relation` (rows can't be added until you say how they connect: ask the person how, in the team's words, and preview again with `relation`; when no row would stay, `counts.keepable` is `0` and apply is refused with `422 NOTHING_KEPT`), `nothing` (already shown, or nothing to apply). A section made from a list never shows every connection of the thing: only the kinds the list is about (`scope`). Without a view, the rows that match say what the list is about: new rows are connected the way they are (`relation`, `direction`) and made as their one type; with nothing to go by, a new row has no `type` (ask which: `{"type": "…"}`). Each row has a `status`: `match` (already the team's), `confirm` (an AI proposal the team confirms), `connect`, `new` (added as `type`), `ask` / `other_type` (ask the person which `candidates` it is, or new unless `exact`, or leave it out; with a view, `other_type` can only be left out), `name_taken` / `unreachable` / `skipped` (left out; never say why beyond "that name is in use"). A name Knowledge has exactly (or as another name) is that thing even with "y"/"and" in it. `also` is what Knowledge already shows in that section that the list doesn't name: tell the person it shows too, by name (to stop showing one, they remove that connection on the thing's card). A list of one kind shows the names alone; several kinds say each connection as the card does. `warnings`: `not_whole_team`, `would_unpublish`, `already_shown` (the page already shows it the same way: nothing to add, don't apply), `outsiders_lose_list`: people outside the team can open the page (public, shared with a guest or group, an External member without Knowledge) and will read "Only the team sees this part" where the list is now — say it before asking for the yes; `embed_loses_list`: the page can be embedded on other sites, and there everyone, the team too, reads that note: say it too; `only_first_list`: only the first list or table under the heading becomes the section, what follows stays on the page as it is; `text_leaves`: part of the page's text would leave it, because a section shows only names (in a table also its Type and Connection columns). `leaves` has the other `columns` by name, the Type or Connection columns where the page says something else than Knowledge (`values`), the `names` the page writes another way (`[{ page, shown }]`: "🔴 Ana" will read "Ana"), how many `rows` are left out, how many other `lines` (sub-items, notes) go, whether links, bold, italics, strikethrough or checkboxes do (`marks`), and whether a numbered list loses its numbers (`numbers`): say it before asking for the yes, and that the original text can be put back (`restore_text`, or open the page in Home → **Edit** → **Put the text back**). `shown_as` is exactly how it will look (the list's rows, then `also`); `page.url` and `knowledge_url` are links to hand over. Tell the person, one question at a time, and ask for a yes.
2. **Apply** only after the yes, with `preview_id` and `decisions` (`{"r2":{"use":"<entity id>"}}`, `{"new":true}`, `{"type":"…"}` for a new row with no type, `{"skip":true}` to leave a row out — not a `match` row, which shows either way: `400`). `422 NOTHING_KEPT`: none of the page's rows would stay; preview again (with `relation`) and keep one. The page's list becomes the section's line (a new version, `page_edited`); on a public page that needs approval it is refused (`409 APPROVAL_WOULD_UNPUBLISH`) unless you send `edit_page: false` (the text stays: readers see the page's own list and, under it, the section). `409 PREVIEW_STALE`: something changed since (a thing of that name was made, the page changed): preview again. `409 NAME_TAKEN`: leave that row out. `409 RELATION_TAKEN`: a row's connection clashes; leave it out or preview again. `409 LIST_TWICE`: the page has that list twice, word for word; the person changes one copy first.
3. **Undo** (7 days; MCP `mode: "undo"` with `page`, or REST `…/pages/runs/{run_id}/undo`): what it added goes (except what the team used since or another page shows) and the page gets its own text back (`page_edited`). When the page has more than one such section of the thing, MCP lists their headings: ask which one and undo again with `heading` (the assistant does the same, and its card names the heading). Refused before anything changes when the text could not go back — `409 NOT_PRODUCTION` (publish the newer version first), `APPROVAL_WOULD_UNPUBLISH`, `LINE_TWICE` (the line is in the page twice: leave it once) — say the `hint`. If the text is not back, `text_back` says why and the answer has `text`: give it to the person to paste (`not_in_page`: the section's line is gone from the page, so it goes where they want it). Only `page_edited` or `already_back` (the same lines are already under that heading; `text` comes too, to compare) means the text is in the page. `restore_text` (MCP: `stop_showing` with `restore_text: true`) puts the page's text back without undoing what Knowledge learned; on a public page that needs approval it is refused before anything changes.

Never paste a thing's rows into a page to stand in for a section. A page that shows one holds a line like `<!-- shareout:knowledge-section ps_… · knowledge -->` on its own line; keep it where it is when you edit the page. `GET /v1/artifacts/{id}` and MCP `get_artifact` give `knowledge_sections` (each section's rows as you read them, `status` `shown` / `team_only` / `unavailable` / `knowledge_off` / `sections_off` / `stopped`): read them there, apart from the page's text. `stopped` is a line that shows nothing to anyone (an old version restored after an undo, or a page's source published under another name): tell the person and follow its `hint`.
- Members (and External members whose type includes Knowledge) see what the team confirmed, on every step, filtered to what they may open; anyone else sees "Only the team sees this part". A publish that drops a line the live page had gets it back exactly where it was (under its heading when the text around it changed; `warnings` says so). It replaces a list there only when every line of that list is one of the section's rows and nothing else (no sub-item, no note under an item, no table column the section doesn't show, no other value in one it does); otherwise the line goes in before the list, the warning says the text stays, and nothing of the page's text is dropped. The source editor refuses it (`409 SECTION_LINE_REMOVED`). To remove a section, stop showing it, then delete its line.
- Stopping: any page editor or a workspace owner/admin. `show-again`: whoever stopped it, for 7 days, or an owner/admin who edits the page (`403 NOT_EDITOR` otherwise); a section ShareOut stopped itself (the page went to the trash and was restored) by anyone who edits the page.
- Merging the thing moves its sections to the one kept (the older section stays when the page showed both); renaming a view moves them too; a view a page shows can't be removed or moved to another type (`409`); a page trashed, purged or moved to another workspace stops showing its sections. The rows are not part of the page's text (page search, downloads and AI summaries miss them).
- MCP: `knowledge_edit_entity` actions `show_on_page` (`page`, `mode`, `view`/`heading`, `preview_id`, `decisions`, `run_id` optional for undo, `heading` to pick which one), `stop_showing` (`restore_text`) / `show_again` (`page`, `section`).
- Removing a view pages show: `409 VIEW_IN_USE` with `shown_on` and `pages` (the names of those you can open): stop showing it there first. A page sent for signature has the team-only note where each section is: the envelope comes back with `notices: ["knowledge_sections_left_out"]`; tell the person before sending (if the signer must see those rows, write them into the page first).

## A page's text in a Knowledge entry

A Markdown page's text can be shown, and edited, in the Knowledge entry it is about. The text lives
in the page: the entry reads it live, so an edit in either place is the same text. Same feature as the
sections above (`knowledge.page_sections`, off by default): where it is off, `GET …/texts` answers
`{"enabled": false}`, the rest `403 FEATURE_DISABLED`, and the MCP tools are not listed.

```http
GET    /v1/workspaces/{id}/knowledge/entities/{entityId}/texts                        # the linked text, from pages the caller may open
GET    /v1/workspaces/{id}/knowledge/entities/{entityId}/texts?page={pageId}          # that page's parts, numbered, with its version
POST   /v1/workspaces/{id}/knowledge/entities/{entityId}/texts {"artifact_id":"…","version":3,"sections":[0,1]}   # no sections = all
PUT    /v1/workspaces/{id}/knowledge/entities/{entityId}/texts/{linkId} {"text":"…","text_version":"…"}            # "check":true saves nothing
GET    /v1/workspaces/{id}/knowledge/entities/{entityId}/texts/{linkId}/versions      # what it said in the page's last 20 versions
POST   /v1/workspaces/{id}/knowledge/entities/{entityId}/texts/{linkId}/bring-back {"version":2,"text_version":"…"}
POST   /v1/workspaces/{id}/knowledge/entities/{entityId}/texts/{linkId}/keep          # follow a renamed heading
DELETE /v1/workspaces/{id}/knowledge/entities/{entityId}/texts/{linkId}               # or …/texts?page={pageId}
```

- A part is a heading and what is under it up to the next heading of any level (text before the first heading is the start of the page). Send a part's whole text, without its heading; a heading inside it is `422 HEADING_IN_TEXT` (add it on the page).
- Never copy the linked text into the entry's description, a fact or another page: some people can read the entry and not the page.
- `409 TEXT_CHANGED` (`current.text`, `current.text_version`): someone changed it. Show the person both texts, ask which stays, and save again with the new `text_version`.
- `state`: `ok`; `renamed` (recognized by its text, read-only until it is linked again: `keep`, or `knowledge_link_text` with that part's number); `missing` (the heading is gone) and `unclear` (it could be more than one) have no text: say the `note`, then link the right part or unlink.
- Linking and unlinking: workspace owners and admins who can open the page. Editing and earlier texts: people who can edit the page (`403 NOT_EDITOR`: they ask its owner). `edit_blocked` says why a part is read-only here: `not_editor`, `synced` (its file in Drive or OneDrive is the one to change), `newer_version` (the page has a version people don't see yet), `needs_approval` (a public page that needs approval).
- Someone who can't open the page gets nothing about it, and the same `404` as for a link that doesn't exist.
- Publishing the page again from an older copy never drops a newer linked text silently. `POST /v1/publish` with `base_version` (the version your copy came from): a part changed only since your copy keeps the newer text; changed on both sides, yours wins and its earlier text stays in **Earlier texts**. Either way `warnings` names the part (an entry only to people who see it). Without `base_version`, a part whose text is one of its last 20 versions counts as from an older copy. The editor's Markdown view and Home's **Edit** do the same and say it in a note. Over MCP, `update_artifact` and `edit_artifact` ask first when they would change linked text (`confirm_token`).
- Saved but `waiting_for_tests: true`: the page's own checks run before people see that version; say the `notice`.
- MCP and web assistant: `knowledge_linked_text`, `knowledge_page_headings`, `knowledge_link_text`, `knowledge_edit_linked_text`, `knowledge_bring_back_text`, `knowledge_unlink_text`. Every change answers first with what would change; make it after the person's yes.

## What a saved view still misses: coverage and the fix queue (owners and admins)

A view answers only for the things Knowledge can follow all the way. Typical breaks: a connected
HR system turns each job title into a Role of its own ("OPERARIO CALIFICADO") next to the Role the
quality documents use ("Operario Calificado de Planta"), so its people reach no procedures; and a
person a file names "Ing. Laura Benítez" is a second entry of the HR list's "BENITEZ, LAURA INES".

```http
GET views/{name}/coverage?limit=10&offset=0                 # how far it reaches, what blocks the rest
GET views/{name}/suggestions?kind=pair&limit=10&offset=0    # a blocker next to look-alikes that lead to results
GET views/{name}/suggestions?kind=same&limit=10&offset=0    # two look-alike entries learned from different places
```

- **Coverage** runs the view over every thing of its `on` type at once (same rules as a run;
  never counts the thing itself as its result): `total`, `covered`, `uncovered`, `unlinked` (no
  first connection at all) and `blockers` — things on the path the rest reach that lead to no
  result, biggest first: `blocks` (things that reach it and get no result at all), `layer` (steps
  into the path), `next` (the connection it would follow), `onward` (its links of that connection:
  0 = none; more = they lead to other kinds of things) and up to 3 `things` it blocks. A step that
  only leads to dead ends and the dead end are both listed.
- **`pair`** — for each blocker with look-alikes: up to 3 `candidates` of its type that do lead to
  results, ranked by name (accents, case, punctuation, word order, small words, plural/gender
  endings and abbreviations like "CALIF." / "Gte." do not count), each with `score` (0–1),
  `results`, up to 3 `examples` and `payoff` (`things` that would gain `results` if joined). And
  `evidence`: how the blocked things split by the view type's most telling single-value property
  (`property`, `values` with counts, `none`, `other`, `mixed` = the most common value covers under
  85%). The property: of the team's value/reference properties of the type (else the facts and
  links most of its things have), those most things (30%+) have exactly one of, that split them
  into groups (not one per thing, like an employee number), best predicting which first connection
  a thing has (information gain ratio × share of things with it).
- **`same`** — two things of the view's type, names alike (two words in common at least),
  learned from different places (files and pages, each connector, the team): `a`, `b` (each with
  `from`, `documents`, `mentions`, `covered`, `results`), `into` (keep: the connector's record, else
  the one with results, else the most mentioned) and `payoff` (`things`: 1 when exactly one side
  has results, `results`, `mentions` that move). The one that fixes coverage comes first.
- Every suggestion has a stable `id` (from the things' type and names, so it survives the new ids
  a re-learn gives), to skip or dismiss it client-side. Nothing changes: joining is
  `POST entities/{id}/merge {"into": "{keptId}"}`.
- Computed on every call, nothing stored; counts span every source, the things named are only
  those you may open, and look-alikes are scored with the names you may see. Bounded (10,000 things
  of the type, 50,000 links per step, 200,000 name pairs): `truncated: true` when a bound was hit.
  Members get `403`.

**With a person, one proposal at a time:** read the meter ("540 of 700 people already have their
procedures"), then one card: "Is OPERARIO CALIFICADO the same as Operario Calificado de Planta?
3 people would gain 2 procedures." When `evidence.mixed`, say so ("they work in two cost centers —
maybe not all the same Role"). Merge only after a yes; on a no, move on. Over MCP:
`knowledge_coverage` and `knowledge_suggestions` (`kind` `pair` / `same`), then
`knowledge_edit_entity` `merge`; the workspace assistant has both reads too.

## The company map (everyone reads; owners and admins confirm)

Knowledge lays the workspace out as a company map: processes along the value chain (`band`: `chain`, `management` above, `support` below, in `order`), and on each one the people who work in it (through their profiles), its procedures, its systems, the flows between processes ("delivers to") and from systems ("feeds"), coverage ("mapped X%", the average of its stages; `coverage.stages`: each process's `pct` 0..100 and what it is `missing` of owner, procedures, people, systems, in the map's order) and the most pressing gap. "What do I finish first?" → the first stage under 100 and its `missing`. Read it with one call — `knowledge_company_map` (MCP and the assistant) or `GET …/knowledge/company-map` — before answering "how is the company organized", "what is missing" or "what do I do" (`me` says where the person asking is). `knowledge_process_board` opens one process; `knowledge_explore` lists people, profiles, processes, documents or systems with every group's count (`group`, `filter: ["site:txt:north base"]`, `"gap:no-profile"`; `perProcess` with a filter on).

- **Which type is which** is worked out from the team's type names (Process/Proceso, Profile/Perfil/Role, Person, Document/Procedure, System, Area, Site, Company). If the team named them otherwise: `PUT …/knowledge/company-map/rules {"roles": {"process": "<their type>"}}` (owner/admin).
- **Steps** are the processes the team confirmed, once it confirmed any; the rest wait to be reviewed (`totals.draftProcesses`; `knowledge_explore` with `type: process`, `filter: ["band:-"]` lists them). Never describe those as steps of the chain.
- **Bands and order**, first that says it: the band an owner/admin set (`PUT …/processes/{id}/band {"band": "support"}`, `null` to go back), a fact (`band`/`banda`), how the description opens ("Proceso de apoyo (…)", "Value chain, step 2"), the group it is part of ("Support processes"). Order: an `order`/`orden` fact, "paso N"/"step N" in that opening, a leading number in the name.
- **Connecting processes** is proposed, never assumed, and each proposal says why in one line (`reason`, the workspace's language). Documents by their code: Knowledge finds the part of the codes that says where documents belong (never the part that says the kind of document: PR, IT, FR…) and matches each value to a process by what its documents are about; each value is a `code` proposal, and confirming it places all its documents at once (and every one learned later). `GET …/company-map/rules` shows the convention (`segment`, each value with its process and `how`); the confirmed map is `codes` (also `PUT …/company-map/rules {"codes": {"segment": 1, "map": [{"value": "04", "processId": "…"}]}}`). Then come profiles (through their documents, a look-alike name, or job titles the AI call places, with their people), owners (`owner`: who approves most of a process's procedures, a role heading the area its description names as owner) and systems (named in its procedures, or by the team's description of them; never an email, a tool or ShareOut). Code values, job titles, systems, pages and agents no rule placed come from `POST …/processes/suggest` (one cheap AI call, also nightly). List what waits with `GET …/processes/proposals` (`kind`, `process`), confirm or dismiss in one call (`POST …/processes/proposals/confirm` / `dismiss` `{"ids": […]}`). For owners and admins the map carries each process's best suggestion per empty place (`processes[].suggestions.owner|people|procedures|systems`: `name`, `reason`, the `ids` to confirm), so "what should I confirm?" is one read. A proposal, a suggestion and the Rules `convention` show each person only what they may open, and their numbers count only that: repeat the `reason` the tool returned for this person, never one another person got. A code value confirmed before this keeps proposing its documents one by one (`document` proposals) and comes back as a `code` proposal (`method: code`): confirming it places them all. The map counts only confirmed or learned connections; a dismissed proposal never comes back, and anything learned later (a file, a connector's sync) lands in its process by itself.
- **Documents by a code the person says** (owners/admins, `knowledge_edit_rules` `by_code`): when the person says which part of the codes is a process ("this process is 05"), preview first (`mode` `preview`, `process`, `value`): it lists the documents that have it as a whole part of their code (05 is never 105 or 050) and changes nothing. Show the list, apply only after a yes (`mode` `apply`, the same `value`; `ids` to keep only some), and say it can be undone for 7 days (`mode` `undo`, the `run_id` apply returned). With no `value`, preview says the code the process goes by, if said. In the app: **See and apply** on a code suggestion, **Code of this process** on a process's card. Into one stage of the process: add `stage` (its name or id) to preview and apply; the code says the process, not the stage, so the person says which documents go there and apply needs their `ids`.
- **Names and numbers follow their source**: a person a connector taught is shown — and counted — only for people who may use that data source; a private file's procedures only for who may open it. Every count, total, "mapped X%" and gap is the reader's own, so two people can get different numbers for the same process: answer with the numbers the tool returned for this person, and never repeat names or numbers it did not return. External members get no numbers.
- **What each source brings**: every `sources[]` entry says which of the team's types it taught (`feeds`, most first); a connector the reader may use whole adds how many of each (`feedCounts`, `{"Persona": 696}`), and files and pages add how many of those that taught the map the reader may open (`count`). `totals.documents` is the documents this reader may see. Say these numbers as the tool returned them; a source without them is one whose numbers this person may not know.
- **To improve** (`GET …/knowledge/recommendations`): the person's cards — each `{ class, kind, who, whoLabel, title, gain, action, mins, people, impact, processId?, targetId?, suggestion? }`, most impact first — plus `coverage` and `week` (their own changes this week). Who gets which card is decided on the server: owners and admins every one, whoever may use the people's source (HR) the people cards, a process's owner theirs, anyone else none; the map's `improve.n` is the same count. To answer "what should I do next?", read it and offer the top card's `action` in the person's words. `POST …/recommendations/dismiss {"id"}` ("Doesn't apply") hides a card for the whole workspace for good — only when the person says so; `…/restore` undoes it. Nothing here sends anything outside ShareOut.
- **What each process runs on** (`processes[].runsOn` and `tools[]` `{ id, name, kind: system|spreadsheet|by_hand, connected }`): `connected`, `not_connected` (a system ShareOut does not read), `spreadsheet` (Excel, Google Sheets, planilla…), `by_hand` (paper, manual) or `unknown` (nobody said: ask, never assume). A system wins over a spreadsheet beside it; `tools` still names both. `tools` lists at most six; `toolsMore` is how many more. Only real systems count in `counts.systems` and `coverage`: a process only on a spreadsheet or by hand lacks its system (a `no-system` gap with `runsOn`), never call it complete, and the next step is to add or connect its system. Percentages from before 17 December 2026 counted spreadsheets: a lower one now is the new way of counting, not the team doing worse. It is worked out from the tools the reader may see, so say "as far as you can see".
- **Questions to the owners** (Pedidos de conocimiento, `GET …/knowledge/asks`): the questions ShareOut asks this person about the map — the To improve cards routed to who can answer each (a process's owner, HR for people, owners and admins for the rest) and owners nobody checked in 90 days ("Is Juan still the owner of Quoting?") — at most 3 open, each `{ id, kind, question, why, answers, process_id, slot, pick_type }`. They also show in Home's Needs you and the bell. To answer one for the person, `POST …/knowledge/asks/{id}/answer {"answer": "yes" | "no" | "unknown", "to"?}` (`no` needs `to`: an id from `GET …/knowledge/entities?type=<pick_type>`; with `pick_type` empty, from `GET …/knowledge/explore?type=` with the part its `slot` is about: `person`, `profile`, `document` or `system`); confirm with them first, since an owner's or admin's answer changes the map (and says who said it), and anyone else's is noted and passed to the admins (`applied`: `changed` · `noted` · `relayed` · `closed`). The weekly email is off until an owner or admin turns it on (`PUT …/knowledge/asks/settings {"email": true}`); `GET …/knowledge/asks/preview?member=` shows it without sending.
- **You are here**: a member confirms the person they are (`POST …/knowledge/me {"confirm": true}`, suggested from a keyed hash of their email when a connector teaches people with emails) or an owner/admin says who is who (`PUT …/knowledge/members/{userId}/person`).
- **Load the structure from a photo or a text** (owners and admins): a sketch on paper or a pasted outline becomes a DRAFT — processes (`band`), and inside each its stages, tasks and subtasks — and nothing changes until it is applied. `POST …/company-map/structure` with `{"text"}` or `{"image": {"mediaType", "data"}}` reads it with one metered AI call; when you can see the photo yourself, read it and send `{"nodes": [{"id", "name", "level": "process|stage|task|subtask", "parent", "band"}]}` (no AI call). Go through the draft with the person (`PUT …/structure/{id} {"nodes"}` with the whole list, ids kept; a piece with `exists` is reused, one with `taken` needs another name), then `POST …/structure/{id}/apply` (`{"ids"}` for part; each takes what it sits under) only after a clear yes, and `…/undo` takes back the newest apply for 7 days. MCP: `knowledge_structure` (`draft` · `show` · `edit` · `apply` · `undo` · `discard`); the assistant's `knowledge_structure_draft` only saves the draft and gives its `url`, where the person reviews and applies it (Knowledge → Load from photo or text).
- **How it learns** (`GET …/knowledge/company-map/learning`, every member, one read): where Knowledge learns from (`connectors`: each data source's state, `last_sync_at`, lists — a member only those they may use), the team's `types` (description, properties, switched off), `teamOnly`, `language` (`lang` and `from`), `glossary`, `rules`, `connections` (`builtIn`: no list of the team's yet), saved `views`, and `history` (newest first, what each source taught in the last two weeks: `read`, new `things` by type). Per reader: `history` counts only sources the reader may open (none for an External member), `types` and saved `views` are those of the types the reader can open (owners and admins: all), and a member sees a connection of the team's list only when one comes from a source they may open. `canEdit` is owners and admins; every change goes through its own route (`schema`, `rules`, `views`, `cleanup`, `backfill`, `…/locale`, `sources/connectors/{id}`).
- **Preview a file or a page** (`GET …/knowledge/sources/preview`, every member, one read): `ref` + `kind` (`page` · `asset`), or `thing` (one of the map's documents: the file or page it comes from), or `slug` (a page link), plus `about` (the thing in focus). Answers `open: true` with `source` (`title`, `owner`, `updated_at`, a page's `slug`/`thumb`, a file's `mime` and content `url`), `passage` (where it names `about`), `things` (what else it names, under the reader's names) and `doc` (the map's document it is) — only to a reader who may open that source; else `{open: false, denied}` (`denied`: there is one they may not open — say so and offer to ask for access, never its contents). `GET …/processes/proposals?quotes=1` gives each `quote` its source (`ref`, `kind`) and each proposal the `docs` it stands on that the reader may see (`id`, `name`).
- The map is rebuilt about 30 s after a change and every night; `GET …/company-map` answers `304` to `If-None-Match` when nothing changed for that reader. The first time a big workspace opens it (and after an update) it answers at once with `building: true`, what exists and no numbers: say the map is being built and ask again in a minute.
- **The new look (preview, off by default; only ShareOut turns it on):** with it on, `GET …/knowledge/company-map` adds `twin` for the person asking: `steps` (process id → `missing` of `owner` · `people` · `procedures` · `systems`, `pct`, and `expired: true` when all its procedures expired), `pct`, `missing`, `mine` (their own processes with something missing; absent when ShareOut does not know who they are), `loose` (totals with no process) and `pages` placed on processes. It also has `sees`: up to 5 problems of the whole company, the most serious first (`kind`: `spof` one person owns several alone · `noowner` · `expired` · `noposition` · `procedures` · `people` · `systems` · `churn` · `signs` · `loose`; `n`, `ids`, `names`, `more`); one goes away when it is solved. `attention` is how many things need someone: each counts once however many problems it has, processes waiting to be confirmed included; what is only in `loose` does not count. An External member gets `pages` only. "What happens if Marta is out / the ERP is down / this procedure expires?" → `GET …/knowledge/company-map/what-if?id=<thing>`: which processes stop, wait or go on and why, and who could cover (`ownerhidden`: another owner this person may not see: say only that there is one; `already`: the document had expired before); an empty `cover` means the map does not say who, so say that and never guess. "What types of things do we have, and how do they connect?" → `GET …/knowledge/company-map/types`: each type with its `total`, the processes its things are in (`steps`), how many are in none (`loose`), and the `relations` between types; the things of one type come from `GET …/knowledge/explore`. Its systems include spreadsheets and work by hand: never call those connected systems. "What did the team fill in today?" → `GET …/knowledge/company-map/today`: `n`, `people` and who did what (`items`); undone work is not counted. MCP: `knowledge_company_map` with `only: "findings"`, `only: "types"`, `only: "today"` or `without: "<name>"`. With the look off, all four say so.
- **Fill what is missing, or ask who knows (new look only; `404` with it off):** a place is `slot` + `id`: `owner` · `people` · `procedures` · `systems` of a process, `cover` of a person, or `me` (no `id`: who the person asking is on the map). Owners and admins fill it: `POST …/knowledge/company-map/places {"slot", "id", "thing"}` → `undo`, which `POST …/places/undo {"undo"}` takes back for 7 days, exactly as it was (only who made it; `409` when someone changed it since). It never replaces an owner (`409 TAKEN`). Anyone who is not External can ask instead: `GET …/places/who?slot=&id=` (the most likely first, with `why`), `POST …/places/ask {"slot", "id", "to"}`, and `POST …/places/ask/{askId}/undo` until it is answered. The colleague sees it in Knowledge, never by email, and answers at `…/asks/{askId}/answer` (`no` + `to`, or `unknown`): an owner's or admin's answer is saved (`applied: "changed"`, with `undo`), anyone else's waits for an owner or admin (`relayed`): say "they will review it", never "saved". An owner or admin reads those answers at `GET …/places/answers?slot=&id=` and accepts one with `yes` (same `undo`) or refuses it with `unknown`. Once a place is filled its questions and waiting answers close: asking or accepting gives `409 TAKEN`. A question about something the reader may no longer see is not listed. In `twin`: `asked` (what this person asked, and its `status`) and `asks` (what colleagues asked them). Confirm who or what goes there before you fill, ask or answer; never pick for the person. MCP: `knowledge_fill_place`.
- **Time** ("todo tiene vida"): replacing a connection (a process's new owner, a person moved to another profile — `POST …/relations/{id}/replace`, a drag onto a profile, an owner's answer to an ask) ends the old one instead of deleting it; `history.undo` puts it back as never ended. Connections the team made carry when they started; learned ones read as always there. `GET …/company-map` carries `life`, per reader: `pulse` (things changed lately: `at`, `new`|`changed`), `stale` (the team's things untouched for 180 days: last touch), `events` ("Qué cambió": `people`, `moved`, `owner`, `joined`, newest first, 30 days), `insights` ("Lo que veo": `spof`, `signs`, `noproc`, `noprofile`, `loose`, `churn`, `island`, each with `id`, `name`, `names`, `ids`, `n` — no `n` for an External member — and `card`, the Para mejorar card when there is one), `before` (each thing's last ended connection), all from connections the reader may open at both ends, and `synced` (when each source was last read). `knowledge_company_map` says the findings and the week's changes in plain words: repeat them as said. The company as it was: `GET …/company-map/as-of?month=YYYY-MM`, and the network the same way with `GET …/graph?lean=1&asOf=YYYY-MM`. Never present a past month as today.

## Learn from a connector (owners and admins)

Knowledge can also learn what lives in a connected system rather than in documents — an HR
system's people with their department, position and boss; its departments, positions and
knowledge-library articles. In **Data sources**, a connector that can teach Knowledge shows
**Learn into Knowledge** on its card (separate from **AI**, which lets the assistant read it
live); **Knowledge → Sources** shows the same block next to the counts of Files and pages.

The person's path is one switch, one optional box, one preview, one button:

1. Switch **Learn into Knowledge** on. Knowledge reads a few records and shows a preview:
   *"212 people — job position, department, site · 31 departments …"*, what it never keeps, and
   that only people who can use that data source will see what it learns.
2. Optionally say what to learn ("people with their job position and department, not time off")
   and update the preview. Empty means what is important for the team, guided by its types,
   glossary and rules.
3. **Learn this** approves exactly that preview. It learns right away, then on its schedule
   (every day by default; every hour or week) and on **Update now**.

Guiding someone through it (MCP `knowledge_connector_source`, or the REST calls below): ask one
question at a time — which connector, then what to learn (offer "what is important" as the
answer) — read the preview back in their words, and approve only after they say yes. Keep
technical words to yourself (no endpoints, plans or schedules by name).

```http
GET  sources/connectors/{connectionId}                    # state; instructions + plan for owners/admins
PUT  sources/connectors/{connectionId}                    {"enabled": true, "instructions": "…", "schedule": "daily"}
POST sources/connectors/{connectionId}/plan               {"instructions": "…", "lang": "es"}   # → plan + preview
POST sources/connectors/{connectionId}/approve            {"version": 3}                        # → 202, learning starts
POST sources/connectors/{connectionId}/sync               # update now (once per 2 minutes)
GET  sources                                              # + kinds and connectors (each with its state)
```

(Under `/v1/workspaces/{workspaceId}/knowledge/`.) What to know:

- **Personal data never gets in.** Before anything else sees a record — the preview's model, the
  store, search — fields that look personal are removed in code: ID and tax numbers, emails,
  phones, addresses, birth dates, salaries and bank details, health and other private details,
  matched by field name and by the shape of the value, plus the connector's own list.
  Instructions cannot turn this off. The preview lists what was left out (`plan.removed`).
- **One model call per preview**, on the Knowledge extraction model (metered as
  `knowledge_extraction`); the same instructions, team rules and lists give the same preview with
  no new call. Syncs use no model, except to read long texts the plan reads (library articles).
  Each record becomes one card line ("Person: Ana Gómez · Position: Field supervisor · Area:
  Operations"): searchable like a page, and the quote behind every fact and connection it adds.
- **Every new preview needs approval**, even one that learns less; until then syncs follow the
  approved one. `approve` takes the `version` the person saw (`409 PLAN_CHANGED` otherwise).
- **A sync replaces what each list taught**: someone who left the system loses their evidence; what
  the team confirmed stays. Turning the switch off forgets everything the connector taught and
  asks for approval again. Deleting the connector does the same.
- **Who sees it:** what Knowledge learns from a data source is seen only by people who can use that
  data source (the preview says so) — today every member, and External members whose type includes
  that data source and Knowledge; clients and guests never. What the team confirmed from it follows
  the same rule and keeps the data source as its origin (switching it off, making it private or a
  record changing never opens it to others), a page's `sdk.knowledge` shows it only when every author
  of the page can use the data source too, and crews read as their owner. `GET sources` lists to members only the
  connectors they can use (`sources/connectors/{id}` is `404` for the others). Owners and admins
  switch, approve and update; members read the state.
- **Not learnable:** private connectors and connectors where each member signs in with their own
  account (`409 NOT_LEARNABLE`, `learnable: false` with `reason`). Knowledge must be on
  (`409 KNOWLEDGE_DISABLED`). Previews need Workers AI (`501 NOT_CONFIGURED`).
- **Limits:** 10,000 records per sync across a connector's lists. When the system refuses the key
  or fails, the state says so in plain words (`sync.error`: `KEY_REFUSED`, `RATE_LIMITED`,
  `UNREACHABLE`, `BAD_RESPONSE`) and the next sync tries again.
- The HR connector teaches people, departments, job positions, segmentation groups, competencies
  and knowledge-library articles. Time off, attendance, shifts, form answers, goals and
  recognitions stay out (one person's absences, hours, opinions and reviews); the assistant can
  still read them live when the connector's **AI** switch is on.

## What Knowledge costs the workspace

Everything Knowledge does is metered per workspace — embeddings, searches, ingest runs, and the workspace store's own storage and database work:

```http
GET /v1/workspaces/{workspaceId}/knowledge/usage?days=30
```

Owner/admin only. Returns `totalCostMicroUsd` and its breakdown:

- `ai[]`: one entry per kind, with `units`, `unitKind`, `events` and `costMicroUsd`:
  - `knowledge_embedding`: tokens
  - `knowledge_extraction`: tokens
  - `knowledge_search`: queries
  - `knowledge_ingest`: Workflow steps
- `storage`: bytes, sources, chunks, rows read and rows written.
- `vectors`: stored vectors and their monthly cost.
- `pricing`: the unit prices used.

Costs are Cloudflare list prices in micro-USD (1,000,000 = $1) before any account-level free allowance. They are tracking only; nothing is billed.

### Re-learn everything (reindex)

Normal learning skips a page or File whose version hasn't changed. When the way pages
are chunked improves (for example, section-level passages across every page of a
multi-page site), sources learned earlier keep their old passages until they are
re-learned. Two ways that happens:

- **Overnight, automatically.** Every source records the `chunker_version` that read it.
  The 03:00 UTC knowledge pass re-learns sources from an older chunker, and retries
  `failed` ones after a backoff (1, 2, 4, 8 days, then it stops). Capped at 10 sources
  per workspace and 60 per night, so a big workspace catches up over a few nights.
- **Now, on request.** A workspace owner/admin (or an instance admin, even outside the
  workspace) calls reindex. It re-learns every live, non-held page and File, or only
  `artifactIds`, through the normal ingest path and metering. Once per workspace per
  10 minutes (`429 RATE_LIMITED` + `Retry-After`); up to 300 sources per call. Without
  ids, each call carries on with the sources the last one left: call again (after the
  10 minutes) until `remaining` is 0. A re-learn nobody carried on for a day starts over.
  `artifactIds` takes page ids and File ids (`dlv_…`). A File that was turned into a page
  is re-learned as that page and listed in `replaced`; every other id left out is in
  `skipped`, with why in `reasons`: `deleted`, `held` (waiting for review),
  `not_published`, or `not_found` (not a page or File of this workspace).

```bash
curl -sS -X POST "$ORIGIN/v1/workspaces/$WS/knowledge/reindex" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"artifactIds":["art_…"]}'      # or -d '{}' for everything
# → 202 { "queued": 1, "remaining": 0, "skipped": [], "reasons": {}, "replaced": [] }

curl -sS "$ORIGIN/v1/workspaces/$WS/knowledge/status" -H "Authorization: Bearer $TOKEN"
# owner/admin, every source a page at a time: ?corpus_limit=100&corpus_offset=100
```

`GET …/knowledge/status` carries `corpus`: `chunker_version`, `last_reindex_at`, `counts`
(`queued`, `ready`, `failed`, `unsupported`) and one row per source: `status`, the
`version` indexed, its `chunker_version` and `outdated`, `chunks`, `chunks_with_page`
(passages on a sub-page), `chunks_with_anchor` (passages that link to a section heading)
and the last `error`. It lists the 500 most recently changed. For an owner or admin
`counts` cover the whole workspace, `total` says how many sources there are, and
`?corpus_offset=` with `?corpus_limit=` (1–500) reads the rest a page at a time.

Section links (`?page=…&section=…`) use the heading's own `id` (or its wrapping
section's) when it has one. A heading without an id gets a text slug instead —
`h-` + the heading lowercased, accents folded, hyphenated, numbered `-2`, `-3` when it
repeats on the page (`3.2 Clasificación` → `h-3-2-clasificacion`). The viewer resolves
it in the page itself, scrolls there and briefly highlights the heading. Headings with
no Latin letters or digits get no slug.

Legacy Word `.doc` (97–2003) is read in-Worker: the text of every story — main body,
footnotes, headers/footers, comments, endnotes and text boxes, a blank line between
stories (no images or heading styles), up to 8 MB. Word 6/95, password-protected or
damaged files, and files whose body is only pictures or drawings ("Document has no
extractable text (images/drawings only)"), show `unsupported` with the reason in `error`. Owners, admins and instance admins see every source; members only
those they may open. A reindexed source shows `queued` until it is learned again.

## Knowledge checks (owners and admins)

A check is a question the team cannot afford to get wrong plus the page, file or connector data that should answer it. A run asks each one through the real Knowledge search, as the person who runs it, and a check passes when that source is among the first 3 found (and, when `must_say` is set, a passage found in it contains that phrase). No AI model is involved: a check costs one Knowledge search, so 100 checks every day stay under US$0.05 a month. `knowledge_checks` states the cost of the current schedule.

**Start from the suggestions, not from a blank list.** Whenever Knowledge has read new sources, ShareOut writes suggested checks from what each one says (the questions a teammate would ask, and the phrase the answer must contain when there is one; a small AI model, once per source, on the workspace's AI budget; titles and headings when AI is unavailable) and tries each one. Ask for them with `knowledge_edit_checks` action `suggest` (the Checks panel and each scheduled run do it too); `knowledge_checks` lists the ones waiting under "Suggested by ShareOut" with how each did. Read them to the person and add the ones they agree with (`knowledge_edit_checks` action `accept`, all or some `ids`); `remove` drops one for good. A suggestion never runs on a schedule and never counts in the score until it is accepted. Then ask for the questions people really ask and add those (`add`, with `expected` chosen from `knowledge_search` results).

**Schedule:** `knowledge_edit_checks` action `schedule` with `off`, `daily`, `weekly` or `monthly`. Scheduled runs search as the person who set it.

**When one fails**, the result carries the cause and the fix. Go through them one at a time:

| `cause` | What happened | Way out |
| --- | --- | --- |
| `not_read` | Knowledge never read the source, or reading failed (`detail`: processing, failed, unsupported, empty) | `knowledge_edit_checks` action `reread`, wait about a minute, run it again |
| `words` | The source never uses the question's words (`detail` lists them) | Offer to edit the page so its title, a heading or first paragraph says it the way people ask (`edit_artifact`), then `reread` and run again |
| `outranked` | Other sources come up first | Make the page more specific, or choose the source that comes up as the answer (`change`) |
| `says_missing` | The source came up and no longer says `must_say` | Ask the person whether the figure changed: fix the page or the check |
| `says_elsewhere` | Another source says `must_say` | Ask which one is right; change the check's `expected` or fix the page |

If the answer is written nowhere, ask the person for it in one question and put it in a page; then add the check for it. After any fix run that check again (`knowledge_run_checks` with its id) and tell the person it now passes.

## For agents

When Knowledge is on, the [workspace assistant](workspace-assistant.md) can consult it instead of re-reading every page:

| Tool | Purpose |
| --- | --- |
| `knowledge_search` | Search by topic, client, person or question; returns cited `passages` from uploaded Files and pages plus note summaries (`kind` filter = notes only) |
| `knowledge_checks` | Owners/admins: the workspace's Knowledge checks, how many pass, why each failing one fails and what fixes it, the checks ShareOut suggests, the schedule and what it costs a month (`only`: `failing`) |
| `knowledge_edit_checks` | Owners/admins: `add` (`question`, `expected`, `must_say`, or `questions`), `suggest` (ShareOut writes suggested checks from new pages and files), `accept` (suggested checks; `ids` or all), `change`, `remove`, `reread` (read the check's source again), `schedule` (`off`, `daily`, `weekly`, `monthly`) |
| `knowledge_run_checks` | Owners/admins: ask the checks now (all, or `ids`), as the caller; returns each result with its cause and fix |
| `knowledge_get` | Read one note in full; its `sources` are `{ id, slug, title, url, available }` — cite the `url`; unavailable sources have no title or link; a note whose summary was cut off comes with `incomplete: true` |
| `knowledge_entity` | One client, person, product or project: connections and quoted mentions |
| `knowledge_facts` | Recorded facts about an entity, each with its source sentence; optional `filter` |
| `knowledge_status` | What is learned, processing, unreadable; entity counts |
| `knowledge_company_map` · `knowledge_process_board` · `knowledge_explore` | The company map, one process opened, a list of one kind of thing with group counts ([above](#the-company-map-everyone-reads-owners-and-admins-confirm)) |

All work only inside a workspace the person belongs to (not Personal home), return `{ "enabled": false }` when Knowledge is off, and only show what the person can open.

Claude, ChatGPT and Claude Code connected through the [MCP connector](../integrations/mcp-connector.md) get the cited corpus and the graph directly:

| MCP tool | Same as |
| --- | --- |
| `knowledge_search` | `GET …/knowledge/search` — numbered passages, each with its source title and link |
| `knowledge_entity` | `GET …/knowledge/entities?q=` + `…/entities/{id}` — one entity, its neighbours, sources and quotes |
| `knowledge_facts` | facts from `…/entities/{id}`, each with the quoted evidence; optional `filter` |
| `knowledge_status` | `GET …/knowledge/sources` + entity counts — counts of what's learned, processing, unreadable or not supported; names only the sources that need attention (up to 10 per status) and counts the rest, plus how many were learned by an older chunker (from `…/knowledge/status`) |
| `knowledge_reindex` | `POST …/knowledge/reindex` (owner/admin, or instance admin); without ids, call it again until nothing is left; `check_only: true` = `GET …/knowledge/status` per-source progress (the 40 most recently changed sources, and how many more; `offset` reads the next 40) |
| `knowledge_get` | `GET …/knowledge/files/{path}` — one note in full with its `source_artifacts` (title + link) |
| `knowledge_from_artifact` | `GET …/knowledge/from/{artifactId}` — the notes learned from one page |
| `knowledge_view` | `GET …/knowledge/views/{name}?entity=` — run a saved view on one thing (by name or id; `confirmed_only: true` = only what the team confirmed); `knowledge_rules` lists the views, `knowledge_edit_rules` `add_view` / `preview_view` / `remove_view` defines them (owner/admin) |
| `knowledge_coverage` | `GET …/knowledge/views/{name}/coverage` (owner/admin) — how far a saved view reaches and what blocks the rest; no `view` when there is only one ([above](#what-a-saved-view-still-misses-coverage-and-the-fix-queue-owners-and-admins)) |
| `knowledge_suggestions` | `GET …/knowledge/views/{name}/suggestions?kind=pair\|same` (owner/admin) — one proposal per item with the exact `knowledge_edit_entity` merge that fixes it |
| `knowledge_company_map` | `GET …/knowledge/company-map` — the processes by band with their counts, coverage, what each runs on, top gaps, sources and where the person asking is. `only: "my_pending"` = `GET …/recommendations` + `GET …/asks` for the person, each with a link; `only: "not_systematized"` = the processes on a spreadsheet or by hand, with one beside a system, or not known; with the new look on, `only: "findings"` = the problems it sees (`twin.sees`), `only: "types"` = `GET …/company-map/types`, `only: "today"` = `GET …/company-map/today` and `without: "<name or id>"` = `GET …/company-map/what-if` |
| `knowledge_process_board` | `GET …/knowledge/processes/{id}/board` — one process (by name or id): who, how (procedures and their state), with what, what comes out, gaps, neighbours; its connections of other types (any verb) are in `knowledge_entity` |
| `knowledge_actions` | `GET …/knowledge/actions?object=&profile=&step=&person=&about=` — what may be done to things, by which profiles, from which state to which; with `person` + `object` + `state` it answers whether that person may act now |
| `knowledge_edit_actions` | `POST/PUT/DELETE …/knowledge/actions[/{id}]`, `PUT …/knowledge/actions/states/{object}` — add, change, remove an action; set an object's states (owner/admin) |
| `knowledge_edit_stages` | `POST …/knowledge/processes/{id}/stages` `{ names, before? }`, `PUT …/stages` `{ order: [ids] }`, `DELETE …/stages/{stageId}` (answers `undo`: history entries to undo, in that order) — add, order, take out the stages of a process (owner/admin); remove takes away only its link to the process (the stage stays in Knowledge, and learning never puts it back; adding it again does); a stage left out of `order` keeps its place; at most 60 per process; one a connected source teaches answers 409 on remove. Rename: `knowledge_edit_entity`. Who does it, systems, documents: `knowledge_edit_connection`. What comes in / goes out, decisions, notes: `knowledge_edit_fact` on the stage, one fact per line |
| `knowledge_fill_place` | `POST …/knowledge/company-map/places` (`fill`, owner/admin) · `/places/undo` (`undo`) · `GET …/places/who` (`who`) · `POST …/places/ask` (`ask`) · `/places/ask/{askId}/undo` (`take_back`) · `…/asks/{askId}/answer` (`answer`, `dont_know`: only a colleague's question) — what is missing on the map, filled or asked; only with the new look on, else it says it is off and changes nothing |
| `knowledge_linked_text` | `GET …/knowledge/entities/{id}/texts` (with `link_id`: `…/texts/{linkId}/versions`) — the page text linked to an entry ([above](#a-pages-text-in-a-knowledge-entry)) |
| `knowledge_page_headings`, `knowledge_link_text`, `knowledge_unlink_text` | `GET …/texts?page=`, `POST …/texts`, `DELETE …/texts/{linkId}` or `…/texts?page=` (owner/admin who can open the page) — see a page's parts, link them, unlink them |
| `knowledge_edit_linked_text`, `knowledge_bring_back_text` | `PUT …/texts/{linkId}`, `POST …/texts/{linkId}/bring-back` (page editor) — change a part's text, or put an earlier one back, as a new version of the page |
| `knowledge_explore` | `GET …/knowledge/explore` — people, profiles, processes, documents or systems, 50 at a time, grouped and filtered, every group's count. Systems: say `systems` (the real ones); a spreadsheet, hand work or a link is listed apart |
| `knowledge_connector_source` | `…/knowledge/sources/connectors/{connectionId}` (+ `/plan`, `/approve`, `/sync`) — learn from a connector: status, turn on (returns the preview), preview, approve, update now, turn off ([above](#learn-from-a-connector-owners-and-admins)) |
| `knowledge_structure` | `…/knowledge/company-map/structure[/{id}[/apply\|/undo]]` (owner/admin) — a photo or an outline as a draft of processes, stages, tasks and subtasks: `draft`, `show`, `edit`, `apply` (after the person's yes; all or `ids`), `undo` the newest apply, `discard` ([above](#the-company-map-everyone-reads-owners-and-admins-confirm)) |
| `knowledge_review_batch` | `POST …/knowledge/review/preview` then `…/review/apply` (owner/admin) — several proposals in one go: `action` (`confirm` or `discard`) with `ids` (up to 200) or `type`. Preview marks `toEveryone` (confirming shows it to the whole team: pass those ids again in `toEveryone` on apply, only after the person agreed) and `failed`; apply answers `done` / `failed` per id |
| `knowledge_cleanup` | `GET` / `POST …/knowledge/cleanup` (owner/admin) — the tidy-up: preview in words with each group's id, `apply` the groups the person approved, `undo` the newest ([above](#tidy-up-what-it-learned-owners-and-admins)) |

Pass `workspace_id` when the person has several workspaces (the tool asks otherwise).

## REST API

All routes require workspace membership (`status` and `reindex` also accept an instance admin). When Knowledge is off, root `GET` returns `{ "enabled": false }` and per-note routes return `404`.

| Method | Endpoint | Who | Purpose |
| --- | --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/knowledge` | Member+ | Settings + counts (`enabled`, `counts`, `lastUpdated`, `total`) |
| `GET` | `/v1/workspaces/{id}/knowledge/status` | Member+ (instance admin too) | Training progress (`queued`, `processed`, `total`, `running`, `lastProcessedAt`) — 24h window — plus `corpus`, per-source status ([reindex](#re-learn-everything-reindex)) |
| `GET` | `/v1/workspaces/{id}/knowledge/checks` | Admin+ | Knowledge checks: `{ checks, suggestions, score: { passed, total, not_run, to_set, got_worse }, history, schedule, next_run_at, cost: { per_run_micro_usd, per_month_micro_usd: { daily, weekly, monthly } }, limits }`. Each check: `{ id, question, expected: { id, kind, title } \| null, expected_hidden, must_say, status: pass\|fail\|gone\|null, rank, cause, detail, got_worse, checked_at, auto }`. `cause`: `not_read`, `words`, `outranked`, `says_missing`, `says_elsewhere`. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks` | Admin+ | `{ "question", "expected"?: { "id", "kind": page\|asset\|connector }, "must_say"? }` or `{ "questions": [ … ] }` (strings or the same objects, at most 50). `201 { added, score }`. At most 100 checks (`409 LIMIT_REACHED`). |
| `PUT` / `DELETE` | `/v1/workspaces/{id}/knowledge/checks/{checkId}` | Admin+ | Change `question`, `expected` or `must_say`; remove one. Removing a suggested one keeps it from being suggested again. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/run` | Admin+ | `{ "ids"?: [ … ] }`; at most 20 per call, so send `{ "since": "<started ISO time>" }` again until `remaining` is 0. Searches as the caller. `{ results, score, remaining }`. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/suggest` | Admin+ | Write suggested checks for sources no check names yet: questions a small AI model writes from each source's text (once per source, workspace AI budget), or its title and heading when AI is unavailable. `{ added, suggestions }`. At most 20 waiting. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/accept` | Admin+ | `{ "ids"?: [ … ] }` (none = all). Suggested checks become checks. `{ added, suggestions, score }`. |
| `POST` | `/v1/workspaces/{id}/knowledge/checks/{checkId}/reread` | Admin+ | Have Knowledge read the check's page or file again. `{ queued: true, next }`; run the check again about a minute later. |
| `PUT` | `/v1/workspaces/{id}/knowledge/checks/schedule` | Admin+ | `{ "schedule": off\|daily\|weekly\|monthly }`. Scheduled runs search as the person who set it. |
| `GET` | `/v1/workspaces/{id}/knowledge/tree` | Member+ | All note summaries grouped by kind (no bodies) |
| `GET` | `/v1/workspaces/{id}/knowledge/files/{path}` | Member+ | One note — full markdown body, `sources` (artifact ids) and `source_artifacts`. `node.incomplete: true` only when its summary was cut off |
| `GET` | `/v1/workspaces/{id}/knowledge/from/{artifactId}` | Member+ | Notes learned from one artifact (the reverse of `sources`) |
| `PUT` | `/v1/workspaces/{id}/knowledge/files/{path}` | Member+ (`index.md`: Admin+) | Replace markdown; marks hand-edited |
| `DELETE` | `/v1/workspaces/{id}/knowledge/files/{path}?forget=1` | Admin+ | Delete; `forget=1` stops re-learn |
| `POST` | `/v1/workspaces/{id}/knowledge/enable` | Admin+ | Turn learning on/off |
| `POST` | `/v1/workspaces/{id}/knowledge/reindex` | Admin+ (instance admin too) | Re-learn every page and File (or `{ "artifactIds": [...] }`) even when unchanged → `202 { queued, remaining, skipped, reasons, replaced }`; 300 per call, the next call carries on; once per 10 min |
| `POST` | `/v1/workspaces/{id}/knowledge/backfill` | Admin+ | Queue up to 200 recent live pages for notes, and every page and File for search → `{ queued, kicked, corpus, corpusRemaining }` |
| `GET` | `/v1/workspaces/{id}/knowledge/search?q=&limit=&full=1&format=md` | Member+ | Cited passages from Files and pages (hybrid search); `full=1` returns whole passages instead of 700-char snippets |
| `GET` | `/v1/workspaces/{id}/knowledge/sources?limit=` | Member+ | What has been learned: counts by status and kind, recent sources, and the connectors that teach it |
| `GET` / `PUT` | `/v1/workspaces/{id}/knowledge/sources/connectors/{connectionId}` | Member+ / Admin+ | A connector as a source: state; switch, instructions, schedule ([learn from a connector](#learn-from-a-connector-owners-and-admins)) |
| `POST` | `/v1/workspaces/{id}/knowledge/sources/connectors/{connectionId}/plan` · `/approve` · `/sync` | Admin+ | Preview what it would learn · approve that version (learns now) · update now |
| `GET` | `/v1/workspaces/{id}/knowledge/entities?type=&q=&status=&limit=&offset=` | Member+ | Entities by mentions + `types` with counts; `next_offset` pages on |
| `GET` | `/v1/workspaces/{id}/knowledge/entities/{entityId}?format=md` | Member+ | One entity: facts, relations, quoted mentions; `layout` by its type's properties, its type's saved `views`, and `origin` (the connected systems' lists it comes from) |
| `GET` / `POST` | `/v1/workspaces/{id}/knowledge/views` | Member+ / Admin+ | The saved views; save one ([saved views](#saved-views-owners-and-admins-define-everyone-runs)) |
| `POST` | `/v1/workspaces/{id}/knowledge/views/preview` | Admin+ | Run a view that is not saved yet on one `entity` |
| `GET` / `PUT` / `DELETE` | `/v1/workspaces/{id}/knowledge/views/{name}` | Member+ / Admin+ | Run it (`?entity=&limit=`); change or save it; remove it |
| `GET` | `/v1/workspaces/{id}/knowledge/views/{name}/coverage` | Admin+ | How far it reaches over every thing of its type; `blockers` biggest first ([coverage](#what-a-saved-view-still-misses-coverage-and-the-fix-queue-owners-and-admins)) |
| `GET` | `/v1/workspaces/{id}/knowledge/views/{name}/suggestions?kind=pair\|same` | Admin+ | The fix queue: look-alikes to join, with `payoff`, `evidence` and stable `id`s |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map` | Member+ | The company map (`ETag`, `304` on `If-None-Match`) |
| `GET` | `/v1/workspaces/{id}/knowledge/processes/{processId}/board[?with=entity]` | Member+ | One process opened: `who`, `how`, `with`, `out`, `gaps`, `neighbors` (6 of each + totals); `with=entity` adds the process's own entity read in `entity` (one request for both) |
| `GET` | `/v1/workspaces/{id}/knowledge/explore?type=&group=&filter=&q=&offset=&limit=` | Member+ | A page of one kind of thing with `groups`, `gapGroups`, `next`, `perProcess`, and for `system` `systems` (how many are real) |
| `GET` · `POST` | `/v1/workspaces/{id}/knowledge/recommendations` · `/recommendations/dismiss` · `/recommendations/restore` | Member+ (scoped per reader) | To improve: the person's cards; "Doesn't apply" `{"id"}` and its Undo |
| `GET` · `POST` | `/v1/workspaces/{id}/knowledge/asks` · `/asks/{askId}` · `/asks/{askId}/answer` | Member+ (not External; only the person asked) | Questions to the owners: the person's open questions, and their answer `{"answer", "to"?}`; `undo` when it filled a place a colleague asked about |
| `GET` / `PUT` · `GET` | `/v1/workspaces/{id}/knowledge/asks/settings` · `/asks/preview?member=` | Member+ / Admin+ · Admin+ | The weekly email switch (`{"email"}`, off by default) and its preview, never sent |
| `GET` / `PUT` | `/v1/workspaces/{id}/knowledge/company-map/rules` | Member+ / Admin+ | `roles`, `codes` (the code → process map) and the `convention` found in the data |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/as-of?month=YYYY-MM` | Member+ | The company at the end of that month vs today: `hide` (made since: `id`, `from`, `to`, `owner`) and `add` (ended, in force then: names, types, `since`, `until`); per reader, `capped` past 5,000 |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/history/{thingId}` | Member+ | A thing's history: `entries[]` (`kind`: `ended` · `linked` · `confirmed` · `edited` · `merged` · `still` · `answered` · `undone` · `learned`; `at`, `other`, `by` / `source`). Only entries whose source and things the reader may open; owners and admins also get the rest without names (`hidden`) |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/what-if?id={thingId}` | Member+ | Only with the new look on (`404` otherwise): what happens without that thing. `steps` (`effect`: `stops` · `waits` · `touched`, `reason`, `n`, `on`, `by`), `stopsAt`, `left` (what nobody else has in charge), and for a person or a position `cover` (empty: the map does not say) and `could`. Per reader; an External member gets no numbers, and `404` for a person or a position |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/types` | Member+ | Only with the new look on (`404` otherwise): the map by type. `types` (`total`, `steps`: the processes its things are in, `loose`: how many are in none) and `relations` between types (`from`, `rel`, `to`; `words` when `rel` is `said`). Per reader: a member gets the types they can open and the ones nothing is of yet, owners and admins every type of the team; an External member gets no numbers and nothing about people or positions |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/today` | Member+ | Only with the new look on (`404` otherwise): what people filled in on the map today. `n`, `people` and the latest 50 in `items` (`slot`, `at`, `to`, `by`, `when`). What was undone is not counted. The day is the workspace's, by its check-in time zone (`zone`); without one, `?tz=`, then UTC. Per reader; an External member gets `external: true` only |
| `POST` | `/v1/workspaces/{id}/knowledge/company-map/places` | Admin+ (`me`: Member+) | Only with the new look on (`404` otherwise): fill a missing place, `{"slot", "id", "thing"}` (`slot`: `owner` · `people` · `procedures` · `systems` of a process, `cover` of a person, `me` with no `id`) → `undo`, or `already`. A job as `thing` in `people` places everyone who has it with one link (`people`: how many had no process). Never replaces an owner (`409 TAKEN`). For `me`, a member only as the person the map suggests |
| `POST` | `/v1/workspaces/{id}/knowledge/company-map/places/undo` | Member+ (not External) | Take it back as it was, `{"undo"}`: only who made it, for 7 days; twice is safe; `409` when someone changed it since |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/places/who?slot=&id=` | Member+ (not External) | Colleagues who may know, the most likely first: `who[]` with `id`, `name`, `why` (`self` · `boss` · `owner` · `works` · `admin`) |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/places/answers?slot=&id=` | Member+ (not External) | What members answered about it, waiting for this owner or admin: `answers[]` with `id`, `text`; empty for anyone else |
| `POST` | `/v1/workspaces/{id}/knowledge/company-map/places/ask` · `/v1/workspaces/{id}/knowledge/company-map/places/ask/{askId}/undo` | Member+ (not External) | Ask one of them, `{"slot", "id", "to"}` → the question's `id` (`already`: they had it); no email. `409 TAKEN` when it is filled. Take it back while nobody answered it |
| `POST` | `/v1/workspaces/{id}/knowledge/company-map/still` | Admin+ | "Still the same" `{id}`: a touch in the thing's history |
| `GET` | `/v1/workspaces/{id}/knowledge/sources/preview` | Member+ | A file or a page previewed: `ref`+`kind`, `thing` or `slug`, `about`; `{open, source, passage, things, doc}` only when the reader may open it, else `{open: false, denied}` |
| `GET` | `/v1/workspaces/{id}/knowledge/company-map/learning` | Member+ | How it learns: sources and their state, types, language, glossary, rules, connections, saved questions, what it learned lately — per reader, `canEdit` for owners/admins |
| `GET` · `POST` | `/v1/workspaces/{id}/knowledge/processes/proposals[?quotes=1]` · `/proposals/confirm` · `/proposals/dismiss` | Admin+ | What the map proposes to connect (`code`, `owner`, `profile`, `system`, `page`, `agent`, `flow`), each with its `reason` and how sure (`sure`: `high` · `mid` · `low`); `quotes=1` adds a passage that says it (`quote: {text, source}`, only from sources you may open); answer it (`{"ids": […]}`) |
| `POST` | `/v1/workspaces/{id}/knowledge/processes/{processId}/place` · `/processes/suggest` | Admin+ | Put a page or agent in a process; place code values, job titles, systems, pages and agents with AI (proposals) |
| `GET` · `POST` | `/v1/workspaces/{id}/knowledge/processes/{processId}/by-code[?value=05&segment=1&stage=…]` · `POST …/processes/by-code/{runId}/undo` | Admin+ | Documents by their code: preview `{ value, segment, documents: [{ id, name, code, linked }] }` (no writes) · apply `{ value, segment?, ids?, stage? }` (`stage`: into that stage of the process; needs `ids`) → `{ applied, already, runId }` (idempotent; foreign ids ignored) · undo → `{ undone }` (only that run, 7 days) |
| `PUT` | `/v1/workspaces/{id}/knowledge/processes/{processId}/band` | Admin+ | `{"band": "chain" \| "management" \| "support" \| null}`: the team's band for a step; the map is rebuilt before it answers |
| `GET` / `POST` | `/v1/workspaces/{id}/knowledge/me` | Member+ | The person you are on the map; confirm or refuse the suggestion |
| `GET` · `PUT` | `/v1/workspaces/{id}/knowledge/members/persons` · `/members/{userId}/person` | Admin+ | Who each member is |
| `GET` | `/v1/workspaces/{id}/knowledge/graph?focus=&depth=&limit=&lean=` | Member+ | Nodes + edges (neighbourhood by the connections you may see, or top entities); `lean=1` = the lean shape, and without `focus` the company network with `shown`/`capped`/`total`; `asOf=YYYY-MM` (lean, no focus): the network at the end of that month The company network carries an `ETag`: send `If-None-Match` for a `304` when nothing you see changed. |
| `GET` | `/v1/workspaces/{id}/knowledge/usage?days=30` | Admin+ | Metered cost: AI, storage, vectors (micro-USD, tracking only) |

**Writing a note (`PUT .../knowledge/files/{path}`).** `{path}` must end in `.md` (e.g. `topics/retention.md`). Send the note itself as `Content-Type: text/markdown`, or JSON `{"content": "<markdown>"}`. The markdown must start with frontmatter carrying `kind` (`artifact-digest`, `topic`, `entity`, `decision`, `timeline`, `overview`), `id` and `title`:

```markdown
---
kind: topic
id: topic.retention
title: Retention
topics: [retention]
---
Retention overview.
```

A note that wouldn't parse (no frontmatter, missing `kind`/`id`/`title`, unknown `kind`) or a JSON body without a string `content` is rejected with `400 VALIDATION_ERROR` (`param: "content"` or `"path"`) — nothing is stored.

The overview, `index.md`, is loaded into every member's assistant, so only owners and admins can write it — a member gets `403 FORBIDDEN` with a hint. `kind: overview` and `id: index` belong to that path only (`400` elsewhere). Agents receive the overview quoted as workspace data inside `<workspace_knowledge>` tags, never as instructions.

**A page that stops being open to everyone.** When a page goes private or into the trash, every note citing it in `sources` (topics, entities, the timeline, the overview) is withheld from other members and their assistants at once, and the next nightly consolidation rebuilds it from the pages still open to all (a note left with none is removed). Notes keep every source id; the API shows the newest 50.

**Sources ↔ notes.** `GET …/knowledge/files/{path}` returns `source_artifacts`, one per id in `sources`: `{ id, slug, title, url, available }`, where `url` is the absolute `$ORIGIN/a/{slug}/` link. When the artifact is deleted, held, in another workspace or private to someone else, it comes back `available: false` with no title, slug or url. The reverse, `GET …/knowledge/from/{artifactId}`, returns `{ enabled, notes: [{ path, kind, id, title }] }` (max 50) — empty when you may not open that artifact, `enabled: false` when Knowledge is off. Home shows these as "Knowledge from this artifact" in the Inspector's Details.

## Related

- [workspace-assistant.md](workspace-assistant.md) — `knowledge_search` / `knowledge_get` / `knowledge_entity` / `knowledge_facts` / `knowledge_status` tools
- [workspace-context.md](workspace-context.md) — Guidance files (same REST as context)
- [catalog.md](catalog.md) — governed map of your *data* (complementary to Knowledge)
- [../core/workspace-home.md](../core/workspace-home.md#workspace-lenses) — Knowledge lens in Home
- [api.md](api.md#workspace-knowledge) — endpoint table
