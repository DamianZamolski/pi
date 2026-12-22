# AGENTS.md

## Wayfinder research findings

Save a `research` ticket's findings as `.scratch/<effort>/research/<slug>.md` on the main branch and commit it together with the ticket's resolution. Start the file with its date ("As of YYYY-MM-DD"), and link it from the ticket's `## Answer`. This replaces the wayfinder skill's throwaway `research/<name>` branch.

## Commits

Write every commit message as a Conventional Commit (v1.0.0), including ones you put into plans, tickets or scripts:

- Header `type(scope)!: description`, ≤72 chars. Types: `feat fix docs style refactor perf test build ci chore revert`. Scope optional: a noun naming the touched area.
- Description in English, imperative, lowercase, no trailing period.
- Body after a blank line when the why isn't obvious.
- Breaking change: `!` in the header plus a `BREAKING CHANGE: <what breaks>` footer.

A project's own commit convention (its AGENTS.md, CONTRIBUTING, commitlint config, or a clear pattern in `git log`) overrides this section.
