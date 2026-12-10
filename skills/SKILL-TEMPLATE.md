---
name: skill-name-kebab-case
description: Third person, trigger first. What the skill does, then "Use when..." with the concrete phrases or situations that should load it. Max 1,024 characters; no angle brackets.
argument-hint: "[what the argument is]"
# disable-model-invocation: true   # only the user can run it (side effects, or purely on-demand)
# allowed-tools: Bash(git log *) Read Grep   # pre-approved while the skill runs
---

# skill-name-kebab-case

One sentence: what this skill does and when a user would run it as `/skill-name`.

Input: $ARGUMENTS

## What to do

1. What to read or run first.
2. How to interpret the input: what happens when it's empty, which formats are accepted.
3. What to produce.

Keep this file under 500 lines. Move long reference material into files next to it (e.g. `references/topic.md`), link them from here one level deep, and say when to read each.

## Output format

```
### Section heading
<content>
```

## Boundaries

- Don't <thing this skill must never do>.
- If the input is missing and the context is ambiguous, ask rather than guess.
