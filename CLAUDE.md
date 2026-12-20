# NINETE Architecture Guide

## Purpose
This document holds the rules and invariants that must not be broken, plus the
map needed to find things.

### Documentation map
Every document in the repository, and when to read it. This list is the index —
if a document is added, add it here too, or nobody will find it.

| Document | What it holds | Read it when |
| --- | --- | --- |
| `CLAUDE.md` (this file) | Rules, invariants, conventions, route map | Always. It is loaded for you |
| `docs/architecture.md` | Runtime flow, request flow, the expense export's JSON format, per-package reference | Orienting in unfamiliar packages, or reading or changing `/exports/expenses.json` |
| `docs/spa-migration.md` | **Migration complete, including Phase 8's table drop.** Historical record of the staged plan that replaced the server-rendered frontend with a Svelte SPA: inventory, cross-cutting concerns (auth, CSRF, CSP, **dates**), why Tailwind (since adopted — §4.1 carries the outcome note) and component libraries were deferred, decisions already made, and the scope reduction dropping macros/foods/moods (§0). Code comments across `web/app/` and `internal/` still cite its sections as rationale — do not delete it | Tracing the *why* behind a design decision a comment attributes to it |
| `docs/mcp.md` | The local MCP server in `mcp/`: why it is a separate module named outside the app's import path, the `contract/api.json` check that keeps its JSON types and query keys in step with the handlers, how to build, test and configure it, and its tools | Touching `mcp/`, or adding an `/api` route the MCP server should reach |
| `docs/performance.md` | What optimization work pays off here and what does not | Before proposing any performance change |
| `docs/monthly-report.md` | The monthly expense report: why its period is one calendar month of `date` and not a ragged credit-card cycle, the tag grouping rules, the two built phases (settings, PDF), and why the scheduled email was dropped | Touching the report, its settings, or anything that groups expenses by tag |
| `docs/deployment.md` | How the app runs in production: deploy scripts, systemd unit, Caddy, migrations, versioning, backups, rollback | Answering anything about production, or editing `scripts/` |
| `docs/deployment.local.md` | Host specifics: paths, service account, hostname, scheduled jobs, known gaps. Git-ignored here — it is a symlink into the private `ninete-secrets` repo (see below) | Touching the deploy account or the host config. Assume it exists even if you cannot read it |
| `web/README.md` | How the directories under `web/` work and how code reaches the browser: the shell template's data contract, CSP nonce rule, the Svelte build chain | **Before editing anything under `web/`** |
| `web/app/README.md` | Working rules for the Svelte sources: what belongs in `lib/`, `components/`, `routes/<resource>/`, where tests go, and what lint and formatting cover | Before adding a file under `web/app/` |
| `.claude/skills/update-deps/SKILL.md` | The `/update-deps` skill: how to list, apply and verify dependency updates, and which packages have special rules | Updating any dependency, GitHub Action or CI tool version |
| `TODO.md` | Known bugs and follow-up work deliberately left out of the change that surfaced them | Before reporting a bug as new, and before "fixing" something adjacent |
| `README.md` | Setup, prerequisites, commands, troubleshooting | Running the project locally for the first time |

## Project Scope
NINETE is a personal tracking app for expenses. It has one user — the owner — and will almost certainly never have two people using it at the same time. Treat that as a fixed design constraint, not a temporary stage the project will grow out of.

**Macros, foods and moods have been dropped.** The decision is recorded in `docs/spa-migration.md` §0, the code was removed in that plan's Phase 0B, and the `foods`, `macro_entries`, `macro_goals` and `mood_entries` tables — along with `internal/repo/{macro_entry,macro_goal,food,mood_entry}.go`, their column constants, and the `TestColumnConstantsMatchSchema` cases guarding them — were dropped in Phase 8. Do not revive the features and do not port them to the SPA. Expenses and what hangs off them — recurrent expenses, budgets, tags, categories, dashboard, exports, delete-data, auth — are what the app keeps.

