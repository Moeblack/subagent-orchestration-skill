# Adversarial Review

Read this file when the task needs independent challenge, blocker discovery, cross-checking, or multi-round convergence.

## Purpose

Adversarial review is not a vote. It is a way to search for failure modes from independent perspectives. The main agent proposes or receives a candidate plan, design, patch, or claim. Review workers try to block it with evidence.

## Recommended flow

1. Write the candidate claim, artifact path, assumptions, evidence, and pass criteria.
2. Assign independent review angles, such as official specification, security, tests, implementation reality, user experience, performance, or maintenance.
3. Keep first-round reviewers independent. Do not show one reviewer another reviewer's output.
4. Require `APPROVE`, `BLOCK`, `CONCERN`, or `NEEDS_INFO`.
5. Limit `BLOCK` output to the highest-impact 3 to 5 blockers.
6. Fix accepted blockers and record rejected suggestions with reasons.
7. Run targeted follow-up review with the exact previous blocker list and revision summary.
8. Stop when all critical blockers are resolved or the user accepts remaining risk.

## Review output contract

```md
Decision: APPROVE | BLOCK | CONCERN | NEEDS_INFO

Findings:
1. [finding]
   Evidence: [path, URL, command output, reproduction]
   Impact: [why it matters]
   Suggested fix: [actionable fix]

Unverified:
- [item]
```

## Follow-up review contract

```md
Decision: APPROVE | REJECT

Resolved blockers:
- [blocker id]

Still blocking:
- [blocker id] — [why unresolved]

Do not review new areas unless the revision introduced a new severe risk.
```

## Main-agent rules

- A single high-confidence security or correctness blocker can outweigh many broad approvals.
- Multiple reviewers finding the same root cause should become one fix item.
- Conflicting recommendations require targeted follow-up, not arbitrary selection.
- Do not let reviewers make the final product or trade-off decision. The main agent must summarize the trade-off for the user when needed.
