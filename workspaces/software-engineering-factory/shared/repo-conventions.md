# Repository Conventions

Rules for branches, commits, pull requests, definition of done, releases, repository hygiene, and AI disclosure.

## Branching

- Never commit directly to the project default branch. Use short-lived branches named `type/short-slug`, such as `feat/add-login` or `fix/session-expiry`.
- Branch from the latest default branch and rebase or merge it in before requesting review.
- One branch maps to one task or a small group of related tasks. Keep unrelated work on separate branches.
- Delete branches after merge.

## Conventional Commits

Use `type(scope): summary` for commit messages. Valid types include `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `build`, and `ci`.

- Keep the summary imperative and under 72 characters.
- Put reason and context in the body when the change is not obvious from the summary.
- Reference the task ID in the body or footer, for example `Refs: TASK-004`.
- Mark breaking changes with `!` and a `BREAKING CHANGE:` footer.

## Pull Request Template

```markdown
## Summary
[What changed and why]

## Traceability
- Tasks: TASK-...
- Upstream: REQ-... / ARCH-... / INC-...

## Changes
- [key change]

## Verification
- [command run and result]
- [manual check or screenshot where relevant]

## Risk and Rollback
- Risk: [low / medium / high and why]
- Rollback: [how to revert]

## AI Disclosure
[Disclosure per defaults/person.md]
```

Keep the template sections. Write "none" rather than deleting a section.

## Definition of Done

A task is done only when:

- Acceptance criteria and task done criteria are met.
- Code follows `coding-standards.md` and security baseline controls.
- Tests cover the new behavior and failure paths, and pass.
- Linter, formatter, and type checks pass where configured.
- Docs or changelog entries are updated when behavior or configuration changes.
- A PR was reviewed and approved by a human.
- Traceability links are recorded and the task status is updated.

## SemVer and Changelog

- Follow Semantic Versioning for released packages or services: MAJOR for breaking changes, MINOR for backward-compatible features, PATCH for backward-compatible fixes.
- Keep a changelog with an Unreleased section and entries grouped by Added, Changed, Fixed, Deprecated, Removed, and Security.
- Link changelog entries to task or incident IDs.

## Repository Hygiene

- Commit lockfiles, build scripts, and configuration templates. Never commit local environment files, secrets, or build output.
- Keep `.gitignore` current. Remove files that are no longer used instead of leaving them around.
- Do not commit large generated artifacts unless the repository convention requires them.
- Keep the default branch releasable at all times.

## AI Disclosure

Disclose AI assistance in commits, pull requests, and implementation records using the style recorded in `defaults/person.md`. The disclosure names the tool or assistant when known and states that a human reviewed the change. Never claim human authorship of unreviewed AI output.
