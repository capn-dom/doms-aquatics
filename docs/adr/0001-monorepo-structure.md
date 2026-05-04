# ADR-0001: Use a Monorepo for Backend and Frontend

- **Status:** Accepted
- **Date:** 2026-05-03
- **Deciders:** Dominic Di Modugno

## Context

Dom's Aquatics consists of two distinct deployable applications:

1. A **Symfony 7 REST API** (backend) that handles business logic, persistence, payments, and integrations.
2. A **Nuxt 3 web application** (frontend) that consumes the API and renders the storefront.

These could live in either:

- **Option A:** A single Git repository with `backend/` and `frontend/` folders (monorepo).
- **Option B:** Two separate Git repositories (`doms-aquatics-api` and `doms-aquatics-web`).

A decision was needed before any application code was written.

## Decision

We will use a **single monorepo** containing both `backend/` and `frontend/` as top-level folders.

## Rationale

### Why monorepo

- **Single source of truth.** API contract changes and frontend updates can be committed atomically in one PR, eliminating "which repo is ahead?" confusion.
- **Easier onboarding.** A single `git clone` and `docker compose up` brings up the entire system. Lower friction for portfolio reviewers.
- **Shared tooling.** One CI configuration, one issue tracker, one set of GitHub Actions, one CHANGELOG.
- **Shared documentation.** ADRs, domain models, and runbooks live alongside the code they describe.
- **Industry-aligned.** Many modern teams (Vercel, Stripe, Shopify, Google) use monorepos for related services.

### Why not multi-repo

- **Coordination overhead.** Cross-cutting changes require synchronized PRs across two repositories.
- **Versioning friction.** Need to keep API and frontend versions in sync manually.
- **Reviewer fatigue.** Portfolio readers must navigate two repos to understand the system.

### When we would reconsider

This decision should be revisited if any of the following become true:

- The frontend and backend are owned by separate teams with different release cadences.
- The repository grows large enough that clone times or CI durations become problematic (typically >1GB or >10min CI).
- A third deployable component (e.g., a mobile app) joins, and a clearer separation of concerns is needed.

## Consequences

### Positive

- Single PR can change API and frontend together, kept in lockstep.
- Simpler local development setup.
- One README, one issue tracker, one place to look.

### Negative

- CI must be configured to run only the relevant test suite when only one side changes (path filtering in GitHub Actions).
- Tooling must be careful to scope to the correct subdirectory (e.g., `npm install` runs in `frontend/`, `composer install` runs in `backend/`).
- Cannot grant repository access to one side only; collaborators see everything.

## References

- [Monorepo.tools](https://monorepo.tools/)
- [Why Google Stores Billions of Lines of Code in a Single Repository (CACM, 2016)](https://cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/)
- [Nx Documentation](https://nx.dev/)