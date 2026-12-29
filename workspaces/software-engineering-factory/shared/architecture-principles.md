# Architecture Principles

Rules for architecture work, quality attributes, decision records, diagrams, and tiny-change classification.

## Quality Attributes

Every project states its priorities for the attributes that matter to it. Common attributes:

- **Security:** authentication, authorization, least privilege, data protection.
- **Reliability:** failure handling, recovery, backups, idempotency.
- **Performance:** latency, throughput, resource use, scaling limits.
- **Maintainability:** clear boundaries, testability, low coupling, documentation.
- **Operability:** deployability, observability, rollback, configuration.
- **Compatibility:** API contracts, migrations, version support.

For each attribute the project prioritizes, state the target or constraint and how it will be verified. When attributes conflict, state which one wins and why.

## Boundaries

- Define components by responsibility and own their data. Avoid shared mutable state across boundaries.
- Dependencies point in one direction. A lower-level module does not import a higher-level module.
- Cross a boundary through an explicit interface or contract. Keep transport and storage details behind the boundary.
- Prefer fewer boundaries when the system is small. Add a boundary when it buys independent change or testing.

## Architecture Decision Records

- Record every significant decision as its own ADR file: `output/<slug>-adr-NNN-<title-slug>.md`.
- Each ADR covers context, decision, consequences, trade-offs, rejected options, and status.
- "No decision needed" is not a valid entry. If a decision was obvious, record the constraint that made it obvious.
- Supersede an ADR with a new ADR. Never rewrite an accepted decision to hide history.
- The architecture document carries an ADR index: ID, title, status, and link.

## Diagrams

- Include at least a system context or component diagram showing boundaries and data flow. Use plain text, ASCII, or Mermaid so it renders in markdown.
- Label arrows with what flows between components.
- Update diagrams when boundaries or flows change. Do not leave stale diagrams beside newer text.

## Observability

- Design for logs, metrics, and traces at component boundaries. Each service or job emits actionable signals for its failure modes.
- Define health checks or readiness signals for long-running services.
- Never log secrets or personal data. Use IDs and structured fields.
- State which alerts or dashboards an operator needs before deployment.

## Tiny-Change Criteria

A change qualifies as tiny only when all of these are true:

- It touches only a few files and stays inside one existing module or component.
- It does not change a public API, data schema, security control, authentication, authorization, or deployment topology.
- It adds no new dependency, service, or infrastructure component.
- It can be verified by existing tests or a small targeted test.
- It is easy to revert.

If any criterion is unclear or false, do not classify the change as tiny. Run Stage 02.
