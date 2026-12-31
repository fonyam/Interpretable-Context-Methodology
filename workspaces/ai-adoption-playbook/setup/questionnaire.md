# Onboarding Questionnaire: AI Adoption Playbook

Read this file when the user types "setup". Run setup in a per-client workspace copy, not the pristine template. Ask ALL questions below in a single conversational pass. The user should be able to answer everything in one message. These configure the client context for the current engagement and hydrate placeholders across the workspace. Per-stage inputs such as discovery-call notes, process documents, interview transcripts, and live operational metrics are collected through `engagement-intake/` and at the start of each stage run by that stage's `CONTEXT.md`.

---

Ask these questions all at once. The user should be able to answer everything in one message.

### Q1: What is the client's business name?
- Placeholder: `{{CLIENT_NAME}}`
- Files: `client-context/client-profile.md`, `shared/methodology-quality-standards/adoption-gap-readiness-report-template.md`, `shared/methodology-quality-standards/ai-workflow-design-spec-template.md`, `shared/methodology-quality-standards/client-ai-workflow-playbook-template.md`, `shared/methodology-quality-standards/deployment-enablement-pack-template.md`, `shared/methodology-quality-standards/validation-qa-report-template.md`, `shared/reusable-templates/quarterly-optimization-review-template.md`, `stages/01-assess/references/preliminary-snapshot-format.md`, `stages/03-build/references/asset-manifest-format.md`
- Type: free text
- Example: "Northwind Logistics" or "Acme Health Group"

### Q2: Which industry does the client operate in?
- Placeholder: `{{INDUSTRY}}`
- Files: `client-context/client-profile.md`, `shared/methodology-quality-standards/adoption-gap-readiness-report-template.md`, `shared/methodology-quality-standards/ai-workflow-design-spec-template.md`, `shared/methodology-quality-standards/client-ai-workflow-playbook-template.md`, `stages/01-assess/references/preliminary-snapshot-format.md`
- Type: selection
- Options: technology & telecommunications, finance, healthcare & pharma, retail & e-commerce, insurance, manufacturing, logistics, distribution & wholesale, services
- Default: services
- Note: Map the answer to the industry playbook file: technology & telecommunications -> `technology-telecommunications.md`; finance -> `finance.md`; healthcare & pharma -> `healthcare-pharma.md`; retail & e-commerce -> `retail-ecommerce.md`; insurance -> `insurance.md`; manufacturing -> `manufacturing.md`; logistics -> `logistics.md`; distribution & wholesale -> `distribution-wholesale.md`; services -> `services.md`. Answer distribution & wholesale for technology or electronics distributors; Stage 01 also loads the optional `references/technology-distribution-avnet.md` companion after the distribution playbook. For any other industry, use `services.md` as the generic baseline, run the research skill for sector-specific barriers and compliance controls, and record the playbook gap in the Stage 01 output.

### Q3: What process areas or business units are in scope for this engagement?
- Placeholder: `{{ENGAGEMENT_SCOPE}}`
- Files: `client-context/client-profile.md`, `shared/methodology-quality-standards/adoption-gap-readiness-report-template.md`
- Type: free text
- Example: "Accounts payable invoice intake, vendor onboarding, and monthly close reporting"
- Default: "To be confirmed during the Stage 01 assessment"

### Q4: Who are the key stakeholders and their roles?
- Placeholder: `{{STAKEHOLDERS}}`
- Files: `client-context/client-profile.md`
- Type: free text
- Example: "Jane Doe -- COO (executive sponsor); Sam Lee -- Head of Operations; Priya Shah -- IT Security Lead"
- Default: "Executive sponsor and operational lead to be confirmed during the assessment"

### Q5: What systems and tools does the client use today?
- Placeholder: `{{TOOL_STACK}}`
- Files: `client-context/client-profile.md`
- Type: free text
- Example: "Microsoft 365, SharePoint, Salesforce, Slack, QuickBooks; no automation platform yet. Optional tools in use: n8n, Zapier, BI dashboard."
- Default: "To be confirmed during the Stage 01 inventory"
- Note: List client systems and accounts, and state which optional tools (n8n, Zapier, BI dashboard, local model runtime) are in use or needed. Client-side accounts are recorded here; agent-side install guides live in `shared/setup-guides/`.

### Q6: What are the client's preferences or constraints for local vs cloud AI models?
- Placeholder: `{{MODEL_PREFERENCES}}`
- Files: `client-context/client-profile.md`
- Type: free text
- Example: "Cloud models allowed for non-sensitive drafting; client data must stay local; prefer approved API providers for approved use cases"
- Default: "Cloud models allowed for approved use cases; no local-only requirement"
- Note: If the client requires local models, Stage 03 includes local model runtime tooling.

### Q7: What regulations or compliance regimes apply to this client?
- Placeholder: `{{COMPLIANCE_REGIME}}`
- Files: `client-context/compliance-profile.md`, `shared/methodology-quality-standards/adoption-gap-readiness-report-template.md`
- Type: free text
- Example: "HIPAA and state privacy law; SOC 2" or "GDPR" or "None -- not a regulated industry"
- Default: "None -- not a regulated industry"
- Note: For regulated industries, the Assess and Design stages load the compliance controls from the selected industry playbook file.

### Q8: What baseline adoption or performance metrics does the client have today?
- Placeholder: `{{BASELINE_METRICS}}`
- Files: `client-context/metrics-and-goals.md`, `shared/methodology-quality-standards/adoption-gap-readiness-report-template.md`
- Type: free text
- Example: "Invoice processing: 18 minutes per invoice, 4% error rate; 2 of 12 team members use AI tools weekly"
- Default: "To be measured during the Stage 01 assessment"

### Q9: What target outcomes or success metrics should the engagement achieve?
- Placeholder: `{{SUCCESS_METRICS}}`
- Files: `client-context/metrics-and-goals.md`
- Type: free text
- Example: "Cut invoice processing time to under 5 minutes, reduce errors below 1%, and get 8 of 12 team members using the workflow weekly within 90 days"
- Default: "To be defined with the client in the Design stage"

### Q10: Does this client retain ongoing support after handoff? (optional stage)
- Placeholder: `{{ONGOING_SUPPORT}}`
- Files: `client-context/client-profile.md`
- Type: yes/no
- Default: No
- Note: Record the answer in client context. Keep `stages/07-support/` in the template and in every client copy; never remove optional stages during setup. Stage 07 stays gated on this value and runs only when the answer is Yes.

---

## After Onboarding

Replace every placeholder listed above with the client's answers. Use the defaults for any question the user skips. Then verify that no double-brace SCREAMING_SNAKE_CASE placeholder remains in the hydration targets. Do not scan `setup/questionnaire.md` or code inside `skills/`, where double braces are ordinary syntax.

Always keep `stages/07-support/` and its routing entries in place. Record `Ongoing support retained: Yes` or `No` in `client-context/client-profile.md`; Stage 07 reads that field and is skipped when the answer is No.

Tell the user:

"You are set up for [client name] in [industry]. The client profile, compliance profile, and metrics are recorded in `client-context/`. Complete the intake checklist and discovery-call notes in `engagement-intake/`, then start Stage 01 (`stages/01-assess/CONTEXT.md`). Each later stage will collect its own run-specific inputs when you start it."
