---
name: setup
description: Install the Claude Code Game Studios template (agents, skills, hooks, project.yaml, CLAUDE.md) into the current project folder. Use when the user says "set up game studios", "install game studios", "kur", or runs /game-studios:setup.
---

# Install Claude Code Game Studios into this project

The template is shipped inside this plugin at `${CLAUDE_PLUGIN_ROOT}/template`.

1. Find the template folder. Try `${CLAUDE_PLUGIN_ROOT}/template` first. If that
   path does not exist, run:
   `find ~/.claude/plugins -type d -path "*game-studios*/template" | head -1`
2. Show the user the current folder (`pwd`) and ask them to confirm it is the
   project folder to install into.
3. Copy without overwriting any existing file:
   `cp -Rn "<template>/." .`
4. If `CLAUDE.md` or `.claude/settings.json` already existed, tell the user they
   were kept as-is, and the template versions were NOT copied over them.
5. Run `chmod +x .claude/hooks/*.sh .claude/scripts/*.sh` (ignore errors).
6. Tell the user: restart Claude Code in this folder so the project agents,
   skills and hooks load. Then start with `/start`, or `/prototype <game idea>`.
