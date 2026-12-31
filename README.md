<a name="readme-top"></a>

<p align="center">
  <a href="https://lms.memorare.ai/">
    <img src="images/memorare-logo-wordmark.png" alt="memorare.ai" width="55%" />
  </a>
</p>

<h1 align="center">AI-Native LMS &amp; Agentic System for Campus</h1>

<p align="center">
  <strong>All-in-one in the new ed platform of the future.</strong><br />
  Secure, coordinated agents and apps for course creation, assessment, teaching, learning, and all kinds of operations.
</p>

<p align="center">
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/platform-lms.memorare.ai-blue" alt="Live platform" />
  </a>
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/Explore-Our%20Platform-2ea44f" alt="Explore our platform" />
  </a>
  <a href="https://memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/website-memorare.ai-blue" alt="Website" />
  </a>
  <a href="https://github.com/Bimsara132/memorarem-bimsara/blob/main/LICENSE" target="_blank">
    <img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License" />
  </a>
</p>

<p align="center">
  <a href="#platform">Platform</a>
  ·
  <a href="#whats-included">What's included</a>
  ·
  <a href="#pricing">Pricing</a>
  ·
  <a href="#faq">FAQ</a>
  ·
  <a href="#quick-start">Quick start</a>
  ·
  <a href="#repository-layout">Repository</a>
</p>

---

