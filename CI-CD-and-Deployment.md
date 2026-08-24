# CI/CD and Deployment

![CI/CD Pipeline](diagrams/cicd.svg)

Rich Tutor uses GitHub Actions for production deployment.

## Developer Workflow

Normal development follows:

    edit
      ↓
    git add
      ↓
    git commit
      ↓
    git push

A push to the production branch triggers CI/CD.

## Validation

The workflow performs validation before production deployment.

The pipeline includes:

- repository checkout;
- Python environment setup;
- dependency installation;
- Python syntax validation;
- basic secret scanning;
- Docker build.

Deployment does not proceed if validation fails.

## Deployment

GitHub Actions establishes an SSH connection to the production Lightsail host.

Application source is synchronized while production state such as `.env` and SQLite data remains server-side.

The workflow invokes:

    richdeploy tutor

## richdeploy

`richdeploy tutor` provides the server-side deployment contract.

Its responsibilities include:

- locating `/home/ubuntu/rich-tutor`;
- checking production configuration;
- preserving persistent data;
- backing up SQLite;
- correcting persistent-directory permissions;
- validating Python;
- rebuilding Docker;
- recreating the service;
- polling the health endpoint;
- failing deployment when readiness fails.

## Public Verification

A successful local health check is followed by public verification against:

    https://tutor.richmackos.com/health

This verifies more than the Flask process.

It exercises the public path through DNS, TLS, Nginx and the application.
