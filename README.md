# Claude Code Project Template

A template repository for bootstrapping new projects with [Claude Code](https://claude.ai/code) pre-configured.

## What's Included

- **`CLAUDE.md`** — Project-level instructions for Claude Code
- **`AGENTS.example.md`** — SkillsMP pre-task skill discovery workflow (copy to `AGENTS.md` to activate)
- **`.claude/`** — Claude Code project settings directory
- **`.serena/project.yml`** — [Serena](https://github.com/oraios/serena) MCP server configuration for semantic code tools
- **`.gitignore`** — Sensible defaults for Python, Node, and Claude Code local settings

## Usage

### As a GitHub Template

1. Click **"Use this template"** on GitHub to create a new repo from this template
2. Clone your new repo
3. Update `.serena/project.yml` with your project name and languages
4. Update `CLAUDE.md` with your project-specific instructions

### Manual Setup

```bash
git clone https://github.com/dhruvghulati/codeTemplate.git my-new-project
cd my-new-project
rm -rf .git
git init
```

## Global Configuration

For settings that apply to **all** your projects (not just this one), use:

| What | Where |
|---|---|
| Global instructions | `~/.claude/CLAUDE.md` |
| Global settings (plugins, hooks, permissions) | `~/.claude/settings.json` |
| Global skills | `~/.claude/skills/` |
| Global hooks | `~/.claude/hooks/` |

## Customizing

- **Languages**: Edit `languages` in `.serena/project.yml` (supports `python`, `typescript`, `javascript`, `go`, `rust`, `java`, etc.)
- **Ignored paths**: Add patterns to `ignored_paths` in `.serena/project.yml`
- **Claude instructions**: Add build commands, conventions, and architecture notes to `CLAUDE.md`
