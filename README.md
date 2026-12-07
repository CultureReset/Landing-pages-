# Landing-pages-  (Frontdesk)

**What it is.** "Frontdesk", a multi-tenant link-in-bio landing-page platform for businesses, built with Next.js 16, React 19, Tailwind 4 and SQLite (`node:sqlite`). **What it does.** Every account gets a public page at `/p/<handle>` (quick actions, listings or menu, links, gallery, hours, testimonials, enquiry form) and a dashboard (page builder, showcase editor, lead pipeline, analytics, QR/NFC/vCard sharing, team seats, plan screens), plus an operator console at `/admin`. **Status: working product, not deployed from this repo.** `npm run test:tenancy` passes (34 of 34); billing is not wired to a payment processor and no email is sent.

## Where it fits

Standalone as far as the code shows: it does not mention Ghost, NODE, GCR or CyberCheck, and has its own SQLite database and accounts. Its idea (a business gets a landing page, a QR code and a lead inbox) is close to the "sales pages" and "link tree" style repos in the same account, but nothing here links to them. The branch is named `claude/link-tree-platform-xedfzi`.

## How it works

1. Sign-up (`src/app/(auth)/signup`, `src/lib/actions/auth.ts`) creates a user, a session cookie (opaque random token stored in a `sessions` table; passwords hashed with scrypt in `src/lib/passwords.ts`) and a site, then sends the user through four onboarding steps (`/onboarding`, `src/lib/actions/onboarding.ts`).
2. `src/lib/db.ts` opens SQLite (`FRONTDESK_DB_PATH`, default `data/frontdesk.db`, WAL mode) and creates the tables `teams`, `users`, `sites`, `links`, `items`, `leads`, `events`, `testimonials`, `media`, `sessions`, plus a `schema_migrations` run-once list. `src/lib/repo.ts` and `src/lib/users.ts` hold the queries.
3. The dashboard (`src/app/dashboard/*`) edits through server actions in `src/lib/actions/*`. Every mutation that takes an id from the client passes the guard in `src/lib/tenant.ts`, which refuses rows whose `site_id` is not the caller's.
4. The public page (`src/app/p/[slug]/page.tsx`, `src/components/public/*`) renders ten reorderable sections with a theme resolved to CSS variables (`src/lib/themes.ts`) and per-vertical vocabulary (`src/lib/vocab.ts`). Item detail pages are at `/p/<slug>/i/<id>`.
5. Visitors generate `events` through `/api/track` and leads through `/api/leads` (rate limited by `src/lib/rate-limit.ts`, in-process). Owners read them in Leads and Analytics (`src/lib/analytics.ts`) and can export CSV (`/api/leads/export`).
6. Plan limits come from `src/config/plans.ts` and are enforced by `src/lib/entitlements.ts`. `/admin` is open only to emails in `ADMIN_EMAILS` (everyone else gets a 404) and can change plans, grant credits, feature or suspend tenants.
7. Uploads are stored as blobs in SQLite and served from `/api/media/[id]`; demo images come from `/api/img/[seed]`; QR codes from `/api/qr/[slug]`, contact cards from `/api/vcard/[slug]`, share covers from `/api/cover`.

## What's inside

| Path | Contents |
|---|---|
| `src/app/` | routes: marketing home, `(auth)` login and signup, `onboarding`, `dashboard/*` (overview, builder, links, showcase, testimonials, leads, analytics, studio, share, team, settings), `admin`, `p/[slug]` public pages, `legal/[doc]`, `suspended`, and 9 API route handlers |
| `src/components/` | `ui/`, `dashboard/`, `public/`, `marketing/`, `admin/`, onboarding and brand components |
| `src/lib/` | db, repo, auth, users, tenant guard, entitlements, billing, rate limit, themes, vocab, analytics, local draft writer (`writer.ts`), server actions, seed helpers |
| `src/config/` | brand, plans, features, marketing copy, reserved handles, rate limits (the white-label layer) |
| `scripts/` | `seed.ts` (seven demo businesses with 60 days of traffic) and `test-tenancy.ts` (the unit suite) |
| `tests/` | Playwright browser suites (`routes`, `flow`, `isolation`, `limits`, `security`, `responsive`), runner `run.mjs`, `README.md` |
| `AGENTS.md`, `CLAUDE.md` | agent notes: a Next.js 16 warning to read the bundled docs before coding |
| Config | `package.json`, `next.config.ts`, `postcss.config.mjs`, `tsconfig.json`, `.env.example` |

## Run / deploy

