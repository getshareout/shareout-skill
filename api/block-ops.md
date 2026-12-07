# REST API: Block ops (edit a whiteboard, grid, doc or deck with JSON)

A **block** is a ready-made tool inside a page (`<so-canvas block="board">`, `<so-deck block="deck">`…).
Its content is a list of items. You never write the tool's HTML: you send **ops** (JSON) and
everyone who has the page open sees the change live. Engines and their kinds: `GET /v1/blocks`.

| Call | Access |
|---|---|
| `GET /v1/data/{artifact}/blocks/{block}` | read the page |
| `GET /v1/data/{artifact}/blocks/{block}?format=text` | read the page |
| `GET /v1/data/{artifact}/blocks/{block}?format=md` | read the page |
| `POST /v1/data/{artifact}/blocks/{block}/init` `{ type, preset?, ops? }` | edit the page (`data:write` token) |
| `POST /v1/data/{artifact}/blocks/{block}/ops` `{ ops, if_version? }` | edit the page (`data:write` token) |

## Ops

```json
{ "ops": [
  { "op": "add", "item": { "k": "a", "kind": "note", "text": "Idea", "x": 0, "y": 0 } },
  { "op": "add", "item": { "k": "b", "kind": "note", "text": "Inside a", "parent": "a" } },
  { "op": "update", "id": "a", "changes": { "text": "Better idea", "x": null } },
  { "op": "move", "id": "a", "index": 0 },
  { "op": "remove", "id": "old1" },
  { "op": "meta", "changes": { "title": "Plan" } }
], "if_version": 12 }
```
→ `{ "success": true, "data": { "version": 13, "applied": 6, "ids": { "a": "a", "b": "b" } } }`

- **Ids:** send `id` to choose it, or a key `k` (later ops in the same call use `k` as the id;
  when `k` is letters/digits/`_`/`-` it becomes the id). Without either, an id is generated.
- **Fields:** the kind's own fields (its manifest) plus `x, y, w, h, rot, z, parent, style, bind`
  on every kind. In `update`, `null` removes a field. `kind` and `id` never change.
- **Order:** every top-level item (no `parent`) is in `order`; `move` changes it (top-level
  only). Setting `parent` takes an item out of `order`; clearing it puts it at the end. Removing
  an item removes what is inside it. `id`, `k` and `kind` never change.
- **Formatted text:** a `"format": "ytext"` field takes a string, inline Markdown in
  `<field>_md` (`{ "text_md": "Ship **today**, see [plan](https://x.co/p)" }`) or a delta
  (`[{ "insert": "today", "attributes": { "bold": true } }]`; marks `bold`, `italic`, `code`,
  `strike`, `link`). Links other than `http(s):` / `mailto:` lose the link, keep the words.
- **All or nothing:** one bad op refuses the whole call with `400` naming the op and listing
  what is allowed (`hint`). Nothing is applied.
- **Limits:** 500 ops and 1 MB per call → `413`. Split bigger changes.
- **Conflicts:** `if_version` = the `version` you read. If someone changed the block since,
  `409 VERSION_CONFLICT`; the message carries the current version: read again, retry.

## Create and read

`init` creates the block once: `{ "type": "canvas", "preset": "whiteboard", "ops": [...] }`.
Again with the same type → `applied: 0`, nothing changes; with another type → `409`.

`GET` returns `{ type, schemaVersion, version, meta, items: [...], order }` (a block nobody
started: `type: null`, `version: 0`; `ops` on it → `404`, call `init`). Every write is audited. Text fields come
back as plain strings, or as a delta when they carry formatting. `?format=md` returns Markdown
(a doc as headings, lists, to-dos, quotes, tables; other engines as an outline). `?format=text` returns the title and every text field in order, one per
line (for search, Knowledge, summaries).
