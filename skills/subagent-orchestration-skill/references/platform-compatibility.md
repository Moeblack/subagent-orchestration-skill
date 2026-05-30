# Platform Compatibility Notes

Read this file when installing or adapting this skill for a specific agent client.

## Shared Agent Skills rules

Most Agent Skills-compatible clients share these rules:

- A skill is a directory that contains `SKILL.md`.
- `SKILL.md` uses YAML frontmatter followed by Markdown instructions.
- `name` and `description` are required by the open Agent Skills specification.
- `name` should be lowercase letters, numbers, and hyphens only, no leading or trailing hyphen, no consecutive hyphens, maximum 64 characters, and should match the parent directory name.
- `description` should explain both what the skill does and when to use it.
- `references/`, `scripts/`, and `assets/` are common optional directories.
- Agents usually load only name and description at discovery time, then load the full `SKILL.md` only when relevant.

This repository follows those constraints and intentionally avoids platform-specific required fields.

## Install paths

| Platform | Project path | User path | Notes |
| --- | --- | --- | --- |
| Portable convention | `.agents/skills/subagent-orchestration-skill/` | `~/.agents/skills/subagent-orchestration-skill/` | Best cross-agent path when supported. |
| Claude Code | `.claude/skills/subagent-orchestration-skill/` | `~/.claude/skills/subagent-orchestration-skill/` | Supports additional Claude-specific fields, but this skill does not require them. |
| OpenAI Codex | `.agents/skills/subagent-orchestration-skill/` | `~/.agents/skills/subagent-orchestration-skill/` | Optional `agents/openai.yaml` is included for Codex UI metadata. |
| VS Code / GitHub Copilot | `.github/skills/subagent-orchestration-skill/`, `.agents/skills/subagent-orchestration-skill/`, or `.claude/skills/subagent-orchestration-skill/` | `~/.copilot/skills/subagent-orchestration-skill/`, `~/.agents/skills/subagent-orchestration-skill/`, or `~/.claude/skills/subagent-orchestration-skill/` | The `name` field must match the parent directory. Invalid names can silently fail to load. |
| Gemini CLI | `.gemini/skills/subagent-orchestration-skill/` or `.agents/skills/subagent-orchestration-skill/` | `~/.gemini/skills/subagent-orchestration-skill/` or `~/.agents/skills/subagent-orchestration-skill/` | User approval may be required before the skill directory is accessible. |
| Windsurf | `.windsurf/skills/subagent-orchestration-skill/` or `.agents/skills/subagent-orchestration-skill/` | `~/.codeium/windsurf/skills/subagent-orchestration-skill/` or `~/.agents/skills/subagent-orchestration-skill/` | Can be invoked manually with `@subagent-orchestration-skill`. |
| Cursor | `.cursor/skills/subagent-orchestration-skill/` if Agent Skills are supported in the installed version | User-level path depends on Cursor configuration | If native skills are unavailable, adapt the body into a rule or project instruction. |

## Platform-specific caution

### Claude Code

Claude Code supports additional fields such as `context: fork`, `agent`, `allowed-tools`, `disable-model-invocation`, and dynamic shell injection. This skill does not use those fields so it remains portable. If you create a Claude-specific fork, you may add `context: fork`, but do not add it to the portable version unless you accept reduced compatibility elsewhere.

### OpenAI Codex

Codex uses the open skill structure and can read optional `agents/openai.yaml`. This repository includes a minimal `agents/openai.yaml`, but the runtime skill remains `SKILL.md`.

### VS Code / GitHub Copilot

VS Code and Copilot require valid `name` and `description`. Keep `name` equal to the parent directory. Use `.github/skills/` for repository-scoped sharing.

### Gemini CLI

Gemini CLI may ask for consent before activating a skill and granting access to the skill directory. This skill contains no scripts, so the main risk is prompt behavior, not code execution.

### Windsurf

Windsurf supports workspace and global skills and can also discover `.agents/skills/`. If automatic invocation is unreliable, invoke the skill manually with `@subagent-orchestration-skill`.

### Cursor and rule-based tools

If the installed Cursor version or another tool does not support Agent Skills natively, copy the `SKILL.md` body into that tool's rule or instruction format. The serial fallback still applies, but progressive disclosure and reference loading may not work.

## Why the skill name includes `-skill`

The installable skill directory is `skills/subagent-orchestration-skill/`. The open specification and GitHub CLI validator expect the `name` field to match the skill directory name, so the skill name is `subagent-orchestration-skill`.

If you publish this skill inside a different repository name, keep the installable directory name as `skills/subagent-orchestration-skill/` or update the `name` field and all install instructions consistently.
