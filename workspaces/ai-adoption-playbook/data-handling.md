# Client Data Handling and Confidentiality

Workspace-level rules for keeping client materials and secrets out of tracked template files and version control.

## Core Rules

- Never store client confidential data or secrets in the pristine template.
- Work in a per-client workspace copy such as `engagements/<client-slug>/` or a copied workspace folder. `engagements/` is gitignored; if copying elsewhere, keep the copy out of version control or copy the workspace `.gitignore` rules with it.
- Store client documents in `engagement-intake/materials/` in the client copy. Store credentials, API keys, and tokens only in the client-approved password manager or secret store.
- Do not put credentials, personal data, or confidential client excerpts in tracked files, shared deliverables, prompts, logs, or commit messages. Use placeholders or redacted examples in shared files.
- Check `git status` before every commit. Never commit `engagement-intake/materials/`, `.env` files, keys, secrets, or a hydrated client context into the template repository.
- Limit access to the client copy and materials to the engagement team, follow the client's NDA, retention, and deletion requirements, and delete local copies when requested.
- If a secret or confidential client file is accidentally committed, remove it from tracking, rotate the exposed secret, notify the engagement owner, and follow the client's incident process.

## What Is Safe to Track

- Workspace templates, stage instructions, reference guides, and placeholder-bearing files with no real client values.
- Approved, redacted deliverables stored in the client's own system, not the pristine template repository.
