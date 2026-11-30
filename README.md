# agent-metaskills

Skills for managing skills across coding agents.

## Skills

| Skill | What it does |
| --- | --- |
| [multi-add-skill](skills/multi-add-skill/SKILL.md) | Creates or updates one user-level skill for Claude Code, Codex and OpenCode at once, so the same skill is available in all three. |

## Install

Copy a skill folder into each agent's user-level skills directory:

```sh
for dir in ~/.claude/skills ~/.codex/skills ~/.config/opencode/skills; do
  mkdir -p "$dir" && cp -R skills/multi-add-skill "$dir/"
done
```
