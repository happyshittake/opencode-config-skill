# opencode-config

A skill for [opencode](https://opencode.ai) that guides agents through correctly reading, updating, migrating, and validating opencode configuration.

Covers:
- **Config editing** — providers, MCPs, agents, permissions, formatters
- **TUI config** — themes, keybinds, custom colors
- **Instruction files** — AGENTS.md, CLAUDE.md, context-aware rules
- **Migration** — legacy key mapping (mode→agent, tools→permission, etc.)
- **Validation** — common errors, schema checks, format rules

## Install

```bash
npx skills add happyshittake/opencode-config-skill
```

[![skills.sh](https://skills.sh/b/happyshittake/opencode-config-skill)](https://skills.sh/happyshittake/opencode-config-skill)

## What it does

When an opencode agent is asked to modify its own config (add a provider, change the theme, set permissions, etc.), this skill provides:

1. **Correct file locations** — which config file to edit for each scenario
2. **Format rules** — JSONC syntax, schema references, env var substitution
3. **Working examples** — copy-paste JSONC snippets for common operations
4. **Migration mapping** — legacy key → modern key table
5. **Validation checklist** — common mistakes and how to avoid them
6. **Full reference** — every config option with types, defaults, and descriptions

## Structure

```
skills/
  opencode-config/
    SKILL.md              # Main skill (loaded by the agent)
    config-reference.md   # Full config field reference
    tui-reference.md      # TUI config reference
```

## License

MIT
