# Local JJ Config

This file captures the user's current JJ configuration as of 2026-03-19 from `~/.config/jj/config.toml`.

Use these conventions when they match the task. Do not assume they are portable to every JJ repo.

## Frequently used aliases

```toml
aliases.P = ["git", "push"]
aliases.Pa = ["git", "push", "-r", "bookmarks() & ~conflicts() & mine() & megamerge & ~dev"]
aliases.f = ["git", "fetch"]

aliases.m = ["resolve", "--tool", "mergiraf"]

aliases.l = ["log", "-r", "ancestors(reachable(@, mutable()), 2)"]
aliases.ll = ["log", "-r", "ancestors(reachable(@ | bookmarks(), mutable()), 2)"]

aliases.ra = ["rebase", "-d", "trunk()"]

aliases.ad = [
  "bookmark", "move",
  "--from", "heads(bookmarks() & ::@)",
  "--to", "coalesce(@ & ~empty(), @-)",
]
```

## Megamerge refresh alias

```toml
aliases.refresh = [
  "util", "exec", "--", "sh", "-c", """
  jj f && \
  jj ra && \
  jj abandon 'description(exact:\"[integration merge]\")' 2>/dev/null; \
  jj new -m '[integration merge]' $(jj log -r 'heads(trunk()::bookmarks())' --no-graph -T 'commit_id ++ \" \"')
  """
]
```

Interpretation:

- refresh remote state
- rebase mutable work onto `trunk()`
- delete the previous integration merge if it exists
- build a fresh `[integration merge]` commit over current bookmark heads

## Revset aliases

```toml
revset-aliases.dev = "private-dev"
revset-aliases.g = "heads(bookmarks() & ::@)"
revset-aliases.h = "trunk()"
revset-aliases.j = "@"
revset-aliases.jj = "@-"
revset-aliases.jjj = "@--"
revset-aliases.jjjj = "@---"
revset-aliases.jjjjj = "@----"
revset-aliases.jjjjjj = "@-----"

revset-aliases.bases = "dev | trunk()"
revset-aliases."downstream(x,y)" = "(x::y) & y"
revset-aliases.branches = "downstream(bases, bookmarks()) & mine()"
revset-aliases.branchesandheads = "branches | (heads(bases::) & mine())"
revset-aliases.curbranch = "latest(branches::@- & branches)"
revset-aliases.nextbranch = "roots(@:: & branchesandheads)"
revset-aliases.megamerge = "trunk()::(merges() & ::@)"
```

## Log and template conventions

```toml
revsets.log = "@ | megamerge | trunk()"
templates.git_push_bookmark = '"alex/jj-" ++ change_id.short(5)'
ui.default-command = "log"
ui.graph.style = "square"
```

Important implications:

- plain `jj` means `jj log`
- default logs intentionally foreground the current working copy, the megamerge path, and `trunk()`
- automatically generated push bookmarks are prefixed with `alex/jj-`

## Template details

The user relies on a custom `medium` template and short author/signature formatting. If output readability matters, prefer `jj lll`.
