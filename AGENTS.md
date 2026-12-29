# AGENTS.md

## Wayfinder research findings

Save a `research` ticket's findings as `.scratch/<effort>/research/<slug>.md` on the main branch and commit it together with the ticket's resolution. Start the file with its date ("As of YYYY-MM-DD"), and link it from the ticket's `## Answer`. This replaces the wayfinder skill's throwaway `research/<name>` branch.

## Wayfinder map exit

When a map clears, before `/to-spec`, record every resolved decision that passes the ADR test in the `domain-modeling` skill's `ADR-FORMAT.md` as an ADR in `docs/adr/`. Tickets are history; ADRs are the rules later agents load.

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

## Command-line flags

In code artifacts you write (scripts, Makefiles, Dockerfiles, CI config, doc snippets, subprocess argument lists), spell each flag in its long form when the tool has one: `rm --recursive --force`, not `rm -rf`. Use the long form only when every platform the file targets accepts it (infer targets from the shebang, base image or CI runner); macOS, BSD and busybox often lack GNU long flags, so keep the short form there.

When you edit a file, rewrite its other short flags the same way as part of the same change. A project's AGENTS.md or documented convention overrides this section.

## Commits

In a git repo, keep your work committed and pushed:

- **Before your first edit**, if the working tree is dirty, commit the existing changes (tracked and untracked) first, grouped by whole files into one commit per logical change, each message describing what its diff does. Leave out files that look like secrets (`.env`, keys) and name them to the user. Subagents skip this step.
- **After each finished, verified logical change**, commit only the paths you changed (`git add <paths>`).
- **Push after every commit** to the checked-out branch, `main` included (`git push -u origin HEAD` when it has no upstream). On rejection, `git pull --rebase` and push again. Subagents commit only; the main session pushes after they return. No remote: commit and say so.
- Hooks always run and pushes are never forced. When a hook fails on your own changes, fix the cause. Stop and ask the user when a hook fails on their changes, a rebase conflicts (abort it first), or a merge, rebase or cherry-pick is already in progress.
- Outside a git repo, skip all of this.

Write every commit message as a Conventional Commit (v1.0.0), including ones you put into plans, tickets or scripts:

- Header `type(scope)!: description`, ≤72 chars. Types: `feat fix docs style refactor perf test build ci chore revert`. Scope optional: a noun naming the touched area.
- Description imperative, lowercase, no trailing period.
- Body after a blank line when the why isn't obvious.
- Breaking change: `!` in the header plus a `BREAKING CHANGE: <what breaks>` footer.

A project's own commit convention (its AGENTS.md, CONTRIBUTING, commitlint config, or a clear pattern in `git log`) overrides this section.
