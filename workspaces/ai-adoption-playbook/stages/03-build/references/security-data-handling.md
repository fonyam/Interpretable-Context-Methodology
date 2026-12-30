# Security and Data-Handling Rules

## Secret Management

- Store API keys, passwords, and tokens only in the password manager.
- Never write secrets into prompts, configs, logs, or repository files.
- Reference secret names in docs, not values.

## Client Data Handling

- Use only the data needed for the workflow.
- Respect data residency and retention constraints from the compliance profile.
- Redact sensitive fields in test fixtures and examples.

## Access Boundaries

- Use least-privilege service accounts or connections.
- Separate consultant access from client-owned accounts.
- Record access grants and revocations in the deployment pack.

## Pre-Delivery Check

Search the build package for credential patterns before handoff. If a secret is found, rotate it and remove it.
