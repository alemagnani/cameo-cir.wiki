# Decisions and Rationale

Each entry: **Date — Decision — Rationale — Status.**

- **2026-05-09** — Use the [README](https://github.com/alemagnani/cameo-cir/blob/main/README.md) and this wiki as the single source of truth for experiments and decisions. *Rationale:* keeps design intent and result history co-located with the code, reviewable in git history. *Status:* active.
- **2026-05-09** — Pull the five task-recommended papers (MagicLens, ZSCIR, UNION, LaSCo/CASE, CIRCO/iSEARLE) into `related_papers/`. *Rationale:* organizers' explicit reading list — covers ZS-CIR SOTA, training-data construction, target representations, and the matching benchmark methodology. *Status:* active. See [Reference Papers](Reference-Papers).
- **2026-05-09** — Plan staged rollout: A (MagicLens ZS) → B (iSEARLE) and C (TransAgg+UNION) in parallel → D (rerank) on the winner. *Rationale:* A is the cheapest credible number; B and C address the two main gaps (domain, training-data); D layers on the winner without committing to it early. *Status:* active. See [Candidate Approaches](Candidate-Approaches).

## Open questions

- Translate Vietnamese queries to English vs. use a multilingual encoder? (Probably try both — translation is cheap; multilingual is more elegant.)
- Stage-1 candidate cutoff for reranking — K=50 seems standard; revisit after seeing recall@K curves.
- Do we have access to per-product textual metadata (Vietnamese titles, descriptions) at inference? If so, fuse it into the product representation.
