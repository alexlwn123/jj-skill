# Megamerge Workflow

Use this file when the task involves the user's integration-merge graph shape, `jj absorb`, or reasoning about several parallel feature lines.

## Sourced guidance

Chris Krycho's writeup highlights the key behavior of `jj absorb`: it moves changes into the closest mutable ancestor where those lines were last modified, and if JJ cannot determine a destination unambiguously, it leaves the changes in place. That makes it well suited to a stack or merge-based workflow where incidental edits often belong to older commits.

The same article emphasizes two JJ mental model points that matter here:

- branches are anonymous by default, so not every line of work needs a named branch/bookmark early
- the working copy is just another commit

Source:

- https://v5.chriskrycho.com/journal/jujutsu-megamerges-and-jj-absorb/

## User-specific graph model

The user's log commonly looks like:

```text
@  y       alex :
○            os      alex : [integration merge] (empty)
├─┬─┬─┬─┬─┐
│ │ │ │ │ ○  vzon    oz   : feat: add copy and share buttons to invite QR screens ol/copy-share-invites*
│ │ │ │ ○ │  ol      alex : chore: squelch noisy bridge log alex/jj-olktl
│ │ │ │ ├─┘
│ │ │ ○ │  twtn    maan2: fix: sp transfer conflict ma/twtno*
│ │ │ ├─┘
│ │ ○ │  ml      alex : test: stability pool transfer integration tests
│ │ ├─┘
│ ○ │  v       alex : chore: add integration test for federation invite toggle in qr alex/jj-vunot
│ ├─┘
○ │  mw      alex : local: bunch of changes private-dev
├─┘
◆  yokq    alex : fix: transfer money screen on small devices master
```

Interpret it as:

- `master`/`trunk()` is the immutable or semi-immutable base
- `private-dev` is a long-lived local base for ongoing work
- feature commits or bookmarked heads stack and merge above those bases
- `[integration merge]` is a deliberate synthetic merge used to test the combined state

## Operating guidance

- Preserve the existence of `[integration merge]`; do not abandon it casually unless explicitly rebuilding it.
- Treat the integration merge as an environment for validation, not necessarily the place where final logical changes belong.
- When the user makes edits while sitting on or near the integration merge, consider `jj absorb` first if the changes obviously belong to underlying feature commits.
- When refreshing the graph, rebuild the integration merge from current heads instead of manually re-merging line by line if the local alias already automates that.
- Distinguish between:
  - edits that belong in one underlying feature line
  - cross-cutting edits that legitimately belong in the integration merge

## Local automation tied to megamerge

The user's config defines:

```toml
revset-aliases.megamerge = 'trunk()::(merges() & ::@)'
```

and a `refresh` alias which:

1. fetches remote state
2. rebases mutable work to `trunk()`
3. abandons the old `[integration merge]` if present
4. creates a new `[integration merge]` commit from `heads(trunk()::bookmarks())`

That is the preferred entry point for restoring the megamerge after branch movement.
