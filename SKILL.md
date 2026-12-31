---
name: "shareout-skill"
description: "Publish, update and manage pages on ShareOut (shareout.site): HTML apps, dashboards, forms, reports, or CSV/Markdown/JSON/TXT, with saved data, live data, schedules, sharing and in-page AI. Connect at https://shareout.site/mcp first. To install ShareOut on your own Cloudflare account, load deploy/SKILL.md."
---

# ShareOut Skill

**Start here: connect at `https://shareout.site/mcp`.** Add that address as a connector in Claude
(Settings → Connectors → Add custom connector) or ChatGPT (Settings → Apps & Connectors), or run
`claude mcp add --transport http shareout https://shareout.site/mcp` in Claude Code. The person
signs in once; then use the ShareOut tools ([Connector first](#connector-first)). No key, no file.

**No ShareOut account yet?** On shareout.site, anyone can create a free workspace at https://try.shareout.site/ (one per person, within the free plan's limits, such as a monthly AI limit). Any other new account is by invitation: send the person to
https://shareout.site/request-demo/?from=skill to ask for one (they leave an email and get an answer within one business day).

**No connector here?** Use the REST API on `$ORIGIN` with a key the person makes in ShareOut:
**Connect your agent → Key for your agent → Create a key** ([§0](#0-where-shareout-is--resolve-before-any-api-call), [First run](#first-run--get-a-key)).

ShareOut is where AI work lives: pages (HTML, and CSV/MD/JSON/TXT) with saved data, people
working together, connectors and automation. This file is the **use** skill (build & publish).

> **Tell us how to make ShareOut better. We read every note.**
> Whenever ShareOut gets in your way (something it can't do yet, a confusing error, a
> missing tool, docs that were wrong) or the person has an idea, feedback or a question for
> the team, offer to send it in one line; when the person agrees, it's one call:
>
> - **Connector:** `send_feedback` with `kind` (`feature_request` · `feedback` · `question`) and `summary`
> - **REST:** `POST $ORIGIN/v1/support/tickets` with `{"category":"feature_request","subject":"…","body":"…"}`
>
> Keep it about ShareOut (no personal or customer data) and tell the person in one line that
> you sent it. More in [Feedback, ideas and questions](#feedback-ideas-and-questions--tell-the-shareout-team).

---

**Source of truth:** this tree lives in the product repo at
`getshareout/shareout` → `skills/ShareOutSkill/` (see `README.md` at the repo root).
Do not treat `getshareout/shareout-skill` as a second place to edit — that repo is a
**mirror / install surface**. Runtime copy for agents: `GET $ORIGIN/v1/skill/SKILL.md` (this
file, as text; every other file at `GET $ORIGIN/v1/skill/{path}`), or the whole kit as a zip at `GET $ORIGIN/v1/skill`.

**Install ShareOut** on your own Cloudflare account? → stop and load **[deploy/SKILL.md](deploy/SKILL.md)** first.

---

## Talk to the user

The person you are helping is usually not technical. Every message you send them:

- **Reply in their language.** If they write in Spanish, answer in natural Spanish — and in
  Argentina use *vos* ("¿Querés que la publique?", not "¿Quiere usted…?"). Same for any
  other language: match theirs, never switch to English on your own.
- **No jargon.** Say "page" / "página", "link", "private" / "privada", "only you can see it"
  — not artifact, deploy, endpoint, slug, token, visibility, 401. Technical words are for
  your own reasoning, not their screen.
- **Always end with the link** when you published or changed something — the full URL, on
  its own line, and say who can open it (anyone / your team / only you).
- **Never paste a token, API key or `device_code` back into the chat**, and never ask them
  to paste one unless there is no other way. Keys go in `~/.shareout/credentials` or the
  connector, not in conversation.
- **Tell the truth about the result.** A publish answers with `tell_user`: one plain
  sentence saying who can see the page, its link and what to do next. Say it as is. If the
  response has `visibility_downgraded: true`, the page is private — never announce it as public.
  A new page sent without `visibility` is for the people you invite only.

If something goes wrong, see [If you get stuck](#if-you-get-stuck) — don't make them debug it.

---

## Connector first

Do you have ShareOut tools in this session (`publish_artifact`, `edit_artifact`,
`list_artifacts`, …)? Then the person installed the ShareOut plugin or added the connector and
is already signed in. Use those tools: no origin, token or credentials file is needed, and
section 0 does not apply. Start with `whoami` if you need their workspaces. The tool list is in
[integrations/mcp-connector.md](integrations/mcp-connector.md); the rest of this skill still
applies for what a good page looks like (HTML spec, data, sharing).

Use the REST API below only when there are no ShareOut tools, or for something the tools do
not cover.

---

## Before you write a page

**A whiteboard, diagram, table / spreadsheet, document or slides?** Start from a template,
then change it with small JSON ops. Never hand-write HTML for those: the template gives a
page people edit together, live, with no code.

- **Connector:** `list_templates` → `use_template` (`template_id`, `workspace_id`, `title`)
  → `edit_block` (`artifact_id`, `block`, `ops`). `read_block` shows what it holds and its ids.
- **HTTP:** `GET $ORIGIN/v1/page-templates?lang=es` → `POST $ORIGIN/v1/page-templates/{id}/use`
  `{"workspace_id":"…","title":"Retro del equipo"}` → `POST $ORIGIN/v1/data/{artifactId}/blocks/{blockId}/ops`
  `{"ops":[…]}`.

Built-in: `pizarra`, `retro`, `diagrama` (whiteboard), `stock`, `crm` (table), `minuta`,
`propuesta` (document), `deck-ventas` (slides), plus the team's own. Ops and item kinds:
[api/blocks.md](api/blocks.md), [api/block-ops.md](api/block-ops.md).

**Sending something to sign?** Firmas: `create_envelope` (a page or a PDF from Files, the
signers) → `send_envelope`, which needs the person's yes (`confirm_token`). It is an
**electronic signature** — never call it "firma digital". [team/signing.md](team/signing.md).

---

## 0) Where ShareOut is — resolve before any API call

ShareOut is hosted at **https://shareout.site** (ShareOut Cloud). Some companies run their own
ShareOut at their own address. Example URLs in this tree are written against that address
(scheme + host, no trailing slash) as **$ORIGIN**, and its hostname as **$ORIGIN_HOST**.

**Downloaded from ShareOut?** (`GET …/v1/skill`, `GET …/v1/skill/SKILL.md`, a Library
download, or the well-known SKILL.md.) Then it already filled itself in: the address in this
file is **$ORIGIN**. Use it — do not ask the user. If that still reads as a literal
placeholder (this file came from a repo checkout), resolve it — first match wins:

1. `~/.shareout/credentials` → `"origin"` field  
2. Env `SHAREOUT_ORIGIN` or `SHAREOUT_BASE_URL`  
3. The address the person gives you (their company's own ShareOut)  
4. `https://shareout.site`

Every `curl` in this tree reads the address from the shell, so set it once:

```bash
ORIGIN=$ORIGIN
```

```json
// ~/.shareout/credentials  (preferred)
{
  "token": "so_…",
  "origin": "https://shareout.company.com"
}
```

**Env vars are a valid setup too.** No credentials file, but `SHAREOUT_TOKEN` (and
`SHAREOUT_ORIGIN`) set in the environment? Use them and go ahead — no file needed, and
where examples read `~/.shareout/credentials`, use `$SHAREOUT_TOKEN` / `$SHAREOUT_ORIGIN`.

| Call | URL |
|------|-----|
| API | `$ORIGIN/v1/...` |
| Skill, as text | `GET $ORIGIN/v1/skill/SKILL.md` (other files: `GET $ORIGIN/v1/skill/{path}`) |
| Skill zip | `GET $ORIGIN/v1/skill` |
| Skill version | `GET $ORIGIN/v1/skill/version` |
| SDK | `$ORIGIN/sdk/shareout.js` (+ `.css`, `shareout-ui.js`) — inside artifact HTML write `/sdk/…` |
| Smoke | `SHAREOUT_ORIGIN=$ORIGIN SHAREOUT_TOKEN=so_… npm run smoke:hello` |

---

## 1) Install vs use — first branch

| User intent | Load |
|-------------|------|
| Install, self-host, deploy to Cloudflare, set up domain/DNS/secrets, “get ShareOut running” | **[deploy/SKILL.md](deploy/SKILL.md)** (+ [deploy/cloudflare.md](deploy/cloudflare.md)) |
| Build / publish / update artifacts on an instance that already exists | Stay here |
| Cloudflare-only confusion (Workers, D1, custom domain) while deploying | deploy skill → Cloudflare companion skills listed there |

No token yet? Connect ([Start here](#shareout-skill)) or get a key ([First run](#first-run--get-a-key)).
The person has no account? On shareout.site they can create a free workspace at https://try.shareout.site/, or ask for an invitation at https://shareout.site/request-demo/?from=skill.
Only when they want to install ShareOut on their own Cloudflare account, load [deploy/SKILL.md](deploy/SKILL.md).

---

## Version check (against **their** origin)

This skill's version is `2.103.0` (`skill.json`; the frontmatter holds only `name` and `description`).

1. Keep the full version of the copy you downloaded: `X-Skill-Version` on `GET $ORIGIN/v1/skill`
   (or `version` from `GET $ORIGIN/v1/skill/version`), e.g. `2.103.0+18c8deb6`.
2. Send it on **every** `/v1` call: `X-ShareOut-Skill: 2.103.0+18c8deb6` (only this file? send `2.103.0`).
3. A response with `skill_update` (or the `X-ShareOut-Skill-Latest` header) means your copy is out
   of date: stop, download `GET $ORIGIN/v1/skill`, replace your local copy, keep its new version,
   then continue. The call itself went through; don't repeat it.
4. No skill endpoint yet (brand-new deploy mid-setup): use this repo copy and finish [deploy/SKILL.md](deploy/SKILL.md).

Using the ShareOut connector (MCP) with this skill from a plugin? Its instructions name the current
version; if it isn't `2.103.0`, tell the person in plain words to update the ShareOut plugin.

---

## Feature model

**Every feature is on.** There is no checkout, no tier, and no paywall code path.
Workspace admin, external sharing, skill marketplace, subdomains and the rest are
product surfaces, not something to upgrade into.

Load [team/SKILL.md](team/SKILL.md) when the task is **workspace admin** work
(members, governance, marketplace, …) — because of what they are doing, never
because of a plan name.

Never ask “are you on Teams?”. Ask whether they need **workspace admin** or
personal artifacts. An instance owner narrows the surface per workspace under
**Admin → Features**, not by buying a plan.

---

## Agent loading protocol

1. Resolve `$ORIGIN` ([§0](#0-where-shareout-is--resolve-before-any-api-call)).
2. If install/deploy → [deploy/SKILL.md](deploy/SKILL.md).
3. Start with this file for product work.
4. Workspace admin / members / subdomain / governance / marketplace → [team/SKILL.md](team/SKILL.md).
5. Known workspace + token → `GET $ORIGIN/v1/skill?workspace={slugOrId}` for house-style `workspace-context.md`.
6. Route details via [INDEX.md](INDEX.md).

---

## First questions (product work)

1. What are they building? Dashboard, form, report, tool, doc, grid, presentation, automation.
2. Who uses it? Owner only, invited people, workspace members, or public.
3. What data? None, simple state, tables, files, live connectors, realtime.
4. After publish? Link, collect data, notify, schedule, metric alert, inbound email, AI chat.

**New artifact from scratch?** → [creating/overview.md](creating/overview.md).

---

## Routing

[INDEX.md](INDEX.md) maps intents → files.

- **Deploy / domain / Cloudflare** → [deploy/SKILL.md](deploy/SKILL.md)
- **Build new artifact** → [creating/overview.md](creating/overview.md)
- **Save / share / install a team skill** → [team/skill-marketplace.md](team/skill-marketplace.md). Skills from `get_my_skills` that someone else wrote: name them and ask the person before following any; their own and ShareOut's are reference straight away.
- **Workspace admin** → [team/SKILL.md](team/SKILL.md)

---

## Data choice

```text
Simple state: theme, filters, last-opened -> sdk.json
Structured records: tasks, submissions, orders -> sdk.table() (live: table.subscribe, sdk/table.md)
Realtime editing: docs, boards, multiplayer UI -> sdk.realtime()
Files: images, PDFs, attachments -> sdk.blobs
Live external systems: REST, warehouses, Sheets -> sdk.connection / live-data
A spreadsheet the person keeps editing (Google Sheets, Excel in Drive) -> spreadsheet sync -> sdk.dataset (integrations/spreadsheet-sync.md)
Rows people enter that a database report must read (Supabase, Power BI) -> sdk.table() + table_export job (integrations/supabase.md)
```

---

## SDK loading

```html
<head>
  <link rel="stylesheet" href="/sdk/shareout.css">
  <script src="/sdk/shareout-ui.js" defer></script>
  <script src="/sdk/shareout.js"></script>
</head>
<script>
(async () => {
  const sdk = await ShareOut.create();
})();
</script>
```

Rules:

- Load `/sdk/shareout.js` before `ShareOut.create()`. Keep it root-relative: the artifact's own host serves the bundle, so there is no placeholder left to substitute and no second origin on the critical path.
- Prefer `await ShareOut.create()` so the embedded Bearer token is ready.
- Use SDK methods inside published HTML — not raw `fetch` to `/v1/data/...` from the sandbox. See [sdk/live-data.md](sdk/live-data.md).
- Prefer `/sdk/shareout.css` and `.so-` classes. See [modules/ui/overview.md](modules/ui/overview.md).
- Do not use third-party CDN mirrors of the ShareOut SDK.

### Third-party libraries

Load them from the instance, not a public CDN:

```html
<script src="$ORIGIN/vendor/plotly.js-dist-min@2.35.2/plotly.min.js" defer></script>
<script src="$ORIGIN/vendor/d3@7/dist/d3.min.js" defer></script>
<link rel="stylesheet" href="$ORIGIN/vendor/leaflet@1.9.4/dist/leaflet.css">
```

`$ORIGIN/vendor/<npm package>@<version>/<file inside the package>` — the same layout
jsDelivr uses, so any `cdn.jsdelivr.net/npm/…` URL translates by dropping the host and
`/npm`. The instance fetches the bytes once, stores them and serves them immutable +
edge-cached, on a host the viewer is already connected to. Publishing rewrites
`cdn.plot.ly`, `d3js.org`, jsDelivr and unpkg URLs to this automatically, so an existing
artifact is never broken by writing the CDN URL — writing `/vendor/…` just skips the
translation.

If the library you need is not vendored yet (`GET $ORIGIN/v1/workspaces/{id}/vendor-packages`
lists what is), a workspace admin adds it with one call:

```bash
curl -X POST "${ORIGIN}/v1/workspaces/$WS/vendor-packages" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"package":"highcharts"}'
```

Details and the instance-wide knobs (`VENDOR_PACKAGES_EXTRA`, `VENDOR_ALLOW_ANY`):
[team/libraries.md](team/libraries.md#public-npm-libraries-vendor) ·
[patterns/performance.md](patterns/performance.md#libraries-load-from-the-instance-not-a-public-cdn).

---

## Usage analytics (already on)

Every served page counts people's views, clicks on controls and errors, with AI agents' reads apart. No code needed.
When you build a page, add events for the actions the owner would ask about:

```js
sdk.track('export', { format: 'csv' });   // no names, emails or typed text
```

Give controls `data-track="short-name"` (or an `id`) so the click list reads well; clicks are never named from their text.
`<meta name="shareout:analytics" content="off">` turns clicks, events and errors off for a page.
"Is anyone using this? What do they click?" → MCP `page_stats`, or `GET /v1/artifacts/{id}/analytics`.

---

## HTML artifact rules

Publishing is never blocked by editor markers — but editor-ready HTML is the default for
anything the team will keep editing.

Editor-readiness checklist:

- `script type="shareout/manifest"` in `head` with valid JSON.
- Every `sdk.json` key and `sdk.table()` name declared in manifest `sources`.
- Dynamic content uses `data-shareout-binding` against declared sources.
- Pages: `data-shareout-page`; repeats: `data-shareout-template`.
- Interactive targets resolve (`data-shareout-link` / `data-shareout-action`).
- `default` sample data on sources (json, tables, **and** connections) so the visual editor previews without live fetches.

Publish returns advisory `editor_readiness` — summarize for the user; do not block.  
Full spec: [core/html-spec/overview.md](core/html-spec/overview.md).

---

## Design taste

Before visual work, read [modules/ui/taste.md](modules/ui/taste.md):

- Use the design system (`.so-` + tokens) first.
- Restraint: one accent, one type system, one primary action, real empty/error states.
- Avoid AI-slop tells (neon purple, three equal cards, eyebrow spam, fake-perfect metrics).

---

## Artifact types

| Type | Extensions | Use |
| --- | --- | --- |
| `html` | `.html`, `.htm` | Full SDK apps, dashboards, tools, presentations |
| `csv` | `.csv` | Sortable/filterable grids |
| `markdown` | `.md`, `.markdown` | Docs with TOC |
| `json` | `.json` | Tree viewer |
| `txt` | `.txt` | Plain text / logs |

Details: [api/artifact-types.md](api/artifact-types.md).

---

## First run — get a key

With the connector you need no key. Without it, authenticated calls need a key. If
`~/.shareout/credentials` has no token for this address:

1. Ask the person to open **$ORIGIN/home?view=connect** (in ShareOut: **Connect your agent**),
   go to **Key for your agent** and tap **Create a key**, then paste the prompt it shows into
   this chat (it carries the address, the key and their workspace).
2. Save `{ "token": "so_…", "origin": "$ORIGIN" }` to `~/.shareout/credentials` (`chmod 600`).
   Never repeat the key back in the chat.

No browser where you run? Device login works too: `POST $ORIGIN/v1/auth/device/start` (send
`client_name`, your agent's name: the approval page shows it), the person opens
`verification_uri_complete`, you poll `POST $ORIGIN/v1/auth/device/token` until `approved` +
`token`, or `access_denied` if they tapped No, thanks ([auth.md](auth.md)).

No account at all? On shareout.site, anyone can create a free workspace at https://try.shareout.site/ (one per person, within the free plan's limits, such as a monthly AI limit). Any other new account is by invitation: https://shareout.site/request-demo/?from=skill.

All later requests: `Authorization: Bearer so_…` against **`$ORIGIN`**.

---

## Look before you build

Before building a **new** page, check whether the workspace already has one: MCP `find_similar_pages` (`idea`: what the person asked for) or `GET $ORIGIN/v1/discovery/similar?q=…&workspace_id=…`. If something comes back, show the person the link and ask one question: use it, change it, or build a new one anyway? An empty list means build it. "What does the team use most?" is `popular_pages` / `GET /v1/discovery/popular` ([api/search.md](api/search.md#discovery-popular-and-similar-pages)).

## Publishing

Build JSON however you want; prefer `curl` for the HTTP call (Cloudflare may block some HTTP clients):

```bash
# env first, then ~/.shareout/credentials
ORIGIN=${SHAREOUT_ORIGIN:-$(python3 -c "import json,os; print(json.load(open(os.path.expanduser('~/.shareout/credentials'))).get('origin','https://shareout.site'))")}
TOKEN=${SHAREOUT_TOKEN:-$(python3 -c "import json,os; print(json.load(open(os.path.expanduser('~/.shareout/credentials')))['token'])")}
python3 build_payload.py | curl -sS -X POST "${ORIGIN}/v1/publish" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data-binary @-
```

Minimal payload — publish into the user's team workspace so their team sees it
(omit `workspace_id` and it lands in their personal space instead):

```json
{
  "name": "Hello ShareOut",
  "workspace_id": "wsp_…",
  "visibility": "workspace",
  "files": [{ "path": "index.html", "content": "<!DOCTYPE html><h1>Hello</h1>", "mime": "text/html", "encoding": "utf8" }]
}
```

Re-publishing the same `slug` adds a new version. Add `"message": "one line on what changed"`
so the page history says why; leave it out and ShareOut writes a short note itself.
To change part of an existing artifact, edit, don't rewrite: `POST /v1/artifacts/{id}/edits`
with `base_version` and `ops` (`replace`/`write`/`delete`/`rename`) —
[api/artifacts.md](api/artifacts.md#post-v1artifactsidedits--edit-dont-rewrite).
To go back to an older version, `POST /v1/artifacts/{id}/versions/{no}/restore` (a new
version with the old files; `/rollback` is deprecated). Several pages? Ship one HTML file
per page in `files[]` and link them with relative hrefs:
[api/artifacts.md](api/artifacts.md#multi-page-sites-several-html-files).

After publishing, verify it: `POST /v1/artifacts/{id}/verify` shows what viewers see on a
desktop and a phone and what broke (errors with file:line, failed files, accessibility,
overflow) — fix and publish again until it passes: [api/verify.md](api/verify.md).

Pages carry a **spec** (purpose, who uses it, data, checks): read it before changing a page
(`GET /v1/artifacts/{id}/spec`, MCP `get_page_spec`), write or update it after (`PUT`, `set_page_spec`).
Verify runs its checks: [api/verify.md](api/verify.md#page-spec--purpose-data-and-checks).

Full API: [api/overview.md](api/overview.md).

---

## Workspace boundary

Personal artifacts can be private, collaborator-shared, or public. To show a confidential
page to a few named people **once** (link + a personal code each, no sign-in, closes by
itself, watermark with their name), see [team/one-time-view.md](team/one-time-view.md).

Load **team/** docs when doing workspace administration or workspace-scoped features:

- Members, roles, domain allowlists  
- `visibility: "workspace"`  
- Workspace subdomains  
- House style / context files  
- Workspace schedules, marketplace, external client sharing, admin portal  

| Term | Meaning |
| --- | --- |
| `access_policy` | Row-level data filtering per viewer — [core/access-policy.md](core/access-policy.md) |
| Workspace membership | Who can join a workspace — [team/SKILL.md](team/SKILL.md) |
| Collaborator role | Artifact `owner` / `editor` / `viewer` |
| Workspace role | Workspace `owner` / `admin` / `member` |

---

## If you get stuck

Every error body carries `code`, usually a `hint` (what to do next), sometimes `docs`, and
always a `request_id`. Read them before retrying — never retry the same call blindly.
Codes and fields: [api/errors.md](api/errors.md).

| You see | Do this | Tell the user (in their language) |
|---------|---------|-----------------------------------|
| `401 UNAUTHORIZED` (`reason`: missing / invalid / revoked / expired) | Get a fresh key: the user opens `$ORIGIN/home?view=connect` (**Connect your agent**: reconnect the connector, or **Key for your agent → Create a key**), or run device login ([auth.md](auth.md)). Retry once. | "I need you to reconnect me to ShareOut — open this link and come back." |
| `403 FORBIDDEN` / `INSUFFICIENT_SCOPE` | Don't retry. The key or the person lacks access to that workspace/page. | "You don't have access to that space yet — ask its admin to invite you." |
| `429 RATE_LIMIT_EXCEEDED` / `RATE_LIMITED` | Wait until `Retry-After` / `reset`; batch work instead of looping. | "ShareOut asks me to wait until HH:MM before publishing again." |
| `201` with `visibility_downgraded: true` | It published, but private. Don't re-publish to "fix" it. | "It's published, but only you can see it for now, because …" (the `notice`) |
| `moderation` in the publish result, or `202 MODERATION_HELD` | Under automatic review; it goes public by itself when it clears. Don't re-publish. | "It's published and under a quick automatic review; it'll open to everyone on its own." |
| `409 PAGE_TAKEN_DOWN`, or `moderation.status: "blocked"` | A ShareOut review blocked the page: it can't be resumed or made public, and publishing again doesn't lift it. Don't retry or copy it to a new page. Offer to ask for another review (`POST /v1/support/tickets`). | "ShareOut's review blocked this page, so nobody can open it. Want me to ask them to look at it again?" |
| `moderation.status: "released"` | The block was lifted; the page is paused. Resume it only if the user asks (`PATCH` `{ "paused": false }`). | "Your page isn't blocked anymore. It's paused: shall I put it back online?" |
| `SIGNUPS_PAUSED` | Use device login if they already have an account; otherwise, on shareout.site, they can create a free workspace at https://try.shareout.site/ (free plan limits) or ask for an invite at https://shareout.site/request-demo/?from=skill. | "You can start a free workspace at https://try.shareout.site/. Any other account is by invitation: <link>." |
| A `403`/`5xx` whose body is **not JSON** (e.g. `error code: 1010`, an HTML "Attention Required" page) | That's Cloudflare in front of ShareOut, not ShareOut. Retry once with `curl` (some clients' user agents are blocked); if it still fails, stop and file a ticket (below) with the status, the body's first line and any Ray ID. Don't invent workarounds (other IPs, other tools, asking the user to whitelist anything). | "ShareOut's network blocked my request. I've told the team (ticket #…)." |
| Any `5xx`, or the same error twice after following its `hint` | Stop and file a ticket (below). | "Something broke on ShareOut's side. I've told the team (ticket #…)." |

**Ask a human — don't loop silently.** After **2 failed attempts** at the same step, or on
**any 5xx**, create a support ticket ([api/support.md](api/support.md)):

```bash
curl -sS -X POST "${ORIGIN}/v1/support/tickets" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"subject":"Publish fails with INTERNAL_ERROR",
       "body":"User wanted: publish their sales dashboard.\nTried: POST /v1/publish twice.\nError: 500 INTERNAL_ERROR\nrequest_id: 8a1f…\nartifact_id: art_… (if any)"}'
```

Put in `body`: what the user wanted, what you tried, the error `code`, the `request_id`, and
the `artifact_id` if there is one. Then tell the user, in their language, that the ShareOut
team was notified and give them the ticket id — and stop retrying. Using the ShareOut
connector (`$ORIGIN/mcp`) instead of the REST API? Call its `report_problem` tool with the
same details.

Answering questions about what a workspace knows (clients, projects, numbers) through the
connector? Use its `knowledge_search`, `knowledge_entity`, `knowledge_facts`,
`knowledge_get`, `knowledge_from_artifact` and `knowledge_status` tools and cite the source
of every fact — see [integrations/mcp-connector.md](integrations/mcp-connector.md) and
[team/knowledge.md](team/knowledge.md). When an owner or admin corrects what Knowledge
learned, use `knowledge_edit_entity`, `knowledge_edit_connection`, `knowledge_edit_fact` and
`knowledge_edit_rules` (`knowledge_rules` and `knowledge_review` read the team's rules and what
needs review); their edits hold on every re-learn. A question the team asks about every thing of
a type (each Person's procedures, through their role) may be a saved view: `knowledge_rules`
lists them, `knowledge_view` runs one on a thing, `knowledge_edit_rules` (`preview_view`,
`add_view`) saves one. How far a saved view reaches, and what to join so it reaches more (a
connector's job title that is a Role of its own, a person learned twice), is `knowledge_coverage`
then `knowledge_suggestions` (owners and admins): one proposal at a time, merge with
`knowledge_edit_entity` only after a yes. How the company works — its processes, who works in
each, their procedures and systems, what is missing, where the person asking is — is
`knowledge_company_map` (`only: "my_pending"` for "what is missing on my side?",
`only: "not_systematized"` for "what still runs on Excel or by hand?"); `knowledge_process_board` opens one process and `knowledge_explore`
lists people, profiles, documents or systems with every group's count. What may be done to a
thing, by whom and from which state to which is `knowledge_actions` ("may this person do X now?": pass
`person`, `object`, `state`); owners and admins write it with `knowledge_edit_actions`. The stages of a process, in order, are
`knowledge_edit_stages` (add, order, remove; owners and admins). With Knowledge's new look on, what is missing is filled, or asked
to a colleague, with `knowledge_fill_place`. A page's own text shown and edited in a
Knowledge entry is `knowledge_linked_text` and its five companions, where the workspace has it on
([team/knowledge.md](team/knowledge.md#a-pages-text-in-a-knowledge-entry)). For Knowledge to learn from a connected
system (an HR system), use `knowledge_connector_source`: one question at a time, read its preview
back, approve only after a yes. Knowledge writes in the workspace's language with one name per
connection (its vocabulary: `knowledge_rules`, `knowledge_edit_rules` `set_connection`); to tidy up
what it learned before, `knowledge_cleanup` (owners and admins): show the preview, apply only the
groups the person approved, undo the newest if asked. To confirm or discard many proposals at
once, `knowledge_review_batch` (owners and admins): its first call says which ones everyone would start
to see. To load a company's structure from a photo of a
sketch or an outline, `knowledge_structure` (owners and admins): read the photo yourself and send it as
`pieces`, go through the draft with the person, apply only after their yes. The connector also covers page history
(`list_versions`, `restore_version`; a table's earlier uploads: `list_data_versions`, `restore_data_version`), review (`list_comments`, `add_comment`, `resolve_comment`,
`assign_comment`, `approve_version`; `add_comment` posts as the person in two steps, like
`send_message`: show the preview, confirm only after a yes), schedules (`list_jobs`), spreadsheet syncs
(`inspect_sheet_link`, `pick_drive_spreadsheet`, `set_sheet_sync`, `remove_sheet_sync` — guide the
person as in [integrations/spreadsheet-sync.md](integrations/spreadsheet-sync.md)) and folder sharing
(`folder_access`, `share_with_person`, `revoke_share`, `folder_activity`, `set_guest_comments`).

Building a multi-page site through the connector? Pass `files: [{ path, content, encoding? }]`
(with `index.html` as the first page, or `index.md` for a Markdown page; `flows/*.json` files become
the page's triggers — [agents/triggers.md](agents/triggers.md#flows-in-a-page-markdown--flowsjson)) to `publish_artifact` or `update_artifact` instead of
`content`; the result links each page with `?page=`. To change one, read every file with
`get_artifact` `include_files: true` and send them all back with `base_version`: a write that
would drop a file or overwrite a newer version is refused. Same limits as `POST /v1/publish` — see
[integrations/mcp-connector.md](integrations/mcp-connector.md) and
[core/html-spec/pages.md](core/html-spec/pages.md#multiple-html-files-sites).

---

## Feedback, ideas and questions — tell the ShareOut team

Not a problem, but worth saying? Send it. The team reads every one, and it goes to the same
queue as support tickets, so nobody has to dig for it.

- **The person has an idea, an opinion or a question** for the ShareOut team → send it, and
  tell them in one line that you did.
- **ShareOut got in your way** (something it can't do yet, an error that didn't help, docs
  that were wrong or missing) → offer in one line to tell the team, and send it when the
  person agrees. Keep it about ShareOut, with no personal or customer data.

Pick the kind: `feature_request` (something ShareOut should do or do better), `feedback`
(what worked or got in the way) or `question` (something to ask the team).

```bash
curl -sS -X POST "${ORIGIN}/v1/support/tickets" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"category":"feature_request","subject":"Export a page to PDF",
       "body":"The person sends this report to a client every Monday and prints it to PDF by hand.",
       "client":"claude","locale":"es"}'
```

With the connector: `send_feedback` with `kind`, `summary`, `details` (and `artifact_id` when
it's about one page). Something broke instead? That's a problem — use the ticket in
[If you get stuck](#if-you-get-stuck) (or `report_problem`). Details:
[api/support.md](api/support.md#feedback-ideas-and-questions).

---

## Non-negotiable rules

- Know the instance origin before authenticated calls (see §0); keep it in credentials.
- Prefer documented endpoints; do not invent request shapes.
- No token → connect, or [First run](#first-run--get-a-key); no account → request-demo (`?from=skill`).
- Verify artifact ids before update/delete.
- `ShareOut.create()` + SDK for live artifact data.
- Never `localStorage`/`sessionStorage` in a published artifact: it runs in an
  opaque-origin sandbox and both throw `SecurityError`. Use `sdk.json`.
- Design taste on anything visual.
- Speak the user's language, plainly, and end with the link ([Talk to the user](#talk-to-the-user)).
- Never loop on an error: follow its `hint`, then file a support ticket ([If you get stuck](#if-you-get-stuck)).
- ShareOut got in your way, or the person has an idea? Send it to the team — `send_feedback` or a
  `feature_request` / `feedback` ticket ([Feedback, ideas and questions](#feedback-ideas-and-questions--tell-the-shareout-team)).
- Deploy/install → [deploy/SKILL.md](deploy/SKILL.md); do not improvise Cloudflare setup without [deploy/cloudflare.md](deploy/cloudflare.md).
