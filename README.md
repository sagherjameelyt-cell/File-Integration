# File-Integration
# AnchorGate: Safe, Cheap Merging of LLM Code Edits

Code, notebooks and results for the paper **"AnchorGate: Safe, Cheap Merging of LLM Code Edits"** by Muhammad Jameel (University of Sahiwal, Sahiwal, Pakistan).

LLM coding assistants often write an edit as a short *update snippet* that contains only the changed lines and marks the rest with comments such as `// ... existing code ...`. An **Apply** step must merge this snippet into the source file. Current Apply systems use a model that rewrites the whole file, which is expensive and can silently damage code outside the edit. We treat Apply as a **safety problem**: a wrong merge that is applied without warning (a *silent error*) is worse than a refusal.

AnchorGate has four parts:

1. **A deterministic rule engine with three verifier gates** (V1 big deletion, V2 broken syntax, V3 leftover placeholder). It merges a snippet only when it is sure and refuses otherwise.
2. **AnchorGate-Bench**, a benchmark of 2,562 cases from 63 repositories, with a realistic version of 9,174 snippets with five kinds of LLM-style noise, and a set of cases that must be refused.
3. **A small Qwen3-1.7B LoRA model**, reported as a negative result.
4. **A cost-aware hybrid router** that tries the rules first and calls a heavy model (aiXapply-4B-RL, used as a baseline) only when the rules refuse.

We also stress-test the system with snippets written by three small open models, test checks that need no reference file, test an agreement rule (accept a file only when the rules and the heavy model return the same file), and check the scorer with a blinded human study.

> **Naming note.** The project was called *SafeApply* while the experiments ran. The notebooks, the Hugging Face dataset (`zeeshahid/safeapply-research`), some file names (`safeapply_core.py`) and some environment variables (`SAFEAPPLY_*`) still use the old name. SafeApply and AnchorGate are the same system.

---

## Main results

All numbers below are from the paper. "Silent wrong" means a file was returned but does not match the reference under the official aiXapply scorer (`is_same_code`). Intervals and tests are in the paper.

| Data | System | Correct % | Silent wrong % | Refused % |
|---|---|---:|---:|---:|
| aiXapply main (1,637 files) | R2 relaxed rules | 56.3 | 9.4 | 34.3 |
| aiXapply main (1,637 files) | **R4G rules (ours)** | 56.4 | **2.3** | 41.3 |
| AnchorGate-Bench realistic (9,174) | R2 relaxed rules | 70.3 | 27.7 | 2.0 |
| AnchorGate-Bench realistic (9,174) | **R4G rules (ours)** | **88.5** | **2.3** | 9.2 |
| aiXapply main, held-out half (818) | R4G rules | 56.4 | 1.8 | 41.8 |
| aiXapply main, held-out half (818) | **D2 (Python fix, ours)** | **73.8** | 2.7 | 23.5 |
| LLM snippets, test (271 files) | aiXapply-4B alone | 49.8 | 50.2 | 0.0 |
| LLM snippets, test (271 files) | D2 rules alone | 33.6 | 19.6 | 46.9 |
| LLM snippets, test (271 files) | aiXapply-4B + output checks | 48.7 | 37.6 | 13.7 |
| LLM snippets, test (271 files) | agreement of rules and heavy model | 33.6 | 14.8 | 51.7 |

**Router (600 aiXapply main files with saved heavy-model results).** Putting the rules (with the Python fix) before aiXapply-4B-RL gives 93.8% accuracy against 93.3% for the heavy model alone (difference +0.5 points, 95% CI −1.2 to +2.2; non-inferior at a −2-point margin). It removes 77.7% of heavy-model calls and 70.8% of its GPU seconds. With the original rules (before the Python fix) the figures are 63.5% and 58.6%.

**What the results do not show.**

