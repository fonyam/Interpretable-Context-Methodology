# Git Setup

Git versions workflow assets in a private repository so the client and consultant can track changes.

## Install

1. Install Git for your operating system.
2. Configure your name and email.
3. Authenticate to the private repository host with an SSH key or token stored in the password manager.

## Verify

Run `git --version` and `git clone <private-repo-url>` on a test repository.

## How the Workspace Uses It

Build packages, prompts, configs, and client deliverables live in the private repository. Secrets are never committed.
