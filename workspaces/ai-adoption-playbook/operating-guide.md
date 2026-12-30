# AI Adoption Playbook Operating Guide

Concise guide for running an engagement from a per-client workspace copy.

## Start an Engagement

1. Keep `workspaces/ai-adoption-playbook/` as the pristine template.
2. Copy the workspace to `engagements/<client-slug>/` (gitignored) or another per-client folder.
3. In the copy, run `setup` using `setup/questionnaire.md`.
4. Complete `engagement-intake/intake-checklist.md`, save client files in `engagement-intake/materials/`, and fill `discovery-call-notes.md`.
5. Start `stages/01-assess/CONTEXT.md`; it opens with the required intake prompt.
6. Run Stages 01 to 06 in order. Run Stage 07 only when `client-context/client-profile.md` records `Ongoing support retained: Yes`.

## What to Supply Per Stage

Each stage `CONTEXT.md` lists the exact files. Summary:

| Stage | Supply | Main output |
|-------|--------|-------------|
| 01-assess | Client profile, intake checklist, discovery-call notes, and client materials in `engagement-intake/`. Partial mode needs discovery-call notes only; full mode needs the full intake set. | Preliminary Adoption Snapshot or Adoption Gap & Readiness Report |
| 02-design | Stage 01 report or snapshot and selected industry compliance controls | AI Workflow Design Spec |
| 03-build | Stage 02 design spec, tool and model catalog | Workflow Build Package |
| 04-test | Build package, Stage 02 acceptance metrics, safety and compliance checklist | Validation & QA Report |
| 05-implement | QA report, build package, and Stage 01 baseline metrics | Deployment & Enablement Pack with post-launch baseline comparison |
| 06-hand-off | All prior outputs, quality-bar checklist, review gates | Client AI Workflow Playbook & Handoff Pack |
| 07-support (gated) | Stage 06 pack, live operational metrics, and `Ongoing support retained: Yes` | Dashboards, incident SOPs, quarterly optimization reviews |

## Checkpoints, Audits, and Re-runs

- **Checkpoints:** The agent presents the draft decision and the human approves, revises, or rejects it. Do not write the final stage output until the checkpoint is confirmed.
- **Audits:** Run the stage audit before writing to `output/`. Every check must pass or have a documented exception.
- **Failed audit:** Stop before writing or advancing. Record the failed check and evidence, fix the input or deliverable, and rerun the audit. If still unresolved, present options and risk to the human at the checkpoint; record any accepted exception and owner in the stage output or next stage output.
- **Gate rule:** No next stage starts until the prior review gate in `shared/methodology-quality-standards/review-gates.md` is signed off or an exception is documented.
- **Re-run:** Update the inputs, rerun the failed stage from its `CONTEXT.md`, replace its `output/` artifact, and note what changed. Rerun every downstream stage whose inputs changed.
- **Benefits realization:** Stage 05 compares post-launch metrics to the Stage 01 baseline using the same metric definitions, sources, and measurement window. Stage 06 confirms that comparison and records it in the handoff playbook.
