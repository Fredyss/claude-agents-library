---
name: standup
description: Drafts a standup update (yesterday / today / blockers) from the user's recent git activity. Use when the user asks for a standup, a daily update, or a summary of what they worked on recently.
argument-hint: "[time-range, e.g. \"3 days ago\" or \"last friday\"]"
disable-model-invocation: true
---

# standup

Draft a concise standup update from the user's recent git activity: what was done, what's in progress, and any blockers.

Time range: $ARGUMENTS

## What to do

1. **Pick the range.** Use `$ARGUMENTS` as a `git log --since` value if given (e.g. `"3 days ago"`, `"last friday"`). If empty, use `"yesterday"`, except on Monday, where you use `"last friday"`.
2. **Collect commits across all branches:**
   `git log --all --no-merges --since="<range>" --author="$(git config user.email)" --format='%h %ad %s' --date=short`
3. **See what changed:** for the same range and author, `git log --all --no-merges --since="<range>" --author="$(git config user.email)" --stat --format='--- %s'`.
4. **Find new TODO/FIXME lines** added in that range:
   `git log --all --no-merges --since="<range>" --author="$(git config user.email)" -p | grep -E '^\+.*\b(TODO|FIXME)\b'`
5. **In-progress work:** `git branch --sort=-committerdate --format='%(refname:short) %(committerdate:relative)'`; branches with recent commits that aren't merged into the default branch are "today" candidates.
6. Draft the update. Focus on outcomes, not file names or hashes.

## Output format

```
**Yesterday**
- <what was completed, in plain English>

**Today**
- <inferred from unmerged branches or the latest commits>

**Blockers**
- <blockers found in commit messages or new TODO/FIXME lines, or "None">
```

Keep each bullet to one line. If the range has no commits, say so and suggest a wider range (e.g. `/standup "1 week ago"`). Don't modify files.
