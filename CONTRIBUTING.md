# Contributing

## Adding an agent

1. Copy [TEMPLATE.md](TEMPLATE.md) to `agents/<name>.md`.
2. Fill in frontmatter and body. Plugin agents ignore `permissionMode`, `hooks` and `mcpServers`, so don't rely on them.
3. Add a row to the agents table in [README.md](README.md) and an entry in [marketplace.json](marketplace.json).
4. Open a PR.

## Adding a skill

1. Copy [skills/SKILL-TEMPLATE.md](skills/SKILL-TEMPLATE.md) to `skills/<name>/SKILL.md`. The directory name is the command name.
2. Fill in the frontmatter (`name`, `description`, and `argument-hint` if it takes input) and the body. Put long reference material in files next to `SKILL.md`.
3. Add a row to the skills table in [README.md](README.md) and an entry in [marketplace.json](marketplace.json).
4. Open a PR.

Don't add new files under `commands/`: Claude Code has merged commands into skills, and plugin docs prefer `skills/`.

## Before you open a PR

Run the official validator from the repo root. It checks both manifests, every agent and every skill:

```shell
claude plugin validate .
```

The plugin has no `version` in `plugin.json`, so installs track the latest commit and `/plugin update` picks up every merge. Don't add one back unless you want to pin users to a release.

---

## Quality bar — agents

Your agent should pass **at least 4 of these 7** checks:

- [ ] **Frequency** — invoked weekly, not yearly
- [ ] **Delegation clarity** — description makes "when to call" obvious
- [ ] **Context isolation** — protects parent context from noise
- [ ] **Parallelizable** — can run alongside other agents
- [ ] **Deterministic output** — explicit output format
- [ ] **Narrow scope** — one job, not three
- [ ] **Tool minimalism** — ≤ 6 tools, read-only when possible

## Quality bar — skills

Your skill should pass **at least 3 of these 5** checks:

- [ ] **User-initiated** — something the user consciously wants to trigger, not a background task
- [ ] **Arguments documented** — `argument-hint` is set and the body says what happens when `$ARGUMENTS` is empty or malformed
- [ ] **Deterministic output** — explicit output format with section headings
- [ ] **Narrow scope** — one job; does not duplicate a built-in Claude Code skill
- [ ] **Safe by default** — read-only unless the user explicitly asked for edits

---

## Style (both)

- **No persona fluff**: skip "You are a 10x engineer with 20 years of experience". Plain role statements perform better.
- **Write descriptions as triggers** (agents): "Use PROACTIVELY after any edit to `.py` files" beats "Helps with Python".
- **Specify output format explicitly**: agents and skills without it return inconsistent shapes.
- **System prompt / body length**: 30–150 lines for agents. Skills: keep `SKILL.md` under 500 lines and move the rest into reference files. Longer is usually bloat.
- **Descriptions are always loaded**: every agent and skill description sits in context in every session. Keep them to one or two sentences; detail belongs in the body.
- **No overlapping triggers**: if two agents (or two skills) match the same request, delegation becomes unpredictable. Merge them or sharpen the boundary. An agent and the companion skill it preloads may share triggers: the skill serves the main conversation, the agent serves delegated work.

## Review checklist — agents

- Frontmatter has `name`, `description`, `tools` and `model`.
- Agent name is kebab-case and matches filename.
- If the agent has a companion skill, it preloads it with `skills:`.
- Tools list is minimal — justify anything beyond read/search.
- System prompt has a clear `## Output format` section.
- Description starts with "Use..." and names concrete triggers.

## Review checklist — skills

- Directory name is kebab-case (becomes the slash command name) and matches `name`.
- `description` is third person, starts with what it does, then "Use when...".
- `$ARGUMENTS` is present and its handling is documented; `argument-hint` is set.
- Side-effecting or purely on-demand skills set `disable-model-invocation: true`.
- Skill has a clear output format section.
- Skill does not silently modify files unless that is its explicit purpose.
