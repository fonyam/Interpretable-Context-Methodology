# Skills-Pack Standards

A skills pack is a deployable folder of agent instructions and supporting references.

## Required Layout

```
skill-name/
|-- SKILL.md           (name, description, triggers, steps)
|-- references/        (domain rules and examples)
`-- assets/            (templates or scripts)
```

## SKILL.md Rules

- Frontmatter states name and description.
- Body states when to use, inputs, process, outputs, and limits.
- Use lowercase-with-hyphens file and folder names.
- No secrets or client credentials.

## Packaging Rule

Each skills pack is versioned and listed in the build manifest with its purpose and deployment location.
