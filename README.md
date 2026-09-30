# landing-pages- (Frontdesk)

A self-contained link-in-bio and mini-website product for businesses, built with Next.js and its own SQLite database.

## What it is

Frontdesk (package name `frontdesk`) lets a business sign up, build a public page (links, showcase items, gallery, hours, testimonials, contact form) and see the leads and visitor stats it produces in a dashboard. It has its own sign-in, teams, plans and limits, and needs no outside service. It is not connected to the Gulf Coast Radar stack.

## How it works

- Stack: Next.js 16, React 19, Tailwind 4, `qrcode`. Source is under `src/`.
- Storage: SQLite through Node's built-in `node:sqlite` (`src/lib/db.ts`). Tables include teams, users, sites, links, items, leads, events, testimonials, media, sessions and schema_migrations. Uploads are stored in the database.
- Pages in `src/app/`: `p/[slug]` (public page), `p/[slug]/i/[id]` (item detail), `dashboard/`, `onboarding/`, `(auth)/` (login, signup), `admin/`, `legal/`, `suspended/`.
- API routes in `src/app/api/`: `track`, `leads`, `upload`, `media`, `qr`, `vcard`, `cover`, `img`.
- Own auth: cookie sessions with hashed passwords (`src/lib/auth.ts`, `passwords.ts`); tenant checks in `src/lib/tenant.ts`; plan limits in `src/config/plans.ts` and `entitlements.ts`; rate limiting in `src/lib/rate-limit.ts`.
- Billing is display-only: `src/lib/billing.ts` holds credit bundle sizes and there is no payment code.
- Seed data: `scripts/seed.ts` loads demo businesses with sample traffic.
- Tests: `scripts/test-tenancy.ts` and `tests/*.test.mjs` (flow, isolation, limits, responsive, routes, security), run by `tests/run.mjs`.

## Run it

```
npm install
npm run seed       # demo businesses
npm run dev        # http://localhost:3000
npm run build && npm start
npm test           # tenancy check + browser suites
```

Needs a Node version that ships `node:sqlite` (Node 22 or newer). None of the env vars is required to boot. Names from `.env.example`: `FRONTDESK_DB_PATH`, `NEXT_PUBLIC_BASE_URL`, `NEXT_PUBLIC_BRAND_NAME`, `NEXT_PUBLIC_BRAND_TAGLINE`, `NEXT_PUBLIC_PAGE_PREFIX`, `NEXT_PUBLIC_SHOW_POWERED_BY`, `NEXT_PUBLIC_DEMO_ACCOUNT`, `DEMO_ACCOUNT_EMAIL`, `SUPPORT_EMAIL`, `SUPPORT_PRIVACY_EMAIL`, `SUPPORT_BILLING_EMAIL`, `ADMIN_EMAILS`, `SIGNUPS_OPEN`, `SIGNUP_INVITE_ONLY`, `SIGNUP_INVITE_CODES`, `PUBLIC_DIRECTORY`, `UPLOADS_ENABLED`, `HANDLE_CHANGES`, and the `RATE_LIMIT_*` set. I did not run the app or tests while writing this.

## Status

Stalled: a complete, working-looking generic product with no link to the other repos, a single branch (`claude/link-tree-platform-xedfzi`, no main) and no sign it is deployed.

## Where it fits

```mermaid
flowchart LR
  Owner([Business owner]) --> Dash[/dashboard and /onboarding/]
  Visitor([Visitor]) --> Page[/p/slug public page/]
  Dash --> App[Frontdesk: Next.js app]
  Page --> App
  Page -->|track, leads| API[api/track, api/leads]
  API --> App
  App --> DB[(SQLite via node:sqlite)]
```

## Related repos

- Standalone: no shared code or API calls with the `gcr-*` repos.
- Conceptually similar to `Check-user-` (a public link page) but the code is unrelated.
