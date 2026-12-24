# Blocks and page templates

Ready-made, collaborative tools a page can hold: a whiteboard (`canvas`), a table (`grid`), a
document (`doc`) and slides (`deck`). Each lives in a **block**: a tag on the page
(`<so-canvas block="board" preset="whiteboard">`) whose content everyone edits live. An agent does
not write the tool's HTML: it makes a page from a **template** in one call, then changes a block
with a few rows of JSON.

**Prefer this over writing a page** when the person wants a whiteboard, diagram, mind map, org
chart, a shared doc or slides.

## Make a page from a template

```http
GET  /v1/page-templates?category=ventas&lang=es        # public, no token; &previews=1 adds preview_svg (a small SVG)
POST /v1/page-templates/{id}/use                        # token with artifacts:publish (or the Home session)
     { "workspace_id": "wsp_…", "folder_id": "fld_…", "title": "Retro de diciembre", "slug": "retro-de-diciembre" }
→ 201 { "artifact_id", "slug", "url", "title", "reused": false, "blocks": ["board"], "tables": [] }
```

- The page is **private** to the caller until shared, in that workspace (and folder, if given),
  under the same rules as `POST /v1/publish`.
- Calling again with the same template, folder and title returns the same page (`200`,
  `reused: true`) instead of a copy, and finishes anything a failed first call left out.
- `502 TEMPLATE_INCOMPLETE` carries `artifact_id`: the page exists; call again to finish it.
- `slug` (optional): a clean address for the page (`<workspace>/<slug>`, lowercase letters, digits
  and hyphens, ≤ 80, not a reserved path such as `home`). The same caller, template and slug again
  returns the same page; an address another page holds is `409 SLUG_TAKEN` (never republished over).
- The page remembers its template. In a **public showcase workspace** (the instance's
  `PUBLIC_SHOWCASE_WORKSPACES`, e.g. try.shareout.site), a page made from a ready-made template
  shows people outside the workspace "Use this template" in the viewer's bar; it goes to
  `/use-template/{id}` (sign in, pick a workspace, get your own copy). Customers' workspaces never show it.
- When the instance has a lead inbox (`LEAD_INBOX_WORKSPACE`), every showcase page also shows outsiders
  one "leave your email" button (`POST /_lead`). A showcase page opens that same form from its own
  button with `parent.postMessage({ type: 'shareout:lead', source: '<short-slug>' }, '*')`; never
  build a second email form or a WhatsApp link on a showcase page.
- Ready-made templates carry a meta description, Open Graph and a Twitter card in their `<head>`
  (Spanish); change them on your page with `edit_artifact` like any other part of the head.
- Not the email templates of `/v1/templates` ([templates.md](templates.md)).

### The templates

Categories `compartir` (pages made to send around), `equipo`, `ventas`, `operaciones`. Every one opens already filled with example content
(generic names and numbers) for the person to replace.

