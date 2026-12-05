# Contributing to sequeless-filter

## Setup

Requires JDK 25. The Maven wrapper (`./mvnw`) is committed, so no local Maven install is
needed. A devcontainer (`.devcontainer/`) provides a ready JDK 25 toolchain.

```bash
make verify    # confirm a green baseline
```

There are no local git hooks. Conventional Commits are checked in CI, not on commit. Releases run
through release-please in CI, not via husky or any pre-commit/pre-push tooling.

## Workflow

1. **Branch** off `main`.
2. **Make the change** with tests — the test is the specification. Format with `make fmt`.
3. **Verify** with `make verify` (`./mvnw -B verify`).
4. **Commit** with messages that follow **Conventional Commits** (see the section below).
5. **Open a PR** following the template. The `pr-title.yml` check lints the PR title with commitlint. CI runs all gates.

## Conventional Commits

`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
Every release is a patch bump (`always-bump-patch` in `release-please-config.json`), including
breaking changes. The commit history drives each module's generated `CHANGELOG.md` (via
release-please) — **never hand-edit the changelog**.

## Recording a decision (ADR)

`make new-adr title="Short title"` scaffolds the next-numbered record under `docs/adr/`; fill
in Context / Decision / Consequences and reference its number in your PR. One ADR per
non-obvious decision; ADRs are immutable — supersede with a new one rather than editing.

## Quality gates

Enforcer (dependency hygiene, including the "no Spring" ban in filter-core and filter-sql-adapter)
and ArchUnit (boundaries) run in `make verify`. CodeQL (static analysis) runs in CI.
