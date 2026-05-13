# AI Day — VibeCode a PoC in Under 60 Minutes

> **Vibecoding**: steering an AI pair-programmer with clear intent rather than writing every line yourself. You own the *what* and *why*; the AI owns the *how*.

This repo is the companion to the AI Day breakout session. Everything you need — workflow, prompt templates, and six ready-made PRDs — lives here.

---

## Prerequisites

| Tool | Why |
|---|---|
| [VS Code](https://code.visualstudio.com/) (or Cursor / JetBrains) | IDE |
| [Claude Code extension](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) | AI pair-programmer with plan mode |
| Or GitHub Copilot licence | Inline completions as a second AI layer |
| Node.js 20+ & npm | Runs the suggested Next.js stack |

---

## The Workflow

```
Idea → PRD → Plan → Challenge → Build → Test → Repeat
```

### 1. Get an Idea

Pick a pain point you can *show* in a UI. It doesn't need a real ML model — rule-based logic that *looks* intelligent is enough for a PoC.

**Good framing:** "Users struggle with X. What if they could see Y?"

---

### 2. Write a PRD

You have two options:

#### Option A — Let AI write it for you

Paste this prompt into Claude (chat or inline):

```
You are a product manager writing a concise PRD for a demo PoC.

Context: [one sentence about the problem]

Write a PRD with these exact sections:
- Goal (one sentence)
- Core Message (the insight you want the audience to take away)
- Target Audience
- Scope — Included (bullet list) and Excluded (no external APIs, no real ML)
- Functional Requirements (5 items, numbered)
- Technical Constraints (local-only logic, demo-safe, no secrets)
- Suggested Stack (Next.js, React, Tailwind, local JSON/config)
- Success Criteria
- Stretch Goals (2–3 nice-to-haves)

Keep it under one page. Be specific enough that a developer can build it in under 60 minutes.
```

#### Option B — Use a predefined PRD

| # | PRD | What it demos |
|---|-----|---------------|
| 1 | [Smart Search Query Rewriter](PRD_1.md) | Intent detection + query expansion |
| 2 | [Search Quality Visualizer](PRD_2.md) | Side-by-side ranking comparison with scores |
| 3 | [Dynamic Facet Generator](PRD_3.md) | Auto-generates filters from product category |
| 4 | [AI Promotion & Bundle Generator](PRD_4.md) | Campaign copy and bundle ideas from inputs |
| 5 | [Smart Return Risk Predictor](PRD_5.md) | Return risk scoring with recommendations |
| 6 | [AI Product Description Optimizer](PRD_6.md) | Analyzes and rewrites product copy |

---

### 3. Plan with AI (Plan Mode)

Open Claude Code and enable **Plan Mode** (toggle in the UI or type `/plan`).

Paste your PRD and say:

```
Read this PRD and create an implementation plan.
Do not write any code yet.
Ask me all relevant questions to specify the scope for the PoC
```

Claude will produce a step-by-step plan and identify the critical files before touching anything. Review it — this is your last cheap checkpoint before code starts flowing.

---

### 4. Challenge the AI

Before approving the plan, push back. Good prompts:

- *"What's the simplest possible version of step 3?"*
- *"Why did you choose that data structure? What's the alternative?"*
- *"What could go wrong during a live demo and how do we prevent it?"*
- *"Cut the scope by 30%. What stays?"*

This turns passive code generation into a design conversation. The best PoCs come from this dialogue.

---

### 5. Build the Minimum PoC

Approve the plan and let Claude Code implement it. The suggested stack for all six PRDs:

- **Next.js** (App Router) — zero-config dev server
- **React + Tailwind CSS** — fast, readable UI
- **Local JSON / TypeScript config** — no database, no secrets, always works offline



Then hand Claude Code the PRD + plan and say: *"Implement this."*

---

### 6. Test & Iterate

Smoke-test the one happy path that you'll show on stage. Then ask Claude:

```
What edge cases could break this during a live demo?
Fix the top two.
```

If it works — ship it. If not — repeat from step 4.

---

## Repo Structure

```
/
├── readme.md                       ← you are here
├── Vibe_Coding_PoC_Handout.pdf     ← Handout
├── PRD_1.md                        ← Smart Search Query Rewriter
├── PRD_2.md                        ← Search Quality Visualizer
├── PRD_3.md                        ← Dynamic Facet Generator
├── PRD_4.md                        ← AI Promotion & Bundle Generator
├── PRD_5.md                        ← Smart Return Risk Predictor
└── PRD_6.md                        ← AI Product Description Optimizer
```

Each PRD folder can become its own Next.js app. Build one per breakout session or pick your favourite.

---

*Happy vibecoding. The best PoC is the one that ships.*
