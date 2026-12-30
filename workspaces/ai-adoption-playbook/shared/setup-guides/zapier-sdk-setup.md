# Zapier SDK CLI Setup

The `zapier-workflow-create` skill requires the `zapier-sdk` CLI to build and inspect Zapier workflows.

## Install

1. Install the `zapier-sdk` CLI following the Zapier agent-skills instructions in `skills/zapier-workflow-create/SKILL.md`.
2. Authenticate to the client's Zapier account through the password manager.
3. Confirm the skill can list existing workflows.

## Verify

Run the skill's setup or doctor command and confirm the account connects.

## How the Workspace Uses It

Stage 03 uses it to build Zapier workflows, Stage 04 to exercise them, and Stage 05 to confirm deployment. Skip this guide when the engagement does not use Zapier.
