# MoE Topology Note — Full-Pipeline Cost Act (Design)

Approved 2026-11-29. Amends the approved design of the same day.

- **Critique addressed:** the note priced only expert FFOs; tokenizer, embeddings, attention, router, all-to-all were implicit free. The note's own style ("state the assumptions") was violated by its biggest hidden one.
- **Change (approach A, chosen over full restructure B and separate page C):** insert a new act after the heterogeneous placement act and before/around the routing act: "the pipeline you weren't pricing."
- **New content:**
  - Per-stage cost of one token through one layer on the toy fleet: CPU tokenizer; embedding lookup; attention (dense, replicated, **bandwidth-bound** — the key new hardware axis); router GEMM + all-to-all dispatch; expert FFOs.
  - Re-derive "capability": one 8:3:1 number is no longer enough. Attention cares about HBM bandwidth; experts care about tensor-core FLOPs. Compute two per-tier ratios, show placement must satisfy both.
  - New figure: the token's journey through the full stack (CPU host → tiers → back), in the house SVG style.
  - Update: tables, Fig 2, "what to do Monday", the honest-end list, hero/standfirst, homepage card blurb.
- **Voice/shape unchanged:** learning-in-public, beginner-comprehensible, assumptions inline, numbers script-verified.
