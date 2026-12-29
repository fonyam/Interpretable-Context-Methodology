# Podman Setup

Podman runs project containers, test dependencies, and local builds without a background daemon.

## What It Is

Podman is a container runtime that can run rootless containers. This workspace may use it for local databases, build environments, integration tests, and container images. Podman provides a Docker-compatible CLI; use `podman` in place of `docker`, and `podman compose` or `podman-compose` where the project uses Compose.

## Install

**Ubuntu or Debian:**

```bash
sudo apt-get update
sudo apt-get install -y podman podman-compose
```

**macOS:**

```bash
brew install podman podman-compose
podman machine init
podman machine start
```

**Other systems:** follow the install instructions at https://podman.io/docs/installation.

## Verify

```bash
podman --version
podman compose version
podman run --rm hello-world
```

Expected: version output and the hello-world container prints a success message. On macOS, confirm the Podman machine is running with `podman machine list`. If permissions fail on Linux, check the rootless Podman setup and user namespaces for the distribution.

## How This Workspace Uses It

- Local dependencies and test services run through Podman Compose when the project stack requires containers.
- Build and integration checks may run inside containers.
- Deployment images follow the security baseline: minimal base images, pinned versions, non-root users where possible.
- Stages that need containers verify Podman before starting.
