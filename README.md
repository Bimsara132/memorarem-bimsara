<a name="readme-top"></a>

<h2 align="center">
  <a href="https://lms.memorare.ai/">
    <img width="50%" src="images/memorare-logo-wordmark.png" alt="memorare ai" />
  </a>
</h2>

<p align="center">
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/platform-lms.memorare.ai-2ea44f?style=flat-square" alt="Platform" />
  </a>
  <a href="https://memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/website-memorare.ai-blue?style=flat-square" alt="Website" />
  </a>
  <a href="https://lms.memorare.ai/#pricing" target="_blank">
    <img src="https://img.shields.io/badge/Pricing%20%26%20plans-view-2563eb?style=flat-square" alt="Pricing and plans" />
  </a>
</p>

<h1 align="center">AI-Native LMS and Agentic System</h1>

<p align="center">
  <a href="https://lms.memorare.ai/"><img src="https://img.shields.io/badge/Explore%20Our%20Platform-lms.memorare.ai-2ea44f?style=for-the-badge" alt="Explore Our Platform" /></a>
  &nbsp;
  <a href="https://lms.memorare.ai/#pricing"><img src="https://img.shields.io/badge/Pricing%20%26%20plans-Free%20%7C%20Subscribe%20%7C%20Credits-2563eb?style=for-the-badge" alt="Pricing and plans" /></a>
</p>

> All-in-one in the new ed platform of the future. Secure, coordinated agents and apps for course creation, assessment, teaching, learning, and all kinds of operations.

