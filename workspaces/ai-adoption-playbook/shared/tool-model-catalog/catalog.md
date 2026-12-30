# Tool and Model Catalog

Client-specific systems and accounts are engagement inputs captured through client context, not workspace install prerequisites.

## Default Approved Stack

| Category | Tool or Platform | Purpose | Access Checklist |
|----------|------------------|---------|------------------|
| Agent CLI | OpenCode CLI | Run the workspace and agent workflows | Installed, configured with a model provider |
| Models | Local or cloud models | Reasoning, drafting, extraction | Provider access, model preference recorded |
| Task management | ClickUp | Work tracking and client collaboration | Workspace invite, list access |
| Documents | Microsoft Office | Client deliverables and document review | License, shared folder access |
| Automation | Zapier | No-code workflow automation | Account, connected apps, zapier-sdk CLI |
| Scripting | Python | Data processing, evaluation scripts | Python installed, package access |
| Version control | Git and private repository | Asset versioning and history | Repo access, credentials in password manager |
| Document conversion | Document-conversion CLI | Convert client documents to Markdown | CLI installed and verified |
| Secrets | Password manager | Store credentials and API keys | Vault access, sharing rules agreed |
| Automation (optional) | n8n | Self-hosted workflow automation | Instance URL, API key, n8n skill loaded |

## Later Catalog Entries

| Category | Example | Status |
|----------|---------|--------|
| CRM | Client CRM platform | Add when first engagement requires it |
| E-signature | Signature platform | Add when first engagement requires it |
| Accounting | Accounting platform | Add when first engagement requires it |
| BI dashboards | Dashboard platform | Add when first engagement requires it |

## Evaluation and Cost Notes

- Estimate cost per run for model-backed steps before build.
- Prefer deterministic automation or native features for repeatable rules.
- Record model fallback and local-model constraints from client context.
