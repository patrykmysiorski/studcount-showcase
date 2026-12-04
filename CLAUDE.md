# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## What this repository is

The **public showcase** for Studcount, a web app for tracking brick sets and the parts owned per part + color, built on the Rebrickable API catalog. The application code lives in a separate **private** repository. This repo contains only documentation: `README.md` and Architecture Decision Records in `docs/decisions/`. There is no code, build, lint or test tooling here.

The private repo is the source of truth for ADRs. A CI job syncing `docs/decisions/` from the private repo on every merge to `main` is **planned**; until it exists, ADRs are copied manually. Once it exists, edits to ADRs made only here will be overwritten.

## Rules

- Never use the word "LEGO" in names, titles, repo/package names or headings. Descriptive use only, with the ® trademark disclaimer.
- This repo is public: no secrets, no internal IDs (e.g. Railway project/service IDs), no links to the private repository.
- The README must reflect the real state of the project. Mark anything not built yet as planned. Never present a plan or an idea as implemented.
- ADR content is authored by the owner in the private repo. Here, only fix links, formatting and the README index. For English mistakes, point them out (mistake → correct version) instead of rewriting.
- Keep the README footer: LEGO® trademark disclaimer and Rebrickable attribution.
- Writing style: plain, concise English.

## Content structure

- `README.md`: pitch, MVP scope, status ("Week N of 24"), architecture sketch, stack table, roadmap checklist, ADR index table.
- `docs/decisions/NNN-kebab-title.md`: ADRs numbered from `000`. Shape: `# ADR NNN: Title`, `Status` and `Date` (ISO), then `## Context`, `## Decision`, `## Alternatives`, `## Consequences`, and a closing "When we revisit:" line.

When an ADR is added, add a row to the ADR table in `README.md` with a link to the exact file. Keep links and file paths consistent.

## Project context (for keeping the docs accurate)

- Monorepo (pnpm workspaces + Turborepo): `apps/web` (Next.js), `apps/api` (Express, planned), `packages/shared` (Zod schemas = the API contract), `packages/ui` (design system, planned).
- Front first, on a contract: the frontend runs on MSW mocks that follow the `shared` schemas until the backend exists.
- Staging: https://studcountweb-staging.up.railway.app/ (Railway, no payment method, hard cost cap by design), auto-deployed on every merge to `main` in the private repo.
- When updating the README status or roadmap, keep it consistent with the ADRs.