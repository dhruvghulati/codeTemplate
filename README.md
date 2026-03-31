# Claude Code Project Template

A template repository for bootstrapping new projects with [Claude Code](https://claude.ai/code) pre-configured.

## What's Included

- **`CLAUDE.md`** — Project-level instructions for Claude Code
- **`AGENTS.example.md`** — SkillsMP pre-task skill discovery workflow (copy to `AGENTS.md` to activate)
- **`.claude/`** — Claude Code project settings directory
- **`.serena/project.yml`** — [Serena](https://github.com/oraios/serena) MCP server configuration for semantic code tools
- **`.gitignore`** — Sensible defaults for Python, Node, and Claude Code local settings
- **`.cursor/rules/`** — Cursor Project Rules (persistent agent instructions)
- **`.env.example`** — Environment variable placeholders (copy to `.env`)
- **`.vscode/tasks.json`** — Optional “run on folder open” bootstrap task
- **`scripts/bootstrap.sh`** — Creates `.env` from `.env.example` if missing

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

## Cursor auto-bootstrap (optional)

This template includes a safe, idempotent bootstrap that **only creates** `.env` if it does not exist:

- Script: `scripts/bootstrap.sh`
- Task: `.vscode/tasks.json` runs it on `folderOpen`

VS Code / Cursor will prompt you once per folder to allow automatic tasks. To manage this later:

- Command Palette → **“Tasks: Manage Automatic Tasks in Folder”** → Allow / Deny

## Global Configuration

For settings that apply to **all** your projects (not just this one), use:

### Cursor (shared root + per-project MCP)

| What | Where |
|---|---|
| Global MCP servers (shared across all projects) | `~/.cursor/mcp.json` |
| Project-only MCP servers (repo-specific) | `.cursor/mcp.json` |
| Project rules | `.cursor/rules/` |
| User rules | Cursor Settings → Rules |

Recommended split to avoid prompt/tool bloat:

| Keep global (`~/.cursor/mcp.json`) | Keep project-only (`.cursor/mcp.json`) |
|---|---|
| MCPs you use in almost every repo | Domain-specific MCPs (payments, CRM, n8n, etc.) |
| Lightweight utility MCPs | Heavy or niche MCPs |
| Stable/authenticated integrations you always need | Experimental integrations |

Notes:
- Cursor merges global + project MCPs, and project entries override global entries if server names match.
- Use unique server names for project-only MCPs to avoid accidental overrides.
- If global MCP loading is inconsistent in a Cursor build, duplicate only the minimal core set into `.cursor/mcp.json` for that repo.

Quick verification checklist:
1. Confirm `~/.cursor/mcp.json` exists and is valid JSON.
2. Open the repo in Cursor and check **Settings → Features → Model Context Protocol**.
3. Verify global MCP servers are visible and enabled for the workspace.
4. If a global server is missing at runtime, copy only that required core server into repo-local `.cursor/mcp.json` as a workaround.

### Claude Code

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
