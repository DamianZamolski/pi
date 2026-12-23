# AGENTS.md

## Wayfinder research findings

Save a `research` ticket's findings as `.scratch/<effort>/research/<slug>.md` on the main branch and commit it together with the ticket's resolution. Start the file with its date ("As of YYYY-MM-DD"), and link it from the ticket's `## Answer`. This replaces the wayfinder skill's throwaway `research/<name>` branch.

## Code comments

Keep only **functional** comments:

- read by a tool or runtime: lint/type directives, build tags, shebangs, license headers, generated-file markers, JSDoc types in plain JS
- a one-line why for a workaround or gotcha the code cannot show
- ponytail `shortcut:` comments; record your own open work this way
- existing TODO/FIXME/HACK markers
- doc comments on exported API, where the repo already uses them

When you edit any file (code, config, scripts), delete every other comment in it as part of the same change. A project's AGENTS.md or documented convention overrides this.

## Language

Write every code artifact in English, whatever language the user writes in: identifiers, file and directory names, comments, test names, log and error messages, branch names, commit and PR text, and repo docs (README, ADRs, plans, `.scratch/` files). Keep identifiers and file names ASCII. Official domain acronyms and registry names stay untranslated inside English names (`validatePesel`, `NipNumber`); translate ordinary words (`faktura` → `invoice`). User-facing UI copy follows the product's audience.

In a repo with non-English names, write new names in English and leave existing ones as they are. A project's AGENTS.md or documented convention overrides this section.

## Commits

Write every commit message as a Conventional Commit (v1.0.0), including ones you put into plans, tickets or scripts:

- Header `type(scope)!: description`, ≤72 chars. Types: `feat fix docs style refactor perf test build ci chore revert`. Scope optional: a noun naming the touched area.
- Description imperative, lowercase, no trailing period.
- Body after a blank line when the why isn't obvious.
- Breaking change: `!` in the header plus a `BREAKING CHANGE: <what breaks>` footer.

A project's own commit convention (its AGENTS.md, CONTRIBUTING, commitlint config, or a clear pattern in `git log`) overrides this section.
