# Security Guide

## Best Practices

### Access Control
- Implement **role-based access control (RBAC)** using guards and decorators.
- Use **JWT or OAuth2** authentication and refresh tokens with short lifetimes.

### Input Validation & Sanitization
- Use `class-validator` and `class-transformer` (or similar) to validate and sanitize all incoming data.
- Sanitize inputs to prevent SQL injection, NoSQL injection, and cross‑site scripting (XSS).

### Configuration & Secrets Management
- Store secrets in environment variables or a secret manager; **never hard‑code credentials** in the codebase.
- Rotate keys regularly and restrict access on a need‑to‑know basis.

### Secure Coding Practices
- Use parameterized queries and ORM methods to avoid injection vulnerabilities.
- Avoid using `eval` or executing untrusted code.

### Dependencies & Packages
- Keep dependencies up to date and remove unused packages.
- Run vulnerability scanners (e.g., `npm audit`) and address reported issues.

### Logging & Monitoring
- Log authentication attempts, errors and suspicious activities.
- Monitor logs and set up alerts for unusual patterns.

### Database Security
- Apply the principle of least privilege: grant the minimal permissions required to database accounts.
- Use encryption at rest and in transit for sensitive data.

### Deployment & Infrastructure
- Enforce HTTPS and secure headers (e.g., with the `helmet` middleware).
- Harden server configuration (firewall rules, disable unused ports).

### Testing & Audits
- Perform regular security testing, including penetration tests and automated scans.
- Review code for security issues during pull requests.

### Incident Response
- Maintain an incident response plan outlining steps to detect, contain, and recover from security breaches.
- Keep backups and logs to help with forensics.

## Common Security Pitfalls
- **Hardcoding secrets** in the repository (e.g., API keys, database credentials).
- **Insufficient input validation**, allowing injection attacks or storing untrusted data directly.
- **Exposing detailed error messages or stack traces** to users, which can reveal implementation details.
- **Misconfigured CORS** or overly broad access control, allowing cross‑origin requests from any domain.
- **Using outdated dependencies** or unpatched packages with known vulnerabilities.
- **Lack of rate limiting** and brute‑force protection on authentication endpoints.
- **Not encrypting sensitive data** (passwords, tokens) at rest or in transit.
