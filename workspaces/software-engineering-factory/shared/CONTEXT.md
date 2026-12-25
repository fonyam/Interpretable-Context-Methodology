# Shared Context

Cross-stage rules and references. Every stage points here for the rules it applies. These files are loaded selectively by section; load only the section the stage names.

## Routing

| File | Contains | Used By |
|------|----------|---------|
| `run-flags.md` | Entry modes, run flags, checkpoint meanings, loop and gate rules | All stages |
| `coding-standards.md` | Language idioms, error handling, typing, testing conventions, comments, AI diff rules | Stages 04 and 05 |
| `architecture-principles.md` | Quality attributes, boundaries, ADR rules, diagrams, observability, tiny-change criteria | Stages 01 and 02 |
| `security-baseline.md` | OWASP controls, secrets, dependency hygiene, SAST, auth, validation, encryption, least privilege | All stages |
| `repo-conventions.md` | Branching, Conventional Commits, PR template, definition of done, SemVer, changelog, AI disclosure | Stages 04, 06, and 07 |
| `traceability-conventions.md` | ID scheme, frontmatter, link chain, external IDs, status lifecycle, traceability matrix | All stages |
| `agent-escalation-policy.md` | S1 to S4 severity, patch SLAs, autonomous fix criteria, escalation, loop limits, production approval gate | All stages |
| `tool-setup/CONTEXT.md` | Baseline tool setup guides and rules for stack-specific guides | All stages |

## Rule

Each fact has one home. Stage artifacts carry project-specific values and links; the shared files carry the rules.
