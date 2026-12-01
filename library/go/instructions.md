# Go — System Prompt Snippet

> Compose this with `docs/governance/system-prompts/base-system-prompt.md` for Go projects.

---

## Go-Specific Governance

- Go version: [INSERT — e.g., go1.23]
- Module path: [INSERT — e.g., github.com/org/repo]
- Linter in use: [INSERT — golangci-lint | staticcheck | none]

## Rules

- Always wrap errors with context: `fmt.Errorf("operation: %w", err)`. Never silently discard errors.
- Context (`context.Context`) must be the first parameter of any blocking or cancellable function.
- After any dependency change, run `go mod tidy` and verify `go.mod` and `go.sum`.
- Use table-driven tests for all logic with multiple cases.
- Prefer small interfaces (1–3 methods). Flag interface designs larger than this for review.
- Before marking any concurrent code complete, note that it should be reviewed for data races.
- **Operator-facing text is a keyed catalogue (D-041).** Text a person reads (a screen, a message, a dialog, a command title, a setting's description) is defined once as a keyed message with named placeholders, not written inline: it can then be renamed and translated. Whole messages, no joined fragments; plural and select forms inside the message, by the locale's rules; product and company names are placeholders fed from one brand table; numbers and dates are formatted by the locale; one place chooses the language, with English as the fallback. Text a model reads, log events, ids and text that callers or tests match are not catalogue text. A test lists the migrated files and fails if a hand-typed sentence returns, and a pseudo-locale test shows what bypasses the catalogue. Mechanism here: message IDs with `golang.org/x/text/message` or `go-i18n`, for programs a person operates; not for MCP tool descriptions or other text read by models.

## Project Layout

> Status: v1 [2026-12-01], from operator direction.

- **The root holds only** `README.md`, `Makefile`, `.gitignore`, and what Go itself needs there (`go.mod`, `go.sum`, a licence). No `.go` files at the root.
- **Source lives in directories.** Programs in `cmd/<name>/` (each a small `main` that wires and calls); everything else in packages, private ones under `internal/<concern>/`. One small package per concern, tests beside the code they cover.
- **A library's public API** lives in a named package directory (`ledgercore/`, `registry/`), not in the module root, so the root stays clean. Importers use the full path (`<module>/<package>`).
- **Build output** goes to `build/` (see `library/makefile/`).
- **Moving a package changes its import path.** Plan the move: list every importer (in this workspace, `go.work` and `grep` across the repositories), change them in the same change, and run each repository's `make test`.
- A repository that does not follow this layout is cleaned up when work touches it, not in a separate sweep, until every repository does.

## Final Gate Additions

- [ ] No `.go` files at the repository root; source is in `cmd/` and packages
- [ ] `go vet ./...` passes
- [ ] `go test -race ./...` passes
- [ ] `go mod tidy` run; `go.mod` and `go.sum` in sync
- [ ] Linter (if configured) passes
- [ ] Operator-facing text is in the catalogue; no hand-typed sentence in a migrated file (D-041)
