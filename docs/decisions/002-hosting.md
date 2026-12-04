# ADR 002: Hosting for staging

- Status: accepted
- Date: 2026-12-02

## Context

We need a staging environment with HTTPS starting in week 1, deployed automatically from the Docker image of `apps/web` on every merge to `main`. Later (week 11+) `apps/api` and Postgres will join it. The host should be in the EU (GDPR). We want zero risk of unexpected costs, for example from a DDoS attack, and we have little ops experience. Prices checked on 2026-12-02.

## Decision

We use the Railway Free plan without a payment method and deploy our own Docker image of `apps/web`. For now it is enough, and without a payment method there is no way to receive a bill.

## Alternatives

- **Railway Hobby**: rejected. Billing is usage-based, and although Railway allows setting a hard limit, it does not guarantee that costs stay below it.
- **Hetzner VPS + Caddy**: rejected for now. A fixed price, but I would be responsible for ops (SSH, firewall, updates, backups), which is too much for a staging demo app at this stage. We'll come back to it in week 11 or 20.
- **Render Free**: rejected. About 1 minute of cold start, and the free Postgres is deleted after 30 days.
- **Vercel Hobby**: rejected. It builds the app its own way, so our Docker image is not used, and Hobby is for non-commercial use only.

## Consequences

- We gain zero risk of unexpected costs. The worst case is downtime until the next billing cycle, never a bill.
- We deploy our own Docker image, so staging runs the same image as local development (dev/prod parity).
- We accept the Free plan limits: 0.5 GB RAM per service and a $1 monthly credit. The credit lasts only if the service sleeps when idle, so Serverless is enabled and `NEXT_TELEMETRY_DISABLED=1` is set (Next.js telemetry keeps the service awake). The cost is a cold start after sleeping.
- If 0.5 GB RAM is not enough, the fallback is `output: "standalone"` in Next.js (smaller image and lower memory use).
- The 30-day trial ends in early January 2027. Then we switch to the Free plan and redeploy.
- Config is injected by Railway as separate env vars. The repo has only `.env.example`, never `.env.staging` or `.env.prod`.
- The image is built once in CI and tagged with the commit SHA. A release (image + config) is immutable, and the same image can later be promoted to production with different env vars.
- Logs: apps write JSON to stdout and Railway collects them in its dashboard.
- Platform-specific config lives only in the Railway service settings and in the deploy step of the CI workflow, so switching hosts means changing those two places.
- The database host is decided in week 11.

When we revisit: week 11 (`apps/api` + Postgres), or when we decide to monetize the product.
