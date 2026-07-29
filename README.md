# Aspect-Based Summary Hallucination Dataset

A benchmark for detecting hallucinations in **aspect-based summaries of scientific papers**. Each row is a single summary sentence, labeled with the paper it summarizes, the aspect it addresses, and whether it contains a hallucination relative to the source paper.

All hallucinations in this dataset are **naturally-occurring** outputs of a generative model — none were synthetically injected. An earlier version of this dataset contained manually-perturbed sentences (single words replaced with the literal string `"incorrect"`, or a canned contradictory sentence appended verbatim); these were identified and removed during a manual audit, so every hallucinated sentence here was produced by the generator model in the natural course of summarization.

## Files

- `Aspect-Based Summary Hallucination Dataset.csv` — the full dataset.

## Schema

| Column | Description |
|---|---|
| `Sentence` | A single sentence from a generated aspect-based summary of a scientific paper. |
| `Paper Name` | Title of the source paper being summarized. |
| `Intrinsic Hallucination` | `Yes`/`No` — whether the sentence misrepresents or distorts information actually present in the source paper. |
| `Extrinsic Hallucination` | `Yes`/`No` — whether the sentence introduces information not supported by the source paper at all. |
| `Aspect` | One of `Motivation`, `Contribution`, `Methodology`, `Main Results`, `Paper Goal`. |
| `Hallucination` | `1` if either `Intrinsic Hallucination` or `Extrinsic Hallucination` is `Yes`, else `0`. |

## Dataset statistics

| | Sentences | Hallucinated | Non-hallucinated |
|---|---|---|---|
| **Overall** | 1,017 | 192 (18.9%) | 825 (81.1%) |

**By domain** (60 papers total):

| Domain | Papers | Sentences | Hallucinated | Non-hallucinated |
|---|---|---|---|---|
| Natural Language Processing | 20 | 350 | 73 (20.9%) | 277 |
| Computer Vision | 22 | 435 | 88 (20.2%) | 347 |
| General Machine Learning | 18 | 232 | 31 (13.4%) | 201 |

**By aspect:**

| Aspect | Sentences | Hallucinated | Non-hallucinated |
|---|---|---|---|
| Motivation | 96 | 6 | 90 |
| Contribution | 188 | 24 | 164 |
| Methodology | 291 | 66 | 225 |
| Main Results | 286 | 79 | 207 |
| Paper Goal | 156 | 17 | 139 |

## How it was built

For each source paper, an aspect-based summary was generated with **Llama-3.2-1B-Instruct**, prompted to produce a detailed, free-flowing (non-bulleted) summary covering the paper's motivation, contribution, methodology, main results, and paper goal, sampled at high temperature (T=0.95, top-p=0.95) to encourage elaborate, free-form generation. A small, open, non-GPT model was used deliberately: smaller instruction-tuned models hallucinate more often than larger ones, which naturally yields enough hallucinated sentences without resorting to synthetic perturbation, and it keeps the dataset independent of the GPT/Gemini model families typically used as hallucination-detection baselines.

Each generated summary was split into sentences, and every sentence was manually checked against its source paper and labeled for intrinsic/extrinsic hallucination and its aspect.

## Citation

If you use this dataset, please cite the associated paper (citation to be added upon publication).
