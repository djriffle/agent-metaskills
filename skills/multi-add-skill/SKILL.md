---
name: multi-add-skill
description: Create or update a user-level skill for Claude Code, Codex, and OpenCode together so the same skill is available in all three agents. Use when asked to add, author, install, or revise a custom skill across these providers.
---

# Multi-Provider Skill Creation

Develop each requested skill for all three user-level providers:

- Claude Code: `~/.claude/skills/<skill-name>/`
- Codex: `~/.codex/skills/<skill-name>/`
- OpenCode: `~/.config/opencode/skills/<skill-name>/`

Use the same portable `SKILL.md` as the shared source of truth in every location. Keep its required YAML frontmatter limited to fields understood by all three providers unless provider documentation confirms broader compatibility.

Before writing, inspect any existing copy in all three locations and preserve intentional content. Reconcile differences rather than silently replacing a newer or provider-specific version. If provider-specific metadata or supporting files are genuinely needed, keep them alongside the shared instructions only in the applicable provider directory.

When creating or updating a skill:

1. Choose a valid lowercase, hyphenated skill name and create the matching directory under each provider's `skills` folder.
2. Write concise instructions that describe when the skill applies, the desired outcome, and any non-obvious constraints.
3. Copy the shared skill instructions and shared resources to all three locations so their contents remain equivalent.
4. Validate every installed copy with any validation tools available for that provider. At minimum, verify that each `SKILL.md` exists, has valid YAML frontmatter containing `name` and `description`, and uses the same `name` as its directory.
5. Report the three installed paths and disclose any intentional provider-specific differences.

Do not treat a request to create one skill as permission to modify unrelated skills or provider configuration. Ask before overwriting irreconcilable user-authored differences or installing external dependencies.
