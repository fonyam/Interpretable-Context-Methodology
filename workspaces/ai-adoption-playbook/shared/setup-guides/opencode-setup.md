# OpenCode CLI Setup

OpenCode CLI runs the workspace and agent workflows. It is the host for every stage.

## Install

1. Install OpenCode CLI following the current official install instructions.
2. Configure a model provider with access to the preferred local or cloud model from client context.
3. Confirm the workspace root opens in OpenCode.

## Verify

Run `opencode --version` and confirm a model responds in a session.

## How the Workspace Uses It

Every stage runs inside OpenCode. Agents read `CLAUDE.md`, route through `CONTEXT.md`, and load only the files named in the stage Inputs table.
