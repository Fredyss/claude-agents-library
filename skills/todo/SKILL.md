---
name: todo
description: Finds TODO, FIXME, HACK and XXX comments in the codebase and returns them grouped and prioritized for triage. Use when the user asks what's left to do, wants to triage tech debt, or asks to list TODO/FIXME comments.
argument-hint: "[path or glob]"
---

# todo

Scan the codebase for TODO, FIXME, HACK and XXX comments and return a prioritized list, grouped by severity and file, ready for triage.

Scope: $ARGUMENTS

## What to do

1. **Search tracked files only**, so `node_modules`, build output and anything else in `.gitignore` are skipped:
   `git grep -nwE 'TODO|FIXME|HACK|XXX' -- <scope>`
   Use `-w`, not `\b`: `git grep -E` uses the platform's POSIX regex, which has no `\b` on macOS.
   Use `$ARGUMENTS` as `<scope>` (a path or a pathspec glob like `'*.ts'`); if empty, search the whole repo (omit `-- <scope>`). Outside a git repo, fall back to `grep -rnE` with `--exclude-dir` for `node_modules`, `.git`, `dist`, `build` and `vendor`.
2. **Drop false positives:** matches inside string literals, lockfiles, vendored or generated code, and docs that only mention the markers (like this skill).
3. **Group:** FIXME / XXX (broken or dangerous) before HACK (workaround) before TODO (planned work). Within a group, order by file.
4. For large result sets (over ~50), show counts per directory and only the FIXME/XXX entries in full, then offer to expand the rest.

## Output format

```
### FIXME / XXX  (<count>)
- `file:line` — <comment text>

### HACK  (<count>)
- `file:line` — <comment text>

### TODO  (<count>)
- `file:line` — <comment text>

### Summary
<total count, files with the most, obvious quick wins>
```

Omit empty categories. Don't modify files.
