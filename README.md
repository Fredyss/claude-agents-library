# claude-agents-library

A curated library of Claude Code subagents and skills.

## Install via plugin (recommended)

```shell
/plugin install fredyss-agents --marketplace Fredyss/claude-agents-library
```

On Claude Code older than 2.1.275, add the marketplace first:

```shell
/plugin marketplace add Fredyss/claude-agents-library
/plugin install fredyss-agents@claude-agents-library
```

Skills are invoked as `/fredyss-agents:explain`, agents work automatically.

The plugin was called `claude-agents-library` until December 2026; Claude Code no longer accepts names starting with `claude-`. The marketplace declares the rename; if your install doesn't move over after `/plugin marketplace update claude-agents-library`, uninstall `claude-agents-library` and install `fredyss-agents` with the command above.

To pick up later changes, run `/plugin marketplace update claude-agents-library`. The plugin has no pinned version, so every merge to `main` is an update.

---

## Manual install

### Agents

Copy any `.md` file from `agents/` into:
- `~/.claude/agents/` — available in every project
- `<project>/.claude/agents/` — scoped to that project

| Agent | Purpose |
|---|---|
| [code-reviewer](agents/code-reviewer.md) | Reviews diffs for bugs, style, and regressions |
| [security-auditor](agents/security-auditor.md) | Scans changes for OWASP issues and leaked secrets |
| [python-specialist](agents/python-specialist.md) | Deep Python expertise — idioms, perf, framework-aware |
| [js-ts-specialist](agents/js-ts-specialist.md) | JavaScript/TypeScript across all frameworks (detects from project) |
| [codebase-explorer](agents/codebase-explorer.md) | Answers "where/how" questions without bloating main context |
| [fullstack-developer](agents/fullstack-developer.md) | Delivers one feature end to end across schema, API, and UI |
| [system-design-expert](agents/system-design-expert.md) | Designs and reviews scalable backend systems |
| [solidity-specialist](agents/solidity-specialist.md) | Writes, reviews, audits, and tests Solidity/EVM contracts and dApp frontends |

### Skills (slash commands)

Each skill is a directory under `skills/`. Copy the whole directory into:
- `~/.claude/skills/` — available in every project
- `<project>/.claude/skills/` — scoped to that project

| Skill | Command | Purpose |
|---|---|---|
| [explain](skills/explain/SKILL.md) | `/explain <file-or-symbol>` | Explains what a file or function does and why |
| [standup](skills/standup/SKILL.md) | `/standup [time-range]` | Generates a standup update from recent git activity |
| [todo](skills/todo/SKILL.md) | `/todo [path]` | Lists and prioritizes TODO/FIXME/HACK comments |
| [system-design](skills/system-design/SKILL.md) | `/system-design [prompt]` | Designs scalable systems end-to-end with reference material |
| [solidity-dapp](skills/solidity-dapp/SKILL.md) | `/solidity-dapp [prompt]` | Writes, reviews, and secures Solidity contracts and web3 frontends |
| [improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md) | `/improve-codebase-architecture [area]` | Finds deepening opportunities and presents them as a visual HTML report |
| [codebase-design](skills/codebase-design/SKILL.md) | `/codebase-design` | Vocabulary and principles for designing deep, testable modules |
| [domain-modeling](skills/domain-modeling/SKILL.md) | `/domain-modeling` | Maintains the project glossary (GLOSSARY.md) and records ADRs |
| [grilling](skills/grilling/SKILL.md) | `/grilling` | Stress-tests a plan or decision through relentless questioning |
| [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md) | `/diagnosing-bugs` | Debugs hard bugs and perf regressions: build a red feedback loop first, then hypothesise |
| [tdd](skills/tdd/SKILL.md) | `/tdd` | Test-first red → green loop with rules for tests worth keeping |
| [prototype](skills/prototype/SKILL.md) | `/prototype` | Builds throwaway code to answer one logic or UI design question |
| [handoff](skills/handoff/SKILL.md) | `/handoff [next focus]` | Compacts the conversation into a handoff doc for a fresh agent |
| [writing-for-agents](skills/writing-for-agents/SKILL.md) | `/writing-for-agents` | How to write skills, agents and CLAUDE.md files that agents follow reliably |
| [blast-radius](skills/blast-radius/SKILL.md) | `/blast-radius [PR, commit range, or file]` | Finds what a change breaks beyond the diff and proves the fact it's safe because of |
| [correct](skills/correct/SKILL.md) | `/correct` | Turns mistakes agents keep repeating into architecture, types, lints or tests |
| [unslop](skills/unslop/SKILL.md) | `/unslop` | Cuts AI tells from a piece of writing |

`improve-codebase-architecture`, `codebase-design`, `domain-modeling`, `grilling`, `diagnosing-bugs`, `tdd`, `prototype`, `handoff` and `writing-for-agents` are vendored from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, v1.3.2). `improve-codebase-architecture` builds on `codebase-design`, `domain-modeling` and `grilling`, and `tdd` uses `codebase-design`: install them together for the full workflow.

`blast-radius`, `correct` and `unslop` come from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, Lauren Tan); `blast-radius` is adapted for Claude Code.

---

## Authoring your own

- **New agent**: copy [TEMPLATE.md](TEMPLATE.md) → `agents/<name>.md`
- **New skill**: copy [skills/SKILL-TEMPLATE.md](skills/SKILL-TEMPLATE.md) → `skills/<name>/SKILL.md`

See [CONTRIBUTING.md](CONTRIBUTING.md) for quality guidelines and the review checklist, and run `claude plugin validate .` before opening a PR.

## Principles

1. **One job per agent/skill** — composable beats monolithic.
2. **Specific `description`** — for agents, this decides whether they get invoked at all.
3. **Minimal tool surface** — least privilege; read-only when possible.
4. **Deterministic output** — structured report the parent can consume.
