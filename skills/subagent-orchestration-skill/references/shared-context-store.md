# Shared Context Store

Read this file when multiple workers, review rounds, or future sessions need the same facts.

## Principle

Worker agents should be treated as stateless unless the platform explicitly guarantees shared memory. Chat history is not a reliable shared context store. Facts that future workers need must be written into a durable place or embedded directly in each worker prompt.

## Recommended lightweight structure

For repository work, use a task-specific directory such as:

```text
docs/agent-work/<task-name>/
├── README.md
├── MASTER_CONTEXT.md
├── STATUS.md
├── DECISIONS.md
├── HANDOFF.md
└── reports/
```

Use a lighter single-file store when the task is small:

```text
agent-context.md
```

If file writing is unavailable, include the full context in each prompt.

## File purposes

- `README.md`: Index and explains which files workers should read.
- `MASTER_CONTEXT.md`: Long-lived goal, constraints, terms, boundaries, and target artifacts.
- `STATUS.md`: Current phase, completed work, blockers, next actions, and validation status.
- `DECISIONS.md`: Accepted and rejected decisions with reasons.
- `HANDOFF.md`: Compact summary for future sessions or workers.
- `reports/`: One report per worker, review role, search angle, or implementation slice.

## Main-agent responsibilities

1. Before delegation, write the shared background, split strategy, validation criteria, and report locations.
2. During delegation, tell each worker exactly which context files to read.
3. After delegation, write each worker's conclusion, evidence, blockers, concerns, and unknowns into reports or status.
4. After fixes, record the mapping from previous blocker to fix to validation result.
5. Before follow-up review, provide the previous report path and the revision summary.
6. At the end, update `STATUS.md` and `HANDOFF.md` so future work does not depend on chat memory.

## Minimum prompt for a worker using a shared store

```md
You are a stateless delegated worker. Before starting, read these shared context files:
- docs/agent-work/<task-name>/MASTER_CONTEXT.md
- docs/agent-work/<task-name>/STATUS.md

Task: [clear task]
Scope: [files, sources, role, or risk area]
Output: Write or return [report path or structured result]
Evidence required: [file paths, URLs, command outputs, reproduction steps]
Completion criteria: [approve/block criteria]
```

## Follow-up review context

A follow-up worker must receive:

1. Shared context path.
2. Files or artifacts under review.
3. Previous full blocker list.
4. Evidence for each blocker.
5. Revision summary that maps to each blocker.
6. Expected validation points.
7. Pass and still-blocked criteria.
8. Output format.

If any of these are missing, the worker should return `REJECT: missing review context` instead of guessing.