```bash
npm install
npm run seed          # demo businesses
npm run dev           # http://localhost:3000
npm run build && npm start
npm run test:tenancy  # no server needed; I ran it: 34 passed, 0 failed
npm run test:browser  # Playwright against a running app (needs npx playwright install chromium); not run
```
Requires a Node with `node:sqlite` (I used v22.23). No Dockerfile or hosting config. Env var names (from `.env.example`): `FRONTDESK_DB_PATH`, `NEXT_PUBLIC_BRAND_NAME`, `NEXT_PUBLIC_BRAND_TAGLINE`, `NEXT_PUBLIC_BASE_URL`, `NEXT_PUBLIC_PAGE_PREFIX`, `NEXT_PUBLIC_SHOW_POWERED_BY`, `SUPPORT_EMAIL`, `SUPPORT_PRIVACY_EMAIL`, `SUPPORT_BILLING_EMAIL`, `ADMIN_EMAILS`, `SIGNUPS_OPEN`, `SIGNUP_INVITE_ONLY`, `SIGNUP_INVITE_CODES`, `PUBLIC_DIRECTORY`, `UPLOADS_ENABLED`, `HANDLE_CHANGES`, `NEXT_PUBLIC_DEMO_ACCOUNT`, `DEMO_ACCOUNT_EMAIL`, `RATE_LIMIT_SIGNUP`, `RATE_LIMIT_LOGIN_IP`, `RATE_LIMIT_LOGIN_ACCOUNT`, `RATE_LIMIT_LEADS`, `RATE_LIMIT_UPLOADS`, `RATE_LIMIT_TRACK`.

## Last month

No commits since 2026-11-07. History: 7 commits on the default branch, 2026-08-30 (data layer and public pages, auth and dashboard, leads/analytics/studio/sharing/team/marketing site, multi-tenant configuration-driven rewrite, vCard and upload-safety fixes) and 2026-09-13 (browser test suites committed, rate limits made configurable). One more branch, `claude/repo-code-analysis-y4n1k7`, holds a later README.

## Gaps and risks

- No payment processor (`changePlanAction` in `src/lib/actions/account.ts` only changes the plan); no email sending (leads are only stored).
- Rate limiting is in-process, so it is per instance. SQLite limits it to one box.
- The one-click demo sign-in (`NEXT_PUBLIC_DEMO_ACCOUNT`) signs anyone in as the demo tenant and defaults to on outside production; it must be off in a real deployment. A demo account password is set in `scripts/seed.ts` and was printed in the earlier README (not repeated here).
- Browser tests were not run here.
- No real secrets committed; `.env.example` holds placeholders only.

---

# Reference: product details (from the earlier README)

## What's in it

### The public page — `/p/[slug]`

The deliverable each business is buying. Mobile-first, themed per site, and
composed from ten sections the owner can rename, reorder or switch off:

| Section | What it does |
| --- | --- |
| Quick actions | Call, WhatsApp, book, email, Save Contact — an icon row under the header |
| Highlights | Three headline numbers ("14 years", "$186M sold") |
| Showcase | Listings, vehicles, menu, services or packages, with filter tabs |
| Link stack | The classic tap-through list, with one highlighted call-to-action |
| Gallery | A scrolling image strip with a full-screen lightbox |
| About | Long-form bio, location and credentials |
| Testimonials | Swipeable client quotes with ratings |
| Hours | Weekly schedule with today highlighted and a live open/closed badge |
| Enquiry form | Name, email, phone, message — straight into the owner's leads |
| Location | Address that opens in maps |

Each showcase entry also gets its own page at `/p/[slug]/i/[id]` with an image
carousel, a specification grid, highlights, the owner's contact actions and a
context-aware enquiry form.

### The dashboard — `/dashboard`

- **Overview** — setup checklist, 30-day stats with period-on-period deltas, a
  traffic chart, your QR code, recent enquiries and top links/listings.
- **Page builder** — seven panels (profile, theme, sections, highlights,
  gallery, hours, address & SEO) beside a live preview that renders the real
  public page in an iframe at phone and desktop widths.
- **Links & actions** — quick actions and the link stack, drag-ordered, with
  highlight and visibility toggles and per-link tap counts.
- **Showcase** — searchable, filterable table with inline feature/visibility
  toggles, plus a full editor: multi-image upload, price and currency, status,
  specifications, highlights and a card preview.
- **Testimonials** — add, edit, hide and reorder social proof.
- **Leads** — a pipeline (new → contacted → qualified → won/lost) with the
  message, the listing they were looking at, private notes, reply shortcuts and
  CSV export.
- **Analytics** — 7/30/90-day ranges, view/tap/enquiry series, a view-to-enquiry
  funnel, referrer and device splits, and your top links and listings.
- **Studio** — a local draft writer for descriptions and social captions, and a
  branded cover composer that renders share images as SVG.
- **Share & QR** — colour-customisable QR codes, NFC card instructions, an
  embed snippet and a printed business-card preview.
- **Team** — seats, members, each with their own page and leads under one brand.
- **Settings** — account, password, sessions, page address, plan and credits.

