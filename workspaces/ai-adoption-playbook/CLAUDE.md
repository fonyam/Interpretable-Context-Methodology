# AI Adoption Playbook

A replicable consultancy process for closing client AI adoption gaps through industry-specific workflows and barrier-removal playbooks.

## Folder Map

```
ai-adoption-playbook/
|-- CLAUDE.md              (you are here)
|-- CONTEXT.md             (start here for task routing)
|-- operating-guide.md     (how to start, run, audit, and re-run an engagement)
|-- data-handling.md       (client data and secret handling rules)
|-- setup/                 (onboarding questionnaire)
|-- engagement-intake/     (intake checklist, discovery-call notes, client materials)
|-- client-context/        (client profile, compliance, metrics)
|-- skills/                (bundled skills: research, writing-for-agents, zapier, n8n)
|-- stages/
|   |-- 01-assess/         (diagnose adoption gap and barriers)
|   |-- 02-design/         (define the workflow solution spec)
|   |-- 03-build/          (produce deployable workflow assets)
|   |-- 04-test/           (validate quality, safety, compliance)
|   |-- 05-implement/      (deploy and enable the client team)
|   |-- 06-hand-off/       (transfer ownership and tailored playbook)
|   `-- 07-support/        (conditional ongoing support)
`-- shared/
    |-- industry-playbook/             (barrier taxonomy and compliance by industry)
    |-- methodology-quality-standards/ (deliverable templates and quality gates)
    |-- tool-model-catalog/            (approved tools, models, selection criteria)
    |-- reusable-templates/            (SOP, runbook, dashboard, review templates)
    `-- setup-guides/                  (agent-side tool setup)
```

## New Engagement Pattern

This workspace tree is the pristine template. Do not run a client engagement in it or tailor its files.

1. Keep the template copy unchanged.
2. For each client, copy the workspace to `engagements/<client-slug>/` or another copied workspace folder.
3. Run `setup`, complete `engagement-intake/`, and write all stage outputs in the per-client copy.
4. Never remove optional stages from the template or a client copy during setup. Record ongoing support status in `client-context/client-profile.md`; Stage 07 stays in place and is gated on that value.

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run onboarding questionnaire to hydrate client context and placeholders |
| `status` | Show pipeline completion for all stages |

## Routing

| Task | Go To |
|------|-------|
| Run an engagement end to end | `operating-guide.md` |
| Handle client data and secrets | `data-handling.md` |
| Start a new engagement | Copy workspace to `engagements/<client-slug>/`, then `setup/questionnaire.md` and `engagement-intake/CONTEXT.md` |
| Run an adoption assessment | `stages/01-assess/CONTEXT.md` |
| Design the AI workflow solution | `stages/02-design/CONTEXT.md` |
| Build workflow assets | `stages/03-build/CONTEXT.md` |
| Test and validate the build | `stages/04-test/CONTEXT.md` |
| Deploy and enable the client team | `stages/05-implement/CONTEXT.md` |
| Hand off ownership and playbook | `stages/06-hand-off/CONTEXT.md` |
| Support a live workflow | `stages/07-support/CONTEXT.md` |
| Update client context | `client-context/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Discover prospect needs | `stages/01-assess/CONTEXT.md`, `engagement-intake/CONTEXT.md`, `shared/industry-playbook/<industry>.md`, `client-context/compliance-profile.md` | Later stage folders, build skills |
| Negotiate a design | `stages/02-design/CONTEXT.md`, prior assessment output, industry compliance controls | Build and test references |
| Build assets | `stages/03-build/CONTEXT.md`, prior design spec, tool catalog, Zapier or n8n skill when applicable | Assessment and handoff references |
| Test a build | `stages/04-test/CONTEXT.md`, build package, design spec metrics section | Industry playbook full file, handoff references |
| Deploy a build | `stages/05-implement/CONTEXT.md`, QA report, build package | Discovery and design references |
| Hand off to client | `stages/06-hand-off/CONTEXT.md`, all prior stage outputs | Support references |
| Run ongoing support | `stages/07-support/CONTEXT.md`, handoff pack, live metrics | Earlier build internals unless needed |
| Onboard a new client | `operating-guide.md`, `data-handling.md`, `client-context/CONTEXT.md`, `setup/questionnaire.md`, `engagement-intake/CONTEXT.md` | Stage outputs from other clients |

## Stage Handoffs

Each stage writes its output to its own `output/` folder. The next stage reads from there. If you edit an output file, the next stage picks up your edits.
