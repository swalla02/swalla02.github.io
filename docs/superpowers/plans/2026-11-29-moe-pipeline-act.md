# MoE Note — Full-Pipeline Cost Act Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the "pipeline you weren't pricing" act to `/moe-topology/`: per-stage costs (tokenizer, embedding, attention, router, all-to-all, experts), the two-capability-axis re-derivation, a full-stack token-journey figure, and consistency updates everywhere else.

**Architecture:** Single-file HTML edit following the existing note structure. New act sits after the placement act, before the demand-skew section. New numbered figure (token journey through the stack) and one new table (per-tier capability under FLOPs vs bandwidth).

**Tech Stack:** Plain HTML/CSS, inline SVG, python3 spot-checks.

**Spec:** docs/superpowers/specs/2026-11-29-moe-topology-pipeline-design.md

## Global Constraints

- Derived numbers to use (already script-verified during design): attention 8·d² = 1.34e8 FLOP/token/layer at d=4096; experts 8×3·d·d_ff = 3.5e8 FLOP (d_ff=3584); both stages 0.5 FLOP/byte at B=1 (bandwidth-bound); ridge points H100 ≈295, A100 ≈156, L4 ≈403 FLOP/byte; FLOP capability ratio 8:3:1, bandwidth ratio 3.35:2.0:0.3 ≈ 11.2:6.7:1; BW-weighted expert split 38/45/13 vs the note's FLOP-weighted 43/32/21.
- Voice: first-person learner; the act opens by owning the mistake ("the tables above priced only expert FFOs").
- Every new number stated inline with its assumption; script-verified before commit.

## Review Focus

- Bandwidth vs FLOP claims must be roofline-consistent (ridge points, 0.5 FLOP/byte at B=1, batch amortization).
- The new figure must use only `var()` token classes (dark mode).
- All other acts must stay consistent: Fig 2's 2.6× claim now needs a "compute-only" caveat; "what to do Monday" gains a measure-bandwidth step; honest-end list updated.
- Homepage card + hero/standfirst must reflect the broader scope.
- Tag balance after edits (html.parser check).

---

### Task 1: Write the new act and figure

**Files:**
- Modify: `moe-topology/index.html` (insert act after Table 3 / memory subtlety paragraph, before "Experts aren't equally wanted")

**Interfaces:**
- Produces: the two-capability concept ("FLOP capability" vs "bandwidth capability") that Task 2's cross-references rely on.

- [ ] **Step 1:** Write the act: (a) own-the-mistake opening; (b) token's journey stage list — CPU tokenizer (the one stage not on GPUs), embedding lookup (~8KB, negligible but placement matters), attention (dense, replicated per card, 8·d² ≈ 1.3e8 FLOP but 0.27GB weight read at B=1 → bandwidth-bound), router GEMM (negligible FLOP, but forces the all-to-all), all-to-all dispatch (bytes × hops × links), experts (3.5e8 FLOP, 0.70GB weights, also bandwidth-bound at B=1); (c) the ridge-point table (295/156/403) and why L4 is bandwidth-starved; (d) the two ratios: FLOP 8:3:1 vs BW 11.2:6.7:1; (e) Table 4: BW-weighted split 38/45/13, contrast with 43/32/21; (f) the batch caveat: B>~150 (H100) amortizes weight reads → compute-bound → prefill lives in the FLOP world, decode in the BW world, serving does both → placement must satisfy both, i.e. the min share per tier: Fast 39%, Mid 33%, Slow 14%.
- [ ] **Step 2:** New figure (Fig 3, renumber existing Fig 3→Fig 4): token's journey — CPU host (tokenizer) → embed on entry tier → per-layer cycle [attention on every card (replicated) → router → all-to-all → experts (placed per tier) → all-to-all back] → final norm → sampler → detokenize on CPU. House SVG style, `var()` classes only, labeled with per-stage cost/bottleneck type (BW vs FLOP vs network).
- [ ] **Step 3:** Renumber subsequent figure references; run python spot-checks on every new number; fix text to match.
- [ ] **Step 4:** Tag-balance check (python html.parser) — must report clean.

### Task 2: Consistency updates

**Files:**
- Modify: `moe-topology/index.html`, `index.html` (homepage card)

**Interfaces:**
- Consumes: Task 1's act and figure numbering.

- [ ] **Step 1:** Fig 2 caption gains "compute-only" caveat (all-to-all and bandwidth priced at zero; see the pipeline act).
- [ ] **Step 2:** Placement act's blockquote/claims get one-line pointer: "this is the FLOP answer; the pipeline act derives the bandwidth answer."
- [ ] **Step 3:** "What to do Monday" — amend step 1 to measure both FLOPs and HBM bandwidth; add replication-step pointer that replicas also need bandwidth capacity.
- [ ] **Step 4:** Honest-end list: replace/extend the all-to-all bullet — now partially answered by the pipeline act, but the *joint* optimization (place to satisfy both axes + network) remains open.
- [ ] **Step 5:** Hero standfirst + homepage card blurb mention the pipeline cost and two-capability finding.
- [ ] **Step 6:** Full-page screenshot (desktop + phone + dark) and homepage card render check.

### Task 3: Ship

- [ ] **Step 1:** Commit on new branch, push, PR (user merges).