The app is still built multi-user and must stay that way: auth flows exist, and every table holding personal data is scoped by `user_id` (`categories` is the one shared lookup table). That scoping is an ownership and correctness boundary — a query that forgets `user_id` is a bug that leaks or destroys another account's data — and it is cheap to maintain. It is not an ambition to serve many people at once.

The distinction matters most when deciding what to optimize. **Do not propose
connection-pool tuning, read/write pool splits, caching layers or queues as a
performance improvement** — `MAX_OPEN_CONNS` defaults to 1 and that is correct
for this app. See `docs/performance.md` for what is worth the effort instead.

## Deployment
Production runs on a single Linux VPS with a standard FHS layout — no containers. `docs/deployment.md` covers the deploy script chain, the systemd unit, Caddy, migrations, and rollback. Read it before answering anything about how the app runs in production.

Host specifics — exact paths, the service account, the hostname, cron, and the list of known gaps — are in `docs/deployment.local.md`, which is git-ignored because this repository is public. Keep it that way: a note that helps someone write code belongs in `deployment.md`, a note that helps someone reach the box belongs in `deployment.local.md`.

That path is a **symlink into the private `ninete-secrets` repo**, which must be cloned as a sibling of this one. The parent directory can be named anything — the link is relative — so long as the two checkouts share it:

```
<parent>/ninete/docs/deployment.local.md -> ../../ninete-secrets/deployment.local.md
<parent>/ninete-secrets/deployment.local.md
```

On a machine where `ninete-secrets` is not cloned the symlink dangles and the file simply reads as absent, which is the case the row above already tells you to assume. `/docs/*.local.md` in `.gitignore` covers the symlink itself, so it never lands in this public repo.

Four facts from it that change how code should be written:
- `prog.Load()` skips `.env` when `ENV=production`, so production config comes only from the process environment (systemd `EnvironmentFile=/etc/ninete/env`). A new config value must be added there, not to a `.env` on the host.
- Templates and static assets resolve through relative paths (`./web/views/...`, `./web/static/`), so the binary only works when started from the repository root. `WorkingDirectory` in the unit is load-bearing — do not introduce more relative-path dependencies without noting it.
- Migrations are applied while the previous binary is still serving. A migration that removes or renames something the running code reads will error until the restart lands.
- The unit runs under `ProtectSystem=strict`, so the app process can write to exactly one directory — the one holding the SQLite file. Runtime writes to the working directory, `/tmp`, or anywhere else fail with `EPERM`. The `./tmp/` convention below is for development only. The sandbox covers only the web process: `migrate.sh` and `task.sh` run outside the unit and are unconstrained, so a file write proven through a task will still fail from a handler. Put anything a task writes beside the database.

The privileged deploy steps are granted per exact command line, so changing which commands the deploy runs, or their arguments, breaks the grant until the host config is updated to match. The privilege setup behind that grant is settled — its constraints, rejected alternatives and accepted residual risk are in `deployment.local.md` under "Sudo policy". Read it before touching that area, and raise anything that looks wrong with the owner rather than acting.

## Invariants
Each of these breaks something real if undone. `docs/architecture.md` describes
the surrounding machinery; this is the part you must not get wrong.

**Client IP** — `realClientIP` (`internal/serve/middleware.go`) rewrites
`RemoteAddr` from the **last** `X-Forwarded-For` entry, which is the only one
Caddy itself wrote. Do not replace it with chi's `middleware.RealIP`: that reads
`True-Client-IP`, then `X-Real-IP`, then the *first* `X-Forwarded-For` entry, and
a stock Caddy sets neither of the first two and appends to the third — so all
three arrive client-controlled and let a caller mint a fresh rate-limit bucket
per request by rotating a header. Binding loopback (`defaultHost` in
`internal/serve/serve.go`) stops direct connections; it does nothing about forged
headers arriving through the proxy.

