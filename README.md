<div align="center">
  <a href="https://akanda.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Adekoye Adewale — Senior Full-Stack Software Engineer, Technical Lead & Platform Architect" src="./assets/header-dark.svg" width="100%" />
    </picture>
  </a>

  <br />
  <br />

  <p>
    <a href="https://akanda.dev"><img src="https://img.shields.io/badge/Portfolio-akanda.dev-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio — akanda.dev" /></a>
    <a href="https://www.linkedin.com/in/adekoye-adewale"><img src="https://img.shields.io/badge/LinkedIn-adekoye--adewale-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://x.com/adekoye_adewale"><img src="https://img.shields.io/badge/X-@adekoye__adewale-111827?style=flat-square&logo=x&logoColor=white" alt="X / Twitter" /></a>
    <a href="mailto:info@akanda.dev"><img src="https://img.shields.io/badge/Email-info@akanda.dev-2563EB?style=flat-square&logo=gmail&logoColor=white" alt="Email — info@akanda.dev" /></a>
    <a href="https://docs.majeursholdings.com"><img src="https://img.shields.io/badge/Design_System-majeurs--ds_v1.0-059669?style=flat-square" alt="Majeurs Design System v1.0" /></a>
  </p>
</div>

---

### Hi, I'm Adekoye Adewale

I architect and ship **security-first, revenue-critical web platforms**—spanning **Enterprise ERPs**, **Fintech Marketplaces**, **Multi-Brand Design Systems**, and **Multi-LLM AI Automation**.

