# Jenkins Web Deployment Operations Guide

This guide describes the operational flow for a GitHub–Jenkins–Apache web deployment. Adapt job names, paths, and service commands to the actual Red Hat host configuration.

## Pipeline stages

1. **Checkout** – retrieve the selected repository revision from Git.
2. **Validate** – check required files and run available syntax or unit checks.
3. **Package** – prepare the website artifact from the workspace.
4. **Deploy** – publish the artifact to the configured Apache document root.
5. **Verify** – confirm that Apache is active and the expected page is served.

## Suggested validation commands

```bash
git status --short
find Website -type f -maxdepth 3
```

For PHP projects, validate changed PHP files with:

```bash
php -l path/to/file.php
```

Run language-specific checks only when the corresponding runtime is installed on the Jenkins agent.

## Deployment safeguards

- Use a dedicated Jenkins service account with only the permissions needed for deployment.
- Keep credentials in Jenkins Credentials, not in the Jenkinsfile or repository.
- Deploy a known Git revision and retain the previous working artifact.
- Avoid running the web server as the Jenkins user.
- Make the deployment step fail when file copying or service verification fails.

## Post-deployment verification

```bash
sudo systemctl is-active httpd
curl -fsS http://localhost/
```

If the service is unavailable, inspect the Jenkins console output and Apache logs before retrying. On Red Hat systems, common log locations include `/var/log/httpd/error_log` and `/var/log/httpd/access_log`.

## Recovery

Restore the previous artifact, verify ownership and permissions, and check the Apache service again. Record the failed revision and the relevant error output so the issue can be reproduced.
