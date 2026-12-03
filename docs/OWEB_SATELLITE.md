# Issuing Treasury — OWeb constellation hosting (Vercel)

Stripe’s Issuing + Treasury sample apps in this repository are hosted on the **One Web LLC** Vercel team (`oweb`), following the same deployment pattern as other constellation satellites (for example `cube-oweb`, `airbyte-oweb`).

This document covers **hosting and release**. Full OneID / Supabase satellite identity is **not** implemented yet — these apps use **NextAuth** and a local Prisma database as in the upstream Stripe sample.

Canonical OWeb contracts (control plane):

- [SATELLITE_ONBOARDING_KIT.md](https://github.com/OneWeb-LLC/oweb/blob/main/docs/SATELLITE_ONBOARDING_KIT.md)
- [SATELLITE_AUTH_RETURN.md](https://github.com/OneWeb-LLC/oweb/blob/main/docs/SATELLITE_AUTH_RETURN.md)

## Production target

| Field | Value |
|---|---|
| Vercel team | `oweb` (One Web LLC) |
| Project | `issuing-treasury-oweb` |
| GitHub | `OneWeb-LLC/issuing-treasury` |
| Root directory | `_base` (BaaS demo; see also `embedded-finance`, `expense-management`) |
| Framework | Next.js |

## Monorepo layout on Vercel

Point the Vercel project **Root Directory** at the app you want to ship:

| Directory | Product |
|---|---|
| `_base` | Multi-region BaaS platform demo |
| `embedded-finance` | Issuing + Treasury for embedded finance |
| `expense-management` | Pre-funded commercial cards |

Each app has its own `package.json` and `vercel-build` script (`prisma generate && prisma migrate deploy && next build`).

## Required environment (Production + Preview)

Copy from the app’s `.env.example` (for `_base`, see `_base/.env.example`). **One OS / constellation keys** are synced from the main `oweb` Vercel project (same set as `locus-oweb`, `docuseal-oweb`): `SUPABASE_*`, `NEXT_PUBLIC_SUPABASE_*`, `NEXT_PUBLIC_OWEB_*`, `OWEB_BUILD_HEAP_MB`.

| Variable | Purpose |
|---|---|
| `POSTGRES_URL` / `DATABASE_URL` | Prisma (use Vercel Postgres or another hosted Postgres) |
| `NEXTAUTH_SECRET` | Session encryption (`openssl rand -base64 32`) |
| `NEXTAUTH_URL` | Public origin, e.g. `https://issuing-treasury-oweb.vercel.app` |
| `CONNECT_ONBOARDING_REDIRECT_URL` | Same as `NEXTAUTH_URL` after Connect onboarding |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY_*` | Stripe test/live publishable keys (region keys for `_base`) |
| `STRIPE_SECRET_KEY_*` | Matching secret keys |

Optional: `NEXT_PUBLIC_DEMO_MODE=true` for demo shortcuts.

## Deploy

1. Connect `OneWeb-LLC/issuing-treasury` to a Vercel project on team **oweb**.
2. Set **Root Directory** to `_base` (or another app folder).
3. Production branch: `main`.
4. Add the environment variables above.
5. Push to `main` (or merge a PR) to trigger production.

## App Store / OneID (later)

To appear in the OWeb App Store with SSO (`launch={app_id}`), this product must follow the onboarding kit: shared Supabase Auth, `/sso` redeem, `POST /api/v1/oneid/activate`, and registration in OWeb `ecosystem-apps.ts`. That is separate from Vercel hosting on the oweb team.

## Related Stripe docs

- [Sample app on Vercel](https://stripe.com/docs/baas/start-integration/sample-app)
- Repository README under `_base/`, `embedded-finance/`, `expense-management/`