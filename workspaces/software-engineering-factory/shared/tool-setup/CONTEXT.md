# Tool Setup Guides

Baseline setup guides for tools used by every project in this workspace. Stack-specific guides are written by Stage 01 at run time to `stages/01-requirements/output/tool-setup/`.

## Baseline Tools

| Tool | Guide | Why It Is Needed |
|------|-------|------------------|
| Docker | `docker-setup.md` | Container runtime for local builds, tests, and parity with deployment |
| Podman | `podman-setup.md` | Rootless container runtime alternative for local builds, tests, and parity with deployment |
| Git and GitHub CLI | `github-setup.md` | Repository, branches, commits, pull requests, and tracker or issue access on GitHub |
| VS Code | `vscode-setup.md` | Primary human editing and diff review surface |
| OpenCode | `opencode-setup.md` | Agent CLI that runs this workspace |

## Stack-Specific Tools

Stage 01 writes one guide per project-specific tool to `stages/01-requirements/output/tool-setup/<tool-name>.md` using `stages/01-requirements/references/tool-setup-guide-format.md`.

Typical stack-specific tool categories:

- Language runtime and version manager
- Package manager
- Linter and formatter
- Test runner
- Browser automation runtime
- Cloud provider CLI
- CI/CD CLI
- Task tracker CLI or API access
- Observability CLI or dashboard access
- Secret manager CLI or access

## Rules

- One guide per tool. If a tool has a baseline guide here, do not write a duplicate stack-specific guide.
- Every stage verifies that required tools and access are present before work starts.
- If a required tool is missing, stop and give the human the install pointer.
- Every guide covers what the tool is, install steps, a verification command, and how the workspace uses it.
