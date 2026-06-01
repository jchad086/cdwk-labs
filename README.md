# CDWK Labs

**AI-enabled delivery. Intelligent automation. Digital operations.**

[cdwk.ca](https://cdwk.ca) — Toronto, ON

---

## About

CDWK Labs is a boutique consultancy focused on AI-enabled product delivery and intelligent automation. We work with federal and provincial government, regulated enterprise, and growing businesses to design and ship solutions that turn complex business processes into efficient, scalable operations.

We've established automation Centres of Excellence, shipped AI-enabled government products, led enterprise-wide workflow modernization, and helped organizations adopt emerging technology responsibly. We understand how organizations actually work — and what it takes to change them.

---

## What We Do

| Service | Description |
|---|---|
| **AI-Enabled Product Delivery** | Discovery to deployment — requirements, solution design, and measurable outcomes |
| **Intelligent Automation & Agent Design** | AI agents and agentic workflows that replace manual, repetitive work at scale |
| **AI Strategy & Governance** | Roadmaps, governance frameworks, and Centre of Excellence design |
| **Digital Operations for SMBs** | Freeing up capacity so growing businesses can focus on higher-value work |
| **Process Analysis & Service Design** | Workflow mapping, journey analysis, and service design as the foundation for AI |
| **Agile Delivery Leadership** | Structured sprints, stakeholder alignment, and continuous improvement |

---

## This Repository

This repo contains the source for [cdwk.ca](https://cdwk.ca) — a single-file static site built with semantic HTML, CSS, and vanilla JavaScript.

### Design decisions

- **Single file** — no build toolchain, no dependencies, no framework overhead. The entire site is one deployable `index.html`.
- **Self-hosted fonts** — DM Serif Display and DM Sans loaded via Google Fonts for a distinctive typographic voice.
- **CSS custom properties** — all design tokens (color, spacing, typography) managed via variables for easy theming.
- **Vanilla JS only** — custom cursor, scroll-triggered reveal animations, grid line effects, and smooth scroll implemented without libraries.
- **Contact form** — inquiry form with name, organization, email, sector, and project description fields. Currently wired to a success state; intended for integration with a form backend (e.g. Formspree or similar) to route inquiries directly to email.
- **No analytics by default** — privacy-respecting out of the box.

### Animations

- Staggered hero reveal on page load (eyebrow → headline → subtext → CTAs)
- Animated grid lines drawing across the hero background
- Scroll-triggered fade-up on all sections using `IntersectionObserver`
- Service card fill animation on hover
- Process step line sweep on hover
- Dual-ring custom cursor with lag effect
- Frosted glass navbar on scroll

---

## Deployment

The site is deployed via GitHub Pages and served at [cdwk.ca](https://cdwk.ca) via a custom domain CNAME.

To run locally — just open `index.html` in a browser. No build step required.

---

## Other Work

This repo is part of a broader portfolio of product, automation, and AI delivery work:

| Repo | Description |
|---|---|
| `automation-coe-framework` *(coming soon)* | Governance model, intake criteria, and roadmap structure for enterprise automation CoEs |
| `smart-procurement-discovery` *(coming soon)* | Product discovery artifacts for an AI-enabled procurement digitization initiative |
| `agentic-workflow-prototypes` *(coming soon)* | Lightweight AI agent prototypes built with Claude — applied to real operational problems |

---

## Contact

Working on something complex? [Let's talk.](https://cdwk.ca/#contact)

---

*CDWK Labs Inc. — Toronto, ON — Secret Clearance held*