| id | category | blocks (engine) | tables | what it is |
|---|---|---|---|---|
| `pizarra` | equipo | `board` (canvas, whiteboard) | — | Team whiteboard: frames Ideas / Próximos pasos / Decisiones with notes |
| `diagrama` | operaciones | `flow` (canvas, diagram) | — | Order → approval → delivery flow, a decision diamond, labelled connectors |
| `retro` | equipo | `board` (canvas, whiteboard) | — | Retro: Qué salió bien / Qué mejorar / Acciones |
| `stock` | operaciones | `productos`, `pedidos` (grid, table) | `productos`, `pedidos` | Stock (price in ARS, value `=[Precio]*[Stock]` shown as ARS, restock alert column `=IF([Stock]<[Mínimo],"Reponer","")` with `alert: true`) and customer orders (total `=[Cantidad]*[Precio unitario]` in ARS, status) |
| `crm` | ventas | `oportunidades` (grid, table) | `oportunidades` | Deals: stage, amount (ARS), probability (percent, stored 0.7), weighted `=ROUND([Monto]*[Probabilidad],0)` shown as ARS, next step, date |
| `minuta` | equipo | `minuta` (doc, page) | — | Meeting notes: attendees, topics, decisions, action items with owners |
| `propuesta` | ventas | `propuesta` (doc, page) | — | Sales proposal: context, goal, scope, timeline (a table), investment, next steps |
| `deck-ventas` | ventas | `deck` (deck, blank) | — | 8-slide sales deck: problem, solution, big number, before/after, chart, quote, next steps |
| `agenda` | compartir | `ajustes` (grid, table; shown to the owner and editors only) | `ajustes`, `reservas`, `reservas_datos` | Meeting booking page: visitors pick a free time and book. Settings are the rows of `ajustes` (`ajuste`, `valor`: meeting name, intro, host name `Tu nombre` and place `Dónde` (both only shown, empty = hidden), minutes, working days, hours, IANA time zone, days ahead, minimum notice in hours, maximum per day) — change them with the table API, never the HTML. Two modes, chosen by the page itself. **Tables (default):** a booking is a row of `reservas` with `inicio` / `fin` (UTC ISO) and nothing else, which everyone who opens the page reads (taken times), plus a row of `reservas_datos` (`reserva` = that row's id, `inicio`, `nombre`, `email`, `nota`) that only the owner and editors read (`read: "editors"`). Never add name or email columns to `reservas`. Both take rows from anyone the page lets write (`add: anyone`): `use_template` turns the page's `allow_anon_write` on, so once the owner makes the page public a visitor books with a name and an email, no account and no code. For one time the first `reservas` row stored is the booking. A visitor with no account cancels from the confirmation screen (a `reservas` row `{cancela, secreto, inicio}` whose `secreto` hashes to the booking's `clave`); a signed-in one deletes their own row. **Google Calendar:** when the page's owner connected their calendar and turned bookings on from the page's own card (`sdk.calendar.status().enabled`), free times, bookings, invitations and who booked are `sdk.calendar` ([sdk/calendar.md](../sdk/calendar.md)); the page sends the `ajustes` rows as the limits and sends them again when they change. In calendar mode the owner chooses who can book from the page (`who_can_book`: anyone with the link, or confirmed emails only). Opening it to people without an account takes one step: make the page public (the workspace's visitor limit must be `yes`). To close it again, make it private or set `allow_anon_write: false` on the page |
| `links` | compartir | — | `ajustes`, `links`, `clics` | Links page for a bio: five styles, QR card, story image; taps per link in `clics` |
| `encuesta-en-vivo` | compartir | — | `ajustes`, `preguntas`, `sala`, `resultados`, `respuestas`, `votos` | Live poll and trivia: the room votes by phone; right answers live in `respuestas` (editors read) |
| `invitacion` | compartir | — | `ajustes`, `asistentes`, `respuestas`, `respuestas_datos` | Event invitation: yes / maybe / no in `respuestas`, who they are in `respuestas_datos` |
| `catalogo` | compartir | — | `ajustes`, `productos`, `pedidos` | Product catalog: the order goes to the owner's WhatsApp and to `pedidos` |
| `testimonios` | compartir | — | `ajustes`, `testimonios`, `recibidas` | Review wall: new reviews wait in `recibidas`; an approved one is copied to `testimonios` |
| `formulario` | compartir | — | `ajustes`, `preguntas`, `respuestas` | One question per screen; questions are rows of `preguntas` |
| `cuando-nos-juntamos` | compartir | — | `ajustes`, `horarios`, `nombres`, `votos`, `participantes` | Pick a date: options in `horarios`, votes in `votos`, who voted in `participantes` |

The seven without blocks are pages of their own (no `read_block` / `edit_block`): change them through
their rows, never the HTML. `ajustes` rows are `ajuste` / `valor` / `ayuda` / `ejemplo`; write only `valor`.
The tables visitors fill (`clics`, `votos`, `pedidos`, `recibidas`, `participantes`, `respuestas` of the
form and the invitation, `respuestas_datos`) take rows from anyone once the owner makes the page public;
those with personal data, and the trivia's answers, are read by the owner and editors only.
Page code finds its own public address in `pageUrl` of the `shareout:init` message (`e.data.data.pageUrl`),
and may use the clipboard, the phone's share sheet and full screen.

A grid's rows live in the page's table of the same name: fill it with the table API
(`POST /v1/data/{artifact}/tables/productos/rows`) or `edit_block` for its columns. Grid formulas
name columns by name (`=[Precio]*[Stock]`, or `=Precio*Stock` for one-word names) or by letter
(`C` = this row's value in the third column); a percent column holds the fraction (0.7 = 70 %).
The other template tables take rows from the page's owner and editors only (manifest `write: "collaborator"`;
the owner opens them to more people with `set_table_permissions` or in Home).

MCP / assistant:

```text
list_templates { "category": "operaciones", "lang": "es" }
use_template   { "template_id": "stock", "workspace_id": "wsp_…", "folder": "Operaciones", "title": "Stock sucursal centro" }
use_template   { "template_id": "deck-ventas", "title": "Propuesta para el cliente" }   # the person's workspace when there is one
use_template   { "template_id": "pizarra", "slug": "pizarra-online-para-equipos" }   # a clean address (try.shareout.site/pizarra-online-para-equipos)
```

Then change it: `read_block` to see the ids, `edit_block` with a few ops (e.g. add a slide, rename
a frame, add a column).

## Save a page as a team template

A page made of blocks can become a template of its workspace: built once, reused by the team and its
agents with `use_template`, with no page to write and no AI spent.

```http
POST   /v1/workspaces/{ws}/page-templates   { "artifact_id": "art_…", "title": "Retro semanal",
         "description": "Una línea", "category": "equipo", "include_rows": false }   → 201 { template }
GET    /v1/page-templates?workspace={ws}&lang=es   # ready-made (source "shareout") + the team's own (source "workspace")
PATCH  /v1/workspaces/{ws}/page-templates/{id}   { title?, description?, category? }
DELETE /v1/workspaces/{ws}/page-templates/{id}
POST   /v1/page-templates/{ptpl_…}/use   { "workspace_id": "{ws}", "title": "Retro de enero" }
```

- Only the page's owner or an editor saves it (token: `artifacts:publish`); only internal members of
  that workspace list or use it. Another workspace gets `404`.
- It keeps the live page, each block's content (as ops, item ids kept) and its tables' columns.
  `include_rows: true` also keeps the rows (at most 1,000 per table: `413 TOO_MANY_ROWS`; 1.5 MB in
  all: `413 TEMPLATE_TOO_LARGE`). Comments, presence, views, share links and secrets never travel;
  row ids, timestamps and `_`-fields are dropped. A page with an `access_policy` is saved without rows
  even with `include_rows: true` (`has_rows: false`).
- `category`: `equipo`, `ventas`, `operaciones` or `otra` (default). One-file pages made of blocks only
  (`400 NOT_A_BLOCK_PAGE`); 200 templates per workspace (`409 TEMPLATE_LIMIT`).
- Rename or delete: whoever saved it, or a workspace owner or admin (`can_manage` in the list).

MCP / assistant: `save_as_template { "artifact_id": "…", "title": "Retro semanal", "category": "equipo" }`;
`list_templates` includes the team's own (MCP: `workspace_id` when the person has several).

## What a block holds

```http
GET /v1/blocks?lang=en            # engines: tag, item kinds, presets (public)
GET /v1/blocks/{engine}           # { manifest, example_ops } (public)
```

The manifest lists each item **kind** with its fields as JSON Schema. Fields with
`"format": "ytext"` are text people type together (see "Formatted text" below).

### Per engine: what an agent writes

- **Whiteboard** `<so-canvas block="board" preset="whiteboard">`: `note`, `shape` (`rect`,
  `ellipse`, `diamond`, `band`), `text`, `frame` (`title`; children set `parent` = the frame and
  keep board coordinates inside the frame's box) with `x, y, w, h`; `connector` (`from`, `to`, `label`, `route`: straight | elbow); `image`, `icon`.
  `{ "op": "add", "item": { "k": "n1", "kind": "note", "parent": "f1", "text_md": "**Risk:** prices", "x": 24, "y": 24 } }`
  Leave `x` / `y` out and the item goes to its frame's next free slot (or right of everything); missing `w` / `h` get the toolbar size. `style.font`: `"bold"`, or `"display"` (headline font) for titles and big numbers.
  Tour (presentation): `{"op":"meta","changes":{"tour":{"steps":["frame-a","kpi",…],"autoplay":true,"seconds":4}}}` — the **Recorrido** button flies the camera stop by stop (default stops: top-level frames in reading order); `autoplay` plays it once for viewers who can't edit, and stops when they touch the board. Steps are item ids (or `k` keys from the same call); unknown ids are refused.
- **Table** `<so-grid block="stock" table="productos">`: `column` items (`field`, `name`,
  `type`: text | number | currency (+ `currency`: "ARS"; unset = the page region's own, `es-AR` → ARS, else USD) | percent (store 0.25 for 25 %) | date |
  checkbox | select (+ `options`) | formula (+ `formula`: `=ROUND([Precio]*[Stock],2)`, `=Precio*Stock`
  or letters `=C*D`; + `format`: number | currency | percent to show its result that way, with
  `currency` and, for number/percent, `decimals`); `alert: true` on one column (e.g. `=IF([Stock]<[Mínimo],"Reponer","")`) shows a set value as a red pill and a red chip in the bar with the column name and the count, a click shows only those rows; `total: true` adds the column's sum to a Total row pinned at the bottom; select options show as coloured pills, done-like words green, lost-like red). Dates show dd/mm/yyyy in es. Money shows whole amounts without decimals and
  thousands always grouped (`$ 4.800`, `$ 4.800,50` in ARS on an `es-AR` page), in the page's `<html lang>`. A preset's sample content is only added when `init` gets no `ops`. The rows are the page's table: write them with
  `POST /v1/data/{artifact}/tables/{name}` `{ rows: [...] }`.
  `{ "op": "add", "item": { "kind": "column", "field": "precio", "name": "Precio", "type": "currency", "currency": "USD" } }`,
  `{ "op": "add", "item": { "kind": "column", "field": "total", "name": "Total", "type": "formula", "formula": "=[Cantidad]*[Precio]", "format": "currency", "currency": "ARS" } }`
- **Document** `<so-doc block="notas">`: `heading` (`level` 1–3), `paragraph`, `bullet` /
  `numbered` / `todo` (`indent` 0–5, `checked`, `owner`, `due` YYYY-MM-DD), `quote`, `callout`
  (`icon`, `tone`: info | success | warning | danger), `divider`, `image` (`blob` = an https image
  URL, `caption`, `width`: column | wide | full), `table` (`rows`: list of lists of strings, first
  row = header). For a designed look: `cover` (`text` = big title, `subtitle`, `eyebrow`, `image`
  photo or `color` gradient, `logo`, `details` [{label, value}] ≤ 4; first item of a proposal or
  report), `cards` (`cards` [{label, value, note, trend: up | down, text with `- ` lines, icon,
  badge, highlight}] 2–4: KPIs or price plans) and `gallery` (`images` [{src, alt, caption}] 2–3).
  Order is the order of `add`s (or `index`).
  `{ "op": "add", "item": { "kind": "bullet", "text_md": "Launch on **March 3**, see [the plan](https://example.com/plan)" } }`
  `{ "op": "add", "item": { "kind": "cards", "cards": [{ "label": "Ventas", "value": "$ 38,4 M", "note": "+6 %", "trend": "up" }, { "label": "Entregas a tiempo", "value": "98 %" }] } }`
- **Slides** `<so-deck block="deck" preset="pitch">`: `slide` (`layout`: title | section |
  title-text | two-columns | image | split | big-number | stats | quote | chart, `notes`) at the
  top level; its `text` (`role`: title | subtitle | body | caption | number | quote; body lines
  starting `- ` are bullets), `image` (`blob` URL) and `chart` (`chart`: bar | line, `data`,
  `highlight`) set `parent` = the slide. `split` = photo on the left half + title + body;
  `stats` = title + three cards, each a `number` then its `caption` (add them in that order).
  A chart calls out its highest value in the accent colour; `highlight: <index>` picks another
  bar, `-1` none. Numbers on big-number and stats slides count up in present mode: write them
  as people read them (`"$ 4.200.000"`, `"−38 %"`). Text grows or shrinks to fit by itself:
  never set font sizes.
  `{ "op": "add", "item": { "kind": "text", "parent": "s1", "role": "title", "text_md": "Why **now**" } }`

`describe_block` (or `GET /v1/blocks/{engine}`) returns a full working example per engine.

### Formatted text

A ytext field takes, on `add` and `update`: a plain string; inline Markdown in `<field>_md`
(`text_md`, `title_md`, `caption_md`: `**bold**`, `*italic*`, `` `code` ``, `~~strike~~`,
`[words](https://…)`); or a delta `[{ "insert": "now", "attributes": { "bold": true } }]`.
Links keep only `https://`, `http://` and `mailto:` addresses. A plain string on existing text
keeps the formatting around the change. The document shows formatting; the whiteboard and slides
show the words.

## Read and change a block

```http
GET  /v1/data/{artifact}/blocks/{block}               # { type, version, meta, items, order }
GET  /v1/data/{artifact}/blocks/{block}?format=text   # plain outline
GET  /v1/data/{artifact}/blocks/{block}?format=md     # Markdown (a doc as real Markdown)
POST /v1/data/{artifact}/blocks/{block}/ops
     { "ops": [
         { "op": "add", "item": { "k": "a", "kind": "note", "text": "Idea", "x": 0, "y": 0 } },
         { "op": "add", "item": { "kind": "connector", "from": "a", "to": "n_123" } },
         { "op": "update", "id": "n_123", "changes": { "text": "Mejor idea" } },
         { "op": "remove", "id": "old" },
         { "op": "move", "id": "s2", "index": 0 },
         { "op": "meta", "changes": { "title": "Retro" } } ],
       "if_version": 7 }
→ { "version": 8, "applied": 6, "ids": { "a": "a" } }
```

- `{ "op": "clear" }` removes every item of the block; put it first and the `add`s after it
  rebuild a fresh template in one call (instead of one `remove` per item).

- `k` is the agent's own key for a new item: later ops in the same call (a connector's `from`)
  point to it. Ids never change.
- All ops apply together and show live in every open browser. Up to 500 ops / 1 MB per call.
- `if_version` (from the read) refuses the call if someone changed the block in between.
- Reading takes what opening the page takes; changing takes the page's owner or editor role.

## From Claude or ChatGPT (MCP) and the assistant

`list_templates` → `use_template` → `edit_block`; `list_blocks` / `describe_block` for kinds and
fields, `read_block` for what it holds now and its ids (`format: "md"` to read a doc as
Markdown). See
[../integrations/mcp-connector.md](../integrations/mcp-connector.md).
