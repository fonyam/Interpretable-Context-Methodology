# Prompt Standards

## Required Structure

Every prompt includes:
1. Role and objective.
2. Inputs and data boundaries.
3. Step-by-step instructions.
4. Output schema or format.
5. Guardrails and refusal rules.
6. Examples when helpful.
7. Version and owner header.

## Versioning

Use `prompt-name-v{major}.{minor}.md` and record changes in the manifest. Never edit a deployed prompt without a new version.

## Guardrails

- State restricted data and forbidden actions.
- Require citation or source when grounding answers.
- Define fallback when confidence is low.

## Testing Hooks

Include sample inputs and expected outputs for each prompt so Stage 04 can test them directly.
