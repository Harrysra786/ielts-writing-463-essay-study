# Where IELTS Essays Lose Marks: Empirical Dataset & Findings (N = 463)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)

Open-access aggregate statistics and reproducible figures from **IELTS Hub Empirical Working Paper No. 2026-01**:
*Criterion-Level Determinants of Band 7.0 Performance in IELTS Task 2 Writing: An Empirical Analysis of 463 Evaluated Scripts* (Hardev Singh, December 2026).

- **Full Working Paper:** [https://www.ielts-hub.com/research/where-ielts-essays-lose-marks](https://www.ielts-hub.com/research/where-ielts-essays-lose-marks)
- **Aggregate Dataset (JSON):** [`data/essay-study-stats.json`](./data/essay-study-stats.json)
- **Structured Rubric Failure Patterns (15 Patterns, JSON):** [`data/rubric-failure-patterns.json`](./data/rubric-failure-patterns.json)
- **Annotated Error Taxonomy Examples (Free Reader Sample):** [Behind the Red Pen — Sample Chapters](https://www.ielts-hub.com/books/behind-the-red-pen/reader)

---

## Executive Summary

Across **N = 463** completed IELTS Writing Task 2 scripts evaluated between **July 1, 2025** and **November 6, 2026** (60 active learners; 909 coded sentence-level edits in the modular subset):

1. **Task Response drives the Band 6.5 → 7.0+ jump:** Mean Task Response rises **+1.56 bands** (`6.31 → 7.87`), more than **3×** the jump in Grammatical Range & Accuracy (**+0.45**) and nearly **3×** Lexical Resource (**+0.53**).
2. **Vocabulary is rarely the sole Band 6.5 bottleneck:** Lexical Resource was the sole lowest criterion in only **2.7%** of exact Band 6.5 essays (**2 of 73**). Moreover, **43.9%** of Band 7.0+ scripts (**156 of 355**) scored below 7.0 in *both* Vocabulary and Grammar, while **80.0%** (**284 of 355**) scored 7.0+ in both Task Response and Coherence & Cohesion.
3. **Most Band 6.5 scripts are near-misses for Band 7.0 (CLB 9):** Among Band 6.5 scripts (`n = 73`), **74.0%** already reached 7.0+ in at least one criterion, **38.4%** (`28/73`) were within **0.5 band in a single criterion** of Band 7.0 overall, and **68.5%** (`50/73`) were within **1.0 band** (mean cumulative shortfall: **0.83** band points).
4. **Word count follows an inverted-U curve:** Band 7.0+ attainment peaks at **86.9%** in the **300–349 word** bracket (mean overall **7.39**, mean TR **7.97**), drops to **75.0%** at **350–399 words**, and collapses to **51.4%** below 250 words.
5. **Grammar dominates line-level edits, concentrated in body paragraphs:** Across **909** coded sentence edits (`n = 82` modular subset), **66.3%** were grammar errors (`603`), **19.4%** word choice (`176`), **7.8%** spelling (`71`), and **6.5%** punctuation (`59`). **78.7%** of all errors occurred inside body paragraphs.

---

## Visual Findings

### 1. Vocabulary Myth vs. Task Response Driver at Band 6.5
![Vocabulary Myth vs Task Response Driver at Band 6.5](charts/band65-bottleneck-vs-jump.svg)

### 2. Word-Count Bracket vs. Band 7.0+ Attainment Curve
![Essay Word Count vs Band 7.0+ Attainment Curve](charts/word-count-band7-curve.svg)

### 3. Distance to Band 7.0 (CLB 9) & Band 7.0+ Criterion Profile
![Distance to Band 7.0 (CLB 9) Breakdown](charts/distance-to-clb9-breakdown.svg)

---

## Methodology & Privacy Guarantee

| Field | Specification |
| --- | --- |
| **Observation Window** | `2025-07-01` to `2026-11-06` (493 days) |
| **Total Records / Final Sample** | 466 submitted records; 3 incomplete pending records excluded; **N = 463** completed scripts (0 omitted for missing scores or word counts) |
| **Learners** | 60 distinct learners (mean 7.72 scripts/learner; median 5) |
| **Scoring Protocol** | Four official IELTS Task 2 criteria (TR, CC, LR, GRA) stored at 0.1-band resolution (0–90 integer scale) mapped linearly to 0.0–9.0; overall band computed using official IELTS half-band rounding (mean ≥ 6.75 rounds to Band 7.0) |
| **Pipeline Equivalence** | Legacy pipeline (`n = 381`, mean 7.16, 76.6% Band 7.0+) vs. Modular pipeline with per-sentence error taxonomy (`n = 82`, mean 7.05, 76.8% Band 7.0+) |
| **Anonymization Guarantee** | **100% anonymized aggregate statistics.** Zero user IDs, learner names, email addresses, IP addresses, or raw student essay excerpts are stored or released in this repository. |

---

## Key Empirical Tables

### Table 1: Four-Criterion Means, Transition Deltas, and Band 6.5 Bottlenecks

| Criterion | All Essays Mean (`N=463`) | Band 6.5 Mean (`n=73`) | Band 7.0+ Mean (`n=355`) | Δ (`6.5 → 7.0+`) | Sole Lowest at 6.5 | Lowest incl. Ties at 6.5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Task Response (TR)** | 7.34 | 6.31 | 7.87 | **+1.56** | 28.8% (21/73) | 35.6% (26/73) |
| **Coherence & Cohesion (CC)** | 7.65 | 7.04 | 7.88 | +0.84 | 1.4% (1/73) | 1.4% (1/73) |
| **Lexical Resource (LR)** | 6.91 | 6.53 | 7.06 | +0.53 | **2.7%** (2/73) | 6.8% (5/73) |
| **Grammatical Range & Accuracy (GRA)** | 6.60 | 6.28 | 6.73 | +0.45 | 58.9% (43/73) | 67.1% (49/73) |

### Table 2: Word-Count Brackets & Paragraph Development

| Word Bracket | Scripts (`n`) | Share | Mean Overall | Band 7.0+ Rate | Mean TR | Mean GRA |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `< 250 words` | 105 | 22.7% | 6.79 | 51.4% | 6.40 | 6.50 |
| `250–299 words` | 281 | 60.7% | 7.22 | 84.0% | 7.56 | 6.62 |
| **`300–349 words` (Peak)** | **61** | **13.2%** | **7.39** | **86.9%** | **7.97** | **6.69** |
| `350–399 words` | 16 | 3.5% | 7.09 | 75.0% | 7.20 | 6.61 |

- **Body Paragraph Development (`n = 460` four-plus paragraph essays):** Essays where *both* body paragraphs reached ≥80 words achieved **82.9%** Band 7.0+ (mean 7.26) versus **63.2%** (mean 6.87) when either body paragraph fell under 80 words (−19.7 percentage points).
- **Body Balance:** Essays with <20 words difference between Body 1 and Body 2 hit **78.7%** Band 7.0+ versus **72.9%** for imbalanced essays (≥20 words gap).

### Table 3: Major Task 2 Prompt Types (`n ≥ 30`)

| Prompt Type | Scripts (`n`) | Mean Overall | Mean TR | Band 7.0+ Rate |
| --- | ---: | ---: | ---: | ---: |
| **Discuss both views** | 116 | 7.03 | 6.95 | **69.0%** |
| **Agree or disagree** | 67 | 6.99 | 7.13 | 71.6% |
| **Partly agree** | 32 | 7.16 | 7.42 | 78.1% |
| **Advantages and disadvantages** | 123 | 7.24 | 7.41 | 78.9% |
| **Causes and solutions** | 88 | 7.20 | 7.80 | **85.2%** |

### Table 4: Diagnostic Checklist Gaps (Band 6.5 vs. Band 7.0+)

| Checklist Criterion | Band 6.5 Failed/Partly (`n=73`) | Band 7.0+ Failed/Partly (`n=355`) | Relative Gap |
| --- | ---: | ---: | ---: |
| Introduction paraphrase & clear stance | 46.6% | 7.6% | **6.1×** |
| Appropriate linking words (no overuse/underuse) | 45.8% | 11.8% | **3.9×** |
| Specific, detailed support (not vague) | 42.5% | 13.3% | **3.2×** |
| Intra-paragraph flow & transitions | 45.2% | 16.9% | **2.7×** |
| Conclusion restatement & summary | 38.4% | 16.6% | **2.3×** |
| Extending ideas beyond one sentence | 46.6% | 24.8% | **1.9×** |

### Table 5: Sentence-Level Error Taxonomy (`n = 82` Modular Subset, 909 Coded Edits)

| Error Category | Count | Share of Errors | Mean / Essay | Essays Affected |
| --- | ---: | ---: | ---: | ---: |
| **Grammar** | 603 | **66.3%** | 7.35 | 98.8% |
| **Word choice** | 176 | 19.4% | 2.15 | 90.2% |
| **Spelling** | 71 | 7.8% | 0.87 | 43.9% |
| **Punctuation** | 59 | 6.5% | 0.72 | 40.2% |

---

## 15 Structured Band 6.5 → 7.0 Rubric Failure Patterns

Machine-readable catalog in [`data/rubric-failure-patterns.json`](./data/rubric-failure-patterns.json) mapping every empirical signal in the 463-essay dataset to its official IELTS Task 2 rubric impact, surgical fix, and free public preview chapter reference:

| Pattern ID | Criterion | Failure Mode | Empirical Signal (`N = 463`) |
| :---: | :---: | --- | --- |
| `TR-01` | TR | **The Vanishing Thesis (Fence-Sitting Intro)** | **6.1×** gap (`46.6%` failed at 6.5 vs. `7.6%` at 7.0+) |
| `TR-02` | TR | **The Missing Side (One-Sided Discussion)** | **8.8×** body-org gap (`21.9%` vs. `2.5%`); *Discuss both views* = `69.0%` 7.0+ |
| `TR-03` | TR | **Asymmetrical Scales & Short Second Body** | Both bodies ≥80w = `82.9%` 7.0+ vs. `63.2%` when either <80w |
| `TR-04` | TR | **Half-Answered Prompt & Borrowed Template** | **4.0×** relevance gap (`26.0%` at 6.5 vs. `6.5%` at 7.0+) |
| `TR-05` | TR | **Assertion Stacking & Vague Support** | **3.2×** specificity gap (`42.5%` vs. `13.3%`); `46.6%` failed extension |
| `TR-06` | TR | **Reversing or Unsubstantiated Conclusion** | **2.3×** gap (`38.4%` failed at 6.5 vs. `16.6%` at 7.0+) |
| `CC-01` | CC | **Mechanical Linker Overuse** | **3.9×** gap (`45.8%` failed at 6.5 vs. `11.8%` at 7.0+) |
| `CC-02` | CC | **Choppy Intra-Paragraph Progression** | **2.7×** gap (`45.2%` failed at 6.5 vs. `16.9%` at 7.0+) |
| `CC-03` | CC | **Weak Body 2 Framing & Abrupt Pivots** | **7.9×** Body 2 framing gap (`26.2%` vs. `3.3%`) |
| `LR-01` | LR | **Forced Rare Vocabulary & Collocation Misfires** | Only `2.7%` sole LR bottleneck at 6.5; `19.4%` of edits are word choice (`90.2%` of scripts) |
| `LR-02` | LR | **Informal Register Drift, Shorthand & Repetition** | `91.8%` of Band 6.5 scripts <7.0 LR; `7.8%` spelling edits |
| `GRA-01` | GRA | **Body-Paragraph Grammar Concentration** | `58.9%` sole GRA lowest at 6.5; `66.3%` grammar edits; `78.7%` in bodies |
| `GRA-02` | GRA | **Missing Articles, Copula Verbs & Fragments** | `98.6%` of Band 6.5 scripts <7.0 GRA (mean `6.28`) |
| `GRA-03` | GRA | **Comma Splices & Over-Nested Run-On Clauses** | `40.2%` of scripts have punctuation edits; 350–399w drops to `75.0%` 7.0+ |
| `WP-01` | TR/GRA | **Inverted-U Length Trap (<250w vs. 350+w)** | `<250w` = `51.4%` 7.0+ · `300–349w` peak = `86.9%` · `350–399w` = `75.0%` |

---

## Repository Structure

```text
.
├── README.md                                # Study summary, methodology, tables & citation
├── LICENSE                                  # Creative Commons Attribution 4.0 International (CC BY 4.0)
├── data/
│   ├── essay-study-stats.json               # Full anonymized aggregate statistics (N = 463)
│   └── rubric-failure-patterns.json         # 15 structured Band 6.5 → 7.0 failure patterns
└── charts/
    ├── band65-bottleneck-vs-jump.svg        # Vocab myth vs. Task Response driver at Band 6.5
    ├── word-count-band7-curve.svg           # Word-count bracket vs. Band 7.0+ attainment curve
    └── distance-to-clb9-breakdown.svg       # Proximity to Band 7.0 / CLB 9 & Band 7.0+ profile
```

---

## How to Cite

**APA (7th ed.):**
> Singh, H. (2026). *Criterion-Level Determinants of Band 7.0 Performance in IELTS Task 2 Writing: An Empirical Analysis of 463 Evaluated Scripts* (IELTS Hub Empirical Working Paper No. 2026-01). IELTS Hub. https://www.ielts-hub.com/research/where-ielts-essays-lose-marks

**MLA (9th ed.):**
> Singh, Hardev. "Criterion-Level Determinants of Band 7.0 Performance in IELTS Task 2 Writing: An Empirical Analysis of 463 Evaluated Scripts." *IELTS Hub Empirical Working Paper*, no. 2026-01, 7 Dec. 2026, https://www.ielts-hub.com/research/where-ielts-essays-lose-marks.

**BibTeX:**
```bibtex
@techreport{singh2026ielts_task2_determinants,
  author      = {Singh, Hardev},
  title       = {Criterion-Level Determinants of Band 7.0 Performance in IELTS Task 2 Writing: An Empirical Analysis of 463 Evaluated Scripts},
  institution = {IELTS Hub},
  type        = {Empirical Working Paper},
  number      = {2026-01},
  year        = {2026},
  month       = dec,
  url         = {https://www.ielts-hub.com/research/where-ielts-essays-lose-marks},
  note        = {Dataset v1.0, N = 463 evaluated IELTS Task 2 scripts, CC BY 4.0}
}
```

---

## Further Reading

- **Full Working Paper & Interactive Figures:** [Where IELTS Essays Lose Marks (N = 463)](https://www.ielts-hub.com/research/where-ielts-essays-lose-marks)
- **Qualitative Error Examples:** Annotated Band 6.0–6.5 → Band 8.5 essay rewrites illustrating these exact Task Response, Coherence, Lexical, and Grammar traps can be previewed in the open web reader for [Behind the Red Pen](https://www.ielts-hub.com/books/behind-the-red-pen/reader).

## License

This dataset, documentation, and accompanying SVG figures are released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share, cite, embed, and adapt the data and charts for research, teaching, journalism, or educational guides with appropriate attribution. See [`LICENSE`](./LICENSE) for full terms.
