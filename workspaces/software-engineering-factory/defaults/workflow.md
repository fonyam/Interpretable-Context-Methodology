# Default Workflow

Starting tool and service preferences for a new project. Stage 01 confirms or overrides each value and writes the chosen values into the project requirements document.

| Field | Default |
|-------|---------|
| Git host | {{DEFAULT_GIT_HOST}} |
| Task tracker | {{DEFAULT_TASK_TRACKER}} |
| Observability tool | {{DEFAULT_OBSERVABILITY_TOOL}} |
| Secret manager | {{DEFAULT_SECRET_MANAGER}} |
| Cloud provider or hosting platform | {{DEFAULT_CLOUD_PROVIDER}} |
| CI/CD platform | {{DEFAULT_CI_CD_PLATFORM}} |
| Deploy environments | {{DEFAULT_DEPLOY_ENVIRONMENTS}} |

## How Stage 01 Uses This

1. Read this file as the starting proposal.
2. Ask the user whether each value fits the project.
3. Record the final value in the requirements document under Project Config.
4. Do not edit this defaults file during a project run.
