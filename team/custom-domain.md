# Workspace Custom Domains

A workspace can serve on a hostname its customer owns (`portal.acme.example`), as a full
mirror of its `{workspace}.{apex}` subdomain: home, artifacts, sign-in, API. When a custom
domain is the workspace's **primary**, share links, publish `url`s and invite emails use it.

Load [SKILL.md](SKILL.md) first. Roles: workspace `owner` or `admin` only.

## The short version ("we want ShareOut on our own domain")

Three places do the same thing; pick the one the person is in:

| Where | How |
| --- | --- |
| **ShareOut** | **Admin → Custom domain** (Spanish: **Admin → Dominio propio**): type the address, **Add domain**, copy the two records, **Check again**, **Make primary** |
| **Claude / ChatGPT (MCP connector)** | `get_custom_domains` → `add_custom_domain` (optional `page` for one page) → `get_custom_domains` until live → `set_primary_domain` (whole-workspace domains only) |
| **REST** | the routes below |

What to tell a person who has never touched DNS, in this order:

1. **Pick the address.** A subdomain of a domain they own: `portal.acme.example`,
   `app.acme.example`. A bare domain (`acme.example`, `acme.com.ar`) usually cannot be used:
   offer `www.` or `app.` in front. The tools warn when the address looks bare.
2. **Add it** (Admin page or `add_custom_domain`). They get two DNS records: a `CNAME` and a `TXT`.
3. **Whoever manages their domain adds the two records** — where they bought the domain, or
   their IT. Give the records exactly as returned; offer to write the message to IT for them.
4. **Check** (`get_custom_domains`, or **Check again**) every few minutes, not in a loop. DNS
   usually takes minutes, sometimes an hour. HTTPS sets itself up.
5. **Live** → the workspace opens at `https://portal.acme.example`. **Make primary**
   (`set_primary_domain`) so new links and emails use it. The ShareOut address keeps working.

### Two cases: the whole workspace, or one page

- **Whole workspace** (default): the domain mirrors `{workspace}.{apex}`; one page is at that
  address plus its path (`https://portal.acme.example/a/<slug>/`). Can be primary.
- **One page** ("page domain"): add it with `page` (the page's id or short address) and the
  address opens only that page — `dashboard.acme.example` → that dashboard — while the
  workspace stays on `{workspace}.{apex}` (or its primary domain). On it, `/` is the page with
  the same access rules (sign-in hops through the apex and back), and the page's assets, data
  API, comments and ShareOut bar work; the workspace home and other pages redirect (302) to
  the workspace's address and the rest of the API answers `403 PAGE_DOMAIN_SCOPE`. Its share
  link becomes `https://<page domain>/`. It cannot be primary, counts toward the same 10, and
  uses the same CNAME/TXT steps. Deleting the page or moving it to another workspace stops it
  (status `failed`, `last_error` says why). Page details → More → Own address shows it.

Bare domains (`acme.example`) depend on the DNS provider in both cases (see Notes).

Over MCP, `add_custom_domain`, `set_primary_domain` and `remove_custom_domain` take two steps
with a `confirm_token`; `remove_custom_domain` breaks every link on that address at once.

## Is it on?

`GET $ORIGIN/v1/workspaces/{id}/domains` → `{ enabled, mode, cname_target, domains[] }`.

- `enabled: false` → the instance operator has not turned the feature on. Tell the user
  to ask whoever runs ShareOut; do not improvise DNS. (Operator: set
  `CUSTOM_DOMAINS_CNAME_TARGET`, plus `CF_CUSTOM_HOSTNAMES_TOKEN` +
  `CF_CUSTOM_HOSTNAMES_ZONE_ID` for Cloudflare for SaaS — see
  [../deploy/cloudflare.md](../deploy/cloudflare.md).)
- `mode: "cloudflare"` → Cloudflare verifies and issues HTTPS.
- `mode: "manual"` → ShareOut checks a `_shareout-verify.<host>` TXT record; the
  operator also routes the hostname to the Worker.

## Add → DNS → verify → primary

```bash
curl -sS -X POST "$ORIGIN/v1/workspaces/$WS/domains" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"hostname":"portal.acme.example"}'
# one page only: -d '{"hostname":"dashboard.acme.example","page":"<page id or short address>"}'
```

The response `domain` has `status: "pending"`, `dns[]` (a `CNAME` to `cname_target` and a
`TXT` verification record) and `instructions[]`. Give the user those records **exactly**
and in plain words ("add these two records at whoever hosts acme.example's DNS"). Then:

```bash
curl -sS -X POST "$ORIGIN/v1/workspaces/$WS/domains/$DOMAIN_ID/refresh" -H "Authorization: Bearer $TOKEN"
```

Repeat every minute or two until `status` is `active` (DNS can take a while; don't loop
fast). `failed` → read `last_error`, fix DNS, refresh again. Then, if the user wants links
to use it:

```bash
curl -sS -X PATCH "$ORIGIN/v1/workspaces/$WS/domains/$DOMAIN_ID" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"primary":true}'
```

Change what it opens: `PATCH .../domains/$DOMAIN_ID` with `{"page":"<id or short address>"}`, or
`{"page":null}` for the whole workspace (a primary domain must be unset first: `{"primary":false}`).
Each domain in `domains[]` carries `page`: `null` (whole workspace) or `{ id, name, slug, missing }`.

Remove: `DELETE $ORIGIN/v1/workspaces/$WS/domains/$DOMAIN_ID` (stops serving at once).

## Errors

| `code` | Meaning |
|---|---|
| `HOSTNAME_TAKEN` | Live on another workspace. Only that workspace can release it. |
| `HOSTNAME_CLAIMED` | Another workspace has an unverified claim (< 7 days old). The `hint` gives a `TXT` record that proves the domain is yours: add it in DNS, then add the domain again. |
| `HOSTNAME_NOT_ALLOWED` | The instance's own hostnames, workers.dev, etc. |
| `DOMAIN_NOT_ACTIVE` | Primary needs an `active` domain. |
| `DOMAIN_LIMIT` | 10 per workspace (whole-workspace and one-page domains together). |
| `PAGE_NOT_FOUND` | `page` is not a live page of this workspace. |
| `PAGE_DOMAIN_NOT_PRIMARY` | A one-page domain cannot be primary (or the primary cannot become one). |
| `PAGE_DOMAIN_SCOPE` | (on a one-page domain) that API route is not for this page; use the workspace address. |
| `CUSTOM_DOMAINS_DISABLED` | Feature off on this instance. |
| `DOMAIN_PROVIDER_ERROR` | Cloudflare/DNS call failed; retry later, then file a ticket. |

## Notes

- Use a subdomain (`portal.acme.example`). A bare domain (`acme.example`, `acme.com.ar`)
  cannot take the `CNAME` this needs: its email and domain records live there. For the bare
  domain to work too, use `www.` as the custom domain and have the domain provider redirect
  the bare domain to it.
- `last_error` "custom hostname does not CNAME to this zone" = the `CNAME` is not visible
  yet or points elsewhere. Wait a few minutes and refresh; do not re-add the domain.
- Right after a domain turns `active` it can answer "Not Found" for about a minute. Tell the
  person to reload; nothing is wrong.
- Offer to write the message for their IT: the two records exactly as returned, and that
  email and the rest of their site are not touched.
- Pending or failed hostnames serve nothing (404), never another workspace.
- Sign-in on a custom domain hops through the instance login and back with a one-time
  code; people sign in once per hostname.
- Inside artifacts keep links relative so pages work on every host.
