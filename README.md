# Risk CASS-ET for selective dermatology classification

**Group 5, Institut Teknologi Sepuluh Nopember**

Can a classifier recover a diagnosis it deferred without adding errors? We study seborrheic dermatitis (SD) and pityriasis rosea (PR) on the six-class UCI Dermatology dataset. **The final five cross-validation partitions yielded 69 additional correct predictions from 22 records**, including 53 SD and 16 PR. Risk and Screen CASS-ET each made seven errors in 21,920 clean and one-grade decision events. Five errors in each system had confidence of at least 90%.

The five partitions followed rule selection. They reuse the same 274 records used in earlier model development. Repeated predictions do not count as independent patients. The analysis evaluates a research prototype. Clinical deployment would require independent data, observed grading variability and human evaluation.

## What changed in the classifier?

Class-Adaptive Shrinkage Extra Trees (CASS-ET) samples a split using both gap width and separation between class distributions. It shrinks local class-conditional cumulative distributions toward those at the training root for the threshold draw. Inverse class frequencies affect the split score and the leaf vote. Leaf smoothing is zero.

Risk CASS-ET retains every decision and score issued by Screen CASS-ET. It reconsiders eligible deferrals when clinical and histopathological evidence favor the same SD or PR candidate. An expansion must meet a 5% smoothed training risk target for that predicted class and introduce no new errors on either inner view. The target covers previously issued and added labels for the class. It gives no guarantee on future cases. New scores stay below 90% by design.

## Findings

At 20% one-grade changes on the **final five partitions**, Screen and Risk CASS-ET made one error each. Coverage rose from 58.03% to 58.53%. SD retained recall rose from 21.42% to 23.73% and PR from 13.41% to 14.27%. Five-bin confidence ECE rose from 0.02270 to 0.02366. We count deferrals as missed cases for retained recall.

The table below uses **all 40 partitions**, including 35 used during design, at 20% one-grade changes. Each model faced 54,800 decisions. The last two rows apply the later screening and risk stages to the BET families. The pipelines still differ in their upstream scores.

| System | Coverage | SD recall | PR recall | Pooled ECE | Errors | Errors ≥90% |
|---|---:|---:|---:|---:|---:|---:|
| Screen CASS-ET | 57.72% | 20.99% | 13.20% | 0.02242 | 11 | 4 |
| Risk CASS-ET | 58.24% | 23.40% | 14.11% | 0.02343 | 11 | 4 |
| Adaptive BET | 64.16% | 16.90% | 23.39% | 0.02271 | 323 | 63 |
| Support BET | 72.25% | 43.90% | 44.35% | 0.07608 | 248 | 1 |
| Risk Adaptive BET | 63.32% | 19.97% | 21.36% | 0.01661 | 239 | 63 |
| Risk Support BET | 57.03% | 22.07% | 11.72% | 0.02334 | 14 | 1 |

![Retained recall by class and noise level across 40 partitions]

- **All main conditions.** Pooling clean and one-grade tests gives 704 correct additions from 45 records, including 151 early deferrals and 553 later reviews. The 69 additions above are part of this total. Both models made 34 errors, including 16 at high confidence. At 20%, both retained 80.13% recall for pityriasis rubra pilaris (PRP).
- **Equal workload.** At 31,519 labels per model, Risk CASS-ET made 11 errors, Adaptive BET 106 and Support BET 25. Their respective high-confidence errors were 4, 56 and 1. Equal label counts permit different records. On the same 29,934 decisions, Risk and Support BET each made nine errors. See [matched results](tables/paper_comparison.csv).
- **Calibration.** Among the four primary models, Screen had the lowest own-set pooled five-bin ECE. Adaptive BET led both matched comparisons. Conditioning on predicted class gave ECE 0.02358 for Risk and 0.03036 for Adaptive BET. See [top-label ECE](tables/issued_top_label_calibration.csv) and [paired differences](tables/paired_differences.csv).
- **Stronger perturbations.** Nine of 83 additional labels were wrong across the two-grade tests. At 20% on the same five partitions, Risk made one error in 4,009 issued labels under one-grade changes and 47 in 1,396 under two-grade changes. The perturbation masks differ. See [matched stress tests](tables/matched_strength.csv).

## Run the study

Extract this ZIP first. Run the commands in the folder containing this README, with Python 3.14.5 and the pinned [requirements](requirements.txt). The example below uses PowerShell. On macOS or Linux, activate the environment with `source .venv/bin/activate`.

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python verify_release.py
python -m unittest discover -s tests -v
python example.py
python verify_publication.py
~~~

To reproduce all 44 code cells with the active interpreter in a new directory, run the following command. Keep at least 1 GB of free disk space for logs and outputs. Five workers match the original run. Use one worker to reduce memory use. Pick an unused output directory for each run.

~~~powershell
python reproduce.py --output rerun --workers 5
~~~

## Data credit

İlter and Güvenir, [Dermatology](https://doi.org/10.24432/C5FK5P), UCI Machine Learning Repository, 1998. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The supplied CSV changes delimiters and adds headers. We verified equal row order and values. No clinical images served as model inputs.