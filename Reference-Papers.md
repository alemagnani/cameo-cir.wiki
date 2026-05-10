# Reference Papers

The five task-recommended papers, with links to PDFs, arXiv, code, and the local copy in `related_papers/`.

## MagicLens — *Self-Supervised Image Retrieval with Open-Ended Instructions*
Zhang et al., **ICML 2024**.

- **PDF:** https://arxiv.org/pdf/2403.19651
- **arXiv:** https://arxiv.org/abs/2403.19651
- **Code:** https://github.com/google-deepmind/magiclens
- **Local:** [`related_papers/magic_lens.pdf`](https://github.com/alemagnani/cameo-cir/blob/main/related_papers/magic_lens.pdf)

**TL;DR.** Strongest open ZS-CIR dual-encoder. Trained on 36.7M web-mined (image, instruction, image) triplets with CLIP/CoCa-B/L backbones. SOTA on CIRCO (mAP@5 = 34.1) zero-shot, with a 50× smaller model than prior SOTA.

**What we borrow.** Drop-in zero-shot baseline for CAMEO via the released checkpoint.

---

## ZSCIR / TransAgg — *Zero-shot Composed Text-Image Retrieval*
Liu et al., **BMVC 2023**.

- **PDF:** https://arxiv.org/pdf/2306.07272
- **arXiv:** https://arxiv.org/abs/2306.07272
- **Code:** https://github.com/BUAADreamer/SPN4CIR
- **Local:** [`related_papers/2306.07272v2.pdf`](https://github.com/alemagnani/cameo-cir/blob/main/related_papers/2306.07272v2.pdf)

**TL;DR.** Auto-builds CIR triplets from caption pairs (templates or LLM-edited). Trains TransAgg — a BLIP/CLIP dual encoder + transformer fusion + adaptive aggregation. Trained on only 16K–32K triplets, competitive with SOTA on CIRR & FashionIQ.

**What we borrow.** Recipe for synthesizing CIR training data from an unlabeled product corpus.

---

## UNION — *Lightweight Target Representation for Efficient Zero-Shot Image-Guided Retrieval*
Le et al., **ICDM 2025**.

- **PDF:** https://icdm-mmsr.github.io/static/papers/S25202.pdf
- **Code:** https://github.com/baohl00/UNION_for_IGROT
- **Local:** [`related_papers/S25202.pdf`](https://github.com/alemagnani/cameo-cir/blob/main/related_papers/S25202.pdf)

**TL;DR.** Augments the *target* image representation with a null-text-prompted feature: `[image_emb; null_text_emb]` → Transformer/MLP → fused target. Trained on a 5K refined LaSCo subset (LlavaSCo). +2–3 mAP on CIRCO over a TransAgg-only baseline.

**What we borrow.** Plug-in target representation that improves retrieval with very little training data.

---

## LaSCo / CASE — *Data Roaming and Quality Assessment for Composed Image Retrieval*
Levy et al., **AAAI 2024**.

- **PDF:** https://arxiv.org/pdf/2303.09429
- **arXiv:** https://arxiv.org/abs/2303.09429
- **Code:** https://github.com/levymsn/LaSCo
- **Local:** [`related_papers/2303.09429v2.pdf`](https://github.com/alemagnani/cameo-cir/blob/main/related_papers/2303.09429v2.pdf)

**TL;DR.** Constructs LaSCo — a 389K-triplet open-domain CIR dataset from VQA2.0 complementary pairs. Introduces CASE — a BLIP-based early-fusion baseline with cross-attention and a reverse-query auxiliary task. SOTA on FashionIQ, CIRR, LaSCo.

**What we borrow.** Strong supervised CIR baseline; useful for pre-training/fine-tuning, or as a Stage-2 reranker.

---

## CIRCO / iSEARLE — *Improving Textual Inversion for Zero-Shot Composed Image Retrieval*
Agnolucci et al., **TPAMI 2025**.

- **PDF:** https://arxiv.org/pdf/2405.02951
- **arXiv:** https://arxiv.org/abs/2405.02951
- **Code:** https://github.com/miccunifi/SEARLE
- **Project (CIRCO benchmark):** https://circo.micc.unifi.it
- **Local:** [`related_papers/iSEARLE.pdf`](https://github.com/alemagnani/cameo-cir/blob/main/related_papers/iSEARLE.pdf)

**TL;DR.** Textual inversion for ZS-CIR: image → pseudo-word in the CLIP token embedding space, concatenated with the relative caption, then plain text-to-image retrieval through CLIP. Trained on **unlabeled images only** (ImageNet1K subset). Introduces CIRCO — a multi-ground-truth CIR benchmark on COCO.

**What we borrow.** The textual-inversion network can be pre-trained directly on the 4,075 CAMEO product images without any labels — a natural fit for our zero-supervision setting.
