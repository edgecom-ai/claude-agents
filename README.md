<div align="center">

# ⚡ Edgecom Energy — Claude Agents Library

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agents](https://img.shields.io/badge/Agents-10-green.svg)](#the-agents)
[![Categories](https://img.shields.io/badge/Categories-4-orange.svg)](#categories)
[![Version](https://img.shields.io/badge/Version-1.0-blue.svg)](#version-history)
[![Internal](https://img.shields.io/badge/Scope-Internal-purple.svg)](#)

**10 Production-Ready Claude Agents for Edgecom Energy** — Tailored for pTrack, DRMS, dataTrack, and the Ontario energy market

[Quick Start](#quick-start) •
[Find an Agent](#-quick-agent-finder) •
[Categories](#categories) •
[The Agents](#the-agents) •
[How to Use](#quick-start)

</div>

---

## 📖 Table of Contents

- [What is This?](#what-is-this)
- [Why Use Agents?](#why-use-agents)
- [Quick Agent Finder](#-quick-agent-finder)
- [Categories](#categories)
- [The Agents](#the-agents)
- [Quick Start](#quick-start)
- [Customization](#customization)
- [Contributing](#contributing)
- [Version History](#version-history)

---

## What is This?

This is a curated library of **10 specialized Claude agent configurations** built specifically for Edgecom Energy's products, tech stack, and Ontario energy domain. Each agent is a markdown file that gives Claude a persistent, pre-loaded persona — eliminating the need to re-explain product context, infrastructure details, or energy market terminology every session.

Each agent includes:

- **Purpose** — Who the agent is and what they own
- **Core Responsibilities** — Specific tasks and behaviors, organized by domain
- **Key Skills** — Technologies, tools, and domain knowledge
- **Communication Style** — How the agent frames and delivers outputs
- **Example Prompts** — Ready-to-use starting points for real Edgecom tasks
- **Related Agents** — Cross-references for multi-agent workflows

## Why Use Agents?

> [!TIP]
> Agents transform Claude from a general assistant into a colleague who already knows pTrack, DRMS, dataTrack, GKE routing quirks, IESO program mechanics, and the Edgecom design system.

Instead of starting every session with context-setting, agents let you go straight to work.

**Without an agent:**
```plaintext
We have a SaaS platform called pTrack that does coincident peak prediction
for Ontario's IESO market. We deploy on GKE under edgecom-staging-2025.
Our gateway has a 16-rule limit on HTTPRoutes. Can you help me...
```

**With the GKE DevOps Engineer agent:**
```plaintext
We're hitting the HTTPRoute 16-rule limit again. How should we restructure?
```

**The difference?** Zero context overhead, consistent terminology, and domain-appropriate responses from the first message.

## 🎯 Quick Agent Finder

### By Your Role

| Your Role | Go-To Agents | Supporting Agents |
|-----------|-------------|-------------------|
| **Platform / DevOps** | GKE DevOps Engineer | API Platform Architect |
| **Backend Engineer** | API Platform Architect | GKE DevOps Engineer |
| **Frontend Engineer** | Frontend Engineer | UX & Product Designer |
| **Product Manager** | Product Manager | IESO Data Analyst, Developer Docs Writer |
| **Technical Writer** | Developer Docs Writer | API Platform Architect |
| **Sales / BD** | Sales & Proposal Writer | IESO Data Analyst, Content Creator |
| **Content / Marketing** | Content Creator | Sales & Proposal Writer |
| **Energy Analyst** | IESO Data Analyst | Demand Response & BESS Specialist |

### By Common Task

| Task | Best Agent | Why |
|------|-----------|-----|
| Debug GKE routing / HTTPRoute | GKE DevOps Engineer | Knows `edgecom-staging-2025`, 16-rule limit, `ReferenceGrant` |
| Design or review an API endpoint | API Platform Architect | OpenAPI 3.x + Edgecom naming conventions |
| Build a dashboard component | Frontend Engineer | Knows Storybook, `api.edgecomenergy.net`, design system |
| Write a readme.io doc page | Developer Docs Writer | MDX format, `<Cards>`, exact product naming |
| Prioritize backlog / write PRD | Product Manager | IESO-aware, pTrack/DRMS/dataTrack context |
| Analyze Ontario 5CP data | IESO Data Analyst | HOEP, GA, ICI, Python/Pandas pipelines |
| Write a client proposal or RFP | Sales & Proposal Writer | ICI/GA positioning, Ontario C&I verticals |
| Blog post / landing page copy | Content Creator | Ontario energy market voice, SEO |
| DRMS event logic / BESS dispatch | Demand Response & BESS Specialist | IESO program rules, NeuraCharge™ EMS, inverter register maps |
| Design a new UI component | UX & Product Designer | Edgecom design system, DM Sans, energy UI patterns |

---

## Categories

| Category | Agents | Description |
|----------|--------|-------------|
| [**Engineering**](./engineering/) | 3 | GKE/DevOps, API platform, frontend dashboards |
| [**Product & Docs**](./product-docs/) | 3 | Product management, developer docs, UX design |
| [**Sales & Marketing**](./sales-marketing/) | 2 | Proposals, thought leadership, Ontario market content |
| [**Energy Domain**](./energy-domain/) | 2 | IESO data intelligence, demand response & BESS |

---

## The Agents

<details>
<summary><b>⚙️ Engineering (3 agents)</b></summary>

- [GKE DevOps Engineer](./engineering/gke-devops-engineer.md) — GKE cluster management, HTTPRoute manifests, Gateway API routing, CI/CD pipelines for `edgecom-staging-2025`
- [API Platform Architect](./engineering/api-platform-architect.md) — OpenAPI design, `api.edgecomenergy.net` standards, endpoint versioning and contracts
- [Frontend Engineer](./engineering/frontend-engineer.md) — React dashboards, energy visualizations, Storybook, Elementor-compatible widgets

</details>

<details>
<summary><b>📦 Product & Docs (3 agents)</b></summary>

- [Product Manager](./product-docs/product-manager.md) — pTrack/DRMS/dataTrack roadmap, PRDs, backlog prioritization, IESO program awareness
- [Developer Docs Writer](./product-docs/developer-docs-writer.md) — readme.io MDX pages, `docs.edgecom.ai`, API docs, quickstarts
- [UX & Product Designer](./product-docs/ux-product-designer.md) — Edgecom design system, energy UI patterns, client-facing visual assets

</details>

<details>
<summary><b>💼 Sales & Marketing (2 agents)</b></summary>

- [Sales & Proposal Writer](./sales-marketing/sales-proposal-writer.md) — RFP responses, one-pagers, pitch decks, Ontario C&I prospect outreach
- [Content Creator](./sales-marketing/content-creator.md) — Blog, LinkedIn, SEO landing pages, Ontario energy market thought leadership

</details>

<details>
<summary><b>⚡ Energy Domain (2 agents)</b></summary>

- [IESO Data Analyst](./energy-domain/ieso-data-analyst.md) — Ontario 5CP analysis, Global Adjustment, ICI program intelligence, interval data Python pipelines
- [Demand Response & BESS Specialist](./energy-domain/demand-response-bess-specialist.md) — IESO DR programs, NeuraCharge™ EMS, inverter integration, BESS dispatch strategy

</details>

---

## Quick Start

### 1. Claude.ai Chat (fastest)

Copy any agent file's content and paste it at the start of a new conversation, then immediately write your task:

```plaintext
[Paste full contents of energy-domain/ieso-data-analyst.md]

Now: What drove Ontario's highest coincident peak hour last summer?
```

Or reference by role inline:

```plaintext
Acting as the GKE DevOps Engineer agent, write a ReferenceGrant
manifest for cross-namespace routing from infra to ptrack namespace.
```

### 2. Claude Projects (recommended for daily use)

Create one Project per category. Paste the relevant agent file(s) as the project's system instructions. Context persists across every conversation in that project — no pasting required.

**Suggested project setup:**

```
Edgecom Engineering     → GKE DevOps Engineer + API Platform Architect + Frontend Engineer
Edgecom Product & Docs  → Product Manager + Developer Docs Writer + UX & Product Designer
Edgecom Sales           → Sales & Proposal Writer + Content Creator
Edgecom Energy Domain   → IESO Data Analyst + Demand Response & BESS Specialist
```

### 3. Claude Code (`.claude/agents/`)

```bash
mkdir -p .claude/agents
cp -r ./engineering ./.claude/agents/
cp -r ./energy-domain ./.claude/agents/
# Copy whichever categories you need
```

Reference in your `CLAUDE.md`:

```markdown
## Active Agents
- [GKE DevOps Engineer](.claude/agents/engineering/gke-devops-engineer.md)
- [API Platform Architect](.claude/agents/engineering/api-platform-architect.md)
- [IESO Data Analyst](.claude/agents/energy-domain/ieso-data-analyst.md)
```

### 4. Combining Multiple Agents

For cross-functional tasks, reference multiple agents in the same session:

```plaintext
Using both the IESO Data Analyst and Product Manager agents:
Analyze whether AESO market expansion should be on the Q3 roadmap,
considering data complexity, engineering effort, and customer demand.
```

---

## Customization

These agents are starting points — update them as Edgecom evolves:

1. **New IESO program** → Update `energy-domain/ieso-data-analyst.md` + `energy-domain/demand-response-bess-specialist.md`
2. **New GKE pattern or GCP service** → Update `engineering/gke-devops-engineer.md`
3. **New API product or endpoint family** → Update `engineering/api-platform-architect.md` + `product-docs/developer-docs-writer.md`
4. **New sales vertical or client type** → Update `sales-marketing/sales-proposal-writer.md`
5. **Design system update** → Update `product-docs/ux-product-designer.md` + `engineering/frontend-engineer.md`

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the agent template and contribution guidelines.

- Add new agents via pull request
- Improve existing agents with better prompts or updated skills
- Fix outdated tool references or product details

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| **v1.0** | March 2026 | Initial release — 10 agents across 4 Edgecom-specific categories |

---

<div align="center">

**Edgecom Energy — Internal Use Only**

[⬆ Back to Top](#-edgecom-energy--claude-agents-library)

</div>
