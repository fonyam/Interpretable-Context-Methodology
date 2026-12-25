# Default Stack

Starting stack preferences for a new project. Stage 01 confirms or overrides each value and writes the chosen values into the project requirements document.

| Field | Default |
|-------|---------|
| Language | {{DEFAULT_LANGUAGE}} |
| Framework | {{DEFAULT_FRAMEWORK}} |
| Package manager | {{DEFAULT_PACKAGE_MANAGER}} |
| Database | {{DEFAULT_DATABASE}} |
| Test framework | {{DEFAULT_TEST_FRAMEWORK}} |
| Linter and formatter | {{DEFAULT_LINTER_FORMATTER}} |
| Architecture style | {{DEFAULT_ARCHITECTURE_STYLE}} |
| Default branch | {{DEFAULT_BASE_BRANCH}} |
| Container runtime | {{DEFAULT_CONTAINER_RUNTIME}} |

## How Stage 01 Uses This

1. Read this file as the starting proposal.
2. Ask the user whether each value fits the project.
3. Record the final value in the requirements document under Project Config.
4. Do not edit this defaults file during a project run.
