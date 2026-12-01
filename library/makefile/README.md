# Makefile — Overview

**The standard every repository's Makefile follows: the same six targets, one `build/` directory, and rules that make a Makefile safe for people, scripts and agents to run.**

**Last Updated:** 2026-12-01

---

## Active Files

- `instructions.md`: the standard (targets, layout of the build output, best practices, final gate). Compose it with the project's language overlay.

## Why a standard

- A person, a script or an agent can build any repository with the same words: `make help`, `make build`, `make test`.
- Output always lands in one place, `build/`, so it can be found, cleaned and ignored by version control.
- An agent that runs a Makefile target (the make tools in Photon Datum run one named target as a tracked run) needs a target to be predictable: it never prompts, it ends, it tells the truth with its exit code.

## Key Concerns

- **A build that leaves nothing behind.** `go build ./...` on a library compiles and discards the result, so "build" appears to do nothing. The standard says what `build` must leave in `build/`.
- **`sudo` in a recipe.** Agents and tools refuse to run it. `install` writes to user-writable places, and anything that needs elevation is printed for a person to run.
- **Paths with spaces.** Quote every path (`"$(BUILD_DIR)"`).
- **Silent failure.** A recipe that ignores an error (`-cmd`, `|| true`) hides a broken build.
