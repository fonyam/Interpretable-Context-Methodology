# Architecture Document Format

Every Stage 02 architecture document follows this structure. Save as `output/[slug]-architecture.md`. ADRs are separate files, not embedded sections.

## Frontmatter

```yaml
---
id: [project-slug]-architecture
stage: 02-architecture
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [REQ IDs]
downstream: []
source: [path to requirements document]
external: {}
---
```

## Body Sections

### 1. Overview

One paragraph describing the system shape and the main architectural style. State the context and constraints that drive the design.

### 2. Quality Attributes

| Attribute | Target or Constraint | How It Is Verified |
|-----------|----------------------|--------------------|
| security | [requirement or constraint] | [test, review, or metric] |
| reliability | [target] | [verification] |

List only attributes the project prioritizes. State trade-offs when attributes conflict.

### 3. Components and Boundaries

| ID | Component | Responsibility | Owns Data | Dependencies |
|----|-----------|----------------|-----------|--------------|
| ARCH-001 | [name] | [single responsibility] | [data stores or none] | [component IDs] |

State what stays inside each boundary and what crosses it. Note which modules must not import each other.

### 4. Interfaces and Data Flow

Describe the main interfaces and data flows. For each flow, name the caller, the callee, the contract, and the data crossed. Note trust boundaries and where validation happens.

### 5. Diagrams

Include at least one diagram. Plain text, ASCII, or Mermaid is fine. Label arrows with what flows. Include a system context or component diagram even for small systems.

### 6. ADR Index

| ID | Title | Status | File |
|----|-------|--------|------|
| ADR-001 | [short title] | proposed | `[slug]-adr-001-[title-slug].md` |
| ADR-002 | [short title] | accepted | `[slug]-adr-002-[title-slug].md` |

The index must list every ADR file exactly once with matching IDs and statuses.

### 7. Observability and Operations

List the logs, metrics, traces, health checks, alerts, and dashboards operators need. Note backup, rollback, and deployment topology constraints.

### 8. Risks and Open Questions

List risks with impact and mitigation. List open questions with an owner. Write "none" when empty.

### 9. Traceability

Map each `ARCH` ID and `ADR` ID to its upstream `REQ` IDs and intended downstream `TASK` scope.

## Rules

- One decision per ADR file. Do not embed ADR content in this document beyond the index.
- Every `ARCH` and `ADR` ID appears in frontmatter link fields or the traceability section.
- No implementation code in the architecture document. Interfaces and data shapes are fine.
- Keep the document readable by someone with basic technical background. Explain domain-specific terms on first use.
