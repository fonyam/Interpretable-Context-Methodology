# Setup Guides

Agent-side tool prerequisites shared across stages. Account-based client platforms are catalog entries, not install guides.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Guide | `opencode-setup.md` | Full file | Install and configure OpenCode CLI |
| Guide | `git-setup.md` | Full file | Install Git and connect private repo |
| Guide | `python-setup.md` | Full file | Install Python for build, test, support |
| Guide | `document-conversion-setup.md` | Full file | Install document-conversion CLI |
| Guide | `zapier-sdk-setup.md` | Full file | Install zapier-sdk CLI for Zapier builds |
| Guide | `mermaid-setup.md` | Full file | Install Mermaid diagram renderer |
| Guide | `password-manager-setup.md` | Full file | Set up credential storage |

## Process

1. Identify which guides the current stage needs from its Inputs table.
2. Run each guide's verify step before starting work.
3. Point the user to the guide when a verify step fails.

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Verified tool environment | Agent machine | Installed tools passing verify steps |
