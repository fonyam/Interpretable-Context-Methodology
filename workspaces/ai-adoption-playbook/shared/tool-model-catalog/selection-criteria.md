# Tool and Model Selection Criteria

Use these criteria in Design and Build before committing to a tool or model.

## Decision Order

1. Native platform feature: can the client's existing tool do this reliably?
2. Deterministic automation: is the logic fixed and rule-based? Prefer Zapier or n8n.
3. Model-backed step: does the task need judgment, language, or extraction?
4. Agentic workflow: is multi-step autonomy needed with guardrails?

## Scoring Criteria

| Criterion | Question | Weight |
|-----------|----------|--------|
| Fit | Does it meet the design spec requirement? | High |
| Client constraints | Does it satisfy tool stack, model preference, and compliance? | High |
| Data handling | Does it meet security and residency requirements? | High |
| Cost | Is per-run and license cost acceptable? | Medium |
| Maintainability | Can the client team run and update it? | Medium |
| Reliability | Does it have failure handling and observability? | Medium |

## Output Rule

Record the selected option, rejected alternatives, and rationale in the design spec or build manifest.
