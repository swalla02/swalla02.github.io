# Optimal MoE Inference Topology — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A new site note, `/moe-topology/`, on placing and routing MoE experts across a heterogeneous GPU fleet, written in the site's learning-in-public voice.

**Architecture:** Single static HTML page following the existing note template (`reasoning-caches/index.html` is the freshest reference: same fonts, theme tokens, ~50rem measure, inline SVG diagrams). Three-act structure per the approved design.

**Tech Stack:** Plain HTML/CSS, inline SVG diagrams, no build step.

**Spec:** docs/superpowers/specs/2026-11-29-moe-topology-design.md (conversation-approved design; three acts: beginner setup → heterogeneous placement → hardware-aware routing).

## Global Constraints

- Voice: first-person learner, not a survey. State assumptions, work the maths with concrete numbers, say where it breaks.
- Beginner-comprehensible: every term (expert, router, all-to-all, capacity factor) introduced before used.
- Measure width ~50rem (`.col{max-width:var(--measure)}`); dark mode via the site's token pattern.
- Non-goals: training, distributed-training topology, survey breadth.

## Review Focus

- Numbers must be arithmetically consistent (every worked example checked).
- Page must render correctly at phone width and in dark mode.
- Homepage card must match the house card format exactly.

---

### Task 1: Draft the page content and structure

**Files:**
- Create: `/moe-topology/index.html`

**Interfaces:**
- Produces: `<title>` and card blurb text used by Task 2.

- [ ] **Step 1:** Copy the structural skeleton (head, fonts, CSS tokens, masthead, footer) from `reasoning-caches/index.html`; retitle "Optimal MoE Inference Topology" with a fitting display title; set meta description and canonical to `/moe-topology/`.
- [ ] **Step 2:** Act 1 — MoE for beginners: expert = FFN specialist; router picks top-k; expert parallelism = one slice of experts per device; the two costs (expert compute vs all-to-all dispatch). Small worked model: uniform 8 GPUs, equal experts, derive "balance expert counts" as the obvious answer.
- [ ] **Step 3:** Act 2 — real fleets: mixed tiers (fast/slow/spot), capability-weighted placement (experts per device ∝ device capability, not equal counts), then the demand skew coupling (hot/cold experts × slow/fast GPUs). One full worked example with consistent numbers; state the greedy heuristic and where it fails (all-to-all bottleneck sits on the slowest link; expert demand shifts over time).
- [ ] **Step 4:** Act 3 — hardware-aware routing: steer token flow toward fast tiers, price the quality cost, what to measure. Close with what's unsolved.
- [ ] **Step 5:** Inline SVG diagrams: (a) expert-parallel dispatch in a uniform fleet, (b) placement across heterogeneous tiers, (c) hardware-aware routing trade-off. Diagram colors must use the page's CSS tokens for dark-mode correctness.
- [ ] **Step 6:** Verify every arithmetic claim with a quick script (`python3 -c` spot checks); fix any inconsistency in the text.

### Task 2: Wire into the site

**Files:**
- Modify: `/index.html` (add card at top of `.list`, matching existing card markup)
- Modify: `/sitemap.xml` (add `/moe-topology/` entry with today's date 2026-11-29)

- [ ] **Step 1:** Add homepage card: kind label, `<h2>` title, one-sentence `card-kick` derived from the page's meta description, "Read →".
- [ ] **Step 2:** Add sitemap entry.
- [ ] **Step 3:** Render check at phone width and dark mode (Playwright screenshot); fix layout issues.

### Task 3: Ship

- [ ] **Step 1:** Branch, commit, push, open PR (gh needs `--repo`; user merges).
