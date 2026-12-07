# Claude auto-connect (Enterprise Managed Auth)

Lets a company's Claude users use the ShareOut MCP connector with no ShareOut sign-in and
no consent screen: Claude sends a signed identity assertion, ShareOut finds the person among
the workspace's members and issues a token for **that workspace only**. Load
[SKILL.md](SKILL.md) first.

## How a person turns it on

Tell them the quickest way first; both need a Claude **Team** or **Enterprise** organization.

1. **From Claude (express setup, recommended).** A Claude **Owner** opens Organization
   settings → Connectors → ShareOut → **Set up auto-connect**, picks Identity source
   **Claude-issued** and clicks **Connect**. ShareOut asks a **workspace admin** (owner or
   admin, internal member) to pick the workspace and **Approve** (the screen says when it
   replaces an issuer the workspace already has). Nothing to copy, but it is saved **pending**
   like a pasted URL. Someone who administers no workspace is refused.
2. **From ShareOut.** A workspace admin copies the **Issuer URL** from that same Claude setup
   and pastes it in **Admin → Access → Claude auto-connect** (or the API below). It is saved
   **pending**.

Either way it stays pending until the admin who approved or saved it uses ShareOut in Claude
once (or runs Claude's connection test) with the email of their ShareOut account; that proves
they belong to that Claude organization (approving alone proves nothing: Claude's client is
public). Tell the admin this right after (the API's `hint` says it).

Turning it off: **Turn off** in the same card, or `DELETE` below.

## API

Workspace admins only, as people (agent tokens are refused).

| Method | Path | Does |
| --- | --- | --- |
| `GET` | `/v1/workspaces/{id}/auto-connect` | `{ enabled, pending, issuer, confirmed_at, updated_at, hint? }` |
| `PUT` | `/v1/workspaces/{id}/auto-connect` | body `{ "issuer": "https://identity.anthropic.com/issuers/…" }` → saved as **pending** |
| `DELETE` | `/v1/workspaces/{id}/auto-connect` | turns it off and ends every live auto-connect token of the workspace |

A pending claim never blocks another workspace. Errors: `400 VALIDATION_ERROR` (not a Claude
issuer URL: exactly `https://identity.anthropic.com/issuers/<id>`), `403` (not a workspace
admin, or an agent token), `409 ISSUER_IN_USE` (another workspace has that Claude organization
confirmed). Changing the issuer also ends live tokens.

Express setup is Claude's side of the OAuth server, not something an agent calls: scope
`ema_issuer:manage` (advertised in `/.well-known/oauth-authorization-server`, granted only to
Claude's client `https://claude.ai/oauth/mcp-oauth-client-metadata` with redirect
`https://claude.ai/api/mcp/auth_callback`, never mixed with other scopes), a 5-minute
single-use setup token with `ema_setup_endpoint`, and `PUT /oauth/ema/trusted-issuer`
`{ "ema_issuer": "…" }` → `200 {}` (saved pending, like the `PUT` above), or `access_denied` /
`issuer_in_use` / `invalid_request`.

## Who gets in

Only a person who is an **internal member** of the workspace, has **signed in to ShareOut
before** with the email of their Claude account, and is not covered by another workspace's
enforced SSO. Auto-connect never adds members.

## What the connection can do

The MCP tools offered on these tokens are confined to the workspace (pages, versions,
comments, search, Knowledge reads). Members, sharing, connectors, syncs and messages are not
offered yet. Tell the person plainly when something they ask for is one of those.

Docs: `/teams/claude-auto-connect/`.
