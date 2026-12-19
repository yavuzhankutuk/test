# Game Studios Marketplace

Marketplace wrapper for [Claude Code Game Studios](https://github.com/donchitos/claude-code-game-studios)
(MIT, by Donchitos). The upstream repo is a project template, not a plugin, so it
cannot be added as a marketplace directly. This repo packages it as one.

## Install

```
/plugin marketplace add yavuzhankutuk/game-studios-marketplace
/plugin install game-studios@game-studios-marketplace
```

49 agents and 78 skills are available right after install. Then open your game project folder and run:

```
/game-studios:setup
```

It copies the template into the project (existing files are never overwritten).
Restart Claude Code, then use `/start` or `/prototype <idea>`.
