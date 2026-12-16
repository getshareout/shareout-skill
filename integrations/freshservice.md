# Integration: Freshservice

Freshservice (IT service desk) as a workspace platform connector (`kind: platform`,
provider `freshservice`). Runs server-side over Freshservice's REST API v2 — the page never
sees the key. **Read-only:** only GET endpoints exist; Freshservice's create, update and delete
endpoints are not exposed, and neither are ticket conversations, notes or attachments.

## Create

Admins add it in **Connectors** (Home → IT & service desk → Freshservice): the account's
address (`acme`, `acme.freshservice.com` or any URL copied from the browser, path included)
and an agent's API key (Freshservice → profile picture → Profile settings → Your API key),
then save. **Saving runs the Test first**: a non-`*.freshservice.com` address answers `400`
`FRESHSERVICE_ADDRESS`, a rejected key `400` `FRESHSERVICE_KEY`, and nothing is saved. The key reads what that agent can see,
so use an agent with access to the workspaces and groups you want on your pages.

```json
{ "name": "freshservice", "kind": "platform", "provider": "freshservice",
  "config": { "domain": "acme.freshservice.com" },
  "credentials": { "type": "oauth", "data": { "access_token": "<freshservice api key>" } } }
```

Only `*.freshservice.com` accounts are accepted (a custom help-desk domain is refused: use
the account's `freshservice.com` address). Test (and save) calls `GET /api/v2/tickets?per_page=1`.
Rate limits are account-wide and depend on the plan (Starter: 100 a minute, 40 for listing
tickets); ShareOut paces itself at 40 a minute per connection.

## Query from an artifact

```javascript
const sdk = await ShareOut.create();
const conn = (await sdk.platform.connections()).find((c) => c.name === 'freshservice');

const { data, pagination } = await sdk.platform.execute('freshservice', 'tickets.list', {
  connectionId: conn.id,
  params: { queryParams: { updated_since: '2026-01-01', include: 'stats', per_page: 100, page: 1 } },
});
// data → { tickets: [{ id, subject, status, priority, group_id, responder_id, created_at, stats, … }] }
// pagination → { hasMore, cursor: '<next page>' }

const urgent = await sdk.platform.execute('freshservice', 'tickets.filter', {
  connectionId: conn.id,
  params: { queryParams: { query: "priority:4 AND status:2 AND created_at:>'2026-11-01'" } },
});
// urgent.data → { tickets: [...], total }
```

- `tickets.list` returns only tickets **created in the last 30 days** unless you pass
  `updated_since`. `include=stats` adds `first_responded_at`, `resolved_at`, `closed_at`.
- Paging: `page` (from 1) and `per_page` (or `limit`), at most 100. `pagination.cursor` is the
  next page (from Freshservice's `link` header).
- `tickets.filter`: Freshservice's query language; ShareOut adds the double quotes it needs.
  30 per page, with `total`.
- Status, priority and source are numbers: `tickets.formFields` lists their labels.
- `include=conversations` (and attachments) is dropped: those carry private text.

## Workspace assistant and MCP

Every internal member can read Freshservice from the workspace assistant (web, Telegram,
Slack) and from the MCP connector (Claude, ChatGPT…) once an admin ticks **AI** on the
connector card. `list_connections` shows `readable: true`. Over MCP each endpoint is its own
tool (`freshservice_list_tickets`, `freshservice_filter_tickets`…; all in
[mcp-connector.md](mcp-connector.md)); the web assistant uses `read_connector` with `endpoint` +
`query` / `path`. Both return `{ data, total, next_page }`. Same gates as Humand: AI switch per connector, per-workspace
query limit, external members excluded.

```json
// freshservice_filter_tickets
{ "connection": "freshservice", "query": "status:2 AND group_id:12" }
```

## Knowledge

Knowledge can learn the service desk's structure: `departments.list`, `groups.list`,
`agents.list` (active agents; email and phone numbers never kept) and `locations.list`.
Tickets, problems, changes and requesters stay out of Knowledge; the assistant reads them live.

## Endpoints

| id | Freshservice path | Notes |
|---|---|---|
| `tickets.list` · `tickets.get` | `/tickets` · `/tickets/{id}` | `updated_since`, `filter`, `type`, `workspace_id`, `include=stats`, `order_type` |
| `tickets.filter` | `/tickets/filter` | `query`, `page`, `workspace_id`; returns `total` |
| `tickets.csat` · `tickets.timeEntries` · `tickets.formFields` | `/tickets/{id}/csat_response` · `/tickets/{id}/time_entries` · `/ticket_form_fields` | |
| `problems.list` · `.get` · `changes.list` · `.get` · `releases.list` · `.get` | `/problems` · `/changes` · `/releases` | |
| `assets.list` · `.get` · `assetTypes.list` | `/assets[/{display_id}]` · `/asset_types` | assets: `include=type_fields`, `search`, `filter` |
| `requesters.list` · `.get` · `requesterGroups.list` | `/requesters` · `/requester_groups` | |
| `agents.list` · `.get` · `groups.list` · `.get` · `roles.list` | `/agents` · `/groups` · `/roles` | |
| `departments.list` · `.get` · `locations.list` | `/departments` · `/locations` | |
| `products.list` · `vendors.list` · `contracts.list` · `purchaseOrders.list` · `applications.list` | | |
| `serviceCatalog.items` · `.item` · `.categories` | `/service_catalog/...` | |
| `slaPolicies.list` · `businessHours.list` · `workspaces.list` · `announcements.list` | | |

Path params go in `params.pathParams` (`{ id: 12 }`); all must be set, and dot segments
(`..`) are refused. Errors: a rejected key → `FRESHSERVICE_401` "API key rejected by
Freshservice"; a `400` carries Freshservice's field errors ("Freshservice rejected the request:
updated_since: …"); other upstream failures carry only the HTTP status. API reference:
https://api.freshservice.com/

Requesters and agents are personal data, and ticket subjects and descriptions are written by
your users. Keep pages that show them private or shared with the people who should see them.