- The low silent-error rate holds for well-formed snippets. With snippets written by small open models, both the rules and the heavy model are often wrong, and the rates are higher for weaker writers (agreement: 14.8% to 32.1% silent errors across three writers).
- The small Qwen3-1.7B model does not pay off: adding it to the router lowers accuracy by 4.2 points.
- A blinded two-annotator study (150 cases) shows that the scorer confirms 85.7% of its CORRECT labels but only 25.0% of its APPLIED_WRONG labels (Cohen's kappa between annotators 0.108). Scorer-measured silent-error rates are therefore **not exact counts** of wrong files.

---

## Repository layout

> Adapt this section to the folders you actually uploaded.

```
.
├── README.md
├── notebooks/            one single-cell Kaggle notebook per chunk (chunk 1 to chunk 19)
├── results/              the outputs of each chunk, in one sub-folder per chunk
│   ├── chunk2_reproduction/
│   ├── chunk3_leakage_audit/
│   ├── ...
│   └── chunk19_second_writers/
├── code/                 helper scripts (rule engine, figure and analysis scripts)
├── paper_tables/         the paper tables as CSV (see INDEX.txt for the table numbers)
└── figures/              the figures used in the paper
```

Each notebook is a **single self-contained cell**. It installs its own packages, reads the outputs of earlier chunks from the Hugging Face dataset, does its work, and uploads its results to its own folder in the same dataset. The folder names in the table below are the folder names used in the dataset.

---

## The chunks

The work is split into chunks so that each one fits in a free Kaggle session. Every chunk writes a `chunkN_key_findings.txt` file that summarises its main numbers.

| Chunk | What it does | Hardware and time | Results folder | Paper |
|---|---|---|---|---|
| 1 | Explores the aiXapply test data (languages, sizes, placeholder styles). | CPU | none (exploration only) | Section 5 |
| 2 | Reproduces aiXapply (SFT and RL) and the Qwen3-4B baseline on 600 main files (30 per language) and on the long-context set (51 files). Resumes from what is saved on Hugging Face. | Kaggle T4 x2, several hours over sessions A and B | `chunk2_reproduction` | Section 7 |
| 3 | Audits the aiXapply test sets: copies and near-duplicates between sets, hidden leakage, file age, and overlap with CommitPackFT. | CPU, 30 to 60 min | `chunk3_leakage_audit` | Sections 5, 7 |
| 4 | Builds the deterministic data pipeline (no LLM): update snippets made by code from real commits, ground truth from the real after-commit file, abstain samples, a repository-disjoint split and decontamination. Training data of the small model. | CPU, 40 to 90 min | `chunk4_data` | Section 5 (funnel, Table 30) |
| 5 | Builds **AnchorGate-Bench** from fresh public commits (2025-07-01 to 2026-11-21): `fresh_main`, `long`, `hard`, `refuse`. | CPU, 2 to 5 h, resumes | `chunk5_bench` | Section 5 |
| 6 | First rule systems: R1 strict, R2 relaxed, R3 cascade. | CPU, 15 to 40 min | `chunk6_rules` | Sections 4, 8.1 |
| 6b | Error taxonomy, robust rules R4, verifier gates (R4G), SafeRules (SR), and the realistic benchmark (noise types P1 to P5). | CPU, 20 to 45 min | `chunk6b_realistic` | Sections 4, 5, 8.1, 8.3, 8.7 |
| 6c | R5 tolerant anchors for Python (a negative variant: fewer refusals, more silent errors). | CPU, 20 to 45 min | `chunk6c_python_fix` | Sections 4, 8.6 |
| 7 | Trains the Qwen3-1.7B LoRA edit-plan model (round 1, 8,000 examples) and tests it with and without gates G1 to G3. | Kaggle T4, 2.5 to 5 h, resumes | `chunk7_model` | Sections 6, 8.5 |
| 7b | Round 2 of the small model: padded long files, warm start from round 1 (6,000 examples). | Kaggle T4, 2.5 to 5 h, resumes | `chunk7b_model` | Sections 6, 8.5 |
| 8 | Routers A to D with measured cost (heavy calls, GPU seconds, tokens), paired bootstrap and non-inferiority test. | CPU, about 2 min | `chunk8_router` | Section 8.4 (Table 10) |
| 9 | Full experiments and statistics: rule ablation with repository-clustered intervals, gate ablation, robustness by noise, file size and language, refusal reasons. | CPU, 3 to 5 min | `chunk9_experiments` | Sections 8.1 to 8.7 |
| 10 | Human study. Stage 1 builds the blinded annotation package (150 cases). Stage 2 computes kappa, scorer-versus-human agreement and the reference audit. | CPU | `chunk10_human_study` | Section 9 |
| 11 | Scorer sensitivity under five equivalence rules, the fuzzy-anchor baseline, the coverage-risk figure and the false-correct cases. | CPU, 1 to 2 h | `chunk11_sensitivity` | Section 8.8 |
| 12 | Freezes a development/test split (seed 42) and diagnoses refusals on the development half only. The test half is never scored here. | CPU, about 1 h | `chunk12_dev_split` | Section 8.9 |
| 13 | Chooses the Python fix on the development half, then scores the locked test half once. | CPU, about 1.5 h | `chunk13_frozen_test` | Section 8.9 (Tables 15, 16) |
| 14 | Re-runs the router with the frozen Python fix (end-to-end accuracy and silent errors). | CPU, about 10 min | `chunk14_router_rerun` | Section 8.4 (Table 11) |
| 15 | Real-LLM snippet check: Qwen2.5-Coder-3B writes snippets for 271 test files from 31 held-out repositories. | Kaggle T4 or P100, about 1 h | `chunk15_real_llm_snippets` | Section 8.10 |
| 15b | Same check with an improved prompt chosen on 48 development files. | Kaggle T4 or P100, about 2 h | `chunk15b_real_llm_v2` | Section 8.10 |
| 16 | Heavy model (aiXapply-4B-RL) against rules and router on the same snippets; regenerates the cut-off answers. | Kaggle T4 or P100, 4 to 8 h, resumes | `chunk16_heavy_vs_rules_llm_snippets` | Section 8.11 |
| 17 | Reference-free output checks for the rules and the heavy model, tuned on 162 development files, frozen, scored once on test. | Kaggle T4 or P100, 2 to 3 h, resumes | `chunk17_output_checks` | Section 8.11 |
| 18 | Agreement router: accept a file only when the rules and the heavy model return the same file (AG, AG+). Nothing is tuned. | CPU, about 15 min | `chunk18_agreement_router` | Sections 8.12, 8.13 |
| 19 | Two more snippet writers (Qwen2.5-Coder-1.5B and DeepSeek-Coder-1.3B) on the same 271 test files, with everything frozen. | Kaggle T4 or P100, 3 to 5 h, resumes | `chunk19_second_writers` | Section 8.14 (Table 23) |

Notes:

- The notebook for the frozen test of the Python fix is `chunk13`. In some local copies it is saved under a `chunk12` file name; check the header of the notebook.
- Chunks 12 to 19 follow a **development/test protocol**: choices are made on development repositories or development files with a rule written in advance, then frozen, and the test files are scored once. The test-id fingerprint of the split is `0d447192b9a2d135`.

---

## How to reproduce

### 1. Requirements

- A Kaggle account (free tier is enough) and a Hugging Face account.
- A Hugging Face **write** token stored as a Kaggle Secret named `HF_TOKEN`.
- For the GPU chunks (2, 7, 7b, 15, 15b, 16, 17, 19): Kaggle accelerator GPU T4 x2 (one GPU is used by most) or T4 x1 / P100.
- Internet ON in the Kaggle notebook settings.

The notebooks install what they need (for example `tree-sitter`, `tree-sitter-language-pack`, `datasketch`, `rapidfuzz`, `transformers`, `peft`), so there is no separate requirements file.

### 2. Point the notebooks to your own dataset repository

The notebooks read and write the Hugging Face dataset `zeeshahid/safeapply-research`. To reproduce on your own account, change `HF_OWNER` (and, if you want another name, `OUT_REPO = f"{HF_OWNER}/safeapply-research"`) near the top of each notebook to your own Hugging Face account and dataset repository. This dataset is currently private and will be made public at submission.

### 3. Run the chunks in order

Run the notebooks one by one: 1, 2, 3, 4, 5, 6, 6b, 6c, 7, 7b, 8, 9, 10, 11, 12, 13, 14, 15, 15b, 16, 17, 18, 19. Each chunk reads the outputs of earlier chunks from the dataset. Notes:

- Long chunks **resume**: if Kaggle stops a session, run the same notebook again and it continues from the saved state.
- Chunk 2 has two sessions (`SESSION = "A"` for the 600 main files, `SESSION = "B"` for the 51 long-context files). Change the letter and run again.
- Chunk 10 has two stages. Stage 1 builds the annotation package. Stage 2 is run again after the annotators have finished and their CSV files are in `chunk10_human_study/annotations/`.
- Chunk 19 can use other snippet writers through the environment variable `SAFEAPPLY_WRITERS="model1,model2"`.

### 4. Settings

- Seed 42 for all splits and bootstraps.
- Repository-clustered bootstrap: 4,000 resamples for the benchmark and 2,000 for the later experiments. The aiXapply files have no repository field, so each file is its own cluster.
- Scorer: the official aiXapply `is_same_code` function.
- Snippet writers use greedy decoding; the heavy model aiXapply-4B-RL runs in fp16 with greedy decoding.
- Small model: Qwen3-1.7B with LoRA (rank 32, alpha 64, fp16), trained on a free-tier Kaggle T4.

GPU times and exact wall-clock times can differ between Kaggle sessions. The wall-clock time of the small model's training was not logged.

---

## External data and models

| Resource | Used for |
|---|---|
| `aiXcoder/aiXapply_test_data` (Hugging Face) | The five aiXapply test sets (5,609 files; 1,637 in the main set). |
| `aiXcoder/aiXapply-4B-RL` (Hugging Face) and the aiXapply-4B code repository | The heavy model, used as a baseline. It is not our model. |
| CommitPackFT | Real commits for the training data (chunk 4) and the leakage audit (chunk 3). |
| 63 public GitHub repositories (24 languages) | Fresh commits for AnchorGate-Bench (chunk 5). |
| `Qwen/Qwen3-1.7B` | Base model of the small LoRA planner. |
| `Qwen/Qwen2.5-Coder-3B-Instruct`, `Qwen/Qwen2.5-Coder-1.5B-Instruct`, `deepseek-ai/deepseek-coder-1.3b-instruct` | Snippet writers in the stress tests. |

---

## Important notes

- **Scorer.** All labels come from one automatic scorer. The human study shows that it is too strict in some cases and too lenient in others, so use the silent-error rates for comparing systems under the same scorer, not as exact counts.
- **Clean benchmark.** The clean version of AnchorGate-Bench is circular for rule systems (strict rules score 100% because it was built in their format). Do not use it to rank rule systems.
- **Human study files.** The annotation package contains a secret answer key. Do **not** publish the answer key (`answer_key_DO_NOT_SHARE.csv`) or the blinded case file while a third annotator may still need blinded cases. Publish only the annotators' completed CSV files and the summary tables.
- **Source licenses.** AnchorGate-Bench is built from public repositories. Check the licenses of the 63 source repositories before releasing file contents.

---

## Citation

If you use this work, please cite the paper (the venue, DOI and archive link will be added after submission):

```bibtex
@misc{jameel2026anchorgate,
  title  = {AnchorGate: Safe, Cheap Merging of LLM Code Edits},
  author = {Jameel, Muhammad},
  year   = {2026},
  note   = {Manuscript. University of Sahiwal. DOI and venue to be added.}
}
```

## License

*To be added before release.* Choose a license for the code (for example MIT or Apache-2.0) and a separate license for the released data after checking the source repositories.

## Contact

Muhammad Jameel, University of Sahiwal, Sahiwal, Pakistan. *(Add your contact e-mail or GitHub profile here.)*
