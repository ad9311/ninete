---
name: update-deps
description: Update this project's dependencies in one batch - Go modules (root and mcp/), bun packages, pinned GitHub Actions and CI tool versions. Lists what would change and asks for approval, applies the approved minor and patch updates on a branch, runs every check, then asks again before committing and opening a PR; majors are only reported, or done one at a time when named. Use when the user types /update-deps, or asks to "update dependencies", "check for updates", "what's outdated", or "upgrade <package>".
---

# update-deps

This repo has no Dependabot; this skill replaces it. Meant to run every month or two, or when the
weekly `security` workflow fails.

## Modes

- `/update-deps` - list every minor and patch update, ask for approval, then apply the approved ones in
  one batch; list majors without touching them.
- `/update-deps check` - step 2 only, on the current branch, even with uncommitted changes. Report,
  change nothing, do not ask for approval.
- `/update-deps <package>` - upgrade that one package, majors included, alone on its own branch. Same approval.

## Rules

- The repo's CLAUDE.md wins over this file.
- Majors: one per PR, only when the user names one. Read its release notes first.
- Never downgrade, skip or weaken a check to make an update pass. Leave that package out and say why.
- **Seven-day wait.** Skip releases younger than 7 days, when a compromised release is most likely
  to still be undetected. Exception: a release that fixes a vulnerability `make audit` reports.
- Invoking this skill authorizes the branch and the listing only. Change no dependency until the user
  approves the list (end of step 2). That approval covers the edits, not a commit, push, PR, merge,
  tag or deploy: ask for those separately (step 6).

### Special cases

| Dependency | Rule |
| --- | --- |
| `tailwindcss` | Pinned exact to the Tailwind embedded in `bun-plugin-tailwind`. Never bump it alone. If `bun-plugin-tailwind` has a new release, find the Tailwind version it embeds and move both together |
| `github.com/alexedwards/scs/sqlite3store` | Untagged, so `go list -u` never reports it. Compare against `@latest` explicitly |
| `stylelint` + `stylelint-config-standard` | Majors move together |
| `typescript` major | Only once `@typescript-eslint/*` and `svelte-check` support it (check their peer dependencies) |
| `@typescript-eslint/*` | Plugin and parser stay on the same version |
| `govulncheck` | Pinned twice: `Makefile` and `.github/workflows/security.yml`. Keep in step |
| `golangci-lint` | Pinned twice in `linters.yml`. CI and the local install should match; the user upgrades the local one (`brew upgrade golangci-lint`) |
| Go itself | See "Go version" below. Never part of the batch |

## Steps

### 1. Prepare

Skip this step in `check` mode. `git status --short` must be empty; if not, stop and ask. Then
`git fetch origin --tags` and:
`git switch -c chore/update-deps --no-track origin/main` (add the date if that branch exists).

### 2. List what is behind

Run together; all are read-only:

```bash
# Go, run in the root and again in mcp/
go list -m -u -f '{{if and .Update (not .Indirect)}}{{.Path}} {{.Version}} -> {{.Update.Version}} ({{.Update.Time.Format "2006-01-02"}}){{end}}' all | grep .
# Root only: the untagged module
go list -m -f '{{.Path}} {{.Version}} ({{.Time.Format "2006-01-02"}})' github.com/alexedwards/scs/sqlite3store@latest
bun outdated --minimum-release-age=604800   # * marks a version held back by the wait
make audit
# Newest tag of each major, per action
for r in actions/checkout actions/setup-go oven-sh/setup-bun golangci/golangci-lint-action; do
  echo "$r: $(gh api "repos/$r/tags?per_page=100" --jq '.[].name' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -rV | awk -F. '!s[$1]++' | head -4 | tr '\n' ' ')"
done
gh api repos/golangci/golangci-lint/releases/latest --jq '.tag_name+" "+.published_at'
gh api repos/koalaman/shellcheck/releases/latest --jq '.tag_name+" "+.published_at'
go list -m -f '{{.Version}} {{.Time}}' golang.org/x/vuln@latest
curl -fsSL 'https://go.dev/dl/?mode=json' | jq -r '.[].version'
grep -rhoE 'uses: .*' .github/workflows | sort -u   # what is pinned now
```

