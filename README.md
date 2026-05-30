# Subagent Orchestration Skill

A cross-platform Agent Skill for coordinating subagents, delegated workers, forked contexts, or parallel agent mechanisms.

> Preview status: this is an instruction-only Agent Skill. It does not create subagents, parallelism, a worker runtime, or any delegation tool by itself. True delegation requires host support such as subagents, forked contexts, task delegation, or parallel workers. If the host does not provide that capability, the skill must use its serial fallback and must not claim that independent agents reviewed the work.
>
> Evaluation status: `skills/subagent-orchestration-skill/evals/evals.json` contains blueprint cases only. They have not been run as a cross-platform regression suite yet.

This repository is designed as a standalone GitHub skill repository. The installable skill directory is `skills/subagent-orchestration-skill/`, which contains `SKILL.md` and the bundled references. This layout is compatible with GitHub CLI `gh skill publish` and `gh skill install` discovery.

## What this skill does

Use this skill when a user asks for:

- multiple agents or subagents;
- parallel research or cluster research;
- adversarial review;
- multi-role review;
- project slicing by module, file set, or risk area;
- iterative approval loops where blockers are fixed and rechecked.

The skill teaches the main agent how to split attention, write self-contained worker prompts, maintain a shared context store, aggregate evidence, and avoid pretending that delegation happened when the platform does not support it.

## Cross-platform design

This skill follows the Agent Skills open format:

```text
subagent-orchestration-skill/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
└── skills/
    └── subagent-orchestration-skill/
        ├── SKILL.md
        ├── references/
        ├── agents/
        │   └── openai.yaml
        └── evals/
```

Important compatibility choices:

- `name` matches the parent directory: `subagent-orchestration-skill`.
- `SKILL.md` uses standard frontmatter fields: `name`, `description`, `license`, `compatibility`, and `metadata`.
- The skill does not require platform-specific tool names such as `read_skill`, `subagents`, `Task`, or `Skill`.
- The skill contains no executable scripts and no automatic installer.
- The skill explicitly includes a serial fallback for platforms without real subagent support.
- `agents/openai.yaml` is optional OpenAI Codex UI metadata only. It is not a subagent definition, not a universal agent configuration file, and may be ignored or removed by non-OpenAI hosts.

## Public publishing targets

| Recommendation | Platform or channel | Reason |
| --- | --- | --- |
| Recommended now | GitHub standalone public repository | Canonical source for the complete skill directory, README, LICENSE, references, and releases. |
| Recommended now | Agent Skills directories and aggregators that preserve GitHub as canonical source | Good discovery channel when they link to the repository and keep the complete `SKILL.md` structure. |
| Recommended now | GitHub CLI `gh skill install <owner/repo> subagent-orchestration-skill` | GitHub-native installer with version pinning and release-aware updates. |
| Recommended now | skills.sh / `npx skills add <owner/repo>` style installers | Uses GitHub as source and avoids making this skill look like a JavaScript package. |
| Recommended now | Agent Skills-aware awesome lists after the repository exists | Use a short description that says this is instruction-only and requires platform-provided delegation for true parallelism. |
| Conditional later | Claude Code, OpenAI Codex, Cursor, Windsurf, Gemini, or VS Code plugin marketplaces | Only package these with a separate platform-specific wrapper if needed. Do not pollute this portable skill root with platform-specific plugin manifests unless that becomes an explicit release target. |
| Avoid for this package | npm package, direct VSIX / VS Code Marketplace package, GPT Store, prompt marketplaces | These channels misrepresent the artifact as a JS package, IDE extension, ChatGPT app, or plain prompt and may lose `references/` or compatibility constraints. |

## Installation

### GitHub CLI, preferred when available

```bash
gh skill install Moeblack/subagent-orchestration-skill subagent-orchestration-skill
```

Install to a specific host:

