<a name="readme-top"></a>

<p align="center">
  <a href="https://lms.memorare.ai/">
    <img src="images/memorareailogo.png" alt="memorare.ai" width="140" />
  </a>
</p>

<h1 align="center">memorare LMS</h1>

<p align="center">
  <strong>The learning layer where courses, catalogs, and AI agents share one campus-grade shell.</strong>
</p>

<p align="center">
  <a href="https://lms.memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/demo-lms.memorare.ai-blue" alt="Live demo" />
  </a>
  <a href="https://memorare.ai/" target="_blank">
    <img src="https://img.shields.io/badge/website-memorare.ai-blue" alt="Website" />
  </a>
  <a href="https://github.com/memorareai/memorareai/blob/main/LICENSE" target="_blank">
    <img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License" />
  </a>
  <a href="lmstemplate/" target="_blank">
    <img src="https://img.shields.io/badge/templates-HTML%20%2F%20CSS-lightgrey" alt="Templates" />
  </a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a>
  ·
  <a href="#how-memorare-lms-works">How it works</a>
  ·
  <a href="#-features">Features</a>
  ·
  <a href="#deployment">Deployment</a>
  ·
  <a href="#documentation-map">Docs map</a>
  ·
  <a href="#related-projects">Inspired by</a>
</p>

---

> “Every LMS has a chat widget. We wanted **agents in the workflow**—next to the catalog, inside the course, on the instructor’s desk—not buried in settings.”

