# Workspace GitHub (team repo + who can read it)

A workspace can keep the code of its pages in a GitHub repo. ShareOut's one rule: **the code is
never more visible than the page** — everyone who can read the repo on GitHub must be able to open
the pages stored in it. Today (slice A) an admin connects GitHub, picks the private **team repo**,
and ShareOut keeps checking who can read it. Saving pages to it, PR previews and edits flowing
back come next (design: `docs/github-sync.md` in the repo).

Load [SKILL.md](SKILL.md) first. Roles: workspace `owner` or `admin`, except "connect my GitHub",
which anyone signed in can do. It only exists when the instance has a GitHub App
(`available: true`); otherwise say whoever runs ShareOut adds it ([../deploy](../deploy/SKILL.md),
docs-site `self-host/github-app`).

## The short version ("set up GitHub", "who can read our repo?")

| Where | How |
| --- | --- |
| **ShareOut** | **Admin → GitHub**: one step at a time |
| **Claude / ChatGPT (MCP)** | `get_github_settings` → follow `next_step` → `connect_github_org` → `set_github_team_repo` → `set_github_reader_exception` (if needed) → `set_github_settings` `enabled: true` |
| **Workspace assistant** | "set up GitHub" / "who can read our repo?" (same steps; it proposes a card for the changes) |
| **REST** | the routes below |

Steps, in order — `get_github_settings` returns the current one as `next_step`
(`connect_me` → `install_app` → `connect_org` → `pick_team_repo` → `fix_readers` → `turn_on` →
`ready`). Go one step at a time; hand over links exactly as returned:

1. **Connect your own GitHub** (`connect_me`): the answer carries `connect_url` (valid 10 min).
   The person clicks, approves on GitHub, comes back.
2. **Add the ShareOut app to the GitHub organization** (`install_app`): send them to
   `installUrl`; they pick the organization and the repo for team pages. Then
   `connect_github_org` with the `installation_id` listed.
3. **Pick the team repo** (`pick_team_repo`): `get_github_settings` with `include_repos: true`
   lists repos with `installation_id` + `repo_id`. Must be **private**, and not used by another
   workspace. `set_github_team_repo` (two steps, `confirm_token`).
4. **Fix readers** (`fix_readers`): ShareOut lists who can read the repo on GitHub, each
   `member` (✓ on the team), `exception` (✓ allowed by an admin), `unknown` (⚠ no ShareOut
   account connected) or `not_allowed` (⚠ has an account but is not an internal member:
   External member, client, outsider). For each ⚠: a teammate connects their GitHub
   (`connect_my_github` gives them their link); anyone else is removed on GitHub
   (`https://github.com/{owner}/{repo}/settings/access`) or, for a bot/contractor, allowed with
   `set_github_reader_exception` (`allow: true`, `reason`). A public repo is always ⚠: make it
   private on GitHub.
5. **Turn it on** (`turn_on`): `set_github_settings` `enabled: true`; optional
   `link_policy: "admins"` (default `"members"`). External members can never save pages.

ShareOut re-checks readers on GitHub membership/team/repo changes (webhooks) and every night
(02:00 UTC). A new mismatch pings admins on Telegram and lands in the Activity log
(`github.readers_mismatch` / `github.readers_ok`).

## REST

All under `$ORIGIN`, session or `so_` token (not agent `sot_` tokens). Errors use the standard
envelope; GitHub-specific `code`s carry a `hint`.

| Method + path | Who | What |
| --- | --- | --- |
| `GET /v1/workspaces/{id}/github` | member | State: `available`, `enabled`, `linkPolicy`, `installations`, `teamRepo` (readers only for admins), `installUrl`, `canManage`, `me` |
| `PATCH /v1/workspaces/{id}/github` | admin | `{enabled?, link_policy?}`; `409 GITHUB_NOT_CONFIGURED` without the App |
| `GET /v1/workspaces/{id}/github/installations` | admin | Organizations the admin can connect (`409 GITHUB_USER_NOT_CONNECTED` until they connect their GitHub) |
| `POST /v1/workspaces/{id}/github/installations` | admin | `{installation_id}`; `403 GITHUB_INSTALLATION_NOT_YOURS` if their GitHub can't access it |
| `DELETE /v1/workspaces/{id}/github/installations/{installation_id}` | admin | Disconnect; its repos leave the workspace |
| `GET /v1/workspaces/{id}/github/installations/{installation_id}/repos` | admin | Repos the admin can see, with `isTeamRepo`, `usedByAnotherWorkspace` |
| `PUT /v1/workspaces/{id}/github/team-repo` | admin | `{installation_id, repo_id}` → readers check; `422 GITHUB_REPO_PUBLIC`, `409 GITHUB_REPO_IN_OTHER_WORKSPACE`, `404 GITHUB_REPO_NOT_VISIBLE`, `403 GITHUB_REPO_NOT_ADMIN` (needs admin or maintain on the repo) |
| `DELETE /v1/workspaces/{id}/github/team-repo` | admin | Stop using it |
| `GET /v1/workspaces/{id}/github/repos/{repoRowId}/readers[?refresh=1]` | admin | Stored check, or ask GitHub again |
| `POST /v1/workspaces/{id}/github/repos/{repoRowId}/exceptions` | admin | `{login, reason}` |
| `DELETE /v1/workspaces/{id}/github/repos/{repoRowId}/exceptions/{login}` | admin | Remove an exception |
| `GET /v1/me/github` · `DELETE /v1/me/github` | anyone | Your GitHub link: `{available, connected, login}` / forget it |
| `POST /v1/me/github/connect` | anyone | `{return_to?}` → `{url}` to open (GitHub consent, PKCE) |

## Words

Say "your team's repo", "who can read the code", "connect your GitHub". Never "installation",
"OAuth", "scope" or "ref". The older per-page export (`sdk.github`, integrations/github) is a
different, legacy feature.
