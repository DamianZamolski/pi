---
description: Write or tighten this repo's AGENTS.md
argument-hint: "[focus]"
---
Write the agent context file for this repo. Focus: ${@:-the whole repo}.

The file loads into every turn of every session, so it is a **cache**: it holds only what an agent cannot find by looking.

## 1. Explore

Read the environment the file sits on top of: README, CONTRIBUTING, manifests and task runners (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `justfile`), CI workflows, lint/format/test configs, `docs/`, existing `AGENTS.md` / `CLAUDE.md` files at any depth, and `git log --oneline -20` for commit conventions.

Done when every one of these that exists has been read.

## 2. Draft

Keep a line when an agent working here would get something wrong without it:

- **Commands with a hidden step**: required env or services, the single-test invocation, codegen before build, CI order that differs from the obvious.
- **Unwritten conventions**, each with its reason.
- **Gotchas** no config confesses.
- **Pointers** to deeper docs, each naming when to read it: `Before changing migrations, read docs/db.md.`

Leave everything else to the environment, where it cannot go stale: scripts readable in the manifest, layout visible from `ls`, style the linter enforces, behaviour an agent does by default, and anything a doc already says (point to the doc). Instructions from `~/.pi/agent/AGENTS.md` and parent directories already load; leave them there.

State each rule as the target behaviour: "Run `pnpm gen` after editing `schema.graphql`."

Done when every line passes the test "an agent here would act differently without it". Most repos land under 30 lines; past that, move reference into a doc behind a pointer.

## 3. Write

The file is `AGENTS.md`. For each directory holding a `CLAUDE.md` with content beyond `@AGENTS.md`:

1. Without `AGENTS.md`: `git mv CLAUDE.md AGENTS.md`. With one: merge `CLAUDE.md`'s lines into it.
2. Rewrite `@path` imports as pointers; only Claude Code resolves them.
3. Write `CLAUDE.md` as the single line `@AGENTS.md`, so Claude Code loads the same file. Pi loads only `AGENTS.md` when both exist.

In an existing file, add and update in place and keep the user's lines. List each line you would cut (stale, duplicated, discoverable, or a no-op) with a one-line reason, and remove it only after the user agrees.

## 4. Report

Show the final file, then one line naming what you left to the environment.
