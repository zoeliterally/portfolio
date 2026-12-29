# Cloud Platform & DevSecOps

## Context

A multi-tenant business application runs on Kubernetes and has to stay available while the platform underneath it changes. Builds, deployments, backups, and access all needed to become stricter without slowing developers down.

## Work

- Built an isolated cluster for CI, with unprivileged BuildKit jobs and network limits.
- Set up short-lived, identity-based access from CI to cloud and cluster.
- Introduced shared pipeline templates for secret scanning, image scanning, and immutable release images.
- Built streaming database backups (dump, compress, encrypt, upload) to locked object storage, without plaintext on disk. For PostgreSQL this is a small Go program in an image without a shell.
- Replaced a large number of scheduled Kubernetes jobs with one lightweight runner per tenant, which cut pod starts and infrastructure state.
- Split web server and application into separate containers and moved the web server to a non-root image without a shell.
- Set up central audit logging and alerting across cloud accounts and Linux servers.
- Rolled changes out in stages, from test tenants to the largest installations.

## Technologies

```text
Kubernetes/GKE · Google Cloud · AWS · OpenTofu · GitLab CI/CD
BuildKit · Trivy · Go · age · S3 Object Lock · Keycloak
CloudNativePG · MariaDB · OpenTelemetry · Nix
```

## Outcome

- CI builds run isolated and without privileged containers.
- Release images are traceable to their source and protected against being overwritten.
- Backups are encrypted before they leave the platform and protected against early deletion.
- Fewer moving parts in the cluster, and faster infrastructure plans.

## Good Conversation Topics

- How to migrate CI and backups on a live platform without a big-bang cutover.
- Which security controls help developers, and which only add friction.
- When a small Go program is easier to operate than a shell script in a large image.

[Back to case studies](README.md)
