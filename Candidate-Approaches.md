# Candidate Approaches

Five concrete options, ordered roughly by effort vs. expected payoff. The plan is to land **A** as a baseline first, then run **B** and **C** in parallel, then layer **D** on top of whichever wins, and consider **E** if we have headroom.

See [Reference Papers](Reference-Papers) for what each cited method does.

---

## A. MagicLens-L zero-shot (strong baseline)

- **What.** Encode the 4,075 products with the released MagicLens-L target encoder; for each query encode (*I_r*, *t*) with the multimodal encoder; rank products by cosine similarity.
- **Why first.** Best-in-class open ZS-CIR. CIRCO mAP@5 = 34.1 with no training. Single forward pass — fastest path to a leaderboard number.
- **Risks.** English-only; cleanser-domain unseen; modification-text style may not match training distribution.

## B. iSEARLE / textual inversion on the CAMEO corpus

- **What.** Pre-train iSEARLE's textual-inversion network *on the 4,075 product images* (no labels needed). At inference: image *I_r* → pseudo-word *S\** → feed `"a photo of S* {relative caption}"` through the CLIP text encoder → text-to-image retrieval over product image features.
- **Why.** Specifically designed for ZS-CIR. Domain adaptation comes for free by training the inversion net on cleanser images. Light compute.
- **Risks.** CLIP text encoder is English-only by default → either translate Vietnamese queries to English (NLLB / Claude / GPT) or swap CLIP for a multilingual variant (M-CLIP, SigLIP-mCLIP).

## C. TransAgg + UNION with synthetic CAMEO triplets

- **What.** Generate pseudo-(*I_r*, *t*, *I_t*) triplets from the 4,075 products: pair products via title/embedding similarity, then prompt an LLM to write the modification text bridging them (LaSCo-LLM recipe). Train TransAgg with UNION target features on this synthetic set.
- **Why.** Domain-tailored training without manual labeling. UNION's null-text-augmented target consistently helps when there are few triplets (UNION reports best CIRCO mAP@10 = 34.5 with only 5K triplets).
- **Risks.** Synthetic triplet quality is the bottleneck; needs careful filtering.

## D. Two-stage retrieve-then-rerank

- **What.** Stage 1: any of A/B/C produces top-K (K ≈ 50). Stage 2: rerank with one of:
  - **CASE** (BLIP early-fusion, cross-attention) — strong supervised reranker even when only zero-shot transferred.
  - **VLM-as-judge** — give a vision-language model (Claude / GPT-4V) the reference image, modification text, and each candidate, ask for a relevance score. Slow but powerful for 20 queries × 50 candidates.
- **Why.** Stage 2 cross-encoders / VLMs catch fine-grained mismatches (color, count, claim text) that bi-encoders miss.
- **Risks.** API cost / latency; prompt design for VLM judge.

## E. Vietnamese handling (cross-cutting)

Not a standalone option — applies to A/B/C/D.

- **Translate-to-English** the modification text (cheapest; LLM or NLLB).
- **Use multilingual encoder** (M-CLIP, SigLIP) — replaces English CLIP in B/C.
- **Use product metadata.** The corpus has Vietnamese titles/descriptions — can feed both image and Vietnamese caption into the encoder for richer product representation.

---

## Decision pending

Which of A/B/C lands first depends on whether the released MagicLens checkpoint is straightforward to set up locally; if not, B (iSEARLE) becomes the baseline.
