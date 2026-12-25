# VS Code Setup

VS Code is the main human editing surface for reviewing and editing stage outputs and code diffs.

## What It Is

Visual Studio Code is a cross-platform code editor. In this workspace it is where the human reviews artifacts, edits outputs between stages, and inspects diffs.

## Install

Download from https://code.visualstudio.com/ and install for your platform.

On Ubuntu or Debian, the downloaded `.deb` file can be installed with:

```bash
sudo apt install ./code_*.deb
```

On macOS, open the downloaded archive and move Visual Studio Code to Applications. Optionally install the `code` command from the Command Palette action "Shell Command: Install 'code' command in PATH".

## Verify

```bash
code --version
```

Expected: a version line and commit hash. Opening the workspace with `code .` should show the folder tree.

## Recommended Extensions

Install extensions for the project's language, linter, formatter, and test runner. Common examples:

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension ms-python.python
code --install-extension golang.go
```

Install only the extensions that match the project stack.

## How This Workspace Uses It

- Edit files in `stages/*/output/` between stages. The next stage reads your edits.
- Review branches and pull request diffs before approving a merge.
- Confirm `.vscode/` settings do not contain secrets or machine-specific absolute paths.
