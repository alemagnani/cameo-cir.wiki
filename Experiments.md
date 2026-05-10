# Experiments

Index of every experimental run. Each entry: **ID, date, hypothesis, setup, result, takeaway.**

| ID | Date | Approach | Backbone | NDCG@10 | MAP | Notes |
|----|------|----------|----------|---------|-----|-------|
| —  | —    | —        | —        | —       | —   | no runs yet |

## Detailed entries

<!-- Add per-experiment write-ups below. Keep the table above as the index. -->

### EXP-000 (template)
- **Hypothesis:**
- **Setup:** model, data split, hyperparameters, seed, hardware.
- **Command:** exact CLI invocation.
- **Result:** metric values; link to logs / output dir.
- **Takeaway:** what we learned; what changes next.

---

## Results summary (would-submit only)

Best run so far: *none*.

| Rank | Run ID | Description | NDCG@10 | MAP | Date |
|------|--------|-------------|---------|-----|------|
| —    | —      | —           | —       | —   | —    |

---

## Reproducibility

Per experiment, record: seed, model + checkpoint hash, HuggingFace dataset revision, GPU, exact command. Put the output JSON under `data/<run_id>.json` and the eval JSON under `data/<run_id>.eval.json`.

- Data download: `python scripts/download_data.py`
- Baseline run: `python scripts/run_baseline.py`
- Eval: `python scripts/evaluate.py`