In `bun outdated`, "Update" is the version within the current range and "Latest" may be a major.
For a `0.x` package a minor bump can break: read its changelog, and treat a breaking one as a major.

`go list -m -u` never shows a new Go major, because majors have a different module path (`/v2`).
Mention that only if the user asks for Go majors.

These commands show only the newest version. If it is under 7 days old, take the newest one that is
older: `go list -m -versions <path>`, then
`go list -m -f '{{.Version}} {{.Time}}' <path>@<version>` for its date, or the repo's releases list.

If nothing is behind and `make audit` is clean, say so and stop.

Otherwise show the list: each package with its old and new version and release date, anything held
back by the seven-day wait, majors available (not part of the batch), and what `make audit` reports.
In `check` mode, stop here.

**Ask for approval** before step 3: all of it, only some packages, or nothing. Apply only what was
approved. If the answer is nothing, switch back to the previous branch, delete the new one, and stop.

### 3. Apply the approved updates

If something outside the approved list turns out to need a change, ask again before making it.

- **Go**, root and `mcp/` separately: `go get <path>@<version>` for each listed module, then
  `go mod tidy`. Do not use `go get -u ./...`: it also moves indirect modules nobody chose.
  Afterwards check that the `go` line in both `go.mod` files is unchanged; if a module raised it,
  leave that module out and report it.
- **bun**: `bun update --minimum-release-age=604800` (no `--latest`), then `bun install`. If only
  some packages were approved, name them: `bun update <package>... --minimum-release-age=604800`. Check in
  `git diff package.json` that `tailwindcss`, `bun-plugin-tailwind` and
  `prettier-plugin-tailwindcss` are still exact and no major moved.
- **GitHub Actions**: stay on the current major. Check the release date first with
  `gh api repos/<owner>/<repo>/releases/tags/<tag> --jq .published_at`. Resolve the SHA with
  `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha`, and change the SHA and its `# vX.Y.Z`
  comment in every workflow.
- **CI tools**: `golangci-lint`, `govulncheck` and `shellcheck` pins, minor and patch only.
- **Vulnerabilities**: if `make audit` still reports one after the updates above, it is usually in a
  transitive package, which they do not reach. Say which versions the fix would move and ask before
  applying it, unless the approved list already included it:
  - **bun**: `rm bun.lock && bun install --minimum-release-age=604800`, then `make audit`. If the
    fixed version is under 7 days old, repeat without the flag (the exception in "Rules") and report
    every other version under 7 days old that came in.
  - **Go**: `go get <module>@<fixed version>` in the affected module (root or `mcp/`), then
    `go mod tidy`.

### 4. Verify

`make lint-fix` rewrites files and the test targets share build output, so run these in order:

```bash
make lint-fix && make test && make test-js && make test-mcp && make audit
```

If something fails, find the package responsible, revert only that one, rerun, and report it. A
small code fix an update plainly needs is fine; anything larger is its own PR.

### 5. Review the diff

`git diff --stat` should show only dependency files, workflows, the Makefile pin, and formatting
caused by an updated tool. Skim the release notes of runtime dependencies (`svelte`, `chart.js`,
`lucide`, and every direct Go module) for behaviour changes. Dev tools need this only if they failed.

### 6. Report and ask

Short report: what was updated (old to new), what was left out and why, majors available, and
check results. Then ask once, in a single question, to commit, push the branch and open a PR.

On yes: commit as `chore: update dependencies`, push, open the PR against `main` in English with
the updates listed, wait for CI and report it. Do not put a claude.ai session link in the PR.

Merging, tagging and deploying come after, each when the user asks.

## Go version

When the Go release list has a newer patch, or `govulncheck` reports a standard-library
vulnerability, tell the user. It is a separate PR, because the deploy builds on the host:

1. The user upgrades Go on the VPS and locally (`docs/deployment.local.md`, "Upgrading Go").
2. Raise it in `go.mod`, `mcp/go.mod`, `.golangci.yml` (`run.go`) and `README.md`, run step 4, and
   open the PR.
3. Record the version in `../ninete-secrets/deployment.local.md` (that repo commits on `main`).
4. Production is fixed only once a build with the new Go is deployed.

A new Go minor (1.27 to 1.28) also needs a `golangci-lint` release built with it.
