# Comprehension Koans

An agent skill for people who want AI coding agents to make them more capable, not just faster.

When an agent presents a non-trivial change (one it made, a pull request, or an explanation of existing code), the skill has it teach the mental models the change depends on. It does this with short questions about the actual code, one at a time, and adapts to your answers. It keeps a ledger of what you already understand so it doesn't ask you the same things again.

Routine work is left alone. The skill is for the hard parts, where understanding a change needs a new idea.

The full instructions are in [`skills/comprehension-koans/SKILL.md`](skills/comprehension-koans/SKILL.md).

## Ledgers

Your ledgers are plain Markdown files in `$COMPREHENSION_LEDGER_DIR`, or `~/.agents/understanding/` if it isn't set:

- `general.md` for models that apply across projects
- `<project>.md` for each codebase, named after the repo directory

Agents add and update entries. You can edit them by hand, and your edits win.

## Install

The skill follows the [Agent Skills](https://agentskills.io) format, so any agent that reads `SKILL.md` skills can load it.

### Claude Code

```text
/plugin marketplace add u2i/comprehension-koans
/plugin install comprehension-koans@comprehension-koans
```

### Codex

```bash
codex plugin marketplace add u2i/comprehension-koans --ref main
codex plugin add comprehension-koans@comprehension-koans
```

### Cursor

Settings → Rules, Commands → Project Rules → Add Rule → Remote Rule (GitHub), then paste `https://github.com/u2i/comprehension-koans` and import `cursor-rules/comprehension-koans.mdc`.

### Other agents

Copy or symlink `skills/comprehension-koans/` into the agent's skills directory, for example `~/.agents/skills/` or `~/.claude/skills/`.

## Editing

`cursor-rules/comprehension-koans.mdc` is a copy of `SKILL.md` with Cursor frontmatter. Keep the two bodies identical.
