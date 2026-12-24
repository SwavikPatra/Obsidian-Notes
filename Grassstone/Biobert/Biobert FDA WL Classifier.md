---

## title: BioBERT FDA Warning Letter Classifier - Interview Note tags: [interview, project, nlp, bert, fda] status: verified-against-code updated: 2026-12-18

# BioBERT FDA Warning Letter Classifier

> [!summary] One-liner Fine-tuned BioBERT as a **multi-label** classifier that tags FDA warning-letter observations with up to 12 quality-system categories, then fed those tags into a Python scoring pipeline. It stayed a **prototype** and never ran on a schedule.

Resume line: "Fine-tuned BioBERT to classify FDA warning letters into 12 categories; created Python risk pipeline"

## 1. Problem (from the PRD)

- A warning letter lists several violations, called observations.
- Goal: tag each observation with categories like CAPA, complaints, supplier controls.
- Those tags feed an inspection-readiness score for a company.
- No labeled dataset existed.

## 2. Steps, in order

### Step 1 - Ingest the data

- Three FDA sources were ingested: warning letters (WL), Form 483s, recalls.
- Stored in Postgres with pgvector for embeddings.
- Scale: about 690 WL observations, about 12.9k 483 observations, about 1.2k recalls.

### Step 2 - Create labels (rule-based, NOT an LLM)

- `wl_process.py` maps cited CFR sections plus text regex patterns to categories.
- Output is stored as `observation_categories`, filtered to the 12 PRD codes.
- `prepare_training_data.py` reads those labels to build the training set.
- No LLM labeling is found anywhere in the code.

> [!warning] Memory vs code I remembered "asked an LLM to label". The code shows rules plus hand-written examples. Say what the code supports.

### Step 3 - Fix weak classes with synthetic examples

- Three scripts append hand-authored examples: `add_synthetic_examples.py`, `add_docctl_supp_label.py`, `add_sterile_swval.py`.
- Why: DOC-CTL was almost always co-labeled with other categories, so the model could not separate it.
- Solo examples teach it a clean signal.
- This was driven by F1 results, not guesswork.

### Step 4 - Split the data

- 645 records at the logged run: 548 train, 97 validation.
- A later note says 851 labeled observations in total.
- No separate test set: the 15% split served as validation.
- Plain random split, because stratifying a multi-label set is hard.

### Step 5 - Fine-tune BioBERT

- Base model: `dmis-lab/biobert-base-cased-v1.2`.
- Logged run: 5 epochs, batch 4 with gradient accumulation 4 (effective 16), lr 2e-5.
- Also: max length 256, fp16, gradient checkpointing, seed 42.
- Final script defaults: 12 epochs.
- Why these settings: see section 5.

### Step 6 - Evaluate

- Evaluated 8 June 2026 (from my progress note).
- Best macro F1: **0.7776** at threshold 0.50, against a PRD target of 0.78.
- At the production threshold 0.72, F1 drops to **0.5633**.
- Verdict: failed the PRD gate, narrowly.

### Step 7 - Serve and wire in

- Served by `serve.py` (`/classify`, `/embed`), later in the embedding-reranker-service.
- Served checkpoint: `swavikpatra/biobert-prd-classifier`, added 2026-06-26.
- The 483 ingest DAG posts observations to `/biobert/classify`, then embeds them.
- It also precomputes a centroid (average embedding) per category.

### Step 8 - Scoring pipeline

- File: `score_pipeline_calude.py`.
- `industry_score`: percentile rank (0-100) of recency-weighted category frequency over 36 months, for the OEM's device families.
- `oem_match_score`: 100 x the highest cosine similarity between the OEM's open audit findings and the category centroid.
- Composite = 0.65 x industry + 0.35 x oem_match.
- Output: one row in `inspection_readiness_scores` (composite, per-category scores).
- Weights are hard-coded initial estimates, meant to be tuned.

### Step 9 - Severity backfill (side feature)

- `recall_severity_backfill.py` raises severity 2 to 3 for WL observations whose company had a later recall.
- Match by operator number (exact), else fuzzy company name (token_set_ratio at least 88).
- The audit file has 1,375 rows covering **76 unique observations**.

## 3. The 12 categories

