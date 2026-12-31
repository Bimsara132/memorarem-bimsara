<a name="readme-top"></a>

<p align="center">
  <a href="https://lms.memorare.ai/">
    <img src="images/memorare-logo-wordmark.png" alt="memorare.ai" width="55%" />
  </a>
</p>

<p align="center">
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/platform-lms.memorare.ai-blue" alt="Live platform" />
  </a>
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/Explore-Our%20Platform-2ea44f" alt="Explore Our Platform" />
  </a>
  <a href="https://memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/website-memorare.ai-blue" alt="Website" />
  </a>
</p>

<p align="center">
  <strong>Last updated:</strong> 31 December 2026
</p>

<p align="center">
  <a href="#overview">Overview</a>
  ·
  <a href="#features">Features</a>
  ·
  <a href="#desktop-app">Desktop app</a>
  ·
  <a href="#screenshots">Screenshots</a>
  ·
  <a href="#development">Development</a>
  ·
  <a href="#pricing">Pricing</a>
  ·
  <a href="#faq">FAQ</a>
  ·
  <a href="#get-started">Get started</a>
</p>

---

<a id="overview"></a>

## AI-Native LMS and Agentic System

All-in-one education platform: secure, coordinated agents and apps for course creation, assessment, teaching, learning, and campus operations.

**Production:** **[lms.memorare.ai](https://lms.memorare.ai/)** · **[Pricing](https://lms.memorare.ai/#pricing)**

| | |
|---|---|
| **Web app** | Next.js LMS hosted at `https://lms.memorare.ai` |
| **Sign-in** | Memorare Auth (`auth.memorare.ai`) — Google and email |
| **Desktop (macOS)** | Tauri web shell (~6 MB DMG) — same URL in a native window |
| **Updated** | 31 December 2026 |

> [!TIP]
> Use the live site for the latest UI. The macOS app loads that URL; you do not need a separate offline bundle.

---

<a id="features"></a>

## Features

**Course creation**  
Build paths, catalogs, and instructor workflows.

**Teach and assess**  
Teaching, learning, analytics, and assessments in one workspace.

**Agentic system**  
Campus agents, chat, and tools inside courses.

**Secure operations**  
Instructor and learner portals with Memorare Auth SSO.

[Explore Our Platform](https://lms.memorare.ai/) · [Pricing](https://lms.memorare.ai/#pricing)

---

<a id="desktop-app"></a>

## Desktop app (macOS)

Small installer that opens **https://lms.memorare.ai** — not a 400 MB embedded copy of the site.

| Item | Detail |
|------|--------|
| **Format** | Universal DMG / ZIP (Apple Silicon + Intel) |
| **Size** | ~6–15 MB (web shell) |
| **Requires** | macOS 11+, internet |
| **Build** | `npm run desktop:package:test` (from the main LMS repo) |

First launch may show a Gatekeeper warning (ad-hoc signing for testing). Use **Control-click → Open** or clear quarantine if needed:

```bash
xattr -dr com.apple.quarantine "/Applications/Memorare LMS.app"
```

Share **`Memorare-LMS-web-shell-universal-0.1.0.dmg`**, not older large DMGs that bundled Node and a full standalone server.

---

<a id="screenshots"></a>

## Screenshots

![memorare LMS — Learning Hub with featured courses, course composer, and campus agents](.github/assets/memorare-lms-dashboard.jpg)

---

<a id="development"></a>

## Development

Main application stack (private / local workspace): **Next.js 16**, React 19, Tauri 2 for desktop.

```bash
npm install
npm run dev          # http://localhost:3000
npm run build && npm start   # production server (e.g. PM2 on lms.memorare.ai)
```

Desktop web shell:

```bash
npm run desktop:prepare:shell
npm run desktop:package:test
```

Production deploy serves behind Caddy/nginx at **lms.memorare.ai** (see `ecosystem.config.cjs` in the app repo).

### This GitHub repository

Public **README, branding, and screenshot assets** for Memorare LMS (`memorarem-bimsara`). The full Next.js application source is maintained separately and deployed to **lms.memorare.ai**.

---

<a id="pricing"></a>

## Pricing

Start building with memorare ai

### Free

Get started and explore the platform.

- [Try for free](https://lms.memorare.ai/)
- Full access in test mode

### Subscription

Build more every month with recurring tokens.

**$9.95 USD / month** — [Start with this Plan](https://lms.memorare.ai/#pricing)

- 50 users
- 1 GB data storage
- 300,000 tokens every month
- Cancel your monthly subscription at any time

### Enterprise

Own the entire platform

[Contact us](https://lms.memorare.ai/)

- Full source under a perpetual license
- Deploy on-premise, in your cloud, or air-gapped
- Run any LLM
- Pilot then scale into your system

### Buy credits

| Amount | Label |
|--------|--------|
| $5 | Trying it out |
| $20 | Recommended |
| $100 | Best value |
| Other | Custom amount |

Credits apply on [lms.memorare.ai](https://lms.memorare.ai/#pricing).

[Terms of Use](https://lms.memorare.ai/) · [Privacy Policy](https://lms.memorare.ai/)

---

<a id="faq"></a>

## FAQ

### What is memorare LMS?

An AI-native LMS and agentic system for course creation, assessment, teaching, learning, and operations — live at **lms.memorare.ai**.

### How do I sign in?

Use Google or email via Memorare Auth. Sign-in must start from **https://lms.memorare.ai** (or the macOS app, which loads that URL).

### What is the macOS app?

A lightweight Tauri shell around the production site (~6 MB). Updates to the LMS appear as soon as production is deployed.

### How does pricing work?

Start free to explore, subscribe for monthly capacity, or contact us for enterprise deployment.

---

<a id="get-started"></a>

## Get started

**[Explore Our Platform](https://lms.memorare.ai/)**

---

<p align="center">
  © 2026 <a href="https://memorare.ai/">memorare.ai</a> — 845 Third Avenue, 6th Fl, New York, NY 10022 — Made in U.S.A.<br />
  <a href="https://lms.memorare.ai/">Terms of Use</a> ·
  <a href="https://lms.memorare.ai/">Privacy Policy</a> ·
  <a href="https://lms.memorare.ai/">About</a> ·
  <a href="https://lms.memorare.ai/">Contact</a><br /><br />
  <a href="https://lms.memorare.ai/">Explore Our Platform</a> ·
  <a href="#readme-top">Back to top ↑</a>
</p>