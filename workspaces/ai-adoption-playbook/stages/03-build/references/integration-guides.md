# Integration Guides

## Zapier

- Store credentials in the password manager, never in files.
- Use the `zapier-workflow-create` skill and zapier-sdk CLI.
- Test each trigger and action with sample client data.
- Record workflow IDs and trigger conditions in the build manifest.

## ClickUp

- Confirm workspace, space, list, and field access.
- Document custom statuses and field mappings used by automations.

## Microsoft Office

- Confirm sharing permissions and co-authoring rules.
- Use the document-conversion CLI for agent-readable copies.

## OpenCode CLI and CLI Tools

- Keep client configs in the build package, secrets in the password manager.
- Record required versions and commands in the manifest.

## Rule

Every integration needs a connection check, failure behavior, and owner recorded in the build manifest.
