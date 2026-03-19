# JJ Notes

Use this file when you need the sourced JJ model rather than the user's local conventions.

## Core model

- JJ treats bookmarks as named pointers to revisions. They are analogous to Git branches when syncing with Git, but there is no active/current bookmark.
- JJ history editing is expected. Rewriting commits updates bookmarks automatically.
- The working copy is itself a commit, not a special staging area.

## Practical consequences

- Pushing is bookmark-driven. If work is not attached to the intended bookmark, `jj git push` may do nothing useful.
- `revsets.log` controls what `jj log` shows by default. If a commit "disappears", inspect the configured log revset or use a broader revset.
- `jj util exec` exists specifically to support shell-backed aliases and inline scripts in config. Treat such aliases as powerful but potentially risky shell execution.

## Commands and config features relevant to this skill

- `jj absorb` moves changes from a revision into the stack of mutable revisions when the destination is unambiguous.
- `jj bookmark` manages named pointers.
- `jj git push` updates remote branches via local bookmarks.
- `revset-aliases` can define reusable revset symbols and functions in config.
- `template-aliases` can customize log output and helper formatting.

## Recovery and diagnosis

- Use `jj undo` before reaching for low-level Git or op log recovery patterns.
- As a backup use `jj op log` to inspect repository operations.
- Do NOT use low-level git recovery patterns.

## Sources

- Jujutsu config docs: https://docs.jj-vcs.dev/latest/config/
- Jujutsu bookmarks docs: https://docs.jj-vcs.dev/latest/bookmarks/
- Jujutsu CLI reference: https://docs.jj-vcs.dev/latest/cli-reference/
- Jujutsu FAQ: https://docs.jj-vcs.dev/v0.23.0/faq/
- Jujutsu revsets docs: https://docs.jj-vcs.dev/latest/revsets/
- Jujutsu templates docs: https://docs.jj-vcs.dev/latest/templates/
- Jujutsu GitHub workflow docs: https://docs.jj-vcs.dev/latest/github/
