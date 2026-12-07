# sdk.knowledge

The artifact's own workspace Knowledge from the running page: search it (Files + pages), read one thing laid out by what its type has, run a saved view.

```js
const { hits } = await sdk.knowledge.search('inspection periodicity', { limit: 5 });
for (const h of hits) console.log(h.cite, h.source.title, h.source.url, h.locator, h.text);
```

Each hit: `text`, `locator`, `score`, `cite`, `url`, and `source: { kind, id, title, url }`. `limit` is 1-30 (default 10). Passages are ~700-character excerpts; pass `{ full: true }` to get each whole passage (up to ~1500 characters) when you need to show a cited section in full.

**Who can call it:** only a signed-in *internal* member of the artifact's workspace. Anonymous, public-link and external viewers get 401/403. Hits are filtered to documents that member can open (private pages/files owned by others never appear), and what Knowledge learned from a data source appears only when the viewer and every author of the page can use that data source. The viewer's own private pages and files appear only on a page the viewer wrote. Scope is always the artifact's own workspace; Knowledge must be enabled for it. Calls are metered as `knowledge_search`.

REST: `GET /v1/data/{artifactId}/knowledge/search?q=&limit=&full=1`.

## One thing, laid out by its type

```js
const p = await sdk.knowledge.entity('Person', 'Ana Gómez');   // or sdk.knowledge.entity(id)
p.properties['has role']?.name;        // a reference ("one"): { id, name, type, status, sources } or null
p.properties['cost center']?.value;    // a value: { value, unit, source, status } or null
p.collections['authored'];             // a collection ("many"): { count, items: [{ id, name, type, status, sources }] }
p.missing;                             // required properties nothing fills yet, e.g. ['has role']
p.other;                               // { facts, connections } the type does not describe
p.views;                               // saved views for its type, e.g. ['tasks']
```

Keys are the property names the team gave in Rules (`GET …/knowledge/schema`). By type and name, an exact name or alias wins, then the closest match; 404 when the viewer can see nothing by that name. A type with no properties returns empty `properties`/`collections` and everything under `other`.

## A saved view

```js
const { results, count, truncated } = await sdk.knowledge.view('tasks', p.id, { limit: 20 });
for (const t of results) console.log(t.name, t.via.map((v) => v.name).join(' → '), t.sources);
```

A saved view is a named path the team defined once (`for each Person, Procedure reached through has role → responsible in`). Results: what the team confirmed first, then most mentioned; `via` = the things one path goes through; `limit` 1-100 (default 50); `truncated` = there may be more. Running it on an entity of another type is 400; an unknown view is 404. Worked out on every call, nothing stored.

Both follow the same visibility rule as search: a value, link or hop learned only from something the viewer can't open is left out (a required one then shows in `missing`).

REST: `GET /v1/data/{artifactId}/knowledge/entity?type=&name=` (or `?id=`), `GET /v1/data/{artifactId}/knowledge/views/{name}?entity=&limit=`.
