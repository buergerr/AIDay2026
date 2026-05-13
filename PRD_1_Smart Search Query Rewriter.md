# PRD 1 — Smart Search Query Rewriter

## Title

Smart Search Query Rewriter PoC

---

# Goal

Build a lightweight PoC that simulates AI-powered search query rewriting for e-commerce search without using external APIs or LLMs.

The application should:

* analyze a user query
* detect simple shopping intent
* extract relevant keywords
* generate rewritten search terms
* visualize the transformation process

The PoC should demonstrate how “AI-like” search improvements can be prototyped quickly using structured rules and lightweight logic.

---

# Core Message

> Modern AI search experiences often start with simple, explainable logic before evolving into full LLM-based systems.

---

# Target Audience

* Product Managers
* Search Teams
* Developers
* Innovation Workshops
* AI Beginners

---

# Scope

## Included

### Query Input

User can enter a free-text shopping query.

Example:

```txt id="7w6l2h"
cheap waterproof hiking shoes
```

---

### Intent Detection

The system detects:

* budget intent
* premium intent
* category intent
* feature intent

Example:

```json id="67n0ui"
{
  "budget": true,
  "category": "shoes",
  "features": ["waterproof"]
}
```

---

### Query Rewrite Suggestions

Generate:

* synonyms
* related terms
* broader terms
* alternative product phrases

Example:

```json id="5lz2we"
[
  "trekking shoes",
  "outdoor shoes",
  "waterproof boots"
]
```

---

### Visual Rewrite Pipeline

Display:

```txt id="b7rycb"
Original Query
↓
Intent Detection
↓
Keyword Extraction
↓
Query Rewrites
```

---

## Excluded

* Real AI models
* External APIs
* Authentication
* Database
* Real search backend
* Production ranking

---

# Functional Requirements

## FR1 — Query Input

User can enter a search query.

---

## FR2 — Keyword Extraction

System extracts important keywords via:

* regex
* dictionaries
* keyword mappings

---

## FR3 — Intent Recognition

System recognizes:

* cheap / budget
* premium
* outdoor
* sport
* electronics

---

## FR4 — Rewrite Generation

System generates:

* synonym rewrites
* broader category rewrites
* feature rewrites

---

## FR5 — Visualization

Display:

* detected intents
* extracted keywords
* generated rewrites

---

# Technical Constraints

* No external APIs
* No API keys
* Local mock logic only
* Fast implementation
* Demo-ready in under 1 hour

---

# Suggested Stack

* Next.js
* React
* Tailwind
* Static JSON mappings

---

# Success Criteria

The PoC is successful if:

* users understand the rewrite flow
* rewrites appear intelligent
* query transformations are visible
* demo can be completed live in <5 minutes

---

# Stretch Goals

* Highlight rewritten terms visually
* Add fake search results
* Add “before vs after” ranking
* Add confidence scores

---
