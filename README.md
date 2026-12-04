<div align="center">

# 🧱 Studcount

**Track your brick sets, piece by piece.**

Search a set, add it to your collection, and count the parts you own, down to every color variant.

[![Status](https://img.shields.io/badge/status-under%20construction-orange)](#-status)
[![Staging](https://img.shields.io/badge/staging-live-brightgreen)](https://studcountweb-staging.up.railway.app/)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?logo=turborepo&logoColor=white)

[**Live staging →**](https://studcountweb-staging.up.railway.app/)

</div>

---

## ✨ What is Studcount?

Studcount is a web app for brick collectors who want to know exactly what they have and what is missing.
It is built on top of the [Rebrickable API](https://rebrickable.com/api/) catalog.

> *A **stud** is the little bump on top of a brick. **Count** is what you do with them.*

**MVP scope**

- 🔐 User account
- 🔎 Set search
- ➕ Add sets to your collection, including multiple copies of the same set
- 📋 Set inventory with owned/required counters per part **and color**, for example `3001 Red: 2/4`
- 📈 Completion progress in %, with spare parts excluded

## 🚧 Status

**Week 1 of 24.** The infrastructure is in place: monorepo, CI and automatic deploys to staging on every merge to `main`.
The UI is coming next. The roadmap is below.

## 🏗️ Architecture

```
studcount/
├── apps/
│   ├── web      → Next.js (App Router) + Tailwind
│   └── api      → Node.js + Express 5            (planned)
└── packages/
    ├── shared   → Zod schemas + types: the API contract
    └── ui       → mini design system + Storybook  (planned)
```

**Front first, on a contract.** The API contract lives in `packages/shared` as Zod schemas, shared by `web` and `api`.
Until the backend exists, the frontend runs on [MSW](https://mswjs.io/) mocks that follow the same schemas.
Changing the contract breaks type-checking in every affected place in a single PR.

## 🧰 Stack

| Area | Tech |
|---|---|
| Monorepo | pnpm workspaces, Turborepo |
| Frontend | Next.js (App Router), React, TypeScript, Tailwind |
| State & forms | TanStack Query, React Hook Form + Zod |
| Backend *(planned)* | Node.js, Express 5, pino |
| Database *(planned)* | PostgreSQL, Drizzle ORM |
| Auth *(planned)* | Better Auth (email + password, DB sessions) |
| Testing | Vitest, React Testing Library, MSW, Supertest, Playwright |
| CI/CD | GitHub Actions, Docker, Railway |
| Security | gitleaks (pre-commit + CI), Dependabot, Conventional Commits |

## 🗺️ Roadmap

- [x] Monorepo, tooling, CI, automatic staging deploys
- [ ] Layout, navigation, static views (mobile-first)
- [ ] API contract (Zod) + demo mode on MSW
- [ ] Search with debounce and race-condition handling
- [ ] Inventory counters, filters, optimistic updates
- [ ] Design system + test suite
- [ ] Express API, PostgreSQL, Drizzle
- [ ] Auth, Rebrickable integration with rate limiting
- [ ] E2E tests, production deploy

## 📐 Architecture Decision Records

The code lives in a private repository. The reasoning behind it lives here.

| # | Decision |
|---|---|
| 000 | [Monorepo with Turborepo](docs/decisions/000-monorepo-turborepo.md) |
| 001 | [Private code repository + public showcase](docs/decisions/001-private-repo-and-showcase.md) |
| 002 | [Hosting](docs/decisions/002-hosting.md) |

---

<sub>LEGO® is a trademark of the LEGO Group, which does not sponsor, authorize or endorse this project. Studcount is an independent project. Catalog data comes from [Rebrickable](https://rebrickable.com/).</sub>