# PR Review Checklist

Use this checklist at the second Stage 04 checkpoint before a merge. Record pass or fail for each item in the implementation record.

## Scope and Traceability

- [ ] The PR maps to one or more `TASK` IDs and no unrelated work rides along.
- [ ] Every changed file is needed for the task.
- [ ] The PR description uses the repository template and links upstream IDs.

## Code Quality

- [ ] Code follows `shared/coding-standards.md` and the project language idioms.
- [ ] No dead code, commented-out code, unused imports, or debug output.
- [ ] Error handling is explicit and does not swallow failures.
- [ ] Types or contracts are explicit at boundaries.
- [ ] Comments explain why only where the code cannot be followed without them.

## Tests and Verification

- [ ] New behavior has tests, including failure paths where relevant.
- [ ] All listed tests, lint, format, and type checks passed.
- [ ] Results were actually run; evidence is recorded.
- [ ] No tests were weakened or deleted without an ID and approval.

## Security and Data

- [ ] No secrets, credentials, or personal data in the diff or logs.
- [ ] Input validation, authorization checks, and output encoding apply where needed.
- [ ] Dependency changes are justified and scanned.
- [ ] Migrations or schema changes have a rollback path.

## Repository Hygiene

- [ ] Branch name and commits follow `shared/repo-conventions.md`.
- [ ] Changelog or docs updated when behavior or configuration changes.
- [ ] AI disclosure is present in the PR and commits where applicable.
- [ ] The diff is rebased or merged with the latest default branch.

## Rollback

- [ ] The rollback method is stated and practical.
- [ ] Feature flags or staged rollout are used when the risk is medium or high.

## Decision

Record one outcome: approved for merge, changes requested, or escalated. Human approval is required before merge.
