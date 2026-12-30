# Design

Define the industry-specific AI workflow solution to close the diagnosed gaps.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 | `../01-assess/output/adoption-gap-readiness-report.md` | Full file | Target diagnosed gaps and priorities |
| Stage 01 | `../01-assess/output/preliminary-adoption-snapshot.md` | Full file (where available) | Earlier hypotheses and scope |
| Reference | `references/workflow-architecture-patterns.md` | Full file | Choose workflow pattern(s) |
| Reference | `references/human-in-loop-guardrails.md` | Full file | Design review and guardrail controls |
| Reference | `references/metric-success-guide.md` | Full file | Define success and acceptance metrics |
| Reference | `../../shared/industry-playbook/<industry>.md` | "Regulatory and Compliance Constraints" section | Industry compliance controls |
| Reference | `../../shared/methodology-quality-standards/ai-workflow-design-spec-template.md` | Full file | Spec structure |
| Reference | `../../shared/methodology-quality-standards/value-framework.md` | Full file | Agree value types at the checkpoint |
| Tool setup | `../../shared/setup-guides/mermaid-setup.md` | Full file | Render workflow diagrams |

## Process

1. Read the Adoption Gap & Readiness Report and, where available, the Preliminary Adoption Snapshot.
2. Select workflow architecture pattern(s) covering the prioritized opportunities.
3. Define target workflow steps, roles, tools and models, data flow, integrations, human-in-loop points, guardrails, industry compliance controls, success and acceptance metrics, and build plan.
4. Use `../../shared/methodology-quality-standards/value-framework.md` to state intended value types and confirm them with the human at the checkpoint. State WHAT and WHY only; leave HOW to the Build stage.
5. Run the audit, then write the AI Workflow Design Spec to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Draft workflow blueprint, pattern selection, and intended value types | Approve architecture, scope, and value types before writing the spec |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Contract not implementation | Spec defines WHAT and WHY with no built component code or prop definitions |
| Value types confirmed | Intended value types from the value framework are stated and confirmed at the checkpoint |
| Acceptance metrics | Every prioritized opportunity has measurable acceptance criteria |
| Control coverage | Human-in-loop points, guardrails, and applicable compliance controls are named |
| Traceability | Each design element traces to a diagnosed barrier or opportunity |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| AI Workflow Design Spec | `output/ai-workflow-design-spec.md` | Markdown: workflow blueprint, roles, tools/models, data flow, integrations, human-in-loop points, guardrails, compliance controls, success/acceptance metrics, build plan |
