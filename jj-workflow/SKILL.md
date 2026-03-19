---
name: jj-workflow
description: Use Jujutsu (`jj`) instead of Git for everyday repository work, especially when the user wants JJ-native commands, revsets, bookmarks, rebases, conflict resolution, log inspection, or stacked-change workflows. Use when the user mentions JJ/Jujutsu directly, asks to translate a Git workflow into JJ, works in a repo with `.jj/`, or wants help with a megamerge-style integration workflow, `jj absorb`, custom aliases, revset aliases, or JJ config-driven commands.
---

# Jj Workflow

## Overview

Use JJ-native concepts and commands first. Treat Git as the transport layer for fetch/push and only fall back to raw `git` when JJ cannot perform the task.

Model the repository the JJ way: the working copy is a commit, bookmarks are named pointers, there is no active branch/bookmark, and history rewriting is normal. Prefer explaining actions in those terms instead of Git metaphors.

## Quick Start

1. Confirm the repo is a JJ workspace by checking for `.jj/` or by running `jj root`.
2. Inspect the current shape with `jj log` or the user's preferred log alias before making changes.
3. Read [references/local-config.md](./references/local-config.md) when the repo owner's aliases, revsets, templates, or push conventions matter.
4. Read [references/jj-notes.md](./references/jj-notes.md) when you need the sourced JJ model or command semantics.
5. Read [references/megamerge.md](./references/megamerge.md) when the task involves integration merges, `jj absorb`, or the user's megamerge workflow.

## Operating Rules

- Prefer `jj` commands over `git` commands for local history editing, navigation, conflict handling, and status/log inspection.
- Translate Git requests into JJ concepts explicitly. Example: "branch" usually means bookmark plus a line of commits, not a checked-out branch.
- Preserve the user's existing config conventions. If an alias exists for the operation, prefer using the alias or mention it alongside the underlying command.
- Inspect revsets before mutating history when the command targets more than one commit.
- When pushing, remember JJ pushes bookmarks, not arbitrary commits. Make sure the intended bookmark exists or use the user's established push alias.
- Use `jj op log` and `jj undo`/operation history as the first recovery path after surprising rewrites or concurrent changes.
- Be conservative with `jj absorb`: it is useful because it refuses ambiguous moves. If the destination is unclear, stop and inspect rather than forcing it.

## Workflow Decision Tree

If the user asks to:

- Inspect the graph or find a commit: start with `jj log`, then switch to the local aliases in [references/local-config.md](./references/local-config.md) if they provide a better view.
- Move around a stack: use `jj next --edit` / `jj prev --edit` or the user's aliases `jj n`, `jj p`, `jj +`, `jj -`.
- Start or reshape work: prefer `jj new`, `jj describe`, `jj rebase`, `jj squash`, `jj split`, and `jj absorb`.
- Resolve conflicts: use `jj resolve`, or the user's `jj m` alias when they expect the `mergiraf` tool.
- Sync with remote state: use `jj git fetch` or the user's `jj f`; push with bookmark-aware commands such as `jj git push`, `jj P`, or `jj Pa`.
- Rebuild the integration merge / megamerge: use the user's refresh workflow described in [references/megamerge.md](./references/megamerge.md).

## Standard JJ Workflow

For a normal task:

1. Inspect: `jj log` or `jj l`/`jj ll`/`jj lll`.
2. Position the working copy on the intended change with `jj edit`, `jj next --edit`, or `jj prev --edit`.
3. Make or inspect changes in the working copy commit.
4. Reshape with `jj describe`, `jj new`, `jj split`, `jj squash`, `jj absorb`, or `jj rebase`.
5. Verify the graph again before syncing.
6. Push bookmarks, not just commits.

When a user phrases something in Git terms, convert it:

- "checkout/switch to branch" -> usually `jj edit <rev>` or `jj new <rev>` depending on whether they want to move onto an existing commit or start a new one
- "create branch" -> usually create or move a bookmark, often after `jj new`
- "rebase my stack" -> `jj rebase` over a revset, often using the user's aliases
- "force push" -> usually ordinary `jj git push` after JJ's safety checks, or the user's push alias if that is their convention

## Megamerge Workflow

Assume the user's graph includes:

- `trunk()` as the base line
- `private-dev` (`dev`) as a local long-lived base
- several feature heads/bookmarks descending from those bases
- an explicit `[integration merge]` commit used to merge the active lines of work

Treat `megamerge` as a first-class revset, not a metaphor. In this config it is:

```toml
revset-aliases.megamerge = 'trunk()::(merges() & ::@)'
```

Use this model:

1. Keep `dev` and `trunk()` as the structural bases.
2. Let individual feature lines stay separate and mutable.
3. Use the integration merge commit to combine those lines for testing and local validation.
4. Use `jj absorb` to move incidental edits down into the nearest unambiguous mutable ancestor instead of hand-squashing whenever that is safe.
5. Rebuild or refresh the integration merge when the component branches move.

For this user's setup, the preferred "refresh everything" entry point is the `jj refresh` alias from [references/local-config.md](./references/local-config.md). It fetches, rebases mutable work to `trunk()`, abandons the old `[integration merge]`, and creates a fresh one from heads in `trunk()::bookmarks()`.

When operating in a megamerge repo:

- Avoid flattening the user's graph into a simple linear stack unless the user explicitly asks for that.
- Preserve the dedicated integration merge commit.
- Check whether a commit is part of `megamerge`, `dev`, or `trunk()` before rebasing or abandoning it.
- Prefer `jj absorb` for "these edits really belong to older commits in the stack" moments, especially when merge parents touched distinct files.
- If a change should stay only in the integration merge, do not absorb it automatically.

## Local Conventions

Read [references/local-config.md](./references/local-config.md) before making assumptions about command names. This user relies on:

- short aliases for navigation, logging, fetch/push, rebases, and refresh operations
- revset aliases such as `h`, `dev`, `branches`, `curbranch`, `nextbranch`, and `megamerge`
- custom log templates, especially `medium`
- auto-generated push bookmark names via `templates.git_push_bookmark`

Prefer these local conventions when they make the interaction shorter or safer.

## Communication Style

- Explain JJ actions in terms of commits, bookmarks, and revsets.
- If the user asked in Git terminology, include the JJ translation in one sentence.
- Call out when a command relies on local config and cite the relevant alias or revset.
- If behavior depends on current graph shape, inspect the graph instead of guessing.

## References

- [references/jj-notes.md](./references/jj-notes.md): sourced JJ docs notes on bookmarks, config aliases, templates, `util exec`, pushing, and recovery
- [references/megamerge.md](./references/megamerge.md): sourced notes from Chris Krycho plus the user's graph model
- [references/local-config.md](./references/local-config.md): the user's actual aliases, revsets, templates, and workflow shortcuts
