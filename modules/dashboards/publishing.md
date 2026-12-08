# Publishing

> **Not available — design spec only.** The `sdk.dashboards.*` module has no backend: `/v1/data/{artifactId}/dashboards` returns 404 on every deployment. Do not build on it. For a dashboard with data, use [`sdk.table`](../../sdk/table.md) / [`sdk.json`](../../sdk/json.md) and the patterns in [patterns/dashboards.md](../../patterns/dashboards.md).

Dual-artifact system: Editor mode for creating, Published mode for sharing.

## Architecture

Every dashboard has two URLs:

```
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│   EDITOR                              PUBLISHED                │
│   $ORIGIN_HOST/a/{slug}             $ORIGIN_HOST/p/{slug}   │
│                                                                │
│   ┌──────────────────┐               ┌──────────────────┐     │
│   │                  │   real-time   │                  │     │
│   │   Full editing   │ ───────────►  │   View only      │     │
│   │   Collaboration  │     sync      │   Interactive    │     │
│   │   Versions       │               │   Filters work   │     │
│   │   Auth required  │               │   Shareable      │     │
│   │                  │               │                  │     │
│   └──────────────────┘               └──────────────────┘     │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## Creating a Dashboard

Both artifacts created automatically:

```javascript
const result = await sdk.dashboards.create({
  title: 'Sales Dashboard',
  visibility: 'public'
});

console.log(result.editorUrl);      // $ORIGIN_HOST/a/sales-dashboard
console.log(result.publishedUrl);   // $ORIGIN_HOST/p/sales-dashboard
```

### Response

```typescript
interface CreateResult {
  id: string;                    // Dashboard ID
  editorUrl: string;             // $ORIGIN_HOST/a/{slug}
  publishedUrl: string;          // $ORIGIN_HOST/p/{slug}
  editorArtifactId: string;      // Editor artifact ID
  publishedArtifactId: string;   // Published artifact ID
}
```

---

## Editor Mode (`/a/{slug}`)

Full editing capabilities.

### Authentication

Requires logged-in user with appropriate role:

```javascript
// Opens editor - requires auth
const dashboard = await sdk.dashboards.open('sales-dashboard');

// If not authenticated → redirect to login
// If no permission → 403 error
```

### Features

- Real-time collaborative editing
- Widget management (add, delete, move, resize)
- Data source configuration
- Filter definitions
- Version history
- Collaborator management
- All SDK features

---

## Published Mode (`/p/{slug}`)

View-only, interactive, shareable link.

### Opening

```javascript
// Opens for viewing - no auth required (based on visibility)
const dashboard = await sdk.dashboards.view('sales-dashboard');
```

### Features

- View all widgets
- Interactive filters (use existing filters)
- Real-time data updates
- Follow presenter (if active)
- See pointer position
- Real-time updates from editor

### Not Available

- Edit widgets or layout
- Change data sources
- Modify filter definitions
- Manage versions
- Change collaborators
- Access editor UI

### Filter Interaction

Published viewers CAN interact with filters:

```javascript
// Published mode - filters work
dashboard.filters.setValue('region', 'na');  // ✓ Works
dashboard.presets.apply('preset-q4');        // ✓ Works

// But cannot modify definitions
dashboard.filters.addDefinition({...});      // ✗ Error
```

---

## Real-Time Sync

Published mirrors editor in real-time:

```
Editor User                          Published Viewer
     │                                     │
     │  Updates widget                     │
     │         │                           │
     ▼         │                           │
  Y.js Doc ────┼──────────────────────────►│
               │         WebSocket          │
               │          sync             ▼
               │                      Sees update
               │                      immediately
```

### How It Works

1. Both artifacts share same Y.js document
2. Editor has write access
3. Published has read-only access
4. Changes propagate via WebSocket

### Latency

- Typical: 50-200ms
- Users see changes almost instantly

---

## Visibility Settings

Control who can access published version:

### Options

| Visibility | Access | Discoverable |
|------------|--------|--------------|
| `public` | Anyone on the internet with the link | Yes |
| `private` | Collaborators only | No |

### Setting Visibility

```javascript
// Set visibility
dashboard.publish.setVisibility('public');
dashboard.publish.setVisibility('private');

// Get current
const meta = dashboard.meta.get();
console.log(meta.visibility);  // 'public'
```

### Visibility Behavior

**Public:**
- Appears in workspace homepage (Teams)
- Indexed by search engines
- Anyone on the internet with the link can view

**Private:**
- Only collaborators (owner, editors, viewers) can access
- Requires authentication
- Good for: internal dashboards

---

## Unpublish / Republish

Temporarily hide published version:

```javascript
// Hide published version
dashboard.publish.unpublish();
// Published URL returns 404

// Restore published version
dashboard.publish.republish();
// Published URL works again
```

### Use Cases

- Work in progress - hide until ready
- Corrections needed - hide temporarily
- Time-limited sharing - unpublish after event

---

## URL Patterns

### Standard URLs

```
$ORIGIN_HOST/a/{slug}     → Editor
$ORIGIN_HOST/p/{slug}     → Published
```

### Teams Subdomains

```
{workspace}.example.com/a/{slug}   → Editor
{workspace}.example.com/p/{slug}   → Published
```

### Embed URLs

Embed artifacts in external websites via iframe:

```
$ORIGIN_HOST/embed/{slug}   → Embeddable iframe
```

**Usage:**
```html
<iframe
  src="$ORIGIN/embed/my-dashboard/"
  width="100%"
  height="600"
  frameborder="0"