**Static assets stay off the app chain** — `/static/*` is mounted on the root
router by `setUpFileServer`, outside `setUpAppMiddlewares`. Serving an asset must
never load a session or query the database.

**Auth rate limit is one shared value** — `POST /api/login` and
`POST /api/register` (the only two credential routes; there is no form-post
pair any more) carry the same `authRateLimit()` middleware value, built once
in `setUpAPIRoutes`, so a client
draws on a single budget across both. Each call to `authRateLimit()` builds an
independent counter, so calling it a second time multiplies the allowance
against the same credentials. It is a no-op under `ENV=test` — the suite logs
in ~100 times from one address — and is covered directly in
`internal/serve/middleware_internal_test.go` and
`internal/serve/routes_internal_test.go` instead.

**Bearer tokens never fall back to the session** — `tokenAuth`
(`internal/serve/middleware.go`) runs before `apiCSRF`, and once an
`Authorization` header is present the request is decided by the token alone: a
bad one answers `401`, never the session path. `apiCSRF` exempts only requests
carrying the `KeyAPIToken` that `tokenAuth` set, so a fallback would let a junk
header plus an ambient cookie skip CSRF. Tokens reach only the paths on
`tokenAPIPrefixes` — an allowlist, so **a new `/api` route is browser-only until
you add it there** — and no scope may `DELETE`. `docs/architecture.md` ("Bearer
tokens") has the details.

**Render helpers need `setTmplData`** — anything calling a render helper must sit
inside the app middleware group, which is why `GetApp` (the only render call
left in the codebase) is registered on the group rather than the root router.
`tmplData` *panics* when the key is absent, so this is not a soft failure: the
API chain drops `setTmplData`, and any
handler reachable from it — a fallback, a rate-limit handler — must use
`api.go`'s JSON writers (`APINotFound`, `APITooManyRequests`, …) instead.

**PRAGMA split — do not merge `internal/db/init/database.sql` and
`internal/db/init/connection.sql` back together.** `database.sql` holds settings
SQLite persists in the database file (encoding, page size, journal mode) and runs
once when the pool opens. `connection.sql` holds per-connection settings and runs
from a driver connect hook registered under the driver name `sqlite3_ninete`, so
every connection gets them. Applying `foreign_keys` once at startup leaves later
connections with SQLite's default of OFF, which silently skips
`ON DELETE CASCADE`. The hook reads the value back and fails the connection if it
did not take.

**Environment stamp** — `ENV` and `DATABASE_URL` are independent, so nothing else
stops a development command from opening the production database.
`verifyEnvStamp` (`internal/db/stamp.go`) writes the owning environment into the
SQLite header's `application_id` on first open and fails `Open` when a later open
disagrees. That is why `init/database.sql` must not set `application_id` itself. A
database created before stamping reads back as unstamped and is claimed by
whichever command opens it first, so claim it deliberately once with
`ENV=<env> ./build/migrate stamp` (or `make stamp`).

**No `SELECT *` or `RETURNING *` in `internal/repo`.** Every file declares a
columns constant (`expenseColumns`, `recurrentExpenseColumns`, …) naming its table's
columns in physical order, and queries concatenate it. The `Scan` calls read
positionally, so a reordered table would put values in the wrong struct fields
with no error from SQLite or the driver.

## Layering
- `cmd/*`: process entrypoints and composition.
- `internal/serve`: HTTP server lifecycle, router/middleware/session wiring, template loading.
- `internal/handlers`: HTTP transport adapter (request parsing, context middleware, response rendering).
- `internal/logic`: business rules/use-cases and validation.
- `internal/repo`: SQL persistence.
- `internal/db`: DB open/migrations/seeds.
- `internal/prog`: config/logging/shared utilities.
- `internal/report`: renders the monthly report PDF. Pure — an assembled `logic.MonthlyReport` in, bytes out, no HTTP and no database — so the layout is testable without a server.
- `internal/task`: app-level task hooks executed by `cmd/task`.
- `internal/spec`: test setup/factories for integration-style package tests.
- Preferred dependency direction: handlers -> logic -> repo -> db.
- `mcp/`: the local MCP server, a **separate Go module** (`github.com/ad9311/ninete-mcp`) that talks to
  the app only over `/api/*` with a bearer token. Its module path sits outside `github.com/ad9311/ninete/`
  on purpose, so the compiler refuses any `internal/*` import — do not rename it under the app's path.
  The root `./...` never enters it; use `make test-mcp`/`make lint-mcp`. See `docs/mcp.md`.

## Feature and Route Map
`internal/serve/routes.go` is the source of truth; this is the orientation map.

The SPA is served from `/` and there are no rendered pages. These are the routes outside
`/api/*`:

| Area | Routes | Handlers |
| --- | --- | --- |
| SPA shell | `/`, `/*` — a catch-all serving the shell for any non-API, non-static path. `/login` and `/register` are the guest-reachable exception in `AuthMiddleware`'s `guestRoutes` | `handle_app.go` |
| Auth (non-API) | `POST /logout` | `handle_auth.go` |
| Expense export | `GET /exports/expenses.json` — a file, but on the page chain: it is reached by a plain anchor, so an expired session must answer with a redirect the browser can follow, not the API chain's `401` | `handle_exports.go` |
| Monthly report | `GET /reports/expenses.pdf?month=YYYY-MM` — the same kind of route for the same reason. The month is a plain `YYYY-MM`, not resolved bounds, because the billed date is month-precision and needs no client zone; omitted means last month. See `docs/monthly-report.md` | `handle_reports.go` |
| Infrastructure | `POST /csp-report` | `handle_csp_report.go` |
| Static assets | `/static/*` — mounted on the root router, outside the app chain (see the invariant above) | `setUpFileServer` (`internal/serve/routes.go`), no handler file |

Everything else lives under `/api/*`: `/api/login`, `/api/register`, `/api/session`,
`/api/categories`, `/api/dashboard`, `/api/report-settings`, `/api/tags` (+ `/retag`, `/unused`, `/{id}`), `/api/tokens` (+ `/{id}`), `/api/delete-data` (+
`/expenses`, `/recurrent-expenses`, `/expense-budgets`, `/tags`), `/api/recurrent-expenses`, and
`/api/expenses` (+ `/quick`, `/stats`, `/budgets`) — `api.go`, `handle_api_auth.go`,
`handle_api_session.go`, `handle_api_categories.go`, `handle_api_dashboard.go`,
`handle_api_report_settings.go`, `handle_api_tags.go`, `handle_api_tokens.go`, `handle_api_delete_data.go`, `handle_api_recurrent_expenses.go`,
`handle_api_expenses.go`, `handle_api_quick_expense.go`, `handle_api_expense_stats.go`,
`handle_api_expense_budgets.go`. Business logic lives in `internal/logic/logic_*.go`, one file per
resource, shared by the API handlers above.

**Every person-facing redirect points at the SPA.** `AuthMiddleware` and `PostLogout` send people
to `handlers.AppLoginPath` (`/login`) and `handlers.AppDashboardPath` (`/`) — `AppDashboardPath` is
`"/"`, not `"/dashboard"`, because `router.ts` maps the dashboard to `"/"`. `web/app/lib/api.ts`
holds `AppLoginPath` a second time as `LOGIN_PATH`, since a bundle cannot import a Go constant —
the two literals have to be changed together.

**The `/api/*` group is a sibling of the page group, not a child** (`setUpAPIRoutes`). The two
middleware chains differ, and an `/api` route must never fall through to a rendered template.
`setUpAPIMiddlewares` shares the session, body cap, timeout and CSRF of the page chain and drops
the two pieces that assume HTML: `setTmplData` (no templates) and `AuthMiddleware` (which
redirects rather than answering `401`). Three consequences worth knowing before adding a route:

- **`apiAuth` must keep putting the user in `KeyCurrentUser`.** Dropping `setTmplData` drops the
  only other place that happens, and `getCurrentUser` *panics* when the key is absent — so a
  handler opening with `user := getCurrentUser(r)` would 500 in a way that looks like a client
  bug.
- **`api.NotFound`/`api.MethodNotAllowed` are registered on the group** so an unmatched path
  answers with the JSON envelope. They only take effect once the group has at least one real
  route: a chi sub-router with none never builds its middleware chain.
- **Responses go through `api.go`** — `WriteJSON`, `WriteJSONError`, `WriteAPIError` — which maps
  validation to `422` with `{"error", "fields"}` and unexpected failures to a generic `500` that
  never quotes `err.Error()`. There is no CSP on this chain by design; a JSON response has no
  document to constrain.

`GET`/`PUT /api/report-settings` is the monthly report's configuration — the tags it groups by,
and nothing else. It carries the user's whole tag list in its `GET` response, so the settings page needs one
request rather than two. The report has **no timezone anywhere**: the billed date is
month-precision and carries no zone, the stored `timezone` was only ever there for a scheduled
email, and both were dropped. See `docs/monthly-report.md`.

`POST /api/tags/retag` (`{"from": [...], "to": "..."}`) moves every expense and recurrent expense
tagged with any `from` tag onto `to` in one transaction, creating `to` if needed; a rename is a
retag to a new name. It **never deletes a tag**: the `from` tags stay, unused, for the owner to
remove by hand on `/account/tags`. The report's grouping moves with them, and taggings are updated in place rather
than copied, because the report files an expense by its earliest tagging. An unknown `from` name
is a `422`, not a silent no-op.

`GET /api/tags` lists every tag with its expense and recurrent-expense counts, unused tags
included; `/account/tags` and the MCP server's `list_tags` read it. `DELETE
/api/tags/{id}` removes a tag even when it is in use (its taggings and report-settings row
cascade; the records stay) and `DELETE /api/tags/unused` removes every tag no record carries.
`/tags` is on `tokenAPIPrefixes`, but no token may `DELETE`, so both deletes are browser-only and
the MCP server keeps its no-delete guarantee.

`GET`/`POST /api/tokens` and `DELETE /api/tokens/{id}` manage personal access tokens — the
bearer credential the local MCP server uses. They are session-only: `tokenAuth` keeps tokens off
this group, so tokens are made and revoked in the browser (`/account/tokens`). The `DELETE`
revokes (sets `revoked_at`) rather than removing the row.

Cross-cutting: tags attach to expenses and recurrent expenses (`logic_tag.go`, `repo/tagging.go`); a recurrent expense copies its tags onto every expense it generates, and archives itself once it has generated `occurrence_limit` copies (0 means unlimited), staying out of the cron job until unarchived by hand; categories are global, not user-scoped (`logic_category.go`).

**An expense's `date` is its billed month, stored as UTC midnight on the 1st.** Every writer
sends that: the web form (`calendarMonthToUnix`), quick-add (`parseQuickDate`), the recurrent-expense
copy (`CopyDueRecurrentExpenses`) and the MCP server (`units.ParseMonth`). Any new code that creates
or updates an expense must do the same — the API accepts any epoch and does **not** normalize it, so
this rule lives in the writers. Never store a purchase day there; `created_at` is the only
day-precision date an expense has. Rows written before the billed-month change may still carry
another day (it was never migrated, deliberately): month filters are unaffected, since every bound is
a whole month, but a sort on `date` puts such a row after the same month's 1st-dated rows when ascending
and before them when descending. Read `date` as a month, never as a day.

An expense carries an optional `note` (trimmed, at most 255 characters counted as runes, `''` when absent). Every expense response carries it through `apiExpense`, the list included, so the MCP server can read notes in bulk when reconciling a card statement; the SPA renders it only in the expense's details — its own page and the list's quick-view dialog, which share `routes/expenses/Details.svelte`. The JSON export includes it; the monthly report PDF, search and quick-add do not, and recurrent expenses have no note to copy.

## Engineering Workflow
- **Always write in English.** Code, comments, identifiers, commit messages, PR titles and
  descriptions, documentation, migration names, log messages, and user-facing strings are all
  English, with no exceptions. This holds regardless of the language a request is written in.
- Use `Makefile` targets as the default way to run project commands.
- After implementing changes, run `make lint-fix`. It covers Go, CSS, JS, type
  checking, and the shell scripts under `scripts/` (`make lint-sh` runs shellcheck alone). The shell
  step runs last and skips with a warning when shellcheck is not installed, so
  install it (`brew install shellcheck`) before editing `scripts/` — CI runs a
  pinned version and will not skip.
- **Type checking is two tools, not one.** `bun run typecheck:ts` (`tsc --noEmit`)
  covers `.ts`; `bun run typecheck:svelte` (`svelte-check`) covers `.svelte`,
  which `tsc` cannot parse at all. Both run in `make lint-fix` and in the
  `typecheck` CI job. Dropping either half leaves that language unchecked while
  the run still goes green.
- After implementing changes, run tests via `make test` (or `make test-verbose` when needed).
- `make test` does not cover `mcp/`, a separate module. Anything touching `mcp/` — or the JSON shape of
  an `/api` route it reads — also needs `make test-mcp`. `make lint`/`make lint-fix` do lint it.
- **`contract/api.json` is generated, never hand-edited.** It records the query keys and JSON of
  every token-reachable `/api` route. Changing such a handler's query, request or response struct
  fails `TestAPIContract` until you run `make contract`; `make test-mcp` then fails until `mcp/` follows.
  Adding a token-reachable route fails `TestAPIContractCoversTokenRoutes` until it is in
  `apiContract` (`internal/handlers/api_contract_internal_test.go`). `docs/mcp.md`, "Keeping the API
  contract", has why.
- **Dependencies are scanned in CI** by `.github/workflows/security.yml` (govulncheck for both Go
  modules, `bun audit` over the whole tree, dev dependencies included, because the host runs the
  build tooling on every deploy), on every PR and weekly. `make audit` runs the same checks locally.
  A `bun audit` finding is usually transitive and clears with
  `rm bun.lock && bun install --minimum-release-age=604800` (seven days; drop the flag only when the
  fixed version is younger than that).
- **Every GitHub Action is pinned to a commit SHA** with its version in a trailing comment
  (`uses: actions/checkout@<sha> # v5.1.0`). Bump the SHA and the comment together; a new
  `uses:` line must follow the same form, never a bare tag.
- **Dependencies are updated by hand; there is no Dependabot.** It was removed as noise for a
  one-owner app: the security workflow above is what flags a vulnerable version. The
  `/update-deps` skill (`.claude/skills/update-deps/SKILL.md`) is the routine. Upgrade majors
  one per PR, and leave `tailwindcss` pinned to the Tailwind embedded in `bun-plugin-tailwind`.
- `make test` is the Go suite only. Anything touching `web/app/` also needs `make test-js`,
  which runs the frontend suite in both configured time zones — see `web/app/README.md`.
- Do not create ad-hoc/dynamic errors inline. Define reusable errors in the nearest `errs.go` file to where they are used.
- Use those `errs.go` errors directly or wrap them (for example: `fmt.Errorf("%w", err)`).
- **Build identity is stamped, not stored.** `internal/prog.Version`/`Commit`/`BuildTime` are set with `-X` from `git describe`, by `scripts/build.sh` and the Makefile. There is no `VERSION` file to bump, and `package.json`'s `version` field describes nothing — do not treat it as the app's version. Unstamped builds fall back to `dev`/`unknown`, so nothing may depend on the stamp being present. `docs/deployment.md` has the details.
- Any temporary file should go under `./tmp/`
- Adding a document to the repository means adding a row to the Documentation map above. A document nobody can find is a document nobody reads.

## Migration Conventions
- **File naming**: `YYYYMMDDHHMMSS_description.sql` under `internal/db/migrations/`, with `-- +goose Up` and `-- +goose Down` sections. Every migration must set `PRAGMA user_version` — incremented in `Up`, restored to the previous value in `Down`. Read the newest migration to find the current number rather than guessing.
- **Indexes**: Simple single-column FK columns use only the inline `REFERENCES "table"("col") ON DELETE CASCADE` declaration — do NOT add a separate `CREATE INDEX` for them. Only add explicit `CREATE INDEX` statements for composite or complex indexes (e.g. `CREATE UNIQUE INDEX … ON "table" ("col_a", lower("col_b"))`). Example of correct inline FK: `"user_id" INTEGER NOT NULL REFERENCES "users"("id") ON DELETE CASCADE`.
- **Adding a column**: append it at the end of the table. If a migration rebuilds a table or inserts a column mid-list, the matching columns constant in `internal/repo` must be updated in the same change; `TestColumnConstantsMatchSchema` will fail until it is.

## Testing Conventions
- Test files live in the same directory as the code they test, using external test packages (e.g., `package logic_test`).
- Use package-level `TestMain` when database bootstrapping is needed and run setup through `internal/spec`.
- Write table-driven tests with a `cases` struct containing `name` and `fn func(*testing.T)`.
- Keep test functions uncluttered by delegating repeated setup and record creation to test factories/helpers.
- Use `github.com/stretchr/testify/require` for assertions in tests.
- Ensure test records are unique when sharing a package-level database. Package tests share one database file, so name records after the test (`export_chunk_user`, `pagination_category`) instead of reusing generic names.
- `spec.New(t)` builds app, store and server for a test. For HTTP-level tests, `spec.WrappedHandler()` returns the handler `Start()` serves, `spec.NewGetRequest` / `spec.NewPostRequest` build requests, and `spec.AuthCookies(t, email, password)` performs a real login and returns the cookies for authenticated requests.
- Prefer external test packages, but an internal test file (`package repo`, `package handlers`) is acceptable when the invariant under test is unexported — see `internal/repo/columns_internal_test.go` and `internal/handlers/helpers_internal_test.go`. Name these `*_internal_test.go`.
- When a change fixes a bug, make sure the test fails without the fix before committing. Several tests in this repo carry a comment saying which ones are genuine reproductions and which are only invariant guards; keep that distinction honest.

## File Structure Convention
- ALL handler endpoint files must use the `handle_` prefix (`internal/handlers/handle_*.go`).
- Logic service/business-use-case files must use the `logic_` prefix (`internal/logic/logic_*.go`).
- The `logic_` prefix is ONLY for service-like business logic files (for example: create/update/delete model workflows). Non-service files in `internal/logic` must not use it.
- Unprefixed files in these packages are shared infrastructure, and new code belongs in one of them rather than in a new prefixed file: `handler.go` (dependencies/struct), `render.go` (render helpers), `constants.go` (context keys, template names), `shared.go` and `*_shared.go` (form parsing, pagination, helpers used by several endpoints), `expense_search.go` (expense search/filter parsing), `query.go` (the tagged query structs and `decodeQuery`, the only reader of a request's query string — `forbidigo` enforces it), `errs.go` (sentinel errors), `api.go` (JSON writers and the `/api/*` error mapping).
- Reads and deletes hang off `*Queries`; inserts and updates that participate in a transaction hang off `*TxQueries`. Multi-step writes go through `queries.WithTx`.
- `scripts/*.sh` holds the production deploy scripts, run on the host through a symlink. `rollback.sh` is the exception: never part of a deploy, only run by hand, and the only script that can destroy data (`--with-database` replaces the live database with a snapshot). They carry two constraints that are easy to undo by accident — the `main()` wrap ending in `main "$@"; exit`, and `cd -P` for paths into the checkout — because a deploy rewrites these files while they are running. Read the "Individual scripts" section of `docs/deployment.md` before editing one. They have no test coverage; `make lint-sh` (shellcheck) is the only check.

## UI/Assets Structure
**The frontend is a Svelte SPA**, served from `/`, with no rendered pages. `web/app/README.md`
is the reference for the Svelte sources — read it before adding a file there. `web/README.md`
covers the shell template and the build chain from source to browser.

- **Svelte and CSS sources live in `web/app/`, and are never served.** `web/build.ts` has two
  entry points: `web/app/index.ts` (the SPA) and `web/app/app.css` (the stylesheet).
- `web/views/` holds exactly one template, the SPA shell `web/views/app/index.html`, which
  carries its own `<html>` document — there is no shared chrome and no partials any more.
- `web/static/` holds build output, images and fonts, and is served verbatim. Apart from those
  binary assets, nothing under it is hand-written.
- **Styling is Tailwind v4, CSS-first.** `web/app/app.css` is the whole stylesheet and there is no
  `tailwind.config.js` — tokens, the dark variant and a short component layer live in that file.
  Colours are theme roles (`bg-surface`, `text-muted`, `border-line`) that follow the
  `theme-light`/`theme-dark` class on `<html>` by themselves, so **a `dark:` utility in a
  component means a role is missing** — add it to `app.css`. Reach for a utility first, a shared
  component next, and `app.css` last; `web/app/README.md`'s "Styling rule" is the full order and
  `web/README.md`'s "Styling" section covers the machinery.
- Route definitions are the source of truth in `internal/serve/routes.go`; the client-side route
  table is `web/app/router.ts`.
- **Build output is generated and git-ignored: run `make build-static` after editing any `.ts`,
  `.svelte` or `.css`.** `make dev` and `make test` do it for you; running `go test` directly
  does not, and `internal/serve` asserts `/static/*` serves both the bundle and the stylesheet —
  so a skipped rebuild surfaces as a red Go suite on a path unrelated to the change.
- **`make test` does not run the frontend suite.** `make test-js` does, in two time zones. See
  `docs/spa-migration.md` §3.6 before touching anything dated.
- **Loading feedback is already global.** `lib/pending.ts` counts in-flight `lib/api.ts`
  requests and `components/Spinner.svelte` renders `.route-progress-bar` over the viewport, so a
  new route or form needs nothing added. Only a request that bypasses `lib/api.ts` loses it, and
  one made from inside a modal `<dialog>` renders under the dialog's top layer, so the dialog
  must show and guard its own pending state (`routes/expenses/DetailsDialog.svelte`).
- **The shell must open with `{{ define "layout" }}`.** `parseTemplates`
  (`internal/serve/template.go`) executes it by that name; without the define it renders empty
  and returns a 500 at request time, not at startup. This is a template *name*, unrelated to the
  shared page chrome the SPA removed — do not delete it as leftover.
- **Never hardcode a path prefix in a link.** Write ``href={`${BASE_PATH}/...`}``; `BASE_PATH`
  is `""` today, and `router.ts`'s `onLinkClick` therefore claims *every* same-origin anchor.
  A link that must reach the server directly (the export download) needs `rel="external"`, or
  the client router swallows it. `download` also opts out, but it makes the browser save
  whatever comes back — including a redirect to the login page — so it belongs only on a URL
  that can never answer with anything but the file.

The CSP nonce rule and the constraints on *adding* a view — the `filepath.Glob` depth limit and
the `handlers.TemplateName` match — are in `web/README.md`'s shell-template section, which owns
the template machinery.
