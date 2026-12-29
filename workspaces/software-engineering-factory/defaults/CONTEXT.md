# Defaults

Preferred settings captured once during onboarding. Stage 01 starts from these defaults and records the final per-project values in the requirements document. A project may override any default.

## Routing

| File | Contains | Load When |
|------|----------|-----------|
| `stack.md` | Preferred language, framework, package manager, database, test tooling, linter, architecture style, branch, and container runtime | Starting Stage 01 or checking project defaults |
| `workflow.md` | Preferred git host, task tracker, observability tool, secret manager, cloud provider, CI/CD platform, and deploy environments | Starting Stage 01 or checking tool defaults |
| `person.md` | Developer name, human escalation contact, and AI disclosure style | Starting Stage 01, escalation, or PR authorship |

## Rule

Defaults are starting points only. The requirements document from Stage 01 is the canonical source for the values used by a specific project run.
