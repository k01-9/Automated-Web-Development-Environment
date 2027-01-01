# Web Release Security Checklist

Use this checklist before exposing a web application or a new release to users. It complements automated build and syntax checks; it does not replace a security review.

## Secrets and configuration

- [ ] No passwords, API keys, private keys, or tokens are committed to the repository.
- [ ] Production secrets are injected through the deployment environment or a secret manager.
- [ ] Debug mode and verbose error display are disabled in production.
- [ ] Environment-specific configuration is separated from source code.
- [ ] Example configuration files contain placeholders rather than real credentials.

## Input and session handling

- [ ] Server-side validation is applied to all untrusted input.
- [ ] Database queries use parameterized statements or a safe ORM interface.
- [ ] Output is encoded for its HTML, JavaScript, URL, or other rendering context.
- [ ] State-changing requests use CSRF protection where cookie-based sessions are used.
- [ ] Session cookies use Secure and HttpOnly, and an appropriate SameSite policy.
- [ ] Authentication and authorization checks are enforced on the server, not only in the UI.

## Transport and browser protections

- [ ] HTTPS is enforced for the deployed site.
- [ ] HSTS is enabled only after HTTPS is correctly configured across the intended domain.
- [ ] A restrictive Content Security Policy is considered and tested.
- [ ] Clickjacking protection is configured using CSP frame-ancestors or an appropriate header.
- [ ] Unnecessary server banners and directory listings are disabled.

## Dependencies and delivery

- [ ] Dependencies are pinned or constrained and reviewed for known vulnerabilities.
- [ ] The build uses a reproducible dependency installation process.
- [ ] Generated files, local databases, logs, and editor files are excluded from deployment artifacts.
- [ ] Automated tests and language syntax checks pass.
- [ ] The release artifact is traceable to a commit or build identifier.

## Post-release checks

- [ ] The health endpoint returns the expected response.
- [ ] Authentication, authorization, and a representative form submission are tested.
- [ ] Error logs do not expose secrets or personal data.
- [ ] Monitoring and alerting are enabled for availability and elevated error rates.

## Sign-off

Record the release identifier, environment, reviewer, date, and any accepted exceptions. Every unchecked item should be either resolved or explicitly documented with an owner and a follow-up date.
