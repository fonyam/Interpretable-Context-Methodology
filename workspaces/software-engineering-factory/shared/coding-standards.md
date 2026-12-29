# Coding Standards

How code should look in any project built by this workspace. The project stack and repository conventions supply the specifics; this file sets the floor.

## Core Rules

- Make the smallest coherent change that satisfies the task. Do not mix refactoring, formatting, and behavior changes in one diff unless the task requires it.
- Delete dead code. Do not leave commented-out code, unused imports, unused functions, or commented alternatives.
- Do not add abstractions or configuration for imagined future needs.
- Keep one source of truth for each value or rule. Extract shared constants when the same value is repeated.
- Match the surrounding code style before introducing a new pattern.

## Language and Idiom

- Follow the idioms of the project language and framework. Prefer the standard library and existing project dependencies over new packages.
- Name things for what they mean in the domain. Prefer clear names over short names.
- Add a new dependency only when the need is clear and the dependency is maintained and licensed for the project.
- Keep modules cohesive. A file should have one main reason to change.

## Error Handling

- Never swallow an error silently. Handle it, wrap it with context, or let it propagate.
- Include enough context in an error message to diagnose the failure without reading the whole call stack.
- Fail fast on invalid state. Validate input at boundaries and trust internal calls.
- Clean up resources with the language's standard mechanism, such as `finally`, `with`, or `defer`.
- Do not catch broad exceptions unless the boundary is explicitly meant to contain them.

## Typing

- Use the type system available in the stack. Public functions, module boundaries, and data shapes carry explicit types.
- Avoid escape hatches such as `any`, unchecked casts, or untyped dictionaries unless the alternative is worse. Comment each escape hatch with the reason.
- Prefer modeling valid states with types over validating booleans scattered through the code.

## Comments

- Write a comment only when the code cannot be followed without it.
- Explain why, not what. Do not narrate the code line by line.
- Keep comments current. Delete comments that describe removed behavior.
- Do not add AI attribution or tool chatter in code comments.

## Testing Conventions

- Test behavior and public contracts, not private implementation details.
- Each test has one clear reason to fail. Use descriptive names that state the expected behavior.
- Tests are deterministic. Control time, randomness, network, and filesystem state.
- Include at least one failure-path test for every new error branch.
- Follow the test framework's conventions and use the project's configured runner.
- Do not weaken or delete a failing test to make a suite pass without a task or incident ID recording why.

## AI-Specific Diff Rules

- Touch only files needed for the task. Do not make drive-by formatting or renames.
- Re-read the diff before presenting it. Remove generated noise, stray debug output, temporary files, and secrets.
- Do not claim a check passed unless it was run. Record the commands and results in the implementation record or test report.
- Call out uncertainty and deviations from the task in the PR description and implementation record.
- Keep commits scoped and messages in Conventional Commits format.
- Follow the AI disclosure style recorded in `defaults/person.md`.
