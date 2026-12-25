# OpenCode Setup

OpenCode is the agent CLI that runs this workspace and its skills.

## What It Is

OpenCode is a terminal-based coding agent. It reads workspace routing files such as `CLAUDE.md` and `CONTEXT.md`, loads the references a stage names, and runs the process steps with the human at checkpoints.

## Install

Use the official install script:

```bash
curl -fsSL https://opencode.ai/install | bash
```

Or install through a package manager if preferred:

```bash
npm install -g opencode-ai
```

Follow the current instructions at https://opencode.ai/docs/ if the install method changes.

## Verify

```bash
opencode --version
```

Start the agent in the workspace root:

```bash
opencode
```

The agent should load `CLAUDE.md` from the workspace root. Confirm the configured model provider is authenticated. Follow the provider's auth flow if prompted.

## How This Workspace Uses It

- Start OpenCode in `workspaces/software-engineering-factory/`.
- Type `setup` once to hydrate the defaults placeholders.
- Type `status` to show pipeline completion.
- Name the stage task, for example "Define requirements for the new project", and the agent loads the matching stage `CONTEXT.md`.
- Bundled skills under `skills/` are available to the agent without a global install.
