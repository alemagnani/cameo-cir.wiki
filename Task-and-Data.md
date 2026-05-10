# Task and Data

## The task

NTCIR-19 CAMEO, **Composed Image Retrieval (CIR)** subtask.

**Input.** A reference product image *I_r* + a natural-language modification query *t* (in Vietnamese, possibly mixed with English).

**Output.** A ranked list of products from the official corpus that match the *reference + modification* — i.e., visually similar to *I_r* with the changes described in *t*.

**Domain.** Face cleansers from Vietnamese e-commerce (ViEcom-Rec).

**Evaluation.** TREC-style human relevance judgments. Primary metrics: **NDCG@K** and **MAP**. Submission format follows `sample_submission.json` (downloadable from the task page; saved as `data/queries_sample.json`).

## Why this is hard for off-the-shelf CIR models

- **Niche domain.** Cleansers — small visual differences (size, packaging, formulation, "skincare claim" labels) — pre-trained encoders trained on generic web images may not separate them well.
- **Vietnamese queries.** Most public CIR models are English-only.
- **Tiny test set** (20 queries). No room for a learned curve — robust zero-shot or weakly-supervised wins.
- **Small corpus** (4,075). Exhaustive scoring is trivial; ANN unnecessary.

## The data

| Item | Value |
|---|---|
| Source | HuggingFace [`allietran/CAMEO`](https://huggingface.co/datasets/allietran/CAMEO) |
| Corpus size | **4,075** products (final; the 2,244 figure on the task page was outdated) |
| Domain | Face cleanser, Vietnamese e-commerce |
| Test queries | **20** official CIR queries |
| Modalities per product | Product image(s) + textual metadata (title, description in Vietnamese) |
| Submission template | `data/queries_sample.json` (must be downloaded from task page) |

## Local layout

```
data/
  raw/          # gitignored; HuggingFace dump
  processed/    # cached features, embeddings
  eval_cache/
  queries_sample.json   # official submission template (20 queries)
  test_run.json
  test_run.eval.json
```

## Key constraint

No labeled CIR training set is provided for this corpus — this is essentially a **zero-shot / weakly-supervised** retrieval task, which shapes the approach choices in [Candidate Approaches](Candidate-Approaches).
