# ADR 000: Monorepo with pnpm workspaces and Turborepo

- Status: accepted
- Date: 2026-11-26

## Context

We need to decide how to manage the Studcount codebase, which consists of several packages:

- apps: `web` (frontend, Next.js), `api` (backend, Node + Express, from week 11),
- packages: `shared` (code shared by FE and BE, e.g. API contracts), `ui` (design system), `eslint-config`.

The strongest argument for a monorepo in Studcount is the Zod contract in `shared`: a change to the schema, the frontend and the API ships in a single PR, without publishing a package version and without version drift.

## Decision

We choose Turborepo because it is lightweight, has task caching and adds almost no boilerplate (it builds on top of pnpm workspaces). For now it makes no sense to adopt Nx, which would add more boilerplate without real benefits. It would pay off if we managed a larger number of interdependent packages or had more developers on the project.

We keep `.env.example` per application: each app loads its env from its own directory, and `web` should not know the API secrets at all.

## Alternatives

- **Nx**: too much boilerplate without real wins in such a small monorepo (1 dev).
- **Plain pnpm workspaces**: no task caching and no remote cache in CI.
- **Polyrepo**: a change in any package requires a separate release and installing the new version in every consuming package.

## Consequences

What we gain:

- lightweight setup, minimal boilerplate and few config files,
- task caching locally and in CI.

What we lose / accept:

- a single lockfile, so a dependency update touches all packages,
- the cache is only as good as the `inputs`, `outputs` and `env` declarations in `turbo.json`; misconfigured ones return stale results from the cache,
- in CI we have to deliberately build only the changed packages (`--filter`).

When we revisit: CI is slow despite caching, we need generators or enforced module boundaries, the team grows.