**[memorare LMS](https://lms.memorare.ai/)** is an **AI-native learning management system** and **agentic campus layer** in one workspace. Faculty, learners, and staff get course creation, teaching, assessment, and institutional operations—with **Chat**, **Agents**, and **Tools** that stay inside the LMS instead of scattered across add-ons.

**[Explore our platform →](https://lms.memorare.ai/)**

This repository contains the **open reference UI** (HTML/CSS templates, Learning Hub routes, and dev scripts) that powers the product experience at **[lms.memorare.ai](https://lms.memorare.ai/)**. Wire it to memorare APIs for a full deployment, or self-host the templates behind your gateway.

| | |
|---|---|
| **Product** | [https://lms.memorare.ai/](https://lms.memorare.ai/) |
| **Positioning** | AI-native LMS + coordinated campus agents |
| **For** | Higher ed, K–12, workforce L&D, training providers |
| **This repo** | Presentation layer & Learning Hub templates |

> [!TIP]
> Try the live product at **[lms.memorare.ai](https://lms.memorare.ai/)**, or preview templates locally:
>
> ```bash
> python3 scripts/nocache-server.py
> ```
>
> Open **http://localhost:8080/** → Learning Hub catalog.

![memorare LMS — Learning Hub with featured courses, course composer, and campus agents](.github/assets/memorare-lms-dashboard.jpg)

---

## Platform

Four pillars from the **[lms.memorare.ai](https://lms.memorare.ai/)** experience:

| Pillar | What it means |
|--------|----------------|
| **Course creation** | Build and deliver learning paths |
| **Teach & assess** | Teaching, learning, and assessment in one flow |
| **Agentic system** | Coordinated campus AI agents inside courses |
| **Secure operations** | All-in-one institutional LMS with policy-aware access |

```text
┌────────────────────────────────────────────────────────────────────┐
│                      lms.memorare.ai                                │
├──────────────┬─────────────────────────────────────────────────────┤
│ Campus shell │ Course creation · teach & assess · operations       │
│ Agents       │ memorarem agent · Genius / Teacher Assistant        │
│              │ Create agent · agent gallery · tools & chat         │
└──────────────┴─────────────────────────────────────────────────────┘
                                 │
                                 ▼
              ┌─────────────────────────────────────┐
              │ memorare backend (your deployment)   │
              │ auth · courses · agents · LMS data   │
              └─────────────────────────────────────┘
```

Agents can use **LMS-connected data**—for recruiting, retention, mentoring, and learner support—while chats stay **grounded in course materials** and scoped to the active course.

---

## What's included

### AI-native LMS

All-in-one **course creation**, **assessment**, **teaching**, and **learning**—secure agents and apps in one campus workspace.

### Agentic system inside courses

Coordinate campus agents while you teach and learn—**Chat**, **Agents**, and **Tools** without leaving the LMS.

Example in-product pattern (from [lms.memorare.ai](https://lms.memorare.ai/)):

- **memorarem agent** answers in context—e.g. *“Module 3 quiz help”*
- Grounded in course materials, with suggestions tied to weekly readings
- Conversation saved to the course

### Operations included

Support teaching, learning, and **institutional operations** from one coordinated LMS—so staff and faculty are not juggling separate systems.

### Template repo (this project)

| Capability | In templates |
|------------|----------------|
| Learning Hub & catalog | `homepage/`, categories, featured, more courses |
| Create & manage courses | `createcourse/`, `manage/`, `coursedetails/` |
| Agents | `createagent/`, `allagents/`, `agentview/`, `memorareagent/` |
| Learner home | `homepage_learner/` |
| Embeds | `embed/` for portals and iframes |
| Genius workspace UI | `cch-genius-workspace` — Teacher Assistant pattern |

---

## ⭐ Features

- **📚 Course hub** — Catalog, composer, discovery rails, embeddable views  
- **✏️ Authoring** — Prompt-first course creation and admin surfaces  
- **🤖 Custom agents** — Builder with live preview; org-wide agent directory  
- **🎓 Teacher Assistant / Genius** — Full agent workspace in the course dashboard  
- **🔗 LMS-aware agents** — UX for course-grounded chat (wire to your RAG/API)  
- **👥 Instructor & learner** — Role-specific hub and homepage templates  
- **🎙️ Voice-ready composers** — Dictate / send on supported browsers  
- **♿ Accessible shell** — Labeled nav, landmarks, keyboard-friendly controls  

---

## Pricing

Plans on **[lms.memorare.ai](https://lms.memorare.ai/)** (summary):

| Plan | Summary |
|------|---------|
| **Free** | Get started and explore the platform; full access in test mode |
| **Subscription** | Build every month with recurring capacity (e.g. users, storage, monthly tokens) |
| **Enterprise** | Own the platform—perpetual source license, on-prem / cloud / air-gapped, any LLM, pilot → scale |
| **Buy credits** | Pay-as-you-go credits for additional usage |

Start free on the site, upgrade when you need capacity, or **[contact us](https://lms.memorare.ai/)** for institution-specific deployments.

---

## FAQ

**What is memorare LMS?**  
An AI-native LMS and agentic system—all-in-one for course creation, assessment, teaching, learning, and operations, with secure, coordinated agents and apps.

**What operations does it cover?**  
Course creation, assessment, teaching, learning, and related campus operations so faculty, learners, and staff work in one coordinated system.

**Can agents use LMS data?**  
Yes. Connect learning data to agents for recruiting, retention, mentoring, and support.

**How does pricing work?**  
Start free to explore, or upgrade for recurring capacity. Contact us for enterprise and campus-wide deployments.

Full FAQ: **[lms.memorare.ai](https://lms.memorare.ai/)**

---

## Security and data sovereignty

Learning content and agent transcripts belong in **your** boundary. Enterprise options on [lms.memorare.ai](https://lms.memorare.ai/) include on-premise, your cloud, or air-gapped deployment and **your choice of LLM**.

This UI repository ships **no secrets** and **no student data**. When you connect templates to production APIs, use SSO/LTI, role-scoped agent knowledge, and short-lived tokens for chat and composers.

---

## Quick start

From `memorareai-template` (or this repo once templates are added):

```bash
python3 scripts/nocache-server.py
```

| Step | Action |
|------|--------|
| 1 | Open **http://localhost:8080/** |
| 2 | Entry: `lmstemplate/templates 2/homepage/homepage.html` |
| 3 | Navigate **Create agent**, **All agents**, courses, and manage flows |

```bash
npx --yes serve . -p 8080
```

**Production UX reference:** always compare against **[https://lms.memorare.ai/](https://lms.memorare.ai/)**.

---

## Deployment

| Mode | Description |
|------|-------------|
| **SaaS** | [lms.memorare.ai](https://lms.memorare.ai/) — explore, subscribe, or enterprise |
| **Self-hosted UI** | Deploy this template tree to static hosting; connect your memorare APIs |
| **Enterprise** | Full platform ownership per [pricing](https://lms.memorare.ai/) |

---

## Repository layout

```text
memorareai-template/
├── index.html                 → Learning Hub redirect
├── images/
│   └── memorare-logo-wordmark.png
├── scripts/nocache-server.py
└── lmstemplate/templates 2/   → homepage, createagent, courses, agents, …
```

---

## Development

```bash
node scripts/split-hub-pages.mjs
node scripts/scaffold-createcourse-page.mjs
```

| CSS prefix | Area |
|------------|------|
| `cch-*` | Creator / course hub |
| `smodal-*` | App shell |
| `cch-genius-workspace` | In-course agent workspace |

---

## Related projects (patterns)

| Project | Inspiration |
|---------|-------------|
| [Onyx](https://github.com/onyx-dot-app/onyx) | Agent + knowledge UX, deployment narrative |
| [OpenClaw](https://github.com/openclaw/openclaw) | Composable agents, docs structure |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | Tool-forward agent harness |
| [Moodle](https://github.com/moodle/moodle) | Course-centric LMS and community |

---

## Contributing

Fork, edit templates, preview with `python3 scripts/nocache-server.py`, open a PR with screenshots. No credentials or real roster data in commits.

---

## License

Copyright © [memorare.ai](https://memorare.ai/). Apache License 2.0 unless stated otherwise in `LICENSE`.

<p align="center">
  © 2026 <a href="https://memorare.ai/">memorare.ai</a> ·
  <a href="https://lms.memorare.ai/">lms.memorare.ai</a> ·
  Made in U.S.A.<br />
  <a href="https://lms.memorare.ai/">Explore our platform</a> ·
  <a href="#readme-top">Back to top ↑</a>
</p>