|Code|Notes|
|---|---|
|CAPA-EV, CAPA-RC|CAPA variants (expand suffixes from the PRD)|
|COMP-PR, COMP-NR|Complaint variants (expand from the PRD)|
|PROC-CTRL|Process controls|
|DESIGN-CTL|Design controls|
|SUPP-CTRL|Supplier controls|
|DOC-CTL|Document control|
|LABEL|Labeling|
|SW-VAL|Software validation|
|STERILE|Sterility|
|RISK-MGMT|Risk management|

## 4. Numbers I can quote

- 645 records at the logged run, 851 later; 548/97 split.
- Macro F1 0.7776 at threshold 0.50 and 0.5633 at 0.72, target 0.78.
- Scoring weights 0.65 / 0.35.
- 76 unique severity-upgraded observations (not 1,375).

> [!danger] Do NOT quote
> 
> - 0.0123 F1: an early broken run.
> - "1.37k severity upgrades": those are audit rows, not observations.
> - Any production use or impact: none is evidenced.

## 5. Decisions and why

- **Max length 512 to 256:** my 4GB RTX 3050 ran out of memory at 512; the key violation phrase sits in the first ~200 tokens.
- **fp16, batch 4 with accumulation 4, gradient checkpointing:** all to fit 4GB VRAM (checkpointing saves ~40%).
- **Two thresholds:** 0.50 for training eval, 0.72 for production; the gap shows how fragile the result is.
- **Synthetic examples:** categories overlapped heavily, so solo examples separated them.
- **Rules for labels:** no labeled data, so CFR mapping was the fastest consistent source.
- **BioBERT:** the design doc named BioBERT or Bio_ClinicalBERT; no code comment explains the choice.

## 6. Honest limits (say these first)

- Never in production: only manual DAG runs; on the one logged run the classifier was skipped ("BioBERT unreachable") yet marked SUCCESS.
- No separate test set; the validation set also picked the threshold, so 0.7776 is optimistic (validation leakage).
- Small validation set (97), so rare-class F1 is noisy.
- Labels come from rules, so the model partly learns to imitate the rules.
- `eval_result.json` and the original training folder are gone; only VS Code history survives.
- Team project: many contributors in git.

## 7. Ownership (what git supports)

- I wrote the IR ingest DAGs (2026-06-17/18) and added BioBERT to the service (2026-06-26).
- Training scripts have no git history.
- Verify who wrote `score_pipeline_calude.py` before saying "created".

## 8. The 60-second story

> "The PRD needed each FDA warning-letter observation tagged with up to 12 quality-system categories to feed an inspection-readiness score. No labeled data existed, so I bootstrapped labels with rules: cited CFR sections and text patterns mapped to categories, about 650 to 850 observations. Some categories were almost always co-labeled, so I added hand-written synthetic examples. I fine-tuned BioBERT as a multi-label classifier, on a 4GB GPU, so max length 256, fp16 and gradient accumulation. Best macro F1 was about 0.78 at threshold 0.5, just under target, and 0.56 at the production threshold, so it stayed a prototype. Its predictions fed a scoring pipeline combining industry frequency (65%) with similarity to open audit findings (35%). Next: a held-out test set and more real data for rare classes."

## 9. Likely questions

- **Why multi-label?** One observation often cites several issues; a softmax would force one.
- **Why fine-tune instead of using an LLM?** Cheaper, faster, consistent, can run locally.
- **Why did it fail the target?** Small data, rule-noisy labels, overlapping classes.
- **How would you fix it?** Hand-labeled test set, more real examples, per-class thresholds.
- **Why those weights?** Initial estimates from the design doc, meant to be tuned.
- **Is it in production?** No, a prototype.

## 10. Glossary

- **Multi-label:** each item can have several categories at once.
- **Macro F1:** F1 averaged equally across classes, so rare ones count.
- **Centroid:** the average embedding of one category's examples.
- **Gradient accumulation:** sum gradients over several small batches to mimic a bigger one.
- **Validation leakage:** tuning on the same data you report on (interview-relevant).

## 11. Look up later

- Per-class threshold tuning (interview-relevant)
- Class weights / focal loss for imbalance
- Cohen's kappa for label quality (interview-relevant)

Related: [[Interview Prep]] [[Trip Planner Project]]