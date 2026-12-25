# Git and GitHub CLI Setup

Git tracks code changes. The GitHub CLI handles authentication, repositories, pull requests, and issues from the terminal.

## What It Is

Git is the version control system. `gh` is GitHub's command-line client. The workspace uses both for branches, commits, pull requests, and optional GitHub issue tracking.

## Install

**Ubuntu or Debian:**

```bash
sudo apt-get update
sudo apt-get install -y git gh
```

**macOS:**

```bash
brew install git gh
```

**Other systems:** follow the install instructions at https://git-scm.com/downloads and https://cli.github.com/.

## Verify

```bash
git --version
gh --version
gh auth status
```

If `gh auth status` reports no login, authenticate:

```bash
gh auth login
```

Choose GitHub.com or the enterprise host, HTTPS, and browser or token authentication as appropriate. Confirm the account has access to the project repository.

## How This Workspace Uses It

- Stage 04 creates branches, commits with Conventional Commits, pushes, and opens pull requests.
- Stage 06 reads release tags and repository state.
- Stages 03 and 07 use `gh` or the configured tracker integration when GitHub Issues is the task tracker.
- Every stage that touches the repository checks `git status` first and never commits secrets.
