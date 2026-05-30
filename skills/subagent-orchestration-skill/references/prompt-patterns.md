# Delegated Worker Prompt Patterns

Read this file when writing prompts for subagents, forked contexts, background workers, or serial fallback review sections.

## Base worker prompt

```md
You are a stateless delegated worker. Do not assume you know the main conversation, hidden plans, previous worker outputs, or prior rounds unless they are included here or in files you are told to read.

Task: [clear objective]
Background: [necessary context or shared context files]
Input scope: [paths, URLs, sources, modules, roles, or data]
Output: [report, patch, review result, test result, or structured conclusion]
Allowed actions: [read-only, search-only, patch allowed, tests allowed]
File boundary: [files that may be modified, or "no modifications"]
Evidence required: [paths, URLs, command outputs, screenshots, logs, examples]
Completion criteria: [approve/block rules, maximum findings, required validation]
Conflict rule: Do not change out-of-scope files. If out-of-scope changes are necessary, explain why and ask the main agent to reslice the task.
```

## Cluster search prompt

```md
You are a stateless search worker.

Research question: [specific question]
Angle: [official docs / GitHub issues / user reports / papers / security reports / non-English sources / opposing view]
Required context: [technology, versions, scale, constraints, keywords]
Exclude: [sources or assumptions to ignore]
Evidence required: URLs, evidence type, publication date when relevant, confidence, and unverified points.
Output: Summarized conclusions only. Do not paste full source text.
```

## Adversarial review prompt

```md
You are an independent reviewer looking for blockers. Do not optimize for agreement.

Review angle: [architecture / security / tests / performance / product / maintenance]
Candidate design or artifact: [paste summary or provide file path]
Claims to verify: [list claims]
Block criteria: [what counts as unsafe, wrong, unmaintainable, or unverified]
Output: APPROVE or BLOCK. If BLOCK, list at most 5 blockers. Each blocker must include evidence, impact, and a recommended fix.
```

## Targeted follow-up review prompt

```md
You are a stateless follow-up reviewer. Do not assume you know the previous round.

Reviewed artifact: [path or summary]
Previous result: [APPROVE / BLOCK / CONCERN / NEEDS_INFO]
Previous blockers:
1. [blocker + evidence]
2. [blocker + evidence]
Revision summary:
1. [fix corresponding to blocker 1]
2. [fix corresponding to blocker 2]
Validation requested: [specific checks]
Scope: Only decide whether the listed blockers were resolved. Do not expand into a new broad review.
Missing context rule: If reviewed artifact, previous blockers, or revision summary are missing, output `REJECT: missing review context`.
Output: APPROVE or REJECT. If REJECT, list only unresolved blockers.
```

## Project-slice implementation prompt

```md
You are responsible for one project slice.

Slice: [module, directory, layer, or file set]
Goal: [implementation or analysis goal]
Readable files: [paths]
Writable files: [paths, or "none"]
Tests to run: [commands or "not available"]
Shared constraints: [architecture, style, compatibility, deadlines]
Output: files read, files changed, diff summary, tests run, risks, and unverified points.
```

## Serial fallback section template

Use this when no real worker delegation exists:

```md
The current environment does not provide a real subagent or parallel worker mechanism, so I will run a serial approximation. This is not independent multi-agent approval.

Perspective 1: [architecture]
Perspective 2: [security]
Perspective 3: [testing]
Perspective 4: [product/user]
Perspective 5: [maintenance]

I will keep conclusions separated and then summarize conflicts and decisions.
```

## Prompt anti-patterns

- "Continue from above" without including the previous output.
- "Review this" without scope or pass/fail criteria.
- "Use multiple agents" without saying whether workers can modify files.
- "Only check first-round blockers" without listing the blockers and revisions.
- Asking all workers the same broad question and expecting independent value.
- Asking workers to paste full source material instead of summarized evidence.
