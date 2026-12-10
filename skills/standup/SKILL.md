---
name: standup
description: Drafts a standup update (yesterday / today / blockers) from the user's own recent git activity. Optional argument is how far back to look.
argument-hint: "[time-range, e.g. \"3 days ago\" or \"last friday\"]"
disable-model-invocation: true
---

# standup

Draft a concise standup update from the user's recent git activity: what was done, what's in progress, and any blockers.

Time range: $ARGUMENTS

## What to do

1. **Pick the range.** Use `$ARGUMENTS` as a `git log --since` value if given (e.g. `"3 days ago"`, `"last friday"`). If empty, use `"yesterday"`, except on Monday, where you use `"last friday"`.
2. **Identify the author.** Use `git config user.email`. If it's unset, use the email between `<` and `>` in `git var GIT_AUTHOR_IDENT` (the address git generated for the user's commits) and mention in the output that `user.email` isn't configured. Never run with an empty `--author`: it matches everyone.
3. **One filter for every command below**, written `<filter>`: `--all --no-merges --since="<range>" --author="<email>"`. Spell it out in each command; don't put it in a shell variable, because word-splitting breaks the quoted range.
4. **Commits:** `git log <filter> --format='%h %ad %s' --date=short`
5. **What changed:** `git log <filter> --stat --format='--- %s'`
6. **New TODO/FIXME lines:** `git log <filter> -p | grep -E '^\+.*\b(TODO|FIXME)\b'`
7. **In progress:** find the default branch with `git symbolic-ref --short refs/remotes/origin/HEAD` (fall back to `main`), then `git branch --no-merged <default> --sort=-committerdate --format='%(refname:short) %(committerdate:relative)'`. Branches with recent commits are "today" candidates.
8. Draft the update. Focus on outcomes, not file names or hashes.

## Output format

```
**Yesterday**
- <what was completed, in plain English>

**Today**
- <inferred from unmerged branches or the latest commits>

**Blockers**
- <blockers found in commit messages or new TODO/FIXME lines, or "None">

<only if step 2 used the fallback: "Note: git user.email isn't set; matched commits by <email>.">
```

Keep each bullet to one line. If the range has no commits, say so and suggest a wider range (e.g. `/standup "1 week ago"`).

## Boundaries

- Read-only: don't modify files, branches or config.
- Only the user's own commits; never fill gaps with other authors' work.
