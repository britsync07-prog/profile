# Musfiqur Rahman Saimon
> Full-stack web developer shipping production apps on the Cloudflare edge - Next.js, TypeScript, and a bias for actually deploying things.

## About Me

I'm Musfiqur Rahman Saimon (GitHub: [britsync07-prog](https://github.com/britsync07-prog)), a full-stack developer who builds and ships complete products end to end: marketing sites, SEO content platforms, e-commerce storefronts with real databases, club portals with authentication, and the CI pipelines that deploy them.

My work centers on the TypeScript ecosystem - Next.js App Router, React, Tailwind CSS - deployed primarily to Cloudflare (Pages, Workers, D1, R2) and Netlify. I am comfortable across the stack: from edge functions and OAuth flows to hand-crafted static HTML hardened with edge security headers.

Beyond the web tier I work in Python and Go for scripting and services, Rust with Tauri for desktop tooling, and Laravel for classic server-rendered applications. That range shows up in how I pick tools per problem rather than per habit: a pure-static site when no backend is needed (asentra), an OpenNext worker when SEO-scale server rendering matters (axolotlhub), D1 plus R2 when real data and media are involved (Ray-arein).

I care about the unglamorous parts that make projects real:

- Sitemaps, robots rules and JSON-LD structured data that search engines actually reward
- Schema migrations and typed data modules instead of ad-hoc queries
- JWT middleware and OAuth flows done at the right boundary
- Build-pipeline debugging on CI until deployments are boring and deterministic
- Honest READMEs that describe what a project is - including its limitations

Currently I am deepening two tracks: programmatic SEO platforms on Cloudflare Workers (OpenNext), and full-stack storefront patterns that pair D1 databases with R2 media pipelines. Both tracks feed each other - the content platforms teach scale, the storefronts teach data modeling.

## What I Build

- **SEO content platforms** - programmatic route generation from typed datasets, structured data builders, auto-generated sitemaps, checked-in crawl inventories (`seo-report.json`).
- **Full-stack storefronts** - Cloudflare D1 catalogues with migrations, R2 image upload pipelines (multipart and direct binary), faceted filtering, password-gated admin consoles.
- **Community and club portals** - news engines with dynamic slug routes, animated squad filters, trials recruitment pipelines, fixtures tracking, JWT-protected backoffices.
- **Product marketing sites** - conversion-focused single-file pages, Calendly lead capture, self-hosted product video, zero-build deploy simplicity.
- **Deploy infrastructure experiments** - validating bleeding-edge Next.js builds on Netlify, adapting apps to Workers via OpenNext or next-on-pages, wiring GitHub Actions to Pages.

## Skills Matrix

| Area              | Technologies                                                              | Evidence |
|-------------------|---------------------------------------------------------------------------|----------|
| Frontend          | TypeScript, JavaScript, React 18/19, Next.js 15/16 (App Router), Vite     | axolotlhub, axelo, Ray-arein, Odessey-FC |
| Styling/UI        | Tailwind CSS 3/4, shadcn/Radix primitives, Framer Motion, lucide-react    | all major repos |
| Backend/API       | Cloudflare Pages Functions, Route Handlers, REST design, zod validation   | Ray-arein, tahatest |
| Databases         | Cloudflare D1 (SQLite), schema + migration files, typed data modules      | Ray-arein, Odessey-FC |
| Storage/Media     | Cloudflare R2 uploads, S3-compatible clients (@aws-sdk/client-s3), sharp  | Ray-arein, Odessey-FC |
| Auth              | JWT cookie sessions (jose middleware), shared-secret gateways, Google/Gmail OAuth | Odessey-FC, Ray-arein, tahatest |
| Email integration | Gmail API v1, IMAP fallback (imap-simple/mailparser), nodemailer          | tahatest |
| Python            | Scripting, tooling, service glue                                          | breadth across workspace |
| Go                | Services and utilities                                                    | breadth across workspace |
| Desktop           | Rust + Tauri applications                                                 | breadth across workspace |
| PHP framework     | Laravel applications                                                      | breadth across workspace |
| Testing & quality | ESLint (flat config), TypeScript strict mode, deliberate build-failure probes   | tahatest, axelo |
| Edge & CI/CD      | Wrangler, OpenNext (@opennextjs/cloudflare), @cloudflare/next-on-pages, GitHub Actions to Pages, Netlify plugin | every deployment |

