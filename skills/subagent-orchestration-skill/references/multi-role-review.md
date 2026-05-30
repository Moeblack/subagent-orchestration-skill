# Multi-role Review

Read this file when the task benefits from independent professional perspectives.

## Useful roles

- Architecture reviewer: boundaries, abstractions, coupling, long-term maintenance, and special cases.
- Security reviewer: permissions, secrets, external calls, supply chain, data exposure, and destructive operations.
- Test reviewer: reproducibility, regression coverage, failure clarity, and missing edge cases.
- Performance reviewer: complexity, caching, concurrency, memory, I/O, and resource use.
- Product or user reviewer: user goals, misuse scenarios, copy, workflow cost, and failure recovery.
- Maintainer reviewer: readability, migration path, documentation, support cost, and future debugging.
- Platform compatibility reviewer: client-specific assumptions, installation paths, unavailable tools, and portability.

## Assignment rules

- Each role receives the same core context but focuses only on its assigned concerns.
- Each role should produce evidence-backed findings, not generic advice.
- Each role should output `APPROVE`, `BLOCK`, `CONCERN`, or `NEEDS_INFO`.
- The main agent aggregates by risk and evidence, not by role count.

## Role prompt fragment

```md
Review role: [role]
Only focus on: [specific concern set]
Ignore: [out-of-scope issues]
Decision options: APPROVE, BLOCK, CONCERN, NEEDS_INFO
Maximum findings: 5
Every finding must include evidence and a suggested fix.
```

## Aggregation rules

- Merge duplicate findings across roles.
- Keep severe findings even if only one role found them.
- Convert vague concerns into targeted follow-up questions.
- If roles conflict, ask a targeted reviewer to verify the specific disputed claim.
- Record accepted and rejected recommendations with reasons.
