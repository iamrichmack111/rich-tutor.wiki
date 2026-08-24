# Production Operations

## Application Directory

    /home/ubuntu/rich-tutor

## Deployment

From an authorized development machine:

    ssh richserver 'richdeploy tutor'

Normal releases are deployed automatically by GitHub Actions after `git push`.

## Container Status

    cd /home/ubuntu/rich-tutor
    docker compose ps

## Logs

    docker compose logs --tail=150 rich-tutor

## Local Health

    curl -fsS http://127.0.0.1:5085/health

## Public Health

    curl -fsS https://tutor.richmackos.com/health

## Database

Persistent database:

    /home/ubuntu/rich-tutor/data/rich_tutor.db

## Backups

Deployment infrastructure maintains a backup directory:

    /home/ubuntu/rich-tutor/backups

SQLite should be treated as persistent production state and excluded from source synchronization.

## Production Boundaries

The following are infrastructure/bootstrap concerns rather than normal application-release operations:

- Route 53
- Nginx virtual host creation
- Certbot
- TLS provisioning

Normal releases should not recreate these resources.
