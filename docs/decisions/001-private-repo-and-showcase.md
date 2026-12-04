# ADR 001: Private repo + public showcase

- Status: accepted
- Date: 2026-11-27

## Context

The project is a portfolio piece for job hunting, but it is also meant to become a public application with a possible Pro plan.

## Decision

We choose a private code repository plus a public showcase repository containing the README, screenshots, architecture overview, ADRs and a link to the application. We can also grant recruiters temporary read access for an interview.

## Alternatives

- **Private repo only**: rejected, because in its early phase Studcount is also a portfolio project, and with a private repo recruiters would not be able to look at it before an interview.
- **Public repo**: rejected, because for now we treat Studcount as a learning project, but in the long run as a full-fledged application that we may be able to monetize.

## Consequences

- We keep the option to monetize the product in the future (a public repo could be switched to private later, but existing forks could not be taken back).
- Protection of `main` is not enforced in a private repo on a free GitHub account. Branch protection and rulesets for private repos require GitHub Pro. Without it they can be configured, but nothing will block a push. For now, we rely on a local pre-push hook.
- GitHub Actions minutes are limited. A private repo gets 2,000 free minutes per month, while a public one has no limit. With Playwright e2e tests (week 19), caching and running only the changed packages become important.
- We lose the ability to quickly show the whole codebase and commit history during an interview.
- The showcase has to be kept in sync.. ADRs and the README can drift apart from the private repo. A CI job syncs them to the showcase repo on every merge to main.

When we revisit: when we decide whether the product is mature enough to monetize.