### Onboarding — `/onboarding`

Four steps from sign-up to a published page: business type and name, your
details (which seed your quick-action buttons), a theme, and your handle.

---

## Architecture (from the earlier README)

```
src/
  app/
    page.tsx                 marketing landing page
    (auth)/login | signup    split-screen auth
    onboarding/              four-step setup wizard
    dashboard/               the authenticated product
    p/[slug]/                public pages + item detail
    legal/[doc]/             privacy, terms, refunds
    api/                     track, leads, upload, media, qr, vcard, cover, img
  components/
    ui/                      buttons, fields, cards, modal, icons, reorder list
    dashboard/               shell, charts, editors, managers
    public/                  the page sections visitors see
    marketing/               landing page chrome and sections
  lib/
    db.ts                    SQLite connection + schema
    repo.ts                  typed queries for every table
    auth.ts / users.ts       sessions and accounts
    actions/                 server actions, grouped by domain
    themes.ts                presets and CSS-variable plumbing
    vocab.ts                 per-vertical vocabulary
    analytics.ts             aggregation for the dashboard
    writer.ts                the local draft writer
```

**Stack:** Next.js 16 (App Router, server components, server actions),
React 19, TypeScript, Tailwind CSS v4.

**Storage:** SQLite through Node's built-in `node:sqlite` — no native module to
compile, no database server to run. The file lives at `data/frontdesk.db`
(override with `FRONTDESK_DB_PATH`).

**Uploads** are stored as blobs in SQLite and served from `/api/media/[id]`, so
the app needs no object storage to run anywhere.

**Auth** is session cookies backed by a `sessions` table, with scrypt password
hashing. Set `FRONTDESK_SESSION_SECRET` in production.

**Images** in the demo data are generated on the fly by `/api/img/[seed]` —
deterministic abstract artwork with no third-party image host, so the demo
renders instantly and works offline. Real users upload their own.

### Multi-tenant by construction

The platform is built to be signed up to by many unrelated businesses at once.

**Isolation.** Every row that belongs to a tenant carries its `site_id`, and
every mutation that accepts an id from the client goes through a guard in
`src/lib/tenant.ts` that refuses anything whose `site_id` is not the caller's.
Ids are 96 bits of CSPRNG output, but that is defence in depth — the guard is
the control. Reordering endpoints are additionally scoped in SQL, so a foreign
id is inert rather than merely rejected.

**Privacy between tenants.** A customer's page is never advertised because it
happens to be published. The marketing site reads `featuredSites()`, which
returns only pages an operator has explicitly featured from the admin console.
The team roll-up loads sites for a known list of user ids rather than scanning
the table.

**Suspension.** Suspending a tenant takes their page offline (public pages, QR,
vCard and analytics beacons all treat it as non-existent) and locks the
dashboard, without deleting anything.

**Handles.** Reserved words are refused, uniqueness is enforced
case-insensitively by a database index, and claims are atomic — the index is
the arbiter, not a prior read — so two simultaneous signups cannot both take
the same handle. Creation retries with a suffix on collision.

**Abuse control.** `src/lib/rate-limit.ts` is a bounded fixed-window limiter
covering sign-in (per address *and* per account), sign-up, enquiry forms,
uploads and analytics beacons. It is in-process by design; behind multiple
instances, swap the single `hit()` function for a shared store.

**Limits that are real.** `src/config/plans.ts` defines what each plan includes,
and `src/lib/entitlements.ts` turns that into decisions enforced when a tenant
adds an entry, a link, a quick action, a gallery image, a testimonial, a seat or
an upload. Tenants see their usage in Settings → Plan.

Run the checks:

```bash
npm run test:tenancy   # unit, no server needed
npm run test:browser   # against a running app
npm test               # both
```

`test:tenancy` is 34 assertions against a throwaway database: cross-tenant
reads, directory privacy, handle collisions (including 25 concurrent claims on
one base name), plan ceilings, storage quotas, rate limiting and suspension.

`test:browser` drives the real app in Chromium — 45 assertions across six
suites covering routes, the full product flow, two-tenant isolation, plan
enforcement, upload security and responsive layout. See `tests/README.md`.

### The operator console

Set `ADMIN_EMAILS` and those accounts get `/admin`: every tenant with their
plan, entry/lead/view counts and storage; search and pagination; and per-tenant
controls to change plan, grant credits, feature a page in the public directory,
or suspend. Everyone else gets a 404 — the route does not advertise itself.
Admins cannot suspend their own account.

### Configuration, not code

`src/config/` is the layer you edit to make this yours:

