<a name="readme-top"></a>

<h2 align="center">
  <a href="https://lms.memorare.ai/">
    <img width="55%" src="images/memorare-logo-wordmark.png" alt="memorare ai" />
  </a>
</h2>

<p align="center">
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/memorare%20ai-platform-2ea44f?style=flat-square" alt="memorare ai platform" />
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
  <a href="#pricing">Pricing</a>
  ·
  <a href="#access">Web &amp; desktop</a>
  ·
  <a href="#deployment">Deployment</a>
  ·
  <a href="#faq">FAQ</a>
</p>

# memorare ai — AI-native learning and campus agents

> “Course creation, teaching, and assessment — with coordinated agents that know your materials, not just the public internet.”

**[memorare ai](https://lms.memorare.ai/)** is an all-in-one education platform from **[memorare.ai](https://memorare.ai/)**: catalogs and authoring for instructors, learning and analytics for learners, and **agentic tools inside courses** on one campus workspace.

Sign-in uses **[Memorare Auth](https://auth.memorare.ai)** (Google and email). The live platform is at **[lms.memorare.ai](https://lms.memorare.ai/)**; the macOS app is a lightweight native shell around that URL.

> [!TIP]
> **[Open memorare ai](https://lms.memorare.ai/)** — no install required.

![memorare ai — Learning Hub with featured courses, course composer, and campus agents](.github/assets/memorare-lms-dashboard.jpg)

---

<a id="how-it-works"></a>

## How it works

Instructional workflows (authoring, scheduling, assessment) share one system with **AI agents** grounded in course context. Instructors build and operate courses; learners consume content and progress through paths; agents chat and assist using materials tied to each course.

| Layer | Role |
| ----- | ---- |
| **Learning hub** | Discovery, recommendations, learner home, browse |
| **Course workspace** | Learn, discuss, bookmarks, progress, schedules |
| **Instructor console** | Catalog, manage courses, users, analytics, tools |
| **Agents** | Explore, create, configure, chat, campus claw flows |
| **Auth &amp; billing** | Memorare Auth SSO, profiles, subscriptions and credits |

---

<a id="features"></a>

## Features

### Identity, roles, and access

- **🔐 Memorare Auth SSO** — Google and email; OAuth callback on production origin.
- **🔁 Instructor ↔ learner** — Switch roles; instructor sidebar vs learner chrome; optional **learner portal** hostname.
- **👤 Profiles** — Public profile, courses, skills, credentials, pathways, programs.
- **🖥️ macOS desktop** — Tauri web shell; hosted sign-in and desktop handoff for native builds.
- **🌐 Public marketing** — v2 landing, register, memorare claw entry, demo and legacy login flows.

### Courses and content

- **📚 Course catalog &amp; manage** — Catalog browse, **all-courses** management, create / edit / schedule.
- **🧭 Learning experience** — Per-course learn view, **progress**, **discussion**, **bookmarks**, **dates**.
- **✍️ Authoring** — **Course creator**, **creator v2**, creation prompts, **explore course templates**, custom courses.
- **🧩 edX-oriented APIs** — Catalog, import, syllabus and description generation, course images, agentic assists, course modes and prompts.
- **🎙️ Voice** — Creator voice flows and usage tracking (ElevenLabs integration in app).

### Agents and AI

- **🤖 Explore agents** — Curated agent catalog for campus use cases.
- **➕ Build agents** — Create, configure, and edit agents; agent chat and mentor-style sidebar agents.
- **💬 Chat** — Course and platform chat APIs; agent configure sessions.
- **🦞 memorare claw** — Dedicated claw experience and login-claw entry.
- **🛠️ Tools &amp; customize** — Tools hub and per-tool customization (`/tools`, `/customize`).
- **🔗 memorare ecosystem** — Team, Agents, Twin, Ed, CRM, Open Canvas, Credentials on [memorare.ai](https://memorare.ai/).

### Analytics and operations

- **📊 Learner analytics** — Courses, users (registered, active, at-risk), pathways, programs, resources.
- **🧑‍🏫 Mentor analytics** — Mentors, financial, topics, transcripts; **Ask AI** insights.
- **📈 Engagement** — Credentials and skills engagement views.
- **🤖 Agent analytics** — Messages, topics, transcripts, retention, reports, imports, financial, users.
- **👥 Administration** — Users, invite, learners, instructors, earnings, configure, notifications.
- **📖 Support** — Support AI knowledge base; platform status.

### Learner experience

- **🏠 Learner home** — Home, dashboard, browse, discover, recommended courses.
- **📖 Enrolled courses** — Course list and deep-linked **course content** modules.
- **🎯 Paths** — Pathways and programs in profile and analytics.

### Billing and commercial

- **💳 Subscriptions** — Monthly plans, checkout, cancel flow, billing success pages.
- **🪙 Credits &amp; usage** — Credit packs, usage summary, sync credits, discount validation.
- **🔔 Webhooks** — Billing webhooks for payment provider integration.

### Platform

- **🔌 REST APIs** — Agents, billing, chat, creator-v2, edX, uploads, auth, control panel (`/cp`).
- **🧱 Self-host ready** — Next.js 16 app; PM2 + reverse proxy deployment pattern.

[Explore memorare ai](https://lms.memorare.ai/) · [Pricing](https://lms.memorare.ai/#pricing)

---

<a id="pricing"></a>

## Pricing

Start building on **[memorare ai](https://lms.memorare.ai/#pricing)**.

| Plan | Highlights |
| ------ | ------------ |
| **Free** | Explore the platform; full access in test mode. |
| **Subscription** | **$9.95 USD / month** — 50 users, 1 GB storage, 300,000 tokens/month; cancel anytime. |
| **Enterprise** | Perpetual source license; on-premise, private cloud, or air-gapped; any LLM; pilot → scale. |
| **Buy credits** | $5 / $20 / $100 / custom — usage-based credits on-platform. |

[Terms](https://lms.memorare.ai/) · [Privacy](https://lms.memorare.ai/)

---

<a id="access"></a>

## Access memorare ai from anywhere

| Surface | What you get |
| -------- | ------------- |
| **Web** | Full platform at [lms.memorare.ai](https://lms.memorare.ai/) |
| **macOS app** | Tauri web shell (~6 MB) — same URL in a native window |
| **Learner portal** | Optional learner-facing host for your deployment |

### macOS desktop

Web shell only (not a full offline copy). Requires **macOS 11+** and internet.

```bash
xattr -dr com.apple.quarantine "/Applications/Memorare LMS.app"
```

Use **`Memorare-LMS-web-shell-universal-0.1.0.dmg`** (~6–15 MB). *(Installer filename may still say “LMS”; the app loads memorare ai at lms.memorare.ai.)*

---

<a id="deployment"></a>

## Deployment modes

### Hosted (recommended)

**[lms.memorare.ai](https://lms.memorare.ai/)** — production memorare ai SaaS.

### Self-hosted / development

```bash
npm install
npm run dev
npm run build && npm start
npm run desktop:package:test   # macOS DMG
```

See `docs/deployment-self-hosted.md` and `ecosystem.config.cjs` in the application repository.

### This GitHub repository

**[memorarem-bimsara](https://github.com/Bimsara132/memorarem-bimsara)** — README, branding, and screenshots for **memorare ai**. Application source deploys to **lms.memorare.ai**.

---

<a id="faq"></a>

## FAQ

**What is memorare ai?**  
The AI-native education platform from memorare.ai: courses, campus agents, assessment, analytics, tools, and billing in one product. Sign in at **lms.memorare.ai**.

**What can agents do?**  
Course-grounded chat, configurable campus agents, explore catalog, claw flows, and agent analytics tied to your learning data.

**How do I sign in?**  
Google or email via Memorare Auth at **https://lms.memorare.ai**.

**What is the macOS app?**  
A small window around the live memorare ai site — always up to date with production.

**How does pricing work?**  
Free tier, **$9.95/mo** subscription, credit packs, and enterprise — on the [pricing page](https://lms.memorare.ai/#pricing).

---

## Get started

**[Explore memorare ai →](https://lms.memorare.ai/)**

---

<p align="center">
  <sub>Last updated 31 December 2026</sub><br /><br />
  © 2026 <a href="https://memorare.ai/">memorare.ai</a> — 845 Third Avenue, 6th Fl, New York, NY 10022<br />
  <a href="https://lms.memorare.ai/">Terms</a> ·
  <a href="https://lms.memorare.ai/">Privacy</a> ·
  <a href="https://lms.memorare.ai/">Contact</a> ·
  <a href="#readme-top">Back to top ↑</a>
</p>