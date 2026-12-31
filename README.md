<a name="readme-top"></a>

<h2 align="center">
  <a href="https://lms.memorare.ai/">
    <img width="55%" src="images/memorare-logo-wordmark.png" alt="memorare LMS" />
  </a>
</h2>

<p align="center">
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/platform-lms.memorare.ai-2ea44f?style=flat-square" alt="Live platform" />
  </a>
  <a href="https://memorare.ai/" target="_blank">
    <img src="https://img.shields.io/website?url=https://memorare.ai&up_message=memorare.ai&style=flat-square" alt="Website" />
  </a>
  <a href="https://lms.memorare.ai/#pricing" target="_blank">
    <img src="https://img.shields.io/badge/pricing-view-blue?style=flat-square" alt="Pricing" />
  </a>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a>
  ·
  <a href="#features">Features</a>
  ·
  <a href="#access">Web &amp; desktop</a>
  ·
  <a href="#deployment">Deployment</a>
  ·
  <a href="#development">Development</a>
  ·
  <a href="#faq">FAQ</a>
</p>

# memorare LMS — AI-native learning and campus agents

> “Course creation, teaching, and assessment — with coordinated agents that know your materials, not just the public internet.”

**[memorare LMS](https://lms.memorare.ai/)** is an all-in-one education platform: paths and catalogs for instructors, learning and analytics for learners, and **agentic tools inside courses** (chat, agents, memorare claw) on a single campus workspace.

Sign-in is unified through **[Memorare Auth](https://auth.memorare.ai)** (Google and email). The hosted product at **lms.memorare.ai** is the source of truth; the macOS app is a lightweight native shell around that URL.

> [!TIP]
> **[Open the platform](https://lms.memorare.ai/)** — no install required. Use the desktop app when you want a dedicated window on macOS.

![memorare LMS — Learning Hub with featured courses, course composer, and campus agents](.github/assets/memorare-lms-dashboard.jpg)

---

<a id="how-it-works"></a>

## How it works

memorare LMS connects **instructional workflows** (authoring, scheduling, assessment) with **AI agents** grounded in course context. Instructors build and deliver content; learners progress through paths; agents answer and assist using materials tied to each course — not a disconnected generic chatbot.

Compared to bolting a chat UI onto a legacy LMS, agents, tools, and operations share one session model, one sign-in, and one place to manage courses and analytics.

| Layer | Role |
| ----- | ---- |
| **Learning hub** | Discovery, enrollment, learner home |
| **Course workspace** | Content, agents, chat, assessments |
| **Instructor console** | Catalog, analytics, configuration |
| **Auth** | Memorare Auth SSO → `lms.memorare.ai` |

---

<a id="features"></a>

## Features

- **📚 Course creation** — Paths, catalogs, composers, and instructor tooling.
- **🎓 Teach & assess** — Delivery, quizzes, and learner progress in one system.
- **🤖 Campus agents** — Course-grounded agents; explore agents, chat, and tools without leaving the LMS.
- **🦞 Agentic workflows** — memorare claw and related flows for AI-assisted campus operations.
- **📊 Analytics** — Learner and agent analytics for instructional and operational insight.
- **🔐 Secure access** — Memorare Auth; instructor vs learner portals.

[Explore the platform](https://lms.memorare.ai/) · [Pricing](https://lms.memorare.ai/#pricing)

---

<a id="access"></a>

## Access memorare from anywhere

Use the same account and the same production URL whether you are in a browser or the macOS app.

| Surface | What you get |
| -------- | ------------- |
| **Web** | Full LMS at [lms.memorare.ai](https://lms.memorare.ai/) |
| **macOS app** | Tauri web shell (~6 MB) — opens the live site in a native window |
| **Learner portal** | Learner-facing host (when configured for your deployment) |

### macOS desktop

The installer is a **web shell**, not a 400 MB offline bundle. Updates to the LMS appear as soon as production is deployed.

| | |
|---|---|
| **Requires** | macOS 11+, internet |
| **Size** | ~6–15 MB (universal DMG) |
| **Share** | `Memorare-LMS-web-shell-universal-0.1.0.dmg` |

First open may require **Control-click → Open** (ad-hoc signing for testing). If macOS reports quarantine:

```bash
xattr -dr com.apple.quarantine "/Applications/Memorare LMS.app"
```

---

<a id="deployment"></a>

## Deployment modes

### Hosted (recommended)

**[lms.memorare.ai](https://lms.memorare.ai/)** — managed production; sign in and start building. Subscription and credits are handled on-platform.

### Self-hosted / development

The full application is a **Next.js** stack (React 19) with optional **Tauri 2** desktop packaging. Typical production layout: `npm run build`, process manager (e.g. PM2), reverse proxy (e.g. Caddy) to your domain.

```bash
npm install
npm run dev              # http://localhost:3000
npm run build && npm start
```

Desktop web shell (from the application repo):

```bash
npm run desktop:prepare:shell
npm run desktop:package:test
```

### Enterprise

Perpetual license, on-premise or private cloud, air-gapped options — [contact memorare](https://lms.memorare.ai/).

---

<a id="development"></a>

## Development

| Goal | Start here |
| ---- | ---------- |
| Run locally | `npm run dev` |
| Production build | `npm run build` → `npm start` |
| macOS DMG | `npm run desktop:package:test` |
| Live product | [lms.memorare.ai](https://lms.memorare.ai/) |

### This repository

**[memorarem-bimsara](https://github.com/Bimsara132/memorarem-bimsara)** — public README, branding (`images/`), and screenshot assets for memorare LMS. The main Next.js application is maintained and deployed separately to **lms.memorare.ai**.

---

<a id="faq"></a>

## FAQ

**What is memorare LMS?**  
An AI-native LMS and agentic system for creation, assessment, teaching, learning, and campus operations.

**How do I sign in?**  
Google or email via Memorare Auth at **https://lms.memorare.ai**. OAuth must use the production origin (not loopback).

**What is the macOS app?**  
A small Tauri window that loads the same URL as the website.

**How does pricing work?**  
[Free exploration](https://lms.memorare.ai/), monthly subscription from **$9.95 USD**, enterprise and credit packs on the pricing page.

---

## Get started

**[Explore Our Platform →](https://lms.memorare.ai/)**

---

<p align="center">
  <sub>README layout inspired by leading open AI platform docs · Last updated 31 December 2026</sub><br /><br />
  © 2026 <a href="https://memorare.ai/">memorare.ai</a> — 845 Third Avenue, 6th Fl, New York, NY 10022<br />
  <a href="https://lms.memorare.ai/">Terms</a> ·
  <a href="https://lms.memorare.ai/">Privacy</a> ·
  <a href="https://lms.memorare.ai/">Contact</a> ·
  <a href="#readme-top">Back to top ↑</a>
</p>