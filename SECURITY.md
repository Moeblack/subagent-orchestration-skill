# Security Policy

This repository contains an instruction-only Agent Skill. It has no executable scripts and no automatic installer in the portable skill root.

## Report unsafe guidance

Please report issues if the skill:

- Encourages an agent to pretend that subagents or parallel workers were used when they were not.
- Omits required user approval before destructive, external, or public actions.
- Causes unsafe file writes, publication steps, credential exposure, or unreviewed automation.
- Adds platform-specific behavior that changes permissions or tool access without clear documentation.
- Introduces prompt-injection-prone reference material.

## Safe contribution expectations

- Do not add `postinstall` scripts or automatic installers to this portable repository.
- Do not add executable scripts unless they pass a separate security review and are clearly optional.
- Do not add secrets, tokens, private URLs, internal paths, or proprietary data to examples or evals.
- Keep public release notes honest about eval status and platform limitations.

## Responsible publication

Publishing to GitHub, package registries, marketplaces, or third-party directories is externally visible. Confirm the intended owner, repository name, license, and publication target before taking any external action.
