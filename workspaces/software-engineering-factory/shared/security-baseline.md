# Security Baseline

Minimum security expectations for every project. Apply the relevant items and record any that are not applicable with a reason.

## OWASP Baseline

- **Input validation:** validate all untrusted input at trust boundaries. Prefer allow-lists and typed parsing. Reject invalid input rather than repairing it silently.
- **Output encoding:** encode or parameterize output by context to prevent injection. Use parameterized queries for all database access.
- **Authentication:** use established libraries or providers. Support strong password or token handling, session expiry, and safe recovery flows.
- **Authorization:** check access on the server for every protected action. Do not rely on hidden UI or client checks.
- **Session management:** use secure, HTTP-only cookies where cookies apply; rotate session IDs on login; invalidate on logout.
- **Access control:** default deny. Use least privilege for users, services, tokens, and database roles.
- **Cryptography:** use standard algorithms and libraries. Do not invent crypto. Store passwords only with a modern adaptive hash.
- **Logging and errors:** never log secrets, tokens, or sensitive personal data. Return generic errors to users and keep details in server logs.

## Secrets

- Never commit secrets, credentials, or private keys. Add secret files such as `.env` to `.gitignore`.
- Store secrets in the secret manager or local environment, not in source or plaintext config.
- Rotate a secret immediately if it is exposed. Treat a committed secret as compromised even if the commit is later removed.
- Use least-privilege tokens with the shortest practical lifetime.

## Dependency Hygiene

- Commit lockfiles and pin production dependencies.
- Remove unused dependencies and check new ones for maintenance, license, and known vulnerabilities.
- Run dependency audit or vulnerability scanning in CI where the stack supports it.
- Patch vulnerable dependencies on the schedule defined by the escalation policy.

## Static Analysis and SAST

- Run the project linter, formatter check, type checker, and available static analysis in CI and before merge.
- Add a security analyzer or SAST tool for the stack when one is available and practical.
- Treat high-confidence security findings as blocking. Record accepted low-risk exceptions with a reason and review date.

## Encryption and Data Protection

- Encrypt data in transit with TLS. Encrypt sensitive data at rest using the platform's standard mechanism.
- Collect only the data the task needs. Do not copy production data into test environments without anonymization.
- Define retention and deletion for personal or sensitive data.

## Deployment Security

- Use separate environments and credentials for development, staging, and production.
- Apply the principle of least privilege to CI/CD identities and runtime roles.
- Keep container images minimal and pinned. Do not run as root unless required.
- Production deployment requires explicit human approval under `agent-escalation-policy.md`.
- Keep rollback paths available and documented in the deployment record.

## Patch SLAs

Severity definitions and patch SLA clocks are owned by `agent-escalation-policy.md`. Apply them when triaging security findings and incidents.