></iframe>
```

**Visibility rules** (the artifact response carries `embed_url`, `embed_allowed`, `embed_origins`):
- `public`: embeddable anywhere by default. `embed_origins` is optional; set it to limit the sites.
- Not public (`private` or `workspace`): embeddable only on the sites listed in `embed_origins`, at least one (`*` is refused). Inside the frame a visitor who is not signed in sees a "Sign in to view" card; after signing in (a small popup) they see the page only if they already have access to it. Permissions do not change: same people, same data rules.
- Pages opened with a one-time code, a password or credentials cannot be embedded.
- A site is an origin: `https://example.com` (optionally with a port). `http://localhost:PORT` is accepted for local development. A bad value fails the PATCH with the standard error `{ success: false, error, code }`.
- **Who sets it:** the page's owner and editors, and the owners and admins of its workspace — an admin does not have to add themselves as an editor first (`GET /v1/artifacts/{id}` returns `can_manage_embed`). An admin who doesn't edit the page may send only `embed_allowed` / `embed_origins` (anything else → `403 FORBIDDEN`; name, content and visibility stay its editors'), and gets back `{ success, id, visibility, auth_method, embed_allowed, embed_origins, embed_url, can_manage_embed }`. A page inside a restricted folder needs an admin who can open it (`403 ACCESS_FORBIDDEN`); turning it on for a page that opens with a one-time code, a password or credentials answers `409 EMBED_NOT_AVAILABLE`. Every change of the sites is in the workspace's Activity log (`artifact.embed_origins`).
- People: Home → Share → "Insert in another site" does the same (switch, sites, code to paste). Tell the person in plain words ("insert it in your site"), not "iframe" or "origin".

**Configure embedding via API:**
```javascript
// Allow embedding (a non-public page needs embed_origins in the same call or before)
await fetch('/v1/artifacts/{id}', {
  method: 'PATCH',
  body: JSON.stringify({
    embed_allowed: true,
    embed_origins: ['https://example.com', 'https://docs.mysite.com']
  })
});

// Disable embedding
await fetch('/v1/artifacts/{id}', {
  method: 'PATCH',
  body: JSON.stringify({ embed_allowed: false })
});
```

A workspace owner or admin sends the same PATCH for a closed page they don't edit, with the
embed fields only:

```bash
curl -X PATCH "$ORIGIN/v1/artifacts/$ARTIFACT_ID" \
  -H "Authorization: Bearer $SHAREOUT_TOKEN" -H "Content-Type: application/json" \
  -d '{"embed_allowed": true, "embed_origins": ["https://intranet.example.com"]}'
```

Over the MCP connector: `set_page_embed` (`artifact_id`: id, link or slug; `embed_allowed`; `sites`
replaces the list, `[]` clears it) returns the settings and the code to paste; `get_page_embed` reads them.

---

## Sharing

### Get Shareable URL

```javascript
const url = dashboard.publish.getUrl();
// '$ORIGIN/p/sales-dashboard'

// Copy to clipboard
await navigator.clipboard.writeText(url);
```

### Share Dialog (UI)

```javascript
function showShareDialog() {
  const url = dashboard.publish.getUrl();
  const visibility = dashboard.meta.get().visibility;

  return {
    url,
    visibility,
    setVisibility: (v) => dashboard.publish.setVisibility(v),
    copyUrl: () => navigator.clipboard.writeText(url)
  };
}
```

---

## Presenter Mode from Published

Viewers can follow presenter:

```javascript
// From published view
dashboard.presenter.subscribe(state => {
  if (state.isPresenting) {
    // Someone is presenting
    // Follow their focus
    enterFollowMode(state);
  }
});
```

### Standalone Interaction

If no one is presenting, viewer can interact normally:

```javascript
// Viewer can use filters
dashboard.filters.setValue('region', 'na');

// Viewer can apply presets
dashboard.presets.apply('preset-this-week');
```

---

## SEO & Link Previews

Add Open Graph tags to the dashboard HTML `<head>`. ShareOut extracts them on publish for Slack/WhatsApp/iMessage link previews. See [shared publishing guide](../_shared/publishing.md#link-previews-slack-whatsapp-imessage).

```html
<head>
  <title>Sales Dashboard</title>
  <meta name="description" content="Real-time sales metrics and analytics...">
  <meta property="og:title" content="Sales Dashboard">
  <meta property="og:description" content="Real-time sales metrics and analytics...">
  <meta property="og:image" content="$ORIGIN/t/art_abc123.webp">
  <meta name="twitter:card" content="summary_large_image">
</head>
```

If `og:image` is omitted, ShareOut uses an auto-generated screenshot (`POST /v1/artifacts/{id}/screenshot` to regenerate).

---

## Analytics (Teams)

Track published dashboard views:

```javascript
// Owner can see analytics
const stats = await dashboard.analytics.get();
// {
//   views: 1234,
//   uniqueViewers: 456,
//   avgViewDuration: 180,
//   filterUsage: { region: 234, dateRange: 567 },
//   widgetClicks: { 'chart-revenue': 89, 'table-pipeline': 45 }
// }
```

---

## Best Practices

1. **Use private for controlled sharing:** Only people you invite can view — no random discovery
2. **Set public only when needed:** Anyone on the internet can find it; index-worthy content
3. **Unpublish drafts:** Hide work in progress
4. **Share published URL, not editor:** Keep editing private
5. **Check visibility before sharing:** Avoid access issues
