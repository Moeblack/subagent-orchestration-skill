# Cluster Search

Read this file when the user asks for multi-direction research, real-user evidence, market or ecosystem comparison, source triangulation, or broad web/GitHub/forum investigation.

## Split dimensions

Split search workers by one or more dimensions:

- Source type: official documentation, source code, GitHub issues or pull requests, forums, Reddit, Hacker News, blogs, papers, security reports, release notes.
- Position: supporting evidence, counterexamples, failure cases, user complaints, alternatives, long-term maintenance risks.
- Language or region: English, Chinese, Japanese, Korean, local regulatory or ecosystem sources.
- Technical surface: API design, performance, security, compatibility, migration cost, testing strategy.
- Time: current state, historical regressions, recent changes, deprecations.

## Worker requirements

Each search worker needs:

- Exact research question.
- Technology names, versions, platforms, and constraints.
- Search angle and source scope.
- Exclusions and known false leads.
- Evidence quality rules.
- Output format.
- Confidence and unverified points.

Do not omit context for brevity. Search workers cannot infer the user's hidden goal.

## Evidence ranking

The main agent should rank evidence in this order:

1. Official specifications, product documentation, and source code.
2. Reproducible issues, pull requests, tests, or release notes.
3. Multiple independent user reports that agree.
4. Single blog posts, isolated comments, or unverified anecdotes.

## Conflict handling

If sources conflict:

1. Identify which claim conflicts.
2. Compare source dates and product versions.
3. Prefer implementation and current docs over older commentary.
4. Start a targeted follow-up search if the conflict affects a decision.
5. Report uncertainty instead of forcing a false conclusion.

## Search report format

```md
## Search angle
[angle]

## Conclusion
[short conclusion]

## Evidence
- [URL or file] — [evidence type] — [why it matters]

## Confidence
[high / medium / low]

## Unverified points
- [point]
```