```bash
gh skill install Moeblack/subagent-orchestration-skill subagent-orchestration-skill --agent claude-code --scope user
gh skill install Moeblack/subagent-orchestration-skill subagent-orchestration-skill --agent codex --scope project
gh skill install Moeblack/subagent-orchestration-skill subagent-orchestration-skill --agent gemini-cli --scope user
```

Pin a release:

```bash
gh skill install Moeblack/subagent-orchestration-skill subagent-orchestration-skill --pin v0.1.0-preview
```

### skills.sh / Vercel Labs installer

```bash
npx skills add Moeblack/subagent-orchestration-skill --skill subagent-orchestration-skill
```

### Manual install

Copy or link `skills/subagent-orchestration-skill/` into the skills directory for your agent.

The paths below are best-effort compatibility guidance based on current public documentation. Verify the current client documentation before relying on a path in production, because Agent Skills support and discovery locations are still evolving.

| Platform | Project-level path | User-level path | Notes |
| --- | --- | --- | --- |
| Agent Skills standard | Any configured skills directory | Any configured skills directory | Directory must contain `SKILL.md`. |
| Claude Code | `.claude/skills/subagent-orchestration-skill/` | `~/.claude/skills/subagent-orchestration-skill/` | Can be invoked automatically or by slash command in supporting versions. |
| OpenAI Codex | `.agents/skills/subagent-orchestration-skill/` | `~/.agents/skills/subagent-orchestration-skill/` | Codex can also install from a GitHub directory through its skill installer. |
| VS Code / GitHub Copilot | `.github/skills/subagent-orchestration-skill/` or `.agents/skills/subagent-orchestration-skill/` | `~/.copilot/skills/subagent-orchestration-skill/` or `~/.agents/skills/subagent-orchestration-skill/` | Must keep the directory name equal to `name`. |
| Gemini CLI | `.agents/skills/subagent-orchestration-skill/` or `.gemini/skills/subagent-orchestration-skill/` | `~/.agents/skills/subagent-orchestration-skill/` or `~/.gemini/skills/subagent-orchestration-skill/` | `.agents/skills` is the interoperable alias. |
| Windsurf | `.windsurf/skills/subagent-orchestration-skill/` or `.agents/skills/subagent-orchestration-skill/` | `~/.codeium/windsurf/skills/subagent-orchestration-skill/` or `~/.agents/skills/subagent-orchestration-skill/` | Supports manual `@skill-name` invocation. |
| Cursor | `.cursor/skills/subagent-orchestration-skill/` if your Cursor version supports Agent Skills | See Cursor settings | Some Cursor setups may require conversion to rules. |

## Minimal manual install

From a project root, copy the skill into a portable `.agents/skills` directory:

```bash
mkdir -p .agents/skills
cp -R /path/to/subagent-orchestration-skill/skills/subagent-orchestration-skill .agents/skills/subagent-orchestration-skill
```

For Claude Code project scope:

```bash
mkdir -p .claude/skills
cp -R /path/to/subagent-orchestration-skill/skills/subagent-orchestration-skill .claude/skills/subagent-orchestration-skill
```

For VS Code / GitHub Copilot project scope:

```bash
mkdir -p .github/skills
cp -R /path/to/subagent-orchestration-skill/skills/subagent-orchestration-skill .github/skills/subagent-orchestration-skill
```

## Important limitation

This skill cannot create a subagent mechanism in a platform that does not provide one. It helps the main agent decide when and how to delegate if delegation exists. If delegation does not exist, it instructs the agent to state that limitation and perform a serial approximation instead.

## Development status

Version: `0.1.0-preview`.

The evaluation cases in `skills/subagent-orchestration-skill/evals/evals.json` are blueprints. They document expected behavior but have not been run as a cross-platform regression suite.

See [CHANGELOG.md](CHANGELOG.md) for release notes, [CONTRIBUTING.md](CONTRIBUTING.md) for contribution rules, and [SECURITY.md](SECURITY.md) for reporting unsafe guidance.

## License

MIT. See [LICENSE](LICENSE).
