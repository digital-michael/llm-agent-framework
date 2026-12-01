# Makefile — Standard and System Prompt Snippet

> Compose this with `docs/governance/system-prompts/base-system-prompt.md` for any project that has a Makefile.
> Status: v1 [2026-12-01], from operator direction. Mark additions with `[date]`.

---

## The six targets

Every repository's Makefile defines these, in this order, each marked `.PHONY`:

| Target | What it does |
|---|---|
| `help` | Lists the targets with one line each. It is the default goal, so a bare `make` shows the list. |
| `build` | Makes the artifact in `build/`. It leaves something there: a binary, a package, a bundle. |
| `clean` | Removes the artifacts by removing that one directory (`rm -rf "$(BUILD_DIR)"`) and nothing else. |
| `test` | Runs the test suites. It does not depend on `install` or `deploy`. It may build what it needs. |
| `install` | A local installation (this workstation) after `clean`, `build` and `test`. Somewhat custom per repo. |
| `deploy` | A remote copy or installation (staging, production) after `clean`, `build` and `test`. Custom per repo, and may be a no-op that says so. |

Other targets (`fmt`, `lint`, `verify-*`, `test-pg`) are welcome. They appear in `help`.

## Build output

- Everything a build produces goes under `build/`, directly below the directory that holds the Makefile (example: `ledger-core/build`). `BUILD_DIR := build`.
- `build/` is in `.gitignore`.
- Sub-projects keep their own Makefile and their own `build/`. A root Makefile may call them with `$(MAKE) -C <dir> <target>`.
- A library has nothing to run, but `build` still leaves proof in `build/`: the binaries of its `cmd/` programs, and a stamp file (`build/.built`) holding the commit and the time of the last good build. A target that leaves nothing is not a build.

## Layout of the file

```make
# <repo>: one line on what the Makefile is for.
SHELL        := /bin/sh
BUILD_DIR    := build
.DEFAULT_GOAL := help

.PHONY: help build clean test install deploy

help: ## Show the targets
	@awk 'BEGIN {FS = ":.*## "} /^[a-zA-Z0-9_.-]+:.*## / {printf "  %-12s %s\n", $$1, $$2}' $(MAKEFILE_LIST)

build: ## Build the artifact into build/
	@mkdir -p "$(BUILD_DIR)"
	...

clean: ## Remove build/
	rm -rf "$(BUILD_DIR)"

test: ## Run the test suites
	...

install: clean build test ## Install on this workstation
	...

deploy: clean build test ## Copy to the hosted target (set DEPLOY_HOST)
	@test -n "$(DEPLOY_HOST)" || { echo "deploy: nothing to deploy to (DEPLOY_HOST is not set)"; exit 0; }
	...
```

## Best practices

1. **Every target ends.** No server left running, no prompt, no wait for input. Standard input may be closed, so a recipe that asks a question fails; use a flag or a variable instead.
2. **The exit code tells the truth.** Never hide a failure with a leading `-` or `|| true` unless the recipe says why in a comment.
3. **Quote every path and variable** (`"$(BUILD_DIR)"`, `"$(CURDIR)"`). Paths here contain spaces.
4. **Write only inside the repository** except `install` and `deploy`, which write to their stated destination. Never write into the home directory from `build` or `test`.
5. **No `sudo` in a recipe.** Install to a user-writable place (for example `$(HOME)/.local/bin`). If elevation is unavoidable, print the exact command for a person to run and exit 0 with a clear message.
6. **Atomic installs.** Copy to a temporary name in the destination, then rename over the target.
7. **Declare dependencies in the Makefile,** not in the reader's head: `install: clean build test`.
8. **Idempotent and re-runnable.** Running a target twice gives the same result.
9. **Variables overridable from the command line,** with safe defaults (`DEPLOY_HOST ?=`). Nothing secret in the file: secrets come from the environment or a file outside the repository.
10. **Say what a long target takes.** A target that runs longer than a few minutes says so in its `##` line, so a caller can choose a time limit.
11. **Use `$(MAKE)` for sub-makes,** never a bare `make`. Print directory changes only when useful (`--no-print-directory`).
12. **Keep it small.** Logic that does not fit a few lines goes in `scripts/` and the recipe calls it.

## Final Gate Additions

- [ ] `make help` lists `help`, `build`, `clean`, `test`, `install`, `deploy`
- [ ] `make clean build` leaves a non-empty `build/`
- [ ] `make clean` removes `build/` and nothing else
- [ ] `make test` passes from a clean checkout
- [ ] No recipe uses `sudo`, prompts, or ignores an error without a comment
- [ ] `build/` is in `.gitignore`
