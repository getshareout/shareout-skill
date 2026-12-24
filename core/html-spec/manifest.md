# ShareOut Manifest Structure

Every ShareOut artifact MUST include a manifest in `<head>` declaring all data sources.

## Schema

```typescript
interface ShareOutManifest {
  version: "2.0";
  sources?: {
    json?: Record<string, {
      default?: any;
      schema?: JSONSchema;
    }>;
    tables?: Record<string, {
      schema: TableColumn[];
      /** Who may insert/update/delete rows via the data API. Default `"any"`. */
      write?: 'owner' | 'collaborator' | 'own' | 'any' | { add?: string; change?: string; delete?: string };
    }>;
    blobs?: string[];
    realtime?: string[];
    connections?: Record<string, {
      default?: Record<string, unknown>[];
    }>;
  };
  computed?: Record<string, {
    formula: string;
    display?: string;
  }>;
  formatters?: Record<string, {
    locale?: string;
    currency?: string;
    decimals?: number;
  }>;
  // Maps a UI element (chart/table) to the source that feeds it.
  feeds?: Array<{ element: string; source: string; note?: string }>;
}

// Optional provenance any json/table/connection source can carry. Powers the
// SDK "Data sources" drawer + per-element badges. See Provenance section below.
interface SourceProvenance {
  label?: string;
  description?: string;
  query?: string;            // exact SQL / API call / build step
  tables?: string[];         // underlying source tables
  refresh?: string;          // "daily 12:00 UTC" | "manual" | "live"
  as_of?: string;            // date/time the snapshot reflects
  freshness_sla?: string;    // "24h" | "2d" | "PT6H": stale after this (default: 2× the refresh schedule)
  replication?: { build?: string; publish?: string; notes?: string };
}

interface TableColumn {
  name: string;
  type: "string" | "number" | "boolean" | "date";
  primary?: boolean;
}
```

## Full Example

```html
<head>
  <script type="shareout/manifest">
  {
    "version": "2.0",
    "sources": {
      "json": {
        "settings": {
          "default": { "theme": "light", "language": "en" }
        },
        "metrics": {
          "default": { "revenue": 0, "users": 0, "conversion": 0 }
        },
        "filters": {
          "default": { "dateRange": "30d", "category": "all" }
        }
      },
      "tables": {
        "tasks": {
          "schema": [
            { "name": "id", "type": "string", "primary": true },
            { "name": "title", "type": "string" },
            { "name": "description", "type": "string" },
            { "name": "done", "type": "boolean" },
            { "name": "dueDate", "type": "date" },
            { "name": "priority", "type": "number" }
          ]
        },
        "users": {
          "schema": [
            { "name": "id", "type": "string", "primary": true },
            { "name": "name", "type": "string" },
            { "name": "email", "type": "string" },
            { "name": "role", "type": "string" }
          ]
        }
      },
      "blobs": ["logo.png", "background.jpg"],
      "realtime": ["board-sync", "cursors"]
    },
    "computed": {
      "completedCount": {
        "formula": "count(tasks:done=true)",
        "display": "Completed Tasks"
      },
      "totalRevenue": {
        "formula": "sum(orders:amount)",
        "display": "Total Revenue"
      },
      "avgOrderValue": {
        "formula": "avg(orders:amount)",
        "display": "Average Order"
      }
    },
    "formatters": {
      "currency": { "locale": "en-US", "currency": "USD" },
      "percent": { "decimals": 1 },
      "number": { "locale": "en-US" }
    }
  }
  </script>
  <script src="/sdk/shareout.js"></script>
</head>
```

## Manifest Rules

1. **MUST** be first script in `<head>` (before SDK)
2. **MUST** declare ALL `sdk.json` keys used in artifact
3. **MUST** declare ALL `sdk.table()` names used in artifact
4. **MUST** include `version: "2.0"`
5. **SHOULD** include default values for mock/preview mode

