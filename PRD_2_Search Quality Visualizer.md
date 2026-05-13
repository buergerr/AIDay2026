# PRD 2 — Search Quality Visualizer

## Title

Search Quality Evaluation PoC

---

# Goal

Build a lightweight search quality evaluation tool that compares search result rankings and generates simple relevance scores without using external AI APIs.

The PoC should simulate the core idea behind search quality evaluation systems.

---

# Core Message

> Search quality can be measured, visualized, and iterated quickly — even with lightweight logic.

---

# Target Audience

* Search Teams
* E-Commerce Teams
* Product Owners
* Innovation Workshops

---

# Scope

## Included

### Search Query Input

User enters a query.

Example:

```txt id="l56zgl"
gaming laptop
```

---

### Ranking Comparison

Display:

* Ranking A
* Ranking B

Using mock product data.

---

### Relevance Scoring

The system evaluates:

* keyword overlap
* category match
* feature match
* ranking position quality

---

### Score Visualization

Example:

```txt id="tfq34q"
Ranking A → 42%
Ranking B → 89%
```

---

### Evaluation Explanation

Display why a ranking scored well or poorly.

Example:

```txt id="5m3p2s"
Ranking B contains more gaming-related products
and stronger keyword relevance.
```

---

## Excluded

* Real LLM judge
* Real search engine
* Real embeddings
* Authentication
* Database

---

# Functional Requirements

## FR1 — Query Input

User can enter search queries.

---

## FR2 — Mock Rankings

The app provides:

* predefined ranking datasets
* multiple ranking variations

---

## FR3 — Scoring Logic

System calculates:

* keyword relevance
* category relevance
* simple weighted score

---

## FR4 — Ranking Comparison

User can compare:

* old ranking
* improved ranking

---

## FR5 — Evaluation Summary

System explains:

* why one ranking is better
* which products matched intent better

---

# Technical Constraints

* No external APIs
* No LLMs
* Local-only logic
* Mock data only

---

# Suggested Stack

* Next.js
* React
* Tailwind
* JSON product data

---

# Success Criteria

The PoC succeeds if:

* users understand ranking quality differences
* scoring appears believable
* evaluation feels “AI-like”
* comparison is visually intuitive

---

# Stretch Goals

* Heatmap visualization
* Weighted scoring sliders
* “Intent detected” labels
* Query categories

---
