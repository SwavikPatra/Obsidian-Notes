---

## title: BioBERT FDA Warning Letter Classifier - Interview Note tags: [interview, project, nlp, bert, fda] status: verified-against-code updated: 2026-12-21

# BioBERT FDA Warning Letter Classifier

> [!summary] One-liner Fine-tuned BioBERT as a **multi-label** classifier that tags FDA warning-letter observations with up to 12 quality-system categories, then fed those tags into a Python scoring pipeline. It stayed a **prototype** and never ran on a schedule.

Resume line: "Fine-tuned BioBERT to classify FDA warning letters into 12 categories; created Python risk pipeline"

**How to use this note**

- [[#Part A - Quick revision]]: read the night before an interview.
- [[#Part B - Detailed explanation]]: learn it once, properly, so the quick version makes sense.

---

# Part A - Quick revision

## A1. Problem

- A warning letter lists several violations (observations).
- Goal: tag each observation with up to 12 categories (CAPA, complaints, supplier controls...).
- Tags feed an inspection-readiness score for a company.
- No labeled dataset existed.

## A2. Pipeline in nine steps

1. **Ingest:** warning letters (WL), Form 483s, recalls into Postgres + pgvector.
2. **Labels:** rules (CFR section map + text regex) in `wl_process.py`. Not an LLM.
3. **Synthetic examples:** hand-written, for categories the model confused.
4. **Split:** random 85/15 in `train.py`: 548 train, 97 validation, no test set.
5. **Fine-tune:** `dmis-lab/biobert-base-cased-v1.2`, multi-label, max length 256.
6. **Evaluate:** macro F1 0.7776 at threshold 0.50; 0.5633 at 0.72; target 0.78.
7. **Serve:** `/classify` and `/embed`, called from the 483 ingest DAG.
8. **Score:** 0.65 x industry_score + 0.35 x oem_match_score.
9. **Severity backfill:** severity 2 to 3 when the company had a later recall.

## A3. The 12 categories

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

## A4. Numbers

**Safe to quote**

- 645 records at the logged run (548 train / 97 val); 851 labeled later.
- Macro F1 0.7776 at threshold 0.50, 0.5633 at 0.72, target 0.78.
- Weights 0.65 / 0.35.
- ~690 WL observations, ~12.9k 483 observations, ~1.2k recalls ingested.
- 76 unique observations got a severity upgrade.

> [!danger] Do NOT quote
> 
> - 0.0123 F1: an early broken run.
> - "1.37k severity upgrades": those are 1,375 audit rows for 76 observations.
> - Any production use or impact: none is evidenced.

## A5. Decisions and why

- **Max length 256:** 4GB GPU ran out of memory at 512; key phrase is in the first ~200 tokens.
- **fp16, batch 4 x accumulation 4, gradient checkpointing:** all to fit 4GB VRAM.
- **Two thresholds:** 0.50 for training eval, 0.72 for production.
- **Synthetic examples:** categories overlapped heavily (DOC-CTL almost always co-labeled).
- **Rules for labels:** no labeled data; CFR mapping was the fastest consistent source.
- **BioBERT:** the design doc named BioBERT or Bio_ClinicalBERT; no code comment explains it.

## A6. Honest limits (say these first)

- Never in production: only manual DAG runs; the one logged run skipped the classifier.
- No separate test set; the validation set also picked the threshold (optimistic).
- Validation set is tiny (97), so rare-class F1 is noisy.
- Labels are rule-made, so the model partly imitates the rules.
- Unconfirmed: whether synthetic examples or same-letter observations leaked into validation.
- `eval_result.json` and the original training folder are gone.

## A7. Ownership (what git supports)

- I wrote the IR ingest DAGs (2026-06-17/18) and added BioBERT to the service (2026-06-26).
- Training scripts have no git history (VS Code local history only).
- Verify who wrote `score_pipeline_calude.py` before saying "created".

## A8. The 60-second story

> "The PRD needed each FDA warning-letter observation tagged with up to 12 quality-system categories to feed an inspection-readiness score. No labeled data existed, so I bootstrapped labels with rules: cited CFR sections and text patterns mapped to categories, about 650 to 850 observations. Some categories were almost always co-labeled, so I added hand-written synthetic examples. I fine-tuned BioBERT as a multi-label classifier on a 4GB GPU, so max length 256, fp16 and gradient accumulation. Best macro F1 was about 0.78 at threshold 0.5, just under target, and 0.56 at the production threshold, so it stayed a prototype. Its predictions fed a scoring pipeline combining industry frequency (65%) with similarity to open audit findings (35%). Next: a held-out test set and more real data for rare classes."

## A9. Likely questions, one-liners

- **Why multi-label?** One observation often cites several issues; softmax forces one.
- **Why fine-tune, not an LLM?** Cheaper, faster, consistent, can run locally.
- **Why did it miss the target?** Small data, rule-noisy labels, overlapping classes.
- **Why no test set?** ~650-850 examples, prototype; I'd add a hand-labeled one.
- **How to fix?** Hand-labeled test set, more real examples, per-class thresholds.
- **Is it in production?** No, a prototype.

## A10. Score cheat sheet

- Precision = correct tags / tags made. Recall = correct tags / true categories.
- F1 = 2PR / (P + R). Macro F1 = F1 averaged over classes.
- Higher threshold: precision up, recall down, F1 usually down.
- Validation = practice quiz (tune on it). Test = final exam (touch once).

---

# Part B - Detailed explanation

## B1. The problem in plain words

- The FDA inspects a company and later sends a warning letter listing what it found.
- Each finding is an **observation**, and one letter has several.
- The PRD wanted each observation tagged with categories, so the system could count what inspectors cite most often.
- Those counts became part of a score showing how ready a company is for its next inspection.
- A model (BioBERT) was needed because tagging thousands of observations by hand does not scale.

## B2. Where the labels came from

- A classifier needs examples with answers (labels). None existed.
- `wl_process.py` created them with rules:
    - A **CFR map**: if the observation cites a given regulation section, it gets the matching category.
    - **Text patterns** (regex): if the text contains certain phrases, it gets a category.
- The output was stored as `observation_categories`, then filtered to the 12 PRD codes by `prepare_training_data.py`.
- Each training example is therefore: observation text paired with a **list** of categories.
- No LLM labeling is found in the code.

> [!warning] Memory vs code I remembered "asked an LLM to label". The code shows rules plus hand-written examples. Say what the code supports. If you later find an LLM step in the progress note or design doc, add it then.

**Why this matters:** the model learns to copy the rules. Its score measures agreement with the rules, not real-world correctness.

## B3. Synthetic examples

- Some categories were almost always labeled together with others (DOC-CTL especially).
- The model could not tell them apart, since it never saw one without the other.
- Three scripts appended hand-written examples: `add_synthetic_examples.py`, `add_docctl_supp_label.py`, `add_sterile_swval.py`.
- Solo examples teach a clean signal ("this text is only about document control").
- The additions were driven by F1 results on the weak categories.
- Risk: the model may learn the style of the hand-written examples. Real data beats synthetic.

## B4. Train, validation and test sets

**Exam analogy**

- **Train** = study material. The model learns from it.
- **Validation** = practice quiz. You check it repeatedly and adjust things like the threshold and epoch count.
- **Test** = final exam. You touch it once, at the end, for the honest score.

**Why validation scores run optimistic:** each tweak based on the quiz makes the model adapt to it a little.

**What you actually did**

- Random split inside `train.py`: 15% held out, seed 42.
- 645 records at the logged run: 548 train, 97 validation.
- The 97 served as both validation and the "test". There was no separate test set.
- A later note counts 851 labeled observations in total.
- Stratified splitting was skipped because it is hard with multi-label data.

**Two unconfirmed risks to check**

- If synthetic examples were added **before** the split, some may sit in validation.
- A random split can put two observations from the **same letter** in train and validation. They read alike, so the quiz gets easier. A split by letter avoids this.

**Typical split:** 70/15/15 or 80/10/10.

**If asked "why no test set?"** Be honest: small data, prototype, and the labels came from rules, so a test set from the same source would only measure agreement with the rules. The proper fix is a small hand-labeled test set that you never tune on. Don't claim it was a planned decision unless your notes show that.

## B5. Tokens and max length

- BERT does not read words, it reads **tokens** (word pieces). "sterilization" might become "steril" + "##ization".
- `max_len=256` means: read at most **256 tokens** per observation.
    - Longer text is **cut off** after 256 tokens.
    - Shorter text is **padded** with blanks so batches have equal shape.
- This is **not** the vector length. In BioBERT-base each token becomes a vector of **768 numbers** (the hidden size).
- So the input is up to 256 tokens, and each token turns into a 768-number vector.
- Why 256 and not BERT's maximum of 512:
    - Your 4GB RTX 3050 ran out of memory at 512.
    - Memory grows very fast with length (attention cost grows with the square of length).
    - Your code comment says the key violation phrase sits in the first ~200 tokens, so little is lost.

## B6. Training settings, one line each

- **Base model:** `dmis-lab/biobert-base-cased-v1.2`, BERT pretrained on biomedical text, so it knows domain vocabulary.
- **Fine-tuning:** train the whole model a bit more on your labeled data, with a classification layer on top.
- **Batch size 4 + gradient accumulation 4:** the GPU holds only 4 examples at a time, so it sums gradients over 4 batches before updating. This acts like a batch of 16.
- **fp16:** half-precision numbers, which use less memory and run faster.
- **Gradient checkpointing:** recompute some values instead of storing them. It saves about 40% VRAM and costs some speed.
- **Learning rate 2e-5:** small on purpose, so fine-tuning adjusts the pretrained knowledge without wrecking it.
- **Epochs:** 5 in the logged run; the final script defaults to 12.
- **Seed 42:** makes the split and training repeatable.

## B7. Multi-label output and thresholds

- Single-label models use softmax: probabilities add to 1 and one class wins.
- Yours is **multi-label**: each of the 12 categories gets its own independent probability (a sigmoid per class).
- A **threshold** turns probabilities into tags: tag the category if its probability is at or above the cutoff.
- Two thresholds appear in the code:
    - **0.50** for evaluation during training.
    - **0.72** for production.
- Likely reason for 0.72 (my inference, the code doesn't say): a wrong tag would inflate a company's risk score, so production favors precision.

## B8. Precision, recall, F1: the math

**Setup (made-up numbers for teaching).** An observation truly belongs to **3** categories: CAPA, DOC-CTL, SUPP-CTRL. The model says: CAPA 0.91, DOC-CTL 0.64, SUPP-CTRL 0.55, LABEL 0.30.

**Formulas**

- Precision = correct tags / tags the model made.
- Recall = correct tags / true categories.
- F1 = 2 x P x R / (P + R).

**At threshold 0.50**

- Tags: CAPA, DOC-CTL, SUPP-CTRL (LABEL at 0.30 is ignored).
- Precision 3/3, recall 3/3, F1 = 1.0.

**At threshold 0.72**

- Only CAPA clears the bar.
- Precision 1/1, recall 1/3, F1 = 2 x 1 x 0.33 / 1.33 = 0.5.

**Lesson:** the stricter threshold made no wrong tag. It stayed silent on two right answers, and F1 punishes that.

**Analogies**

- Fishing net: big mesh keeps only big fish (precise, misses many); fine mesh catches most fish plus some junk.
- Smoke alarm: a higher threshold is a _less_ sensitive alarm, quiet but it can miss a real fire.

**Macro F1** repeats this per category over all validation examples, then averages the 12 results, so rare categories count as much as common ones.

## B9. What your scores mean

- **0.7776 at 0.50:** decent, just under the 0.78 PRD target.
- **0.5633 at 0.72:** big drop, meaning many correct categories were scoring between 0.50 and 0.72. The model was unsure on them. That is my reading, and small data (~650 to 850 examples) fits it.
- Verdict from your progress note: **failed the PRD gate**, so no deployment.
- **Caveats to say out loud**
    - It is a _validation_ F1 on 97 examples, not a test F1.
    - The threshold was chosen on that same set (**validation leakage**), so it is slightly optimistic.
    - "Actual" labels are the rule-made ones, so it measures agreement with the rules.
    - `eval_result.json` is not found; the numbers come from your progress note.
- **Fixes:** more real examples, a per-category threshold, a hand-labeled test set, and checking **calibration** (does 0.7 really mean right ~70% of the time).
- Not accuracy: never call F1 "78% accuracy".

## B10. The scoring pipeline

- File: `score_pipeline_calude.py`. For each category it computes two numbers, then blends them.
- **industry_score (65%)**
    - Count how often each category appears in recent FDA observations (last 36 months) for the company's device families, with newer ones weighted more.
    - Convert to a **percentile rank** (0-100). A 90 means "more frequent than 90% of categories".
    - Question it answers: what do inspectors keep citing?
- **oem_match_score (35%)**
    - Each category has a **centroid**: the average embedding of its examples.
    - Take the company's (OEM's) open audit findings, embed them, and measure **cosine similarity** to the centroid (similarity of direction, 1 = same meaning).
    - Score = 100 x the highest similarity.
    - Question it answers: are we already doing what they cite?
- **Composite** = 0.65 x industry + 0.35 x oem_match.
- Analogy: industry_score = how many speeding tickets your area hands out; oem_match_score = how fast you have actually been driving.
- The 65/35 weights are hard-coded **initial estimates** from the design doc, meant to be tuned. No code comment explains them.
- Output: one row in `inspection_readiness_scores` (composite, per-category scores). The only row seen was a test value (composite 32).

## B11. Severity backfill (side feature)

- `recall_severity_backfill.py` raises an observation's severity from 2 to 3 when its company later had a recall.
- Matching: exact operator number first, otherwise fuzzy company name (token_set_ratio at least 88).
- The audit file has 1,375 rows covering only **76 unique observations**: 1,207 exact matches, 168 fuzzy.
- Say "76 observations upgraded", not "1.37k".

## B12. Production status, stated precisely

- The classifier was wired into the 483 ingest DAG (`/biobert/classify`).
- Logs show manual runs only; no scheduled runs were evidenced.
- On the one logged 483 run the classify step printed "BioBERT unreachable, skipping" yet was marked SUCCESS.
- So: prototype, integrated, not running in production.
- Ownership: git shows me on the ingest DAGs and adding BioBERT to the service. Training scripts survive only in VS Code history.

## B13. Interview answers in full

**Walk me through the project:** use the [[#A8. The 60-second story]].

**What was your F1 and what does it mean?** "On my validation set of about 100 observations, the best macro F1 was around 0.78 at a threshold of 0.5, just under our 0.78 target. At the stricter production threshold of 0.72 it fell to about 0.56. Two caveats: the labels came from rules plus hand-written examples, so the score measures agreement with those labels, and I used the validation set to pick the threshold, so it is slightly optimistic. Next I would build a hand-labeled test set and tune a threshold per category."

**Why no test set?** "I had only about 650 to 850 labeled examples, so a three-way split would leave very small sets, and it was a prototype. My F1 is a validation score. The fix is a small hand-labeled test set I never tune on."

**Why BioBERT?** "The design doc named BioBERT as a candidate; it is pretrained on biomedical text, so it knows the vocabulary better than plain BERT." (No code comment gives a stronger reason.)

**Why not just use an LLM?** Cost, latency, consistency, and it can run locally on sensitive text.

**Why did it miss the target?** Small data, rule-noisy labels, overlapping categories.

**What would you do next?** Letter-level split, hand-labeled test set, more real examples for rare categories, per-class thresholds, calibration.

**Avoid:** "78% accuracy", "it was in production", "it was by design" (for the missing test set), "1.37k upgrades".

## B14. Glossary

- **Observation:** one violation listed in a warning letter.
- **CFR:** Code of Federal Regulations, the rule book cited in letters.
- **Multi-label:** each item can have several categories at once.
- **Token:** the word piece BERT reads.
- **Embedding:** a vector of numbers (768 for BioBERT-base) that captures text meaning.
- **Centroid:** the average embedding of one category's examples.
- **Cosine similarity:** how closely two vectors point the same way.
- **Gradient accumulation:** sum gradients over several small batches to mimic a bigger one.
- **Stratified split:** a split that keeps each class's share equal across sets.
- **Validation leakage:** tuning on the same data you report on.
- **Calibration:** whether predicted probabilities match real frequencies.
- **DAG:** a scheduled workflow where steps run in order (likely Airflow).

## B15. Side exercise (keep it separate)

- I also rebuilt a small pipeline with LLM labels as a practice project.
- It is a different design from the original (single-label, different categories). Don't mix the two in the interview.

## B16. Look up later

- Per-class threshold tuning (interview-relevant)
- Class weights / focal loss for imbalance
- Cohen's kappa for label quality (interview-relevant)
- Quadratic attention and why long inputs cost memory (interview-relevant)
- Calibration curves (interview-relevant)

Related: [[Interview Prep]] [[Trip Planner Project]]