# Module + repo migration plan — `orware/sluice` → `sluicesync`

Run this **at transfer time**, not before. Two independent things change, and they
map the *same literal string* `github.com/orware/sluice` to *two different targets* —
so a blind global find/replace WILL break links. Keep them separate.

| What | Old | New | Applies to |
|---|---|---|---|
| **Go import path** | `github.com/orware/sluice` | `sluicesync.dev/sluice` | `*.go`, `go.mod` module line, `Makefile` PKG, `.golangci.yml` local-prefixes, README install command |
| **GitHub repo URL** | `github.com/orware/sluice` | `github.com/sluicesync/sluice` | markdown links, `.goreleaser.yaml` owner + URLs, `.github/` configs, README release links |

**Scope (git-tracked, as of v0.98.1):** ~637 files reference the string — 596 `.go`
(import path), plus the config/doc files itemized below.

> ⚠️ **Sibling-repo trap.** `github.com/orware/sluice-testing`,
> `…/sluice-heroku-migrator`, `…/sluice-validation` share the `…/sluice` prefix.
> Never replace `github.com/orware/sluice` when followed by `-`. Use a
> negative-lookahead (`perl -pe`), not plain `sed`: match `github.com/orware/sluice(?!-)`.
> Whether those sibling links change at all depends on the separate "do the other
> repos move too?" decision.

---

## 0. Preconditions
- [ ] Repo transferred and live at `github.com/sluicesync/sluice`.
- [ ] Vanity host live: `curl -s https://sluicesync.dev/sluice?go-get=1 | grep go-import` returns the tag.
- [ ] On a clean `main`, synced with `origin/main`.

## 1. Import-path rewrite (→ `sluicesync.dev/sluice`)
```bash
# go.mod module line
go mod edit -module sluicesync.dev/sluice

# every .go import (lookahead avoids sluice-testing/-heroku/-validation)
grep -rlZ --include='*.go' 'github.com/orware/sluice' . \
  | xargs -0 perl -pi -e 's{github.com/orware/sluice(?!-)}{sluicesync.dev/sluice}g'

# Makefile PKG var
perl -pi -e 's{github.com/orware/sluice(?!-)}{sluicesync.dev/sluice}g' Makefile

# .golangci.yml local-prefixes (import grouping treats the module as local)
perl -pi -e 's{github.com/orware/sluice(?!-)}{sluicesync.dev/sluice}g' .golangci.yml

# README install command (line ~22): go install github.com/orware/sluice/cmd/sluice@latest
#   -> go install sluicesync.dev/sluice/cmd/sluice@latest   (edit by hand or targeted perl)
```
`go.sum` is keyed by *dependency* modules, not the main module → unaffected. Run
`go mod tidy` afterward for hygiene.

## 2. Repo-URL rewrite (→ `github.com/sluicesync/sluice`)
- **`.goreleaser.yaml`:** `owner: orware` → `owner: sluicesync`; changelog URL
  `github.com/orware/sluice/blob/...` → `github.com/sluicesync/sluice/...`.
- **README.md:** the release links (`/releases/latest`, `/releases/tag/vX`) →
  `github.com/sluicesync/sluice/...`. Leave the `sluice-testing` link decision to (§ siblings).
- **`.github/ISSUE_TEMPLATE/config.yml`:** the (commented) discussions URL.
- **Live docs** (quickstart, cookbook, cutover, comparison-bucardo, roadmap, ADR-0066,
  self-hosted-runner): repo-URL links → `sluicesync`.
- **Historical `docs/releases/release-notes-v0.*.md`:** LEAVE AS-IS. They record what
  each past release's install command/URL actually was under `orware`; rewriting them
  would misrepresent history (and those tags were published under the old path).

## 3. Build + verify (this is a structural change — run the full gate)
```bash
gofumpt -l .            # clean
go vet ./...            # clean
go vet -tags=integration ./...   # type-checks the build-tagged + tagged-test files
go test ./...           # unit
golangci-lint run       # import grouping now expects sluicesync.dev/sluice as local
```
Then push and let CI run the `-race` Integration job (the authoritative gate; this
touches every file, so treat it like a concurrency-class change — green before tag).

## 4. Ship under the new path
- [ ] Commit: `chore: rename module to sluicesync.dev/sluice (vanity import path)`.
- [ ] Cut the first tag under the new path (e.g. `v0.99.0`); `release.yml` publishes
      to `github.com/sluicesync/sluice`.
- [ ] Verify: `go install sluicesync.dev/sluice/cmd/sluice@latest` resolves and the
      binary runs.

## 5. After
- `github.com/orware/sluice@<oldtag>` still resolves via GitHub's transfer redirect
  for anyone pinned to it; new code uses the vanity path.
- Update any external references you control (announcement draft, social, etc.).

## Gotchas checklist
- [ ] Used lookahead `(?!-)` everywhere — no `sluice-testing`/`-heroku`/`-validation` got rewritten.
- [ ] `.golangci.yml` local-prefixes updated, or lint will reflag every import's grouping.
- [ ] `.goreleaser.yaml` `owner` flipped to `sluicesync`, or the release tries to publish to the old repo.
- [ ] Makefile `PKG` updated (used by some make targets / ldflags).
- [ ] Historical release-notes intentionally left untouched.
- [ ] Branch protection re-applied on the new repo before relying on required checks.
