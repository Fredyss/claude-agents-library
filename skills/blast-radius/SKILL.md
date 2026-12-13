---
name: blast-radius
description: "Finds what a change could break beyond the diff before it ships, and proves the one fact it's safe because of by running real code. Use when the user asks for the blast radius of a change, what it could break, or a check of a small diff they don't trust."
argument-hint: "[PR, commit range, or file]"
disable-model-invocation: true
---

<!-- Adapted from https://github.com/cursor/plugins/tree/main/pstack (MIT, commit 67f6abc): rewritten description, added $ARGUMENTS handling, explain in place of how/why, a fresh-context subagent in place of the multi-model arena, and /unslop left to the user -->

# Blast radius

Find what a change breaks somewhere else, before it ships. Use for "blast radius of X", "what could this break", or reviewing a small diff you don't trust yet.

Target: $ARGUMENTS

- **A PR or commit range:** that change.
- **A file:** that file's changes on the current branch since its merge base with the default branch, plus uncommitted ones. A new, untracked file counts as a change in full.
- **Empty:** the current branch's diff from its merge base with the default branch, plus uncommitted changes.

If the target doesn't resolve to a change, or the resolved diff is empty, say so and ask what to check.

Companion to `explain`, which tells you what the code does. Blast radius tells you what it breaks somewhere else.

Listing the callers is not the job. The agent can grep those in a second. The job is the breakage grep won't show you.

## Don't trust your own writeup

A blast-radius writeup that sounds right is worthless. It reads as convincing whether or not it's true. So don't hand back the writeup. Find the one or two facts the whole thing depends on and prove them by running code.

### How sure are you

For each fact the change's safety depends on, get it as far down this list as is cheap, and say where it stopped.

1. You said so. Worthless on its own.
2. You pointed at the line. A real `file:line`, or the library's own source.
3. You showed the bad case can't happen. You walked the failure step by step and it doesn't reach.
4. You ran it. A script or test that calls the real code and fails loud if you're wrong.
5. You reproduced it in the running app.

Step 4 is usually one small script that imports the same library the app ships and calls the exact function you're worried about.

## Steps

1. Read the change. The diff, the symbols it adds, changes, and deletes, and what it now does differently, including the part the diff doesn't spell out. Pull the PR and its commits.
2. Find the one fact it's safe because of. Most changes that look risky are safe because of a single fact, like "this call only drops already-dead cache entries and does nothing else". Find that fact. If it holds, most risky cases are cleared at once. Spend your time here, not on a long list of maybes.
3. Look where grep stops. Read the source of the library you call, and check its pinned version and any local patch. Work out when things run: microtasks, unmount and teardown, Solid versus React. Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another language reading the same bytes, a feature flag, code three hops downstream.
4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line`, a search that finds nothing is still an answer, and never make up a caller or an API.
5. Prove the one fact. Write a script or test that runs the real code, run it, and paste what happened.
6. For a big or wide change, also give the same question to one subagent with a fresh context and only the diff, not your findings. Merge its answer with yours. A second reader that isn't anchored on your one fact catches different real bugs.

## What to hand back

- **What it does.** What changed, including the part that isn't obvious.
- **The one fact it's safe because of.** State it, say which step you got it to, and show the proof. If you couldn't prove it, write unproven.
- **Risks.** Each names how it breaks, the `file:line`, how likely and how bad, and how to check. Paste the proof for the ones that matter.
- **Cleared.** What you checked and why it's fine.
- **Before you merge.** The cheapest test or repro that catches the real bug, including the script you wrote.

Write it plainly, cite real code, and strip anything private before it goes anywhere public. If the user wants the prose tightened, they can run `/unslop` on it.

**Reply:** the writeup above, with the one safety fact either proven or marked unproven.
