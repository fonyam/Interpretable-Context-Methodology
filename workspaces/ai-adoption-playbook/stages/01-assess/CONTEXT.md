# Assess

Diagnose the client's AI adoption gap and barriers.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Client context | `../../client-context/client-profile.md` | Full file | Client identity, scope, tools, stakeholders |
| Intake | `../../engagement-intake/intake-checklist.md` | Full file | Confirm required inputs are present |
| Client materials | `../../engagement-intake/materials/` | All files | Process docs, tool stack, org chart, data sources, existing AI usage |
| Client | `../../engagement-intake/discovery-call-notes.md` | Full file (partial mode required; full mode where available) | Trigger Preliminary Adoption Snapshot or seed the assessment |
| Previous run | `output/preliminary-adoption-snapshot.md` | Full file (full mode, where available) | Carry forward hypotheses into full assessment |
| Reference | `references/assessment-interview-guide.md` | Full file | Conduct interviews |
| Reference | `references/scoring-rubric.md` | Full file | Score readiness |
| Reference | `references/compliance-baseline.md` | Full file | Capture compliance constraints |
| Reference | `references/preliminary-snapshot-format.md` | Full file | Format the partial output |
| Reference | `../../shared/industry-playbook/<industry>.md` | "Adoption Barriers" and "Regulatory and Compliance Constraints" sections | Industry barriers and controls |
| Optional sub-sector reference | `../../shared/industry-playbook/references/technology-distribution-avnet.md` | Full file (technology or electronics distribution clients only) | Technology-distribution workflows and metrics |
| Reference | `../../shared/methodology-quality-standards/adoption-gap-readiness-report-template.md` | Full file | Report structure |
| Tool setup | `../../shared/setup-guides/document-conversion-setup.md` | Full file | Convert client documents when needed |

## Process

1. Ask the user for the engagement inputs with this required prompt:
   > "I am starting the Stage 01 assessment. Please tell me whether this is partial (pre-signing) or full (post-signing) mode, then provide or point me to your completed `engagement-intake/intake-checklist.md`, your `engagement-intake/discovery-call-notes.md`, and any client materials in `engagement-intake/materials/`. Partial mode needs discovery-call notes only; full mode needs the full intake set."
2. Determine mode from the reply: partial (pre-signing, discovery-call based) or full (post-signing).
3. Load the selected industry playbook file and, for regulated industries, applicable compliance controls. If the client is a technology or electronics distributor, also load the optional `technology-distribution-avnet.md` reference after the matching distribution playbook. If the industry is not in the nine playbooks, apply the fallback in `../../shared/industry-playbook/CONTEXT.md` and flag the gap.
4. Gather client inputs through document review, interviews, and tool and data inventory.
5. Partial mode: form barrier hypotheses, likely opportunity areas, industry context, and estimated scope; run the audit, then write the Preliminary Adoption Snapshot and stop.
6. Full mode: establish the adoption baseline and metrics, diagnose barriers against the industry barrier taxonomy, inventory process, tool, and data, capture compliance constraints, score readiness, and prioritize opportunities.
7. Run the audit, then write the Adoption Gap & Readiness Report to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Draft barrier diagnosis, readiness scores, prioritized opportunities | Confirm diagnosis and priority order before writing final report |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Evidence trace | Every barrier and metric cites a client source or interview |
| Taxonomy mapping | Every diagnosed barrier maps to an entry in the industry barrier taxonomy |
| Compliance coverage | Regulated industries have applicable controls listed |
| Sub-sector scoping | Technology-distribution clients use the companion reference in addition to the distribution playbook, not as a substitute |
| Placeholder resolution | No unresolved client placeholder remains in the output |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Preliminary Adoption Snapshot (conditional, partial mode) | `output/preliminary-adoption-snapshot.md` | Markdown: barrier hypotheses, opportunity areas, industry context, estimated scope |
| Adoption Gap & Readiness Report (required, full mode) | `output/adoption-gap-readiness-report.md` | Markdown: baseline metrics, barrier diagnosis, inventory, compliance constraints, readiness scorecard, prioritized opportunities |
