# GitHub And Actions

## Existing GitHub Context

Known GitHub identity:

    https://github.com/PlagueDoctorgeneral

Existing known repo:

    PlagueDr-ProxySuite

GitHub Actions are already part of the founder's world.

## Recommended WP Studio Repo Names

Possible repo names:

- wp-studio
- cured-studio
- cured-wp-studio

Possible URL:

    https://github.com/PlagueDoctorgeneral/wp-studio

## What GitHub Is For

GitHub should be used for:

- storing project code
- tracking changes
- protecting against accidental loss
- running automated checks
- managing issues/tasks
- documenting decisions
- building releases later

GitHub should not be used for:

- secrets
- Safety Vault snapshots
- database dumps
- customer files
- .env files
- wp-config.php
- production credentials

## What GitHub Actions Is For

Early Actions should handle:

- frontend build checks
- TypeScript checks
- linting
- tests
- dependency audits
- security scans

Early Actions should not deploy to production.

Production deploy logic should eventually stay inside WP Studio's controlled deploy manager.

## Starter GitHub Action

Create later:

    .github/workflows/frontend-ci.yml

Suggested workflow:

    name: Frontend CI

    on:
      push:
        branches: [ main ]
      pull_request:
        branches: [ main ]

    permissions:
      contents: read

    jobs:
      build:
        runs-on: ubuntu-latest

        defaults:
          run:
            working-directory: apps/web

        steps:
          - uses: actions/checkout@v4

          - uses: actions/setup-node@v4
            with:
              node-version: 22
              cache: npm
              cache-dependency-path: apps/web/package-lock.json

          - run: npm ci
          - run: npm run typecheck --if-present
          - run: npm run lint --if-present
          - run: npm run build

## GitHub Security Rules

- Do not store secrets in the repo.
- Do not echo secrets in logs.
- Do not run untrusted scripts with secrets.
- Do not allow pull requests from forks to access deployment secrets.
- Do not deploy production from early CI workflows.
- Do not store Safety Vault snapshots in GitHub.
- Do not store database dumps in GitHub.
- Do not store wp-config.php in GitHub.

## Project Rule

GitHub Actions can build and test WP Studio.

WP Studio itself controls WordPress staging/deploy safety.

Do not let a generic CI workflow become a backdoor into customer sites.