| File | Controls |
| --- | --- |
| `brand.ts` | Product name, tagline, URL, page prefix, support emails, "powered by" |
| `plans.ts` | Plans, prices, copy **and** the limits enforced in the product |
| `features.ts` | Signups open, invite-only, demo account, public directory, uploads, handle changes |
| `marketing.ts` | Landing page copy: hero, steps, channels, FAQ |
| `reserved.ts` | Handles nobody may claim |
| `rate-limits.ts` | Abuse thresholds for sign-in, sign-up, enquiries, uploads |

Nothing outside `src/config/` contains the brand name. Most values also accept
an environment variable, so one build can serve several deployments.

### Multi-vertical by design

One engine serves every business type. `src/lib/vocab.ts` maps a business type
to its vocabulary — a real-estate account sees "Listings" and "Under offer", a
restaurant sees "Menu" and "Sold out", a salon sees "Services" and "Fully
booked" — while the schema, editors and public page stay identical. Adding a
vertical is one entry in that file.

### Themes

Eight presets in `src/lib/themes.ts`, each a full palette plus typeface, corner
style, button style, backdrop and header layout. They resolve to CSS custom
properties (`--s-bg`, `--s-accent`, …) that the public components consume, so a
theme change is a data change — no per-theme CSS.

---

## Configuration

Copy `.env.example` to `.env.local`:

| Variable | Purpose |
| --- | --- |
| `FRONTDESK_DB_PATH` | Where the SQLite file lives. Defaults to `data/frontdesk.db`. |
| `NEXT_PUBLIC_BASE_URL` | Used for QR codes, share links and canonical tags. |
| `NEXT_PUBLIC_BRAND_NAME` | White-labels the product name everywhere. |
| `NEXT_PUBLIC_PAGE_PREFIX` | URL segment public pages sit under (default `p`). |
| `ADMIN_EMAILS` | Comma-separated emails allowed into `/admin`. Empty means nobody. |
| `SIGNUPS_OPEN` | Set `false` to close registration. |
| `SIGNUP_INVITE_ONLY` / `SIGNUP_INVITE_CODES` | Gate registration behind codes. |
| `PUBLIC_DIRECTORY` | Show operator-featured pages on the marketing site. |
| `NEXT_PUBLIC_DEMO_ACCOUNT` | One-click demo sign-in. **Turn off in production.** |
| `RATE_LIMIT_*` | Abuse thresholds (see `src/config/rate-limits.ts`). Raise `RATE_LIMIT_SIGNUP` when running the browser tests. |

Sessions are opaque 32-byte random tokens stored server-side and revocable, so
there is no signing secret to manage.

## Scripts

| Command | Does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run seed` | Wipe and reload the demo businesses |
| `npm run test:tenancy` | Unit checks: isolation, limits, rate limiting (no server needed) |
| `npm run test:browser` | Browser suites against a running app (`tests/README.md`) |
| `npm test` | Both of the above |

## Demo accounts

`npm run seed` creates seven businesses across six verticals. All of them share one demo password, set in `scripts/seed.ts`.

| Page | Business | Vertical |
| --- | --- | --- |
| `/p/nora-vance` | Vance & Co. Realty | Real estate (the demo account) |
| `/p/atlas-motorworks` | Atlas Motorworks | Automotive |
| `/p/ember-supper-club` | Ember Supper Club | Restaurant |
| `/p/studio-lune` | Studio Lune | Beauty |
| `/p/northshore-strength` | Northshore Strength | Fitness |
| `/p/halden-partners` | Halden Partners | Professional services |
| `/p/jonah-pike` | Vance & Co. Realty | Second seat on the demo team |

## Notes for taking this further

- **Payments** — the plan screens change the account immediately; there is no
  processor wired in. `changePlanAction` in `src/lib/actions/account.ts` is
  where a Stripe checkout session would go.
- **Email** — leads are stored and shown in the dashboard; nothing is sent.
  `src/app/api/leads/route.ts` is the hook point for a notification.
- **The draft writer** is deliberately local and template-driven: it assembles
  copy from facts already in your dashboard and invents nothing. To swap in a
  hosted model, replace `draftDescription` and `draftCaption` in
  `src/lib/writer.ts` — the call sites take the same shape.
- **Scaling past SQLite** — every query lives in `src/lib/repo.ts` and
  `src/lib/users.ts`. Swapping in Postgres means rewriting those two files and
  nothing else. SQLite runs in WAL mode with a busy timeout, which comfortably
  handles a few hundred tenants on one box; the ceiling is write concurrency,
  not reads.
- **Schema changes** — `MIGRATIONS` in `src/lib/db.ts` is an ordered, run-once
  list applied at startup. Append entries; never edit one that has shipped. A
  database built by an earlier version upgrades in place, verified against a
  rewound copy.
- **Rate limiting across instances** — `hit()` in `src/lib/rate-limit.ts` is the
  single seam. Point it at Redis when you run more than one process.
