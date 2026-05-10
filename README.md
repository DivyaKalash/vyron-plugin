# vyron

Industry-grade polyglot development skills, agents, and hooks for Claude Code.

## Install

In Claude Code:
/plugin marketplace add https://github.com/emitrix-io/vyron
/plugin install vyron@vyron

## Rules note

Claude Code plugins cannot distribute `rules` automatically. After installing
the plugin, copy rules manually from the
[dev-platform-template](https://github.com/YOUR_GH/dev-platform-template):

```bash
git clone https://github.com/YOUR_GH/dev-platform-template /tmp/dpt
mkdir -p ~/.claude/rules/dev-platform
cp -R /tmp/dpt/template/rules/* ~/.claude/rules/dev-platform/
```

## What it ships

- ~28 workflow, architecture, and language-specific skills
- ~17 specialized agents (planner, architect, code-reviewer, language reviewers, etc.)
- Session-memory and security hooks via `hooks/hooks.json`

## License

MIT
