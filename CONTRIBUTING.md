# Contributing

Thank you for improving this skill. This repository is the portable canonical Agent Skill source, so changes should preserve cross-platform compatibility.

## Contribution principles

- Keep `SKILL.md` portable. Do not add required platform-specific fields unless they are accepted by the Agent Skills open specification or are safe for other clients to ignore.
- Do not add scripts, installers, `postinstall` behavior, or remote execution helpers without a separate security review.
- Do not claim that the skill creates subagents or parallelism. It only coordinates delegation mechanisms that the host platform already provides.
- Keep `name: subagent-orchestration-skill` aligned with the repository or install directory name.
- Keep the serial fallback behavior intact for platforms without real delegation.

## Pull request checklist

Before submitting a pull request, verify:

1. `SKILL.md` still has valid YAML frontmatter.
2. `name` still matches the intended install directory.
3. New reference files are linked from `SKILL.md` or another documented entry point.
4. Any platform-specific addition is optional and documented as optional.
5. README still distinguishes installation path compatibility from true delegation capability.
6. Evals are updated when behavior changes.

## Eval evidence format

When running a manual or automated eval, record:

- Platform and version.
- Model, if known.
- Date.
- Prompt used.
- Whether true delegation was available.
- Whether the skill used true delegation or serial fallback.
- Output summary.
- Pass, fail, or inconclusive result.

A future `evals/RESULTS.md` file should use this evidence format.

## Platform wrappers

If you want marketplace support for a specific client, prefer a separate wrapper repository or package, such as a Claude Code plugin, Codex plugin, or VS Code extension. Keep this repository as the portable skill source unless the wrapper is optional and harmless for other hosts.
