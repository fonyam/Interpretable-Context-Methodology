# Software Engineering Factory Workspace

Take a software project from idea to deployed, maintained system through seven traceable stages.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| Define requirements | `stages/01-requirements/CONTEXT.md` | Capture requirements, project config, and stack-specific tool setup guides |
| Design architecture | `stages/02-architecture/CONTEXT.md` | Components, quality attributes, diagrams, and one ADR file per decision |
| Break down tasks | `stages/03-tasks/CONTEXT.md` | Traceable task list mirrored to a tracker when configured |
| Implement tasks | `stages/04-implementation/CONTEXT.md` | Plan, code, review, and merge through branches and PRs |
| Test and review behavior | `stages/05-testing/CONTEXT.md` | Tests, AppMap behavior review, and a PASS or FAIL report |
| Deploy and verify | `stages/06-deployment/CONTEXT.md` | Gate checks, deployment, smoke check, and deployment record |
| Maintain and support | `stages/07-maintenance/CONTEXT.md` | Incidents, patches, escalation, and backlog intake |

## Run Flags and Entry

Start at Stage 01 for a full run, or start at Stage X with upstream inputs supplied by the user or loaded from existing prior outputs. Run flags are per-run gates, not placeholders. Full rules live in `shared/run-flags.md`.

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Defaults | `defaults/CONTEXT.md` | Preferred stack, workflow tools, and person defaults |
| Shared rules | `shared/CONTEXT.md` | Coding standards, architecture principles, security baseline, repo conventions, traceability, escalation, and run flags |
| Tool setup | `shared/tool-setup/CONTEXT.md` | Baseline setup guides for Docker, GitHub, VS Code, and OpenCode |
| Skills | `skills/` | Bundled AppMap, Matt Pocock, and Playwright skills with `SKILL.md` entry points |
| Setup | `setup/` | Onboarding questionnaire and setup flow |
