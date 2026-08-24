# Security

Rich Tutor uses several layers of security and isolation.

## Application Authentication

Application routes distinguish between:

- unauthenticated users;
- administrators;
- parents;
- students.

## Password Hashing

Passwords are stored as hashes rather than plaintext application credentials.

## Forced Password Rotation

Temporary administrator-issued credentials can be marked for mandatory replacement.

## Network Exposure

Gunicorn is bound to loopback:

    127.0.0.1:5085

Nginx is the public entry point.

## TLS

Public traffic uses HTTPS through:

    tutor.richmackos.com

## Secrets

Production secrets are not intended to be committed to Git.

Server-side `.env` configuration remains on the production host.

GitHub Actions uses repository secrets for deployment credentials.

## CI Secret Scan

The CI workflow performs a basic secret scan before deployment.

The workflow definition itself is excluded from matching its own secret-detection regular expression.

## Persistent Data

The SQLite database is excluded from application source synchronization.

This prevents normal deployments from replacing production educational data.
