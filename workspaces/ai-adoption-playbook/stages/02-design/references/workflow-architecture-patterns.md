# Workflow Architecture Patterns

Choose the simplest pattern that closes the diagnosed gap.

| Pattern | Use When | Guardrail |
|---------|----------|-----------|
| Extraction | Unstructured docs need structured fields | Validate schema and spot-check samples |
| Drafting | Team needs first-draft documents or replies | Human review before send or publish |
| Triage | Incoming items need routing or priority | Confidence threshold and fallback queue |
| Routing | Work moves between people or systems | Clear handoff and failure path |
| QA | Output needs checking against rules | Define pass criteria and escalation |
| RAG (retrieval-augmented generation) | Answers need client knowledge base | Cite sources and restrict retrieval scope |
| Agentic | Multi-step task needs tool use and decisions | Step limits, approvals, and audit log |

## Selection Rule

Name the pattern for each workflow step in the Design Spec. Do not stack patterns without a diagnosed need.
