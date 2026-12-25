# ADR Template

One architecture decision per file. Save as `output/[slug]-adr-[NNN]-[title-slug].md` where `[NNN]` is a three-digit number matching the `ADR` ID.

## Skeleton

```markdown
---
id: ADR-001
stage: 02-architecture
status: proposed
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [REQ IDs]
downstream: []
source: [requirements path or conversation reference]
external: {}
---

# ADR-001: [Decision Title]

## Context
[The forces at play: requirements, constraints, existing system, and what makes this decision necessary.]

## Decision
[The choice made, stated in one or two sentences, then any essential detail.]

## Consequences
- [Positive outcome]
- [Negative outcome or cost accepted]

## Trade-offs
[What is gained versus what is given up. Compare the chosen option against the main alternative on the qualities this project prioritizes.]

## Rejected Options
### [Rejected option name]
[What it was, why it was not chosen, and under what condition it would become the better choice.]

## Status History
| Date | Status | Note |
|------|--------|------|
| [YYYY-MM-DD] | proposed | Initial record |
```

## Status Values

`proposed`, `accepted`, `rejected`, `deprecated`, `superseded`. When superseded, add `superseded_by: ADR-NNN` to the frontmatter and a note in Status History.

## Rules

- Record why the decision was made, not just what it is.
- Include at least one credible rejected option. "Do nothing" counts only when it is realistic.
- State the trade-off honestly. A decision without a cost is not a decision.
- Link related diagrams or architecture components by ID.
- Keep each ADR under 200 lines. Split a decision that needs more space into separate decisions.
- Update the ADR index in the architecture document whenever an ADR is added or its status changes.
