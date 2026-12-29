# Software Engineering Factory

Build and maintain a software project end to end: requirements, architecture, tasks, implementation, testing, deployment, and maintenance.

## Folder Map

```text
software-engineering-factory/
|-- CLAUDE.md          (you are here)
|-- CONTEXT.md         (start here for task routing)
|-- setup/             (onboarding questionnaire)
|-- defaults/          (preferred stack, workflow tools, person defaults)
|-- shared/            (cross-stage rules, run flags, tool setup guides)
|-- skills/            (bundled AppMap, Matt Pocock, and Playwright skills)
`-- stages/
    |-- 01-requirements/       (idea -> requirements, project config, tool guides)
    |-- 02-architecture/       (requirements -> architecture + ADR files)
    |-- 03-tasks/              (architecture -> ordered task list)
    |-- 04-implementation/     (tasks -> code, branches, PRs, record)
    |-- 05-testing/            (code -> test report with PASS/FAIL)
    |-- 06-deployment/         (tested code -> deployed system + record)
    `-- 07-maintenance/        (deployment -> incidents, patches, backlog items)
```

Each stage folder has `CONTEXT.md`, `output/`, and `references/`. Outputs are the human edit surface between stages.

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run the onboarding questionnaire and replace all default placeholders. |
| `status` | Scan `stages/*/output/` recursively. Ignore `.gitkeep` files and empty folders. Show each stage as COMPLETE if it contains any other file, otherwise PENDING. |

## Routing

| Task | Go To |
|------|-------|
| Turn an idea into requirements | `stages/01-requirements/CONTEXT.md` |
| Design the architecture and ADRs | `stages/02-architecture/CONTEXT.md` |
| Build the task list | `stages/03-tasks/CONTEXT.md` |
| Implement code through branches and PRs | `stages/04-implementation/CONTEXT.md` |
| Test the implementation and review behavior | `stages/05-testing/CONTEXT.md` |
| Deploy and verify a release | `stages/06-deployment/CONTEXT.md` |
| Triage incidents and maintain a live system | `stages/07-maintenance/CONTEXT.md` |
| Review run flags and entry modes | `shared/run-flags.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Requirements | `defaults/CONTEXT.md`, `stages/01-requirements/CONTEXT.md`, its references, `shared/run-flags.md` | later stages, implementation or testing skills |
| Architecture | `stages/02-architecture/CONTEXT.md`, its references, `stages/01-requirements/output/`, `shared/architecture-principles.md` | coding standards, test tooling, maintenance |
| Tasks | `stages/03-tasks/CONTEXT.md`, its reference, upstream architecture or requirements output, `shared/traceability-conventions.md` | implementation, testing, deployment |
| Implementation | `stages/04-implementation/CONTEXT.md`, its references, tasks output, `shared/coding-standards.md`, `shared/repo-conventions.md`, `shared/agent-escalation-policy.md` | architecture references, maintenance, task tracker tooling |
| Testing | `stages/05-testing/CONTEXT.md`, its reference, tasks and implementation outputs, AppMap and Playwright skills | repository conventions, deployment guides |
| Deployment | `stages/06-deployment/CONTEXT.md`, its references, test report, `shared/agent-escalation-policy.md` | coding standards, architecture docs, maintenance guides |
| Maintenance | `stages/07-maintenance/CONTEXT.md`, its references, deployment record, `shared/agent-escalation-policy.md` | requirements and architecture references, earlier stage files |

Load only the stage you are running plus the files its Inputs table names.

## Stage Handoffs

Each stage writes to its own `output/` folder. The next stage reads from there. Edit an output file between stages and the next stage picks up the edit. Never edit upstream outputs from a later stage.

Run flags are per-run gates, not placeholders. See `shared/run-flags.md`.
