# Optimal MoE Inference Topology — Design

Approved 2026-11-29.

- **Why:** learning-in-public note; uniform GPU fleets are rare, so MoE inference on mixed hardware is the real problem.
- **Shape:** three acts.
  1. MoE + expert parallelism for beginners; two costs (expert compute, all-to-all dispatch); uniform 8-GPU model deriving "balance experts" as the obvious answer.
  2. Heterogeneous tiers (fast/slow/spot): equal expert counts is wrong; capability-weighted placement; the coupling with demand skew (hot/cold experts). Worked example with consistent numbers; greedy heuristic and its failure modes.
  3. Hardware-aware routing: steer token flow toward fast tiers, price the quality cost, what to measure. Honest close on what's unsolved.
- **Voice:** first-person learner, beginner-comprehensible, house style ("state assumptions, price it, say where it breaks").
- **Non-goals:** training, distributed-training topology, survey breadth.
- **Build:** `/moe-topology/index.html` on the site template; homepage card; sitemap; PR for the user to merge.
