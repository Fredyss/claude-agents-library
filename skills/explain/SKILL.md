---
name: explain
description: Explains what a file or symbol does, why it exists, and how it connects to the surrounding code. Use when the user asks to explain, walk through, or make sense of a specific file, function, class, or module.
argument-hint: "[file-path | symbol-name]"
---

# explain

Read the target file or symbol and explain what it does, why it exists, and how it fits into the surrounding code. Assume the reader is a developer who doesn't know this specific module.

Target: $ARGUMENTS

## What to do

- **A file path:** read the file and explain its purpose, public surface, key decisions, and how it connects to the rest of the codebase.
- **A function or symbol name:** locate it with Grep, read it in context, and explain what it does, its parameters and return value, and any non-obvious side effects or invariants. If several definitions match, list them and explain the most likely one.
- **Empty:** explain the file the user most recently referred to in the conversation; if there is none, ask what to explain.

Read `git log -L` or `git log --follow` for the target only when the *why* isn't evident from the code and comments.

## Output format

```
### What it is
<one paragraph: role and responsibility>

### How it works
<step-by-step for non-trivial logic; skip for obvious code>

### Key decisions / gotchas
<non-obvious constraints, historical reasons, sharp edges>

### Connected to
<files/modules that call this or that this calls, only the important ones>
```

Don't pad with generic descriptions of language features. If the code is self-explanatory, say so briefly. Don't modify files.