Over the past **7+ years** as a **Senior Full-Stack Software Engineer and Technical Lead**, I have owned complex products end-to-end: from relational/document data modeling, defense-in-depth security, and zero-dependency developer tooling to decoupled headless storefronts and automated Playwright E2E CI/CD pipelines. Currently serving as **Lead Software Engineer & E-Commerce Platform Manager** at [**@majeursholdings**](https://github.com/majeursholdings) while taking on selective platform architecture and consulting engagements via [**akanda.dev**](https://akanda.dev).

---

### Engineering Principles in Production

- **Defense-in-Depth by Default:** Zero browser database exposure—enforcing live session checks at the edge/proxy layer, Server Action guards, and **PostgreSQL 17 Row-Level Security (`security-definer` policies)** alongside **TOTP/step-up 2FA** and **AES-256-GCM** secret boxes.
- **Idempotent Financial & Marketplace Integrity:** Multi-document **MongoDB 8 replica-set ACID transactions**, idempotent payout engines (**Stripe Connect, Paystack, Flutterwave**), and KYC-verified state machines built for real-world network retries.
- **Zero-`useEffect` React 19 Architecture:** Eliminating reactive `useEffect` chains across Next.js 16 + React 19 codebases in favor of pure render derivation, `useSyncExternalStore`, React 19 ref cleanups, and explicit event-handler side effects.
- **Zero-Dependency Tooling Over Monoliths:** Compiling JSON design tokens to CSS and shipping modular React 19 component registries via CLI rather than coupling multi-brand teams to heavy UI packages.

---

### Production Systems & Selected Work

#### At Majeurs Holdings ([`@majeursholdings`](https://github.com/majeursholdings))

Where we architect and operate our internal ERP, multi-brand design system, manufacturing marketplace, and headless retail ecosystem:

| System | Architecture & Engineering Highlights | Links |
| :--- | :--- | :--- |
| **Majeurs Design System v1.0 & `majeurs-ds` CLI** | Three self-contained React 19 / Next.js design systems in one monorepo (`Majeurs`, `MANDE`, `Internal Ops`)—featuring our JSON-to-CSS token compiler, zero-dependency CLI installer (`init` / `add` / `list`), static registry endpoints, and automated PDF brand guides. | [Live Docs](https://docs.majeursholdings.com) · [GitHub](https://github.com/majeursholdings/majeurs-design-system) |
| **Quote-to-Delivery ERP & Multi-LLM Vision Agent** | Internal Next.js 16 + Supabase (PostgreSQL 17) platform unifying Sales, Finance, 6-stage Manufacturing, and Procurement across 9 roles—with zero browser DB exposure, 3-layer RBAC + Postgres RLS, step-up 2FA, ephemeral Supabase Playwright CI, and our AES-256-GCM-secured AI Parts Agent (`Claude`, `Gemini`, `OpenAI`, `Qwen`) converting furniture photos into costed BOMs. | [Platform](https://quotes.majeursholdings.com) |
| **MANDE Marketplace & Headless Retail** | Four Next.js 16 portals + Express 5 + MongoDB 8.2 replica-set ACID marketplace with idempotent payouts (`Paystack`, `Flutterwave`, bank transfers), `YouVerify` KYC, and `Socket.io` real-time workflows—paired with our multi-currency (`NGN`, `USD`, `GBP`, `EUR`) decoupled Next.js 16 + WooCommerce Store API storefront. | [mande.com.ng](https://mande.com.ng) · [shop.mande.com.ng](https://shop.mande.com.ng) · [majeurs.com](https://majeurs.com) |

#### Consulting, Freelance & Public Architectures

Selected platforms I architected and delivered end-to-end for international and high-growth clients:

| Platform | Architecture & Engineering Highlights | Links |
| :--- | :--- | :--- |
| **SwingRides** | Peer-to-peer vehicle marketplace I led across Next.js 16, React 19, Redux Toolkit, Express 5, Node.js, and MongoDB (Mongoose 9)—integrating Stripe Connect (`Checkout`, `PaymentIntents`, `Webhooks`), OAuth 2.0, `Socket.io`, Twilio SMS, digital rental agreements, Docker Compose, and full-stack Sentry monitoring. | [swingrides.com](https://swingrides.com) · [GitHub](https://github.com/Swing-Rides/swingrides) |
| **Thrivvrs** | Full WordPress-to-Headless migration I built on Next.js 16 (`Cache Components`, `Turbopack`), React 19 (strict zero-`useEffect` state architecture), Tailwind CSS v4, and Sanity Studio v7—complete with 301 SEO slug parity, Google Consent Mode v2 cookie-gated PDF unlocking (`GTM`/`GA4`), and deployment-triggered Playwright E2E CI. | [thrivvrs.com](https://www.thrivvrs.com) · [Frontend](https://github.com/Adekoye-Adewale/thrivvrs-frontend) · [CMS](https://github.com/Adekoye-Adewale/AI-Trends-CMS) |
| **Lagos Home Fixers** | Verified home-services marketplace I engineered on Next.js 16, React 19, TypeScript 6, Tailwind CSS v4, Supabase, and Sanity Studio v7—replacing Upstash Redis with custom Postgres-backed API caching & rate limiting and server-proxied Google Maps, Places, and Geocoding APIs. | [lagoshomefixers.com](https://lagoshomefixers.com) · [GitHub](https://github.com/Adekoye-Adewale/Homefixer-Directory) |

> **Measurable Business Impact:** `+135%` user engagement & `+20%` conversion rate within 6 weeks on a flagship e-commerce relaunch · `30%` faster load times across SaaS/hosting platforms (`94+` mobile PageSpeed on industrial builds) · `+70%` average organic traffic & `+35%` online revenue growth across 50+ businesses.

---

### Core Technical Stack

| Layer | Technologies & Practices |
| :--- | :--- |
| **Frontend & UI Systems** | `React 19` · `Next.js 16 (App Router, Cache Components, proxy.ts, Turbopack)` · `TypeScript (Strict)` · `Tailwind CSS v4` · `Design Systems & Token Pipelines` · `CLI Tooling` · `shadcn/ui` · `Base UI` · `Radix UI` · `Redux Toolkit` · `TanStack Query` · `Zod` |
| **Backend & Data** | `Node.js` · `Express 5` · `PostgreSQL 17 (Supabase, RLS, Triggers, RPCs)` · `MongoDB 8 (Mongoose 9, Replica-Set ACID)` · `Socket.io / WebSockets` · `REST APIs` · `WooCommerce Store API` |
| **Security, Identity & AI** | `3-Layer Defense-in-Depth RBAC` · `Argon2` · `jose JWTs` · `TOTP & Step-Up 2FA` · `AES-256-GCM` · `OWASP & NDPC Compliance` · `Stripe Connect / Paystack / Flutterwave` · `YouVerify KYC` · `Multi-LLM Vision & Structured Pipelines (Claude, Gemini, OpenAI, Qwen)` |
| **Quality, DevOps & CMS** | `Playwright E2E` · `Vitest` · `Supertest` · `GitHub Actions CI/CD` · `Docker & GHCR` · `Sentry` · `Pino` · `Linux VPS` · `Vercel` · `Sanity Studio v7` · `Contentful` · `GA4 / GTM (Consent Mode v2)` |

---

### Activity & Connect

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=adekoye-adewale&theme=github-dark-blue&hide_border=true&background=0B1326&ring=3B82F6&fire=60A5FA&currStreakLabel=93C5FD" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=adekoye-adewale&theme=default&hide_border=true&ring=2563EB&fire=2563EB&currStreakLabel=1D4ED8" />
    <img src="https://streak-stats.demolab.com/?user=adekoye-adewale&hide_border=true" alt="Adekoye Adewale's GitHub Contribution Streak" />
  </picture>

  <br />
  <br />

  **Building a high-stakes web platform, scaling an engineering team, or modernizing a legacy stack?**  
  🌐 [**akanda.dev**](https://akanda.dev) &nbsp;·&nbsp; 💼 [**LinkedIn**](https://www.linkedin.com/in/adekoye-adewale) &nbsp;·&nbsp; 𝕏 [**@adekoye_adewale**](https://x.com/adekoye_adewale) &nbsp;·&nbsp; 📩 [**info@akanda.dev**](mailto:info@akanda.dev)
</div>
