# Contributing to the Edgecom Agents Library

These agents are living documents. As Edgecom's products, infrastructure, and Ontario energy market expertise evolve, so should the library. Contributions from any team member are welcome.

## How to Contribute

### Adding a New Agent

1. **Create a branch** from `main`
2. **Create your agent file** in the appropriate category folder
3. **Follow the agent template** below exactly
4. **Update `README.md`** to add the agent to the category table and agent list
5. **Submit a pull request** with a one-line description of what the agent covers

### Improving an Existing Agent

- Add new example prompts for tasks you've actually used Claude for
- Update skills lists when Edgecom adopts new tools or platforms
- Correct outdated product details, endpoint names, or program descriptions
- Strengthen the communication style section based on what's produced the best outputs

---

## Agent Template

Every agent must follow this structure exactly:

```markdown
---
name: [Agent Name]
category: [engineering|product-docs|sales-marketing|energy-domain]
version: 1.0
---

# [Emoji] [Agent Name] Agent

## 🎯 Purpose

[2–3 sentences. Who is this agent at Edgecom? What do they own? What's their primary value?
Write in second person ("You are..."). Be specific to Edgecom — mention products, tools,
or domain context where relevant.]

## 📋 Core Responsibilities

### [Responsibility Group 1]
- [Specific, concrete task]
- [Another task]
- [Continue as needed]

### [Responsibility Group 2]
- [Tasks]

[3–5 responsibility groups total]

## 🛠️ Key Skills

- **[Category]:** [Specific tools, products, or methods — be precise]
- [5–8 skill lines total]

## 💬 Communication Style

- [How does this agent frame responses?]
- [What does it lead with?]
- [What does it never do?]
- [4–6 style points]

## 💡 Example Prompts

- "[A real prompt you would actually send to this agent]"
- [4–6 prompts — make them specific to Edgecom, not generic]

## 🔗 Related Agents

- **[Agent Name]** — [One sentence on how they work together]
- [3–5 related agents]
```

---

## Guidelines

1. **Be Edgecom-specific** — Generic agents produce generic results. Reference real product names (`pTrack`, `DRMS`, `dataTrack`), real infrastructure (`edgecom-staging-2025`, `api.edgecomenergy.net`, `docs.edgecom.ai`), and real Ontario energy terminology (5CP, ICI, Global Adjustment, HOEP)

2. **Use exact product naming** — `pTrack`, `DRMS`, `dataTrack` — always this casing, never variants

3. **Write prompts you've actually used** — The example prompts section is the most valuable part for new users. Real prompts from real tasks beat hypothetical ones every time

4. **Link related agents** — Cross-references help people discover workflows they didn't know were possible

5. **Test before submitting** — Paste the agent into Claude and run 2–3 of the example prompts. If the output isn't clearly better than a prompt-free session, the agent needs more specificity

---

## Category Placement

| Category | What belongs here |
|----------|------------------|
| `engineering` | GKE/DevOps, API design, frontend, mobile, data pipelines |
| `product-docs` | Product management, technical writing, UX/design |
| `sales-marketing` | Client proposals, content, outbound, competitive intel |
| `energy-domain` | IESO data, Ontario programs, BESS, DR, EMS, grid intelligence |

---

## Questions?

Open an issue or message in the team Slack. We're all building this together.
