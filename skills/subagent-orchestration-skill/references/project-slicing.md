# Project Slicing

Read this file when a task is large enough to split across modules, directories, roles, implementation phases, or risk areas.

## Split strategies

### By structure

- Frontend, backend, data layer, tests, documentation, deployment, configuration.
- Package, module, directory, file type, or bounded context.

### By phase

- Discover relevant files and patterns.
- Compare design options.
- Implement non-overlapping file sets.
- Run local tests or static checks.
- Cross-review implementation slices.
- Merge, resolve conflicts, and run regression checks.

### By attention focus

- Architecture and abstraction boundaries.
- Security and secrets handling.
- State management and data flow.
- Performance and concurrency.
- Test coverage and reproducibility.
- User experience and product risk.
- Maintainability and migration cost.

## File boundary rules

- A file should have only one modifying owner in a given round.
- Shared interfaces, schemas, lockfiles, migrations, generated files, and CI/CD files need special handling because they affect multiple slices.
- If a worker discovers that an out-of-scope file must change, it should report the reason instead of editing it silently.
- The main agent owns merge order, conflict resolution, and final validation.

## Implementation worker output

Each worker should report:

- Assigned scope.
- Files read.
- Files changed.
- Diff summary or proposed patch.
- Tests or checks run.
- Risks introduced.
- Unverified points.
- Follow-up tasks for the main agent.

## Main-agent merge checklist

1. Confirm file ownership did not overlap unexpectedly.
2. Review each patch before merging.
3. Resolve shared interface or schema changes first.
4. Run relevant local tests or checks.
5. Ask targeted follow-up workers to review high-risk merged areas.
6. Record final decisions and unresolved risks.

## Summary format

```md
## Project slicing result

Split strategy: [module / phase / risk / file set]
Delegation capability: [true workers / forked contexts / serial fallback]
Workers used:
- [worker] -> [scope] -> [result]
Changed files:
- [file] -> [owner] -> [status]
Conflicts:
- [conflict] -> [resolution]
Validation:
- [check] -> [result]
Main-agent decisions:
- [accepted / rejected / needs follow-up]
Unverified points:
- [point]
```