## Featured Projects

| Project | Link | One-liner |
|---------|------|-----------|
| Axolotl Hub | [britsync07-prog/axolotlhub](https://github.com/britsync07-prog/axolotlhub) | 59-route SEO content hub with 20 morph profiles, 8 interactive calculators and JSON-LD everywhere - served on Cloudflare via OpenNext. |
| Axolotl Expert | [britsync07-prog/axelo](https://github.com/britsync07-prog/axelo) | Static-exported Next.js care/genetics/health database with data-driven `[slug]` routes and husbandry calculators; GitHub Actions deploys to Cloudflare Pages. |
| Ray Arein | [britsync07-prog/Ray-arein](https://github.com/britsync07-prog/Ray-arein) | Women's fashion storefront plus admin studio: Vite + React front end over a Cloudflare D1 catalogue, R2 image pipeline and Pages Functions auth. |
| Odyssey FC | [britsync07-prog/idkwhy](https://github.com/britsync07-prog/idkwhy) | Football club hub (inside `Odessey-FC/`): filterable squad hub, D1-backed news engine, fixtures tracker and jose-JWT-gated admin backoffice. |
| Ascentra / SentraVault | [britsync07-prog/asentra](https://github.com/britsync07-prog/asentra) | Cyber-security practice site and SentraVault product microsite - pure static HTML with `_headers` edge hardening and Calendly access requests. |
| test-build-recognition | [britsync07-prog/tahatest](https://github.com/britsync07-prog/tahatest) | Netlify CI/deploy laboratory for Next.js 16 that grew into a working event-management dashboard prototype with Gmail-integrated mailboxes. |

### Project Spotlights

- **Most technically layered:** Ray Arein - four Cloudflare primitives working together (Pages, Functions, D1, R2) behind one Vite SPA.
- **Best SEO engineering:** Axolotl Hub - sitemap priorities derived from the same data modules that render pages.
- **Hardest infrastructure problem:** tahatest - systematically bisecting why Netlify would not build Next.js 16, documented commit by commit.


## Tech Stack Summary

- **Languages:** TypeScript, JavaScript, Python, Go, Rust, SQL, PHP
- **Frameworks:** Next.js, React, Vite, Laravel, Tauri
- **UI:** Tailwind CSS, shadcn/Radix, Framer Motion
- **Cloud:** Cloudflare Pages / Workers / D1 / R2, Netlify, GitHub Actions
- **Practices:** programmatic SEO (JSON-LD, sitemaps, crawl reports), schema migrations, JWT/OAuth auth, edge security headers, honest documentation

## Connect

- Email: `saimon@ascentraconsulting.co.uk`
- GitHub: [github.com/britsync07-prog](https://github.com/britsync07-prog) - the primary place to reach me
- LinkedIn: [Musfiqur Rahman Saimon](https://www.linkedin.com/in/musfiqur-rahman-saimon-a5994b3aa)
- Location/Timezone: Bangladesh (GMT+6), comfortable with async collaboration across time zones
- Collaboration: open an issue or discussion on any repository above - bug reports and feedback on the live deployments are especially welcome.
- Availability: open to freelance builds, SEO-platform work and edge-deployment consulting.

This profile repository is intentionally minimal for now. Roadmap: a portfolio landing page in place of this README, pinned-project highlights with screenshots, and per-project case-study write-ups covering deployment architecture and lessons learned.