**[memorare ai](https://lms.memorare.ai/)** is the campus platform from **[memorare.ai](https://memorare.ai/)** — one workspace where instructors author and operate courses, learners progress through paths, and **agents stay grounded in course materials** instead of generic public knowledge.

Beyond traditional LMS modules, memorare ai coordinates **Chat**, **Agents**, and **Tools** inside the same sign-in and the same data model faculty and learners already use.


> [!TIP]
> Try it in the browser — no install required:
> ```
> open https://lms.memorare.ai/
> ```

![memorare ai — Learning Hub with featured courses, course composer, and campus agents](.github/assets/memorare-lms-dashboard.png)

---

## How memorare ai works

memorare ai connects **instructional workflows** (authoring, scheduling, assessment) with **campus agents** that read from course context. Instructors build and deliver learning paths; learners teach, learn, and assess in one system; agents answer and assist using materials tied to each course.

Compared to bolting a separate chatbot onto a legacy LMS, agents, analytics, and operations share one coordinated platform — so faculty, learners, and staff are not switching tools or duplicating logins.

Instead of agents that only know the public internet, memorare ai keeps **chat saved to the course**, mentor flows, and analytics on the same learning data your institution already owns.

## ⭐ Features

- **📚 Course Creation:** Build and deliver learning paths — catalog, manage, creator, templates, and schedules.
- **🎓 Teach & Assess:** Teaching, learning, and assessment in one institutional workspace.
- **🤖 Agentic System:** Coordinated campus AI agents — explore, create, configure, and chat.
- **🦞 memorare claw:** Dedicated claw experiences for AI-assisted campus operations.
- **💬 Chat & Tools:** Course-grounded chat, tools hub, and customize flows without leaving the platform.
- **📊 Analytics:** Learner analytics, agent analytics, mentors, engagement, and operational reports.
- **👤 Profiles & paths:** Skills, credentials, pathways, and programs for learners and instructors.
- **💳 Billing:** Subscriptions, credits, and usage — see **[Pricing & plans](https://lms.memorare.ai/#pricing)**.

memorare ai runs on **[Memorare Auth](https://auth.memorare.ai)** (Google and email) and connects to the broader **[memorare.ai](https://memorare.ai/)** ecosystem — Team, Twin, Ed, CRM, Open Canvas, and more.

Learn more on **[memorare.ai](https://memorare.ai/)**, **[Explore Our Platform](https://lms.memorare.ai/)**, and **[Pricing & plans](https://lms.memorare.ai/#pricing)**.

---

## Security and Sign-In

<p align="center">
  <img src="images/memorareailogo.png" alt="memorare ai" width="35%" />
</p>

Campus data and access need a single, trusted front door. memorare ai uses **Memorare Auth** for SSO, with production OAuth on **https://lms.memorare.ai** so sign-in, agents, and billing share one session model.

Instructor and learner experiences use **role-aware** navigation; optional **learner portal** hostnames support split learner-facing deployments while keeping the same agent and course logic on the backend.

You control where the app runs: **hosted SaaS** at lms.memorare.ai, **self-hosted** Next.js behind your reverse proxy, or **enterprise** on-premise and air-gapped pilots.

---

## Access memorare ai from anywhere

The same platform and permissions apply whether you open a browser or the macOS shell.

- **Web** — Full memorare ai at [lms.memorare.ai](https://lms.memorare.ai/): courses, agents, analytics, and billing.
- **macOS app** — Lightweight Tauri web shell (~6 MB) that loads the live platform; always up to date with production.
- **Learner portal** — Optional learner-facing host for your deployment.
- **Desktop handoff** — Native macOS builds can complete Memorare Auth in the system browser and return to the app.

---

## 🚀 Deployment modes

> Production today is **[lms.memorare.ai](https://lms.memorare.ai/)** (hosted). Self-hosted and enterprise options use the Next.js application with PM2/Caddy or your own stack — see `docs/deployment-self-hosted.md` in the application repository.

memorare ai supports two common paths:

#### Hosted memorare ai

The full product on **lms.memorare.ai** — recommended for teams that want to start immediately. Includes course workspace, agents, analytics, subscriptions, and credits without operating your own servers.

#### Self-hosted / macOS shell

Run the Next.js app on your infrastructure, or ship the **macOS web shell** DMG for users who want a dedicated window:

```bash
npm install && npm run dev
npm run build && npm start
npm run desktop:package:test   # macOS DMG (~6 MB)
```

> [!TIP]  
> **To try memorare ai for free without deploying, visit [lms.memorare.ai](https://lms.memorare.ai/)** — full access in test mode on the Free tier.

---

## 💳 Pricing & plans

Start building with **memorare ai** — **Free**, **Subscription**, and **credit packs** on the live platform.

<p align="center">
  <a href="https://lms.memorare.ai/#pricing"><strong>Pricing &amp; plans</strong></a><br />
  <sub><a href="https://lms.memorare.ai/#pricing">lms.memorare.ai/#pricing</a></sub>
</p>

<p align="center">
  <a href="https://lms.memorare.ai/"><img src="https://img.shields.io/badge/Try%20for%20free-lms.memorare.ai-2ea44f?style=flat-square" alt="Try for free" /></a>
  <a href="https://lms.memorare.ai/#pricing"><img src="https://img.shields.io/badge/Subscription-from%20%249.95%2Fmo-2563eb?style=flat-square" alt="Subscription from $9.95 per month" /></a>
</p>

---

## 🏢 Enterprise

Own the entire platform

- Full source under a perpetual license
- Deploy it on-premise, in your cloud, or air-gapped
- Run any LLM
- Start with a pilot, then scale up into your system

<p align="center">
  <a href="https://memorare.ai/contact"><img src="https://img.shields.io/badge/Enterprise-contact%20sales-111827?style=flat-square" alt="Contact sales" /></a>
  <a href="https://lms.memorare.ai/#pricing"><img src="https://img.shields.io/badge/All%20plans-pricing%20%26%20plans-2563eb?style=flat-square" alt="All plans pricing" /></a>
</p>

---

## 👪 Community & contact

Questions about pilots, enterprise, or partnerships — **[Contact](https://memorare.ai/contact)** or visit **[memorare.ai](https://memorare.ai/)**.

---

<p align="center">
  © 2026 <a href="https://memorare.ai/">memorare.ai</a> — 845 Third Avenue, 6th Fl, New York, NY 10022 — Made in U.S.A.<br />
  <a href="https://lms.memorare.ai/">Terms of Use</a> ·
  <a href="https://lms.memorare.ai/">Privacy Policy</a> ·
  <a href="https://lms.memorare.ai/">About</a> ·
  <a href="https://memorare.ai/contact">Contact</a><br /><br />
  <a href="https://lms.memorare.ai/">Explore Our Platform</a> ·
  <a href="https://lms.memorare.ai/#pricing">Pricing &amp; plans</a> ·
  <a href="#readme-top">Back to top ↑</a>
</p>