# Architecture

## Production System

![Production Architecture](diagrams/system-architecture.svg)

Rich Tutor is deployed as a containerized Flask application.

The primary production request path is:

    Browser
       ↓
    tutor.richmackos.com
       ↓
    Route 53
       ↓
    Nginx
       ↓
    127.0.0.1:5085
       ↓
    Gunicorn
       ↓
    Flask
       ↓
    SQLite

## Web Layer

Nginx provides the public-facing reverse proxy.

The Flask/Gunicorn service is intentionally bound to:

    127.0.0.1:5085

rather than directly exposing the application server to the Internet.

## Application Layer

Gunicorn runs the Flask application inside Docker.

This separates:

- public HTTP infrastructure
- application runtime
- persistent application state

## Persistence

SQLite lives in a persistent host bind mount:

    /home/ubuntu/rich-tutor/data

Production database:

    /home/ubuntu/rich-tutor/data/rich_tutor.db

The database is therefore not stored solely inside the disposable Docker container.

A container can be rebuilt without intentionally destroying student records.

## Health Monitoring

Rich Tutor exposes:

    /health

A successful response resembles:

    {"app":"Rich Tutor","status":"ok"}

The endpoint is used by:

1. Docker health checks.
2. `richdeploy`.
3. GitHub Actions.
4. Public post-deployment verification.

This creates multiple layers of deployment verification.

---

## Rendered Architecture Diagrams

### Production Architecture

![Production Architecture](diagrams/system-architecture.svg)

### Learning Engine

![Learning Engine](diagrams/learning-engine.svg)

### Account and Family Architecture

![Account Model](diagrams/account-model.svg)

### CI/CD Pipeline

![CI/CD Pipeline](diagrams/cicd.svg)

The D2 source files for each diagram are stored beside the rendered SVGs so
the architecture remains editable and version-controlled.