**[memorare LMS](https://lms.memorare.ai/)** is the open learning experience for **[memorare.ai](https://memorare.ai/)**: a **course hub**, **creator composer**, and **multi-agent workspace** (Teacher Assistant, course builder, student affairs, operations, and custom agents) in a single, institution-branded UI.

This repository is the **reference front end**—production HTML/CSS templates, shared shell components, and small dev utilities. Pair it with memorare’s APIs (auth, enrollments, courses, agents, analytics) for a full stack, or host the templates alone behind your gateway.

| | |
|---|---|
| **Live product** | [https://lms.memorare.ai/](https://lms.memorare.ai/) |
| **Audience** | Higher ed, K–12, workforce L&D, training providers |
| **What you ship** | Catalog + authoring + agent catalog + in-context Genius workspace |
| **This repo** | Static templates, no secrets, self-hostable presentation layer |

> [!TIP]
> Preview the Learning Hub locally in one command:
>
> ```bash
> python3 scripts/nocache-server.py
> ```
>
> Then open **http://localhost:8080/** (redirects to the catalog homepage).

---

## How memorare LMS works

memorare LMS combines two ideas that are usually separate products:

1. **A learning platform** — courses, categories, enrollment patterns, instructor admin (the reliability educators expect from systems like [Moodle](https://github.com/moodle/moodle)).
2. **An agent platform** — configurable assistants, chat workspaces, voice-ready composers, and org-wide agent directories (the product depth you see in stacks like [Onyx](https://github.com/onyx-dot-app/onyx), [OpenClaw](https://github.com/openclaw/openclaw), or [Hermes Agent](https://github.com/nousresearch/hermes-agent)).

```text
┌──────────────────────────────────────────────────────────────────┐
│                    lms.memorare.ai (browser)                      │
├─────────────┬────────────────────────────────────────────────────┤
│ Shell       │ Learning surfaces                                   │
│ · Sidebar   │ · Catalog / homepage / learner home                 │
│ · Agents    │ · Course details · create & manage courses          │
│ · Profile   │ · Agent gallery · create agent · Genius workspace   │
└─────────────┴────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌────────────────────────────────┐
              │ memorare services (your deploy) │
              │ SSO · courses · agents · RAG   │
              └────────────────────────────────┘
```

**Templates** in this repo define the UX contract: composers, tabs, chat columns, and admin shells. **Your backend** supplies users, content, streaming agent replies, tools, and permissions—the same split many agent products use between a rich client and a policy-aware API.

Hub pages use **scoped CSS** and `:has()` mode switches (for example `#agent-pick-genius-ai`) so agent workspaces can open inside the course dashboard without a heavy SPA framework—helpful for static hosting and fast institutional rollouts.

---

## ⭐ Features

- **📚 Course hub:** Catalog homepage, categories, featured rails, extended listings, and embeddable fragments for parent portals.
- **✏️ Creator composer:** Prompt-first “build a course” entry and guided create-course flows.
- **🤖 Custom agents:** Create-agent workspace with live chat preview; browse all agents and open dedicated agent views.
- **🎓 Genius AI (Teacher Assistant):** Full-height `cch-genius-workspace` inside the dashboard—chat, panels, channels (UI-ready for API wiring).
- **👥 Role-aware UX:** Instructor hub patterns vs `homepage_learner` for learners; agent column variants under `memorareagent/`.
- **🎙️ Voice-ready prompts:** Dictate/send affordances on composers (browser Speech APIs where enabled).
- **🧩 Portable pages:** Each route under `lmstemplate/templates 2/` ships with colocated assets for CDN or path-based deploys.
- **♿ Accessible shell:** Landmarks, labeled controls, keyboard-friendly navigation (`smodal-*` sidebar patterns).

memorare LMS is designed to work with **hosted or self-hosted** model and agent runtimes—you bring the provider; templates stay provider-agnostic.

---

## Security and data sovereignty

Institutional learning data and agent transcripts are sensitive. A full memorare deployment should keep **authentication, course content, and agent logs** inside your chosen boundary (campus VPC, sovereign cloud, or managed region).

This repository ships **UI only**—no API keys, no student PII, no default telemetry. When you connect templates to memorare APIs:

- Enforce **SSO / LTI** at the edge before serving hub HTML.
- Scope **agent knowledge** per course, role, and tenant.
- Use **short-lived tokens** for composer and chat endpoints.
- Prefer **self-hosted** static assets or your own CDN origin for white-label installs.

---

## Access memorare LMS from everywhere

| Surface | Who | What |
|---------|-----|------|
| **Web — Learning Hub** | Instructors & admins | Catalog, composer, agent entry, course admin |
| **Web — Learner home** | Students | Discovery and learner-oriented hub |
| **In-course Genius workspace** | Teachers & TAs | Agent assistant alongside course context |
| **Embed routes** | Portals & intranets | Partial catalog HTML for iframes and mashups |
| **Agent column** | Instructor / learner embeds | Side rail agents without leaving the page |

Same navigation and design tokens apply across surfaces so agents feel **native to the LMS**, not third-party widgets.

---

## Quick start

**Prerequisites:** Modern browser; optional Python 3.9+ or Node 18+.

From the repository root (`memorareai-template`):

```bash
python3 scripts/nocache-server.py
```

| Step | Action |
|------|--------|
| 1 | Open **http://localhost:8080/** |
| 2 | You land on `lmstemplate/templates 2/homepage/homepage.html` |
| 3 | Explore **Create agent**, **All agents**, **Manage**, and course flows via hub navigation |

**Without Python:**

```bash
npx --yes serve . -p 8080
```

Use the nocache server while editing CSS so browsers do not serve stale styles.

---

## Deployment

### Managed (reference)

**[lms.memorare.ai](https://lms.memorare.ai/)** runs the same template families on memorare’s managed stack—use it as the visual and UX reference for your fork.

### Self-hosted (this repo)

| Mode | Best for | Includes |
|------|----------|----------|
| **Static templates** | Fast UI pilot, design system handoff | HTML/CSS/assets only; you wire `fetch` to your APIs |
| **Full memorare stack** | Production campus / enterprise | SSO, course service, agent runtime, analytics (outside this repo) |

**Checklist:**

1. Upload repo root (or only `lmstemplate/templates 2/`) to object storage or nginx.
2. Set **base paths** if not served from `/`.
3. Point composers and chat to your **agent API** (streaming, tools, RAG).
4. Cache-bust HTML on release; long-cache hashed static assets.
5. Use `embed/` for portal integrations.

---

## Repository layout

```text
memorareai-template/
├── index.html              → redirects to Learning Hub homepage
├── images/                 → shared brand assets
├── css/                    → extracted shared styles (e.g. creator hub)
├── scripts/
│   ├── nocache-server.py   → local preview (:8080)
│   ├── split-hub-pages.mjs → monolith → multi-page split
│   └── scaffold-*.mjs      → page generators
└── lmstemplate/
    ├── instructor/ · learner/
    └── templates 2/        → primary routes (see table below)
```

### Main routes (`lmstemplate/templates 2/`)

| Directory | Purpose |
|-----------|---------|
| `homepage/` | Catalog home, composer, agent picker |
| `homepage_learner/` | Learner-facing home |
| `createcourse/` · `coursedetails/` | Authoring and detail |
| `createagent/` · `allagents/` · `agentview/` | Agent builder and directory |
| `categories/` · `featured/` · `morecourses/` | Discovery |
| `manage/` · `users/` · `configure/` | Administration |
| `embed/` · `memorareagent/` | Embeds and agent column |

---

## Development

**Regenerate hub pages from monolith source:**

```bash
node scripts/split-hub-pages.mjs
```

**Scaffold pages:**

```bash
node scripts/scaffold-createcourse-page.mjs
node scripts/scaffold-configure-page.mjs
node scripts/scaffold-featured-page.mjs
```

**Conventions**

| Prefix | Meaning |
|--------|---------|
| `cch-*` | Creator / course hub |
| `smodal-*` | App shell & sidebar |
| `aws-*` · `cch-genius-workspace` | Agent workspace |

---

## Documentation map

| Goal | Start here |
|------|------------|
| Run locally | [Quick start](#quick-start) |
| Understand agents + courses together | [How memorare LMS works](#how-memorare-lms-works) |
| Find a screen to customize | [Main routes](#main-routes-lmstemplatetemplates-2) |
| Ship to production | [Deployment](#deployment) |
| Institution privacy posture | [Security and data sovereignty](#security-and-data-sovereignty) |
| Report bugs or request features | [GitHub Issues](https://github.com/memorareai/memorareai/issues) |

---

## Related projects (what we learned from)

memorare LMS is not a fork of these projects—we borrowed **patterns** that fit education + agents:

| Project | Link | What we took as inspiration |
|---------|------|-----------------------------|
| **Onyx** | [github.com/onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx) | Agent-first UX, self-host narrative, feature clarity, deployment story |
| **OpenClaw** | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) | One-command onboarding, “how it fits together,” documentation map |
| **Hermes Agent** | [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent) | Composable agent harness and tool-facing workflows |
| **Moodle** | [github.com/moodle/moodle](https://github.com/moodle/moodle) | Course-centric IA, roles, and long-lived open learning community |

---

## Roadmap

- [ ] Documented API binding examples (courses, enrollments, agent chat SSE)
- [ ] Shared single source for `cch-genius-workspace` CSS across pages
- [ ] LTI / SSO integration notes per environment
- [ ] Optional dark theme tokens for institutions
- [ ] Smoke tests: catalog → course → Genius chat

Track work via [GitHub Issues](https://github.com/memorareai/memorareai/issues).

---

## Contributing

1. Fork → branch → edit templates.  
2. Preview with `python3 scripts/nocache-server.py`.  
3. Open a PR with **screenshots** for UI changes.  
4. Do not commit secrets, real rosters, or unlicensed media.

---

## License

Copyright © memorare.ai.  
Licensed under the **Apache License 2.0** unless otherwise stated in `LICENSE`.

---

<p align="center">
  <a href="https://memorare.ai/">memorare.ai</a>
  ·
  <a href="https://lms.memorare.ai/">lms.memorare.ai</a>
  ·
  <a href="#readme-top">Back to top ↑</a>
</p>

<p align="center"><em>Learn with agents. Teach with agents. Run your institution on memorare.</em></p>