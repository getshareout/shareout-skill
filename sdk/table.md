# SDK: Tables (Tier 2)

Structured records with filtering, sorting, pagination. Access via `sdk.table(name)`.

> **Per-viewer data isolation:** to share one table across multiple external customers where each sees only their own rows (multi-tenant dashboards, per-customer reports), see [core/access-policy.md](../core/access-policy.md). Filtering is enforced **server-side** from the signed-in viewer's identity — client-side `find()` filters do **not** secure data, since the page source is visible to viewers.

> **Who may write rows:** set `sources.tables.<name>.write` in the [manifest](../core/html-spec/manifest.md) to `"owner"`, `"collaborator"`, `"own"` (everyone adds, each person changes only the rows they added; rows read carry `_mine`), or `"any"` (default). Restricted tables return `403 TABLE_WRITE_FORBIDDEN` for unauthorized mutators — do not rely on hiding buttons in the page.
>
> **Who may read rows:** everyone who can open the page, unless the table sets `read` in the [manifest](../core/html-spec/manifest.md#table-sources): `"editors"` (only the owner and editors; visitors still add) or `"own"` (each person only the rows they added). A reader the rule gives no rows gets `[]` from `find()` / `0` from `count()` (the raw answer carries `restricted: true`), never an error: a sign-up form keeps working, it just cannot list who signed up.

> **Share a table across artifacts (Teams):** to let *another artifact* in the same workspace read/write this table (one page collects, another displays), use `sdk.workspace.table(name)` — see [team/workspace-tables.md](../team/workspace-tables.md).

## Table Names

Letter first, then letters, digits, or `_` only — max 64 chars (`/^[a-zA-Z][a-zA-Z0-9_]{0,63}$/`).
No hyphens or spaces: `e2e-orders` → `400 INVALID_TABLE_NAME`; use `e2e_orders`. The same rule
applies to workspace shared-table names. Tables are created on first insert.

## Table Methods

```typescript
// Insert single row
insert(doc: Omit<T, 'id'>): Promise<T>

// Insert multiple rows
insertMany(docs: Omit<T, 'id'>[]): Promise<T[]>

// Get by ID
findById(id: string): Promise<T | null>

// Find single match
findOne(filter: Filter<T>): Promise<T | null>

// Query builder
find(filter?: Filter<T>): Query<T>

// Update by ID
updateById(id: string, changes: Partial<T>): Promise<T | null>

// Update by filter
update(filter: Filter<T>, changes: Partial<T>): Promise<{ updated: number }>

// Delete by ID
deleteById(id: string): Promise<boolean>

// Delete by filter
delete(filter: Filter<T>): Promise<{ deleted: number }>

// Count matching rows
count(filter?: Filter<T>): Promise<number>

// Distinct values for field
distinct<K extends keyof T>(field: K, filter?: Filter<T>): Promise<T[K][]>
```

## Query Builder

```typescript
find(filter?: Filter<T>): Query<T>

// Chain methods
query.filter(filter: Filter<T>): Query<T>
query.sort(field: keyof T, order: 'asc' | 'desc'): Query<T>
query.limit(n: number): Query<T>
query.skip(n: number): Query<T>
query.select(fields: (keyof T)[]): Query<T>
query.exec(): Promise<T[]>
```

## Filter Operators

```typescript
type FilterOperator<T> = {
  $eq?: T;
  $ne?: T;
  $gt?: T;
  $gte?: T;
  $lt?: T;
  $lte?: T;
  $in?: T[];
  $nin?: T[];
  $contains?: string;
  $startsWith?: string;
  $endsWith?: string;
};
```

`$contains` / `$startsWith` / `$endsWith` take plain text of any length: `%` and `_` are not wildcards.

Any other `$`-key (or a nested object that isn't an operator map) is rejected with
`400 VALIDATION_ERROR` and `param: "filter.<field>.<op>"` — it is never silently ignored.
`$in` / `$nin` must be arrays.

## REST (server / CLI callers)

```http
POST   /v1/data/{artifactId}/tables/{name}            # insert: one row object, or {"rows":[...]} for bulk
POST   /v1/data/{artifactId}/tables/{name}/query      # {"filter","sort","limit","skip","select"}
POST   /v1/data/{artifactId}/tables/{name}/count      # {"filter"}
POST   /v1/data/{artifactId}/tables/{name}/distinct   # {"field","filter"}
PATCH  /v1/data/{artifactId}/tables/{name}            # {"filter","changes"}
DELETE /v1/data/{artifactId}/tables/{name}            # {"filter"} — rows only
DELETE /v1/data/{artifactId}/tables/{name}?confirm=true   # drop the table
GET|PATCH|DELETE /v1/data/{artifactId}/tables/{name}/{rowId}
```

Row `PATCH` takes the fields to change as the body (`{"estado":"cerrado"}`); the bulk wrapper `{"changes":{...}}` is also accepted and unwrapped, but `changes` is never stored as a field: any other use of that key is a 400. Bulk `PATCH /tables/{name}` needs `filter` (`{}` matches every row) and `changes` as an object, otherwise 400.

Bulk insert is `{"rows": [{...}, {...}]}` (what `insertMany` sends). A top-level JSON array
is rejected with `400 VALIDATION_ERROR` (`param: "body"`) rather than stored as one row.

## Examples

```javascript
const tasks = sdk.table('tasks');

// Insert
const task = await tasks.insert({ title: 'Build', status: 'pending', priority: 1 });

// Query with operators
const urgent = await tasks.find({
  status: { $in: ['pending', 'active'] },
  priority: { $lte: 2 }
}).sort('priority', 'asc').limit(10).exec();

// Pagination
const page2 = await tasks.find({})
  .sort('createdAt', 'desc')
  .skip(20)
  .limit(10)
  .exec();

// Aggregations
const pendingCount = await tasks.count({ status: 'pending' });
const allStatuses = await tasks.distinct('status');
```

## Live changes

`subscribe(cb)` calls `cb` whenever the table changes: from another tab, another person, an agent
or the API. It returns a function that stops listening. All subscriptions on a page share one
connection, which reconnects by itself.

```javascript
const orders = sdk.table('orders');
const off = orders.subscribe(async (change) => {
  // change = { table, op: 'insert' | 'update' | 'delete' | 'drop' | 'resync', keys? }
  const res = await orders.changedRows(change);  // reads only those rows, with your access
  if (!res) return render(await orders.find().exec());  // no keys: read again
  res.rows.forEach(upsertRow);
  res.removed.forEach(removeRow);
});
```

A change never carries row data, only which rows changed; `changedRows` reads them through the
usual access checks. `keys` is left out for a delete by filter, a dropped table, a page with a
row-level access policy, and big batches; `resync` comes after a lost connection. Own tables only
(not `sdk.workspace.table`), up to 10 tables per page. The connection authenticates with a
5-minute socket token the SDK asks for (`POST /v1/data/{artifact}/sockets?t=<tables>`), so it
works on private and workspace pages too.

## Manifest Declaration

Declare each table's schema in your manifest (see [overview.md](overview.md#manifest-declaration)):

```json
"tables": {
  "tasks": {
    "schema": [
      { "name": "id", "type": "string", "primary": true },
      { "name": "title", "type": "string" },
      { "name": "status", "type": "string" },
      { "name": "priority", "type": "number" }
    ]
  }
}
```

## Performance Tips

1. **Fetch once at app root** - Prevents refetching on navigation
2. **Use empty dependency array** - `useEffect(() => {...}, [])`
3. **Pass data as props** - Tabs/views share same data
4. **Invalidate after mutations** - `sdk.invalidateTableCache('tasks')`
5. **Paginate large datasets** - Use `.limit(50)` for 1000+ rows

## Related

- [JSON Store](json.md) - For simple key-value
- [Realtime](realtime.md) - For live collaboration
- [Manifest](../core/html-spec/manifest.md) - Declaring schemas
