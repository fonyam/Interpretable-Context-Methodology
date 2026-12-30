# Hand Off

Transfer ownership, documentation, training, and the tailored playbook to the client.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 | `../01-assess/output/adoption-gap-readiness-report.md` | Full file | Baseline, barriers, priorities |
| Stage 02 | `../02-design/output/ai-workflow-design-spec.md` | Full file | Target workflow design and criteria |
| Stage 03 | `../03-build/output/workflow-build-package/` | Full package | Assets to transfer |
| Stage 04 | `../04-test/output/validation-qa-report.md` | Full file | Validation evidence and limitations |
| Stage 05 | `../05-implement/output/deployment-enablement-pack.md` | Full file | Deployment record, training, SOPs, baseline |
| Reference | `references/handoff-checklist.md` | Full file | Verify transfer completeness |
| Reference | `references/ownership-raci-template.md` | Full file | Define ownership and RACI |
| Reference | `references/asset-transfer-register.md` | Full file | Register transferred assets and accounts |
| Reference | `references/maintenance-calendar.md` | Full file | Set maintenance schedule |
| Reference | `../../shared/reusable-templates/runbook-template.md` | Full file | Runbook structure |
| Reference | `../../shared/methodology-quality-standards/client-ai-workflow-playbook-template.md` | Full file | Playbook structure |

## Process

1. Assemble runbooks, ownership matrix, asset and account transfer register, training references, maintenance calendar, and improvement backlog from prior stage outputs.
2. Verify the handoff checklist is complete.
3. Transfer ownership and assets to the client and record receipt.
4. Run the audit, then write the Client AI Workflow Playbook & Handoff Pack to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 3 | Draft ownership matrix and asset transfer register | Confirm ownership assignments and transfer completion |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Transfer completeness | Every build asset and integration account appears in the transfer register |
| Ownership assigned | Every workflow, tool, and maintenance task has a named client owner |
| Prior evidence linked | Playbook references assessment baseline, design spec, QA report, and deployment pack |
| Handoff checklist | Every checklist item is checked or has a documented exception |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Client AI Workflow Playbook & Handoff Pack | `output/client-ai-workflow-playbook-handoff-pack.md` | Markdown: tailored repeatable playbook, runbooks, ownership matrix, transfer register, training references, maintenance calendar, improvement backlog |
