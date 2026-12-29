# Tool Setup Guide Format

Write one guide per stack-specific tool to `output/tool-setup/[tool-name].md`. The file name is lowercase-with-hyphens and ends in `-setup.md`, for example `postgres-setup.md`.

## When to Write a Guide

Write a guide when the project stack needs a tool that is not covered by a baseline guide in `shared/tool-setup/`. Do not duplicate a baseline guide. If a tool is listed there, point to the baseline guide instead.

## Frontmatter

Every guide starts with YAML frontmatter:

```yaml
---
id: [project-slug]-[tool-name]-setup
stage: 01-requirements
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [project-slug]
downstream: []
source: [requirements document path or user stack selection]
external: {}
---
```

Status values: `draft`, `approved`, `superseded`.

## Required Sections

```markdown
# [Tool Name] Setup

## What It Is
[One or two sentences a beginner understands.]

## Why This Project Needs It
[The stage or task that uses it.]

## Install
[Commands for the user's platform, or a link to official install steps with the key command.]

## Verify
[Commands that prove the tool works and expected output.]

## How This Workspace Uses It
[Which stages call the tool and for what.]

## Troubleshooting
[Two or three common failures and fixes.]
```

## Rules

- Include an install command and a verification command for each platform the user cares about.
- Link the guide to the requirements document ID in `upstream` and follow `shared/traceability-conventions.md`.
- Never include real credentials or tokens. Show the command that prompts for or stores them.
- State the minimum version when the stack requires one.
- Keep the guide under 200 lines. Split a large tool guide into multiple files if needed.
- If the tool requires a paid account or approval, say so in "What It Is".
- Stage 01 lists every guide it writes in the requirements document.
- Stages 02 through 07 load only the guides for tools they use.
