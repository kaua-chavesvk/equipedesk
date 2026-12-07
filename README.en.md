# EquipeDesk

[Português](README.md) · **English**

A bilingual internal help desk for Brazilian Portuguese and English speakers. EquipeDesk uses Next.js App Router, React, strict TypeScript, Tailwind CSS, Supabase Auth, and PostgreSQL with row-level security. Explore the in-memory demo without credentials or connect Supabase for persistent accounts and tickets.

[Production site](https://miakaelsondesk.vercel.app) · [Sign in](https://miakaelsondesk.vercel.app/login) · [Run the demo](#run-the-demo) · [Implementation log](docs/progress.md)

Documentation updated November 17, 2026. The case study was reviewed on November 19 against the source, implementation notes, and deployment records.

## Case study

One person can be an agent at one company and a requester at another. Every ticket operation needs to establish both the current company and the user’s permissions there.

### Architecture decisions

| Choice | Why it fits | Trade-off |
|---|---|---|
| Supabase Auth and PostgreSQL | Sessions and relational data share an identity model. Companies, memberships, tickets, comments, and events have explicit relationships. | Deployments must keep identity settings, database migrations, and policies in sync. |
| Row-level security and transactional SQL functions | PostgreSQL restricts reads and validates multi-step changes atomically. | Policies and functions need database-level tests, especially across companies. |
| Next.js App Router | Server components load authorized context. Client components handle interaction. Route handlers expose the HTTP contract. | Session handling, caching, and server/client boundaries need explicit review. |

### Permissions

A session identifies a user. The `memberships` table assigns a role within each company.

| Role | Ticket access | Responsibilities |
|---|---|---|
| Requester | Own tickets | Open requests, comment, and reopen |
| Agent | Company queue | Take ownership, resolve, and reopen |
| Administrator | Company queue | Work on tickets and manage memberships, roles, and invites |

The server resolves the workspace from the session and memberships. PostgreSQL policies restrict returned rows even when someone edits a URL. Transactional functions verify identity, company, role, and state before applying changes. Platform administrators have a separate protected record in `platform_admins` covering existing and future companies. Only the provisioning process grants this privilege.

[Role matrix](docs/architecture.md) · [Initial policies and commands](supabase/migrations/202611110001_initial.sql) · [Platform access](supabase/migrations/202611120001_platform_admins.sql) · [Isolation tests](supabase/tests/isolation.test.sql)

### Engineering challenges

- **Concurrent edits.** Commands include the last known ticket version. SQL rejects outdated changes with HTTP 409. The interface restores the previous state, explains the failure, and refreshes the queue. [Implementation notes](docs/progress.md#conforto-e-interação--13112026)
- **Large queues.** The database handles search, filtering, counts, and pagination. Date and UUID provide stable ordering. Ticket detail loads independently by company and UUID. Load testing remains a separate task. [Ticket queries](src/lib/ticket-queries.ts)
- **Deployment health.** On November 13, an apparently ready deployment returned 503. The team checked runtime logs, corrected configuration, and verified the public login and rate limiter.
- **Tenant isolation.** The demo makes the interface easy to explore. Database tests exercise the actual authorization boundary. Each requirement needs evidence from the layer that enforces it.

## Production status

The Vercel project is `miakaelson.desk`. Hosted Supabase provides authentication and storage with five migrations applied. Upstash Redis REST supplies rate limiting through `miakaelson-desk-rate-limit` in `gru1`. The resource was provisioned on the Free plan with automatic paid upgrades disabled.

Visitors without a session reach the login screen. The owner’s provisioned administrator account had a confirmed email and a verified platform record. The production login test reached `/aceitar-termos`. The account owner still needed to review and accept the terms before testing workspace creation and ticket operations.

## Features

- Responsive company workspaces, queue metrics, search, filters, list and Kanban views. URL parameters preserve search, filters, and page.
- Portuguese and English across authentication, workspaces, tickets, teams, settings, and privacy.
- Display name, theme, text size, density, contrast, reduced motion, time zone, and view preferences.
- Avatar cropping with mouse, touch, zoom, arrow keys, and centering. Photos become private 256 × 256 WebP images accessible to people who share a company.
- Ticket creation, details, comments, assignment, resolution, and reopening with a reason. Version checks protect concurrent updates.
- Multiple companies per user, invitations, company roles, and separately provisioned platform administration.
- Supabase SSR cookie sessions, registration, login, password recovery, password changes, and callbacks.
- Action-specific schemas and distinct errors for missing companies and failed data requests.
- Versioned legal documents, acceptance records, cookie choices, privacy requests, account summaries, and unsubscribe tools.
- Row-level security, transactional commands, CSRF protection, nonce-based CSP, protected cookies, request and payload limits.
- Local seed data, an in-memory demo, unit tests, SQL tests, browser tests, and CI.

## Delivery history

### November 12, 2026

Invite acceptance now opens the company returned by the API, focuses errors, and supports retry. Authentication validates each action separately. Reopening requires a reason of 3–1,000 characters. Member, comment, and event queries distinguish infrastructure errors from empty results.

Search accepts up to 200 characters and treats SQL wildcards literally. Filters, pagination, and counts moved to the server. The release introduced platform administration, privacy flows, versioned documents, email templates, a license inventory, and retention tooling. Dependency work reduced the recorded audit count from 14 alerts to zero at the time of that review.

### November 13, 2026 · Site recovery and database

The site returned HTTP 503 with `environment_invalid`. Removing the forbidden administrative key from the web runtime and configuring distributed rate limiting restored service. Deployment `dpl_CzDkCqbHQLUrvkgXZ7DcWyVJ9MQH` was rebuilt with the corrected variables. The public login returned 200, Redis passed atomic increment and expiration checks, and a GET to the POST-only `/api/empresas` returned the expected 405.

Provisioning also revealed that the hosted database lacked application tables. The following migrations were applied in order.

| Migration | Purpose |
|---|---|
| `202611110001_initial.sql` | Companies, memberships, invitations, tickets, comments, events, policies, and commands |
| `202611120001_platform_admins.sql` | Platform administrator registry and authorization |
| `202611120002_command_validation.sql` | Additional validation and command quotas |
| `202611120003_privacy.sql` | Acceptance records, preferences, and privacy requests |
| `202611120004_retention.sql` | Retention structures and administrative procedure |

The administrator’s Supabase login and platform privileges were checked. Production browser checks found no resource failures, JavaScript errors, or mobile horizontal scrolling. [Desktop login](artifacts/production-login-restored.png) · [Mobile login](artifacts/production-login-mobile-restored.png)

### November 13, 2026 · Interface redesign

The login and workspace redesign added 16 px inputs, larger actions, password visibility controls, submission feedback, and a POST form enabled after hydration. Queue rows become labeled cards on small screens. Long content wraps. A mobile menu traps focus, supports Escape, and returns focus to its trigger. Loading states cover routes, conversations, and privacy data. Search updates are announced and users can clear filters or retry. Legal pages, team views, and forms share the same visual system. Cookie choices appear in the page flow.

Deployment `dpl_FPTe7y5D66PYXbhXRHq1d4teFiDU` passed login checks at 1440 and 390 px. Of 40 Playwright scenarios, 38 passed initially and the other two passed after timing fixes. Types, lint, and legal document checks also passed. [UX review](docs/frontend-ux.md) · [Desktop](artifacts/redesign-production-desktop.png) · [Mobile](artifacts/redesign-production-mobile.png)

## Pinned versions

| Component | Version |
|---|---|
| Node.js / pnpm | 24 / 11.25.0 |
| Next.js / React | 16.4.6 / 19.3.1 |
| TypeScript / Tailwind CSS | 5.9.3 / 4.1.18 |
| Supabase SSR / JS client | 0.12.7 / 2.119.0 |
| Zod | 4.6.7 |
| Vitest / Playwright | 5.1.0 / 1.65.0 |

Use `package.json` and `pnpm-lock.yaml` for reproducible installs. Before changing Next.js code, read `AGENTS.md` and the matching guide in `node_modules/next/dist/docs/`.

## Run the demo

Use Node.js 24 and pnpm 11.25.0.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:3000](http://localhost:3000). Development uses in-memory data when Supabase variables are absent. Production requires explicit `DEMO_MODE=true` for this mode. Restarting the server restores sample data.

## Local database and authentication

Start Docker Desktop. The repository pins the Supabase CLI. The reset command replaces local database contents.

```sh
pnpm db:start
pnpm db:reset
pnpm exec supabase status
```

Copy `.env.example` to `.env.local`. Enter the URL and public key from the status output, set `NEXT_PUBLIC_SITE_URL=http://localhost:3000`, and restart Next.js.

To populate local accounts, export `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` **only in the seed script’s shell**. Run `pnpm demo:seed`. The script rejects remote domains. Set `DEMO_PASSWORD` to override the local-only default `EquipeDesk-local-2026!`.

| Local account | Aurora | Horizonte |
|---|---|---|
| marina@aurora.example | Administrator | No access |
| lucas@aurora.example | Requester | No access |
| bia@horizonte.example | No access | Administrator |
| rafa@compartilhado.example | Agent | Requester |

To rebuild the local database and recreate accounts, set `CONFIRM_LOCAL_RESET=yes` and run `node scripts/reset-demo.mjs`. Inspect development emails in the Supabase CLI inbox.

## Environment settings

Keep separate databases and variables for development, demo, preview, and production. Use `.env.example` locally. Redeploy after changing Vercel settings.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | Canonical origin, `https://miakaelsondesk.vercel.app` in production |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase HTTPS project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public Supabase key |
| `RATE_LIMIT_REDIS_URL` | HTTPS REST endpoint for Redis |
| `RATE_LIMIT_REDIS_TOKEN` | Server-only REST token with write access |
| `DEMO_MODE` | Explicit in-memory production demo |
| `TRUST_PROXY` | Enable only if a trusted ingress overwrites forwarded headers |
| `LEGAL_ENTITY_NAME`, `PRIVACY_CONTACT_EMAIL`, `LEGAL_ENTITY_CNPJ`, `LEGAL_ENTITY_ADDRESS` | Public operator details and privacy contact |

Map Upstash’s `KV_REST_API_URL` and `KV_REST_API_TOKEN` to the corresponding rate-limit settings. Reserve `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `ADMIN_NAME` for administrative provisioning. The production web server rejects the service role key. Configure the hosted Supabase site URL, callback destinations, and email delivery separately.

[Deployment and recovery](docs/deploy.md) · [Privacy operations](docs/privacy-operations.md)

## Verification

```sh
pnpm lint
pnpm typecheck
pnpm test
pnpm db:test
pnpm build
pnpm exec playwright install chromium
pnpm test:e2e
```

Database tests require Docker and local Supabase. Playwright uses isolated browser contexts, desktop and mobile projects, and failure-only traces. CI installs from the lockfile, starts Supabase, applies migrations, and runs checks. After a migration run `pnpm db:types` and review the diff.

### Architecture and operations

[HTTP contract](docs/api.md) · [Architecture and roles](docs/architecture.md) · [Acceptance criteria](docs/tasks.md) · [Deployment and three-minute walkthrough](docs/deploy.md) · [Platform administration](docs/platform-admin.md) · [Security report](docs/security-report.md)

Production requires HTTPS, a canonical origin, Supabase, and distributed Redis REST rate limiting. Invalid settings or an unavailable limiter block service. Validate settings with `node --env-file=.env.local scripts/check-env.mjs` and scan for secrets with `node scripts/scan-secrets.mjs`.

Unit tests cover authorship, roles, versions, and state transitions. SQL tests exercise database policies. The November 12 review recorded 59 unit tests in six files, 22 existing browser cases, and four additional security cases after adjustments. Local lint, type generation, TypeScript, and build checks passed at that stage. The November 13 Vercel build completed compilation, type checking, page generation, and publication. [Detailed evidence](docs/progress.md)

## Privacy and terms

See `/privacidade`, `/termos`, `/meus-dados`, `/descadastro`, and `/licencas`. Registration requires versioned acceptance, acknowledgment of the privacy policy, and self-declaration of age 18 or older. Marketing is optional and unchecked. Visitors can decline optional cookies. The documented release has no active trackers.

Apply the privacy and retention migrations after the earlier migrations. Run `node scripts/check-legal.mjs` to validate legal snapshots and email footers. The [operations guide](docs/privacy-operations.md) covers requests, retention, incidents, email templates, processor agreements, and open production tasks. Contract and compliance review remains necessary.

## Remaining work

- Have the administrator review and accept the terms, then verify workspace access.
- Exercise company creation, assignment, comments, resolution, reopening, and invitations against hosted Supabase.
- Expand SQL and data API checks for tenant isolation, the last administrator, and concurrent edits.
- Complete member identification, unified activity history, and invitation management.
- Verify hosted transactional email templates, callbacks, and real password recovery.
- Validate backups, restores, log retention, alerts, monitoring, and scheduled retention.
- Complete public operator details, agreements, licenses, and incident procedures.
- Billing, subscriptions, attachments, AI, and marketing campaigns remain outside this release.

## Everyday use

Switch between list and Kanban views. The board reflects the current queue page and filters. Drag on desktop or use keyboard and touch actions. Resolution and reopening require confirmation. Reopening also requires a reason. Optimistic updates roll back after server rejection, with a toast and queue refresh.

Press **Ctrl/Cmd + K** to find companies, actions, or tickets on the current page. Search the full queue or open a UUID directly. Outside a workspace the palette offers workspaces and the data center. Navigate with Tab, arrow keys, and Enter.

The footer offers light, dark, and system themes. Small screens use bottom navigation. Radix UI manages dialog focus and Escape. Animations respect reduced motion. Workspace loading uses skeletons, Sonner reports action results, and next-themes persists the browser preference with the CSP nonce.

The [recorded CI run](https://github.com/kaua-chavesvk/equipedesk/actions/runs/43516599266) passed 81 unit tests, 47 demo browser scenarios, one local Supabase administrator scenario, SQL, and RLS checks. One mobile drag test was skipped. Production browser testing confirmed theme persistence, keyboard palette behavior, and focus handling without JavaScript errors or mobile horizontal scrolling. [Implementation log](docs/progress.md)
