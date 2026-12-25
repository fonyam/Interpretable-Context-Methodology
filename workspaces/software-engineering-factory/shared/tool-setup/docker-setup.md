# Docker Setup

Docker runs project containers, test dependencies, and local builds in the same environment shape as deployment.

## What It Is

Docker is a container runtime. This workspace may use it for local databases, build environments, integration tests, and container images.

## Install

**Ubuntu or Debian:**

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
```

Log out and back in after adding the user to the docker group, or run commands with `sudo`.

**macOS:**

Install Docker Desktop from https://www.docker.com/products/docker-desktop/ and start it once.

## Verify

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Expected: version output and the hello-world container prints a success message. If permissions fail on Linux, confirm the user is in the docker group and the session was restarted.

## How This Workspace Uses It

- Local dependencies and test services run through Docker Compose when the project stack requires them.
- Build and integration checks may run inside containers.
- Deployment images follow the security baseline: minimal base images, pinned versions, non-root users where possible.
- Stages that need containers verify Docker before starting.