## Sources Reference

### JSON Sources

Key-value storage for settings, state, and simple data:

```json
"json": {
  "settings": {
    "default": { "theme": "light" }
  }
}
```

### Table Sources

Structured records with schema:

```json
"tables": {
  "tasks": {
    "schema": [
      { "name": "id", "type": "string", "primary": true },
      { "name": "title", "type": "string" },
      { "name": "done", "type": "boolean" }
    ]
  }
}
```

**Write roles** (`write`, optional) — server-enforced on every row mutation. Default `"any"` (anyone who can open the artifact's data API). Use this for multi-role apps (approval rooms, shared forms). Who **reads** the rows is a separate rule, `read` (below):

| Value | Who can insert / update / delete rows |
|-------|----------------------------------------|
| `"any"` (default) | Owner, editors, viewers, and (when opted in) anonymous public writers |
| `"own"` | Everyone who could write under `"any"` adds rows; each person changes and deletes **only the rows they added** (owner and editors change every row) |
| `"collaborator"` | Artifact owner + editor collaborators only |
| `"owner"` | Artifact owner only |

**`"own"` in detail** (a requests list, a sign-up sheet): who added a row is recorded by the server when it is added (the signed-in person's account; never a field the page sends, so it cannot be faked). Changing or deleting someone else's row by id returns `403 ROW_NOT_YOURS`; an update or delete by filter only touches the caller's rows (it is narrowed, never widened); deleting the whole table needs the owner or an editor. Rows read from an `"own"` table carry a read-only `_mine` (`true` on the viewer's own rows, `false` on the rest, absent for anonymous visitors) — use it to show edit/delete buttons only on the viewer's rows; nobody's email or id is exposed, and `_mine` is never stored. Anonymous public writers (when the page allows them) may add rows but own nothing, so they cannot change or delete any. Rows written by crews, syncs and scheduled jobs belong to nobody and only the owner and editors change them. The row-level `access_policy` still decides which rows each person sees.

**Separate rules for add, change and delete.** `write` also takes an object:
`{"add": …, "change": …, "delete": …}` (a missing key means owner and editors only).

| `add` | Who can add rows |
|-------|------------------|
| `"anyone"` | Whoever opens the page (people without an account only if the page takes anonymous entries) — what `"any"` always meant |
| `"identified"` | People signed in to ShareOut, people who logged into this page with a page username (the username + password gate), or who confirmed their email with a code |
| `"verified"` | People signed in, or who confirmed their email with a code |
| `"signed_in"` | People signed in to ShareOut |
| `"team"` | Full members of the page's workspace |
| `"editors"` / `"owner"` | Owner + editors / the owner only |

`change` and `delete` each take `"anyone"` (everyone who may add), `"own"` (only the rows they added),
`"editors"` or `"owner"`. The owner always passes; editors pass everything except `"owner"`. Shorthands:
`"any"` = anyone/anyone/anyone, `"own"` = anyone/own/own, `"collaborator"` = editors ×3, `"owner"` = owner ×3.
Rows are owned by whoever added them: an account, a page username (the same username owns its rows
across sessions) or a confirmed email — the shared single password identifies nobody. Owners are
recorded by the server and never shown to other viewers; rows carry `_mine` for the reader's own.

**Confirmed emails.** Where a table takes `"verified"` or `"identified"`, a visitor without an account
who tries to add gets `401 VERIFY_EMAIL_REQUIRED`: ask for a code with `POST /v1/data/{id}/tables/_guest/code`
`{"email"}`, then `POST …/tables/_guest/verify` `{"email", "code"}` (same code and 12-hour cookie as guest
comments; `GET …/tables/_guest` says whether the step is open). **The SDK does this for you:** a
`table.insert/update/delete` that gets `VERIFY_EMAIL_REQUIRED` shows a built-in "Confirm your email" step
(email → 6-digit code, in the page's language) and then sends the same write again; build nothing.
`sdk.me()` then returns `visitor: { kind: 'confirmed_email' | 'page_login', name }` to that visitor only.
Page owners also change the rules in Home: the page's details → More → Data → "Who can add and change
data"; workspace limits are in Admin → Access.

**Change it without republishing.** The page's owner and editors (and the workspace's owners and admins)
set a table's rules with `PUT /v1/artifacts/{id}/table-permissions` `{"tables": {"requests": "own"}}`
(MCP `set_table_permissions`); `null` goes back to the manifest. The workspace sets limits for every page
(`PUT /v1/workspaces/{id}/table-permissions`: `visitors` yes | verified | no, `page_logins` true | false,
`default` for tables nobody set). The stricter of workspace and page always wins. Both are audited.

**Who reads the rows** (`read`, optional): server-enforced on every read of the table. Use it for a
table people add to but must not read: a public sign-up form, a suggestion box, a survey.

| Value | Who gets the table's rows |
|-------|---------------------------|
| absent or `"everyone"` (default) | Everyone who can open the page's data, as always (the page's access policy still filters rows) |
| `"own"` | Each person only the rows they added (the same identity as `write: "own"`: an account, a page username or a confirmed email); the owner and editors get every row. A visitor nobody can identify gets none |
| `"editors"` | The page's owner and editors only. Everyone else still adds rows if `write` lets them, and gets back only the row they just added |

