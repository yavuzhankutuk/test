---
name: setup
description: Install the Claude Code Game Studios support files (scripts, docs, hooks, rules, project.yaml, CLAUDE.md) into the current project folder. Use when the user says "set up game studios", "install game studios", "kur", or runs /game-studios:setup.
---

# Install Claude Code Game Studios into this project

The template ships inside this plugin as one archive: `${CLAUDE_SKILL_DIR}/../../template.tar.gz`.

1. Find the archive. Try `${CLAUDE_SKILL_DIR}/../../template.tar.gz` first. If
   that path does not exist, run:
   `find ~/.claude/plugins -name template.tar.gz -path "*game-studios*" | head -1`
2. Show the user the current folder (`pwd`) and ask them to confirm it is the
   project folder to install into.
3. Extract without overwriting any existing file:
   `tar -xzf "<archive>" --skip-old-files -C .`
   If `--skip-old-files` is not supported, use `tar -xzkf "<archive>" -C .`
4. If `CLAUDE.md` or `.claude/settings.json` already existed, tell the user they
   were kept as-is, and the template versions were NOT copied over them.
5. Run `chmod +x .claude/hooks/*.sh .claude/scripts/*.sh` (ignore errors).
6. Tell the user the install is done. Then start with `/game-studios:start`,
   or `/game-studios:prototype <game idea>`.
