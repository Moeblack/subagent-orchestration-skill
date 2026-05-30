# Changelog

All notable changes to this skill are documented here.

## 0.1.0-preview

Initial public preview candidate.

### Added

- Cross-platform `SKILL.md` for orchestrating platform-provided subagents, forked contexts, delegated workers, or parallel worker mechanisms.
- Serial fallback instructions for hosts without real delegation support.
- Reference guides for shared context stores, prompt patterns, cluster search, project slicing, adversarial review, multi-role review, and platform compatibility.
- Optional `agents/openai.yaml` for OpenAI Codex UI metadata.
- Evaluation blueprint cases in `skills/subagent-orchestration-skill/evals/evals.json`.

### Known limitations

- Evaluation cases are blueprints and have not been run as a cross-platform regression suite.
- The skill does not provide subagents, parallel execution, a worker runtime, or any delegation tool by itself.
- True delegation depends on the host platform.
- Plugin marketplace packaging for Claude Code, OpenAI Codex, Cursor, Windsurf, Gemini, or VS Code is not included in this portable repository root.