```json
"signups": { "read": "editors", "write": { "add": "anyone", "change": "editors", "delete": "editors" }, "schema": [ … ] }
```

"Owner and editors" is exactly who `write: "collaborator"` takes: the page's owner, people it is shared
with as **Can edit**, and an owner or editor page token. A workspace owner or admin who is not one of
those does not read the rows (they can change the rule, which is audited).

Someone the rule gives no rows gets an empty answer, never an error the page must handle: `query` →
`{rows: [], total: 0, hasMore: false, restricted: true, hint}`, `count` → `0`, `distinct` → `[]`, a row
by id → `404 ROW_NOT_FOUND`, the CSV export → `404 NO_DATA`, and the table is left out of `GET /tables`
(its row count is theirs too). They cannot change or delete its rows (`403 TABLE_READ_FORBIDDEN`), live
changes of that table (`table.subscribe`) do not reach them, and the page's first paint carries none of
its rows. Under `"own"` every read, count, export, change and delete is narrowed to the reader's own rows
(someone else's row by id is `404`, never "not yours"), and live changes go to the owner and editors only.
There is no count or "is this value already there" to probe: build availability ("slots left") from a
separate table, never from the restricted one. The `agenda` template is the pattern: a table everyone reads
holds only what is taken (`reservas`: start, end), a second one with `read: "editors"` holds who took it
(`reservas_datos`: name, email, note, and the id of the first table's row).

Outside the page, whatever acts for a person gives a table with a read rule (`"own"` included) to the
page's owner and editors only: the assistant, AI tasks, alerts and metrics, MCP `read_rows`, the ZIP
export (the table is left out and named in `RESTRICTED_TABLES.txt`), "save as template" (saved without
rows), syncs that send rows back, and `table.row.*` triggers (an AI task runs only when its owner reads
that table, a send only when whoever made it does, a "tell me when a row is added" notice only for a
member who does; the workspace's events list leaves those events out for anyone else). On a page with an `access_policy`, a row's event goes, the same way, only to people the policy doesn't limit. A page with an `access_policy` is saved as a template without rows, and its ZIP leaves the tables and JSON data out for whoever the policy limits. Change it without republishing: `PUT
/v1/artifacts/{id}/table-permissions` `{"tables": {"signups": {"read": "editors"}}}` (MCP
`set_table_permissions`) — `{read}` alone leaves who writes as it is, `read: null` goes back to the
manifest. The workspace has no limit of its own for reads. Fail-closed: an unknown `read` value, or a
manifest or saved rule that cannot be read, makes the table owner-and-editors only; with a separate
mobile entry page the stricter declaration wins.

Viewers who POST/PATCH/DELETE against a restricted table get `403 TABLE_WRITE_FORBIDDEN`. Reads (`query` / `count` / `GET`) are never gated by `write`: who reads is `read`, above. Fail-closed: a manifest that doesn't parse, or an unknown `write` value, makes the table owner-only; with a separate mobile entry page the stricter declaration of the two wins.

```json
"tables": {
  "approvals": {
    "write": "owner",
    "schema": [
      { "name": "id", "type": "string", "primary": true },
      { "name": "status", "type": "string" }
    ]
  }
}
```

### Blob Sources

File references:

```json
"blobs": ["logo.png", "document.pdf"]
```

### Realtime Sources

Y.js document identifiers:

```json
"realtime": ["board-sync", "cursors"]
```

### Connection Sources

Workspace connection names used with `sdk.connection()`. Each connection may include a `default` array of sample rows. The visual editor resolves `sdk.connection(...).query()` from these defaults — **no live warehouse or API query** — so data-gated artifacts still render and stay editable in the studio.

```json
"connections": {
  "team_bigquery": {
    "default": [
      { "region": "West", "revenue": 125000 },
      { "region": "East", "revenue": 98000 }
    ]
  }
}
```

## Provenance (where the data comes from)

Any `json`, `table`, or `connection` source can carry the optional
`SourceProvenance` fields shown in the Schema above (`label`, `description`,
`query`, `tables`, `refresh`, `as_of`, `freshness_sla`, `replication`) so viewers can answer "where
does this data come from?" Link each chart/table to its source via a
`data-shareout-source="connection:NAME"` attribute or a `feeds` entry. Viewers see it
automatically: the page's **Data** button lists every source with its freshness and
highlights what it feeds (editors also see the query and replication). `so.sources.mount()`
adds an optional in-page drawer + badges. Strongly recommended for any data-backed
artifact; fully optional and backward-compatible.

Full data-provenance patterns: [patterns/data-provenance.md](../../patterns/data-provenance.md).

## Computed Values

Derived values calculated from sources:

```json
"computed": {
  "completedCount": {
    "formula": "count(tasks:done=true)",
    "display": "Completed Tasks"
  }
}
```

### Formulas

| Formula | Example | Description |
|---------|---------|-------------|
| `count(table:field)` | `count(tasks:id)` | Count all rows |
| `count(table:field:filter)` | `count(tasks:id:done=true)` | Count filtered |
| `sum(table:field)` | `sum(orders:amount)` | Sum numeric field |
| `avg(table:field)` | `avg(orders:amount)` | Average |
| `min(table:field)` | `min(products:price)` | Minimum |
| `max(table:field)` | `max(products:price)` | Maximum |

## Formatters

Reusable format definitions:

```json
"formatters": {
  "currency": { "locale": "en-US", "currency": "USD" },
  "percent": { "decimals": 1 },
  "number": { "locale": "en-US" }
}
```

## Validation Checklist

Full compliance checklist: [overview.md](overview.md#compliance-checklist). Manifest-specific checks:

- [ ] Manifest has `"version": "2.0"`
- [ ] All `sdk.json.get('KEY')` calls have corresponding `sources.json.KEY`
- [ ] All `sdk.json.set('KEY', ...)` calls have corresponding `sources.json.KEY`
- [ ] All table schemas include primary key field
- [ ] All `sdk.blobs` usage reflected in `sources.blobs`
- [ ] All `sdk.realtime('DOC')` calls have corresponding `sources.realtime`
- [ ] All `sdk.connection('NAME')` calls have corresponding `sources.connections.NAME` (with `default` rows for editor preview)

## Related

- [Overview](overview.md) - Quick reference
- [Bindings](bindings.md) - Using manifest sources in bindings
