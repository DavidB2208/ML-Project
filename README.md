# Fetal health classification · Weeks 2 and 3

Mohammed-Amine Benhammou and David Bellolo · ESILV A4 Machine Learning

We predict the expert label of each cardiotocogram (CTG) segment. Week 3 asks whether a nonlinear model improves on the Week 2 logistic baseline, and how the types of error change.

**Start with the [Week 3 report](Fetal_Health_Week_3_Report.pdf)** for a four-page summary. The [cumulative notebook](Fetal_Health_Weeks_2_3.ipynb) includes the code, figures and saved outputs. You can read the results without running it.

## How the notebook is organised

| Part | Contents | Runs with “Run all”? |
|---|---|---|
| A · Week 2 | Clean the workbook once, split by exam and explore development data. Reproduce the dummy classifiers, learning curves, weighted logistic baseline and calibration. | Yes |
| B · Week 3 | Reuse the development data. Compare five model families and class weights, select predictors, tune boosting and analyse errors. Check that both parts give identical logistic predictions for each segment. | Yes |
| C · Week 2 archive | Original code and saved text results for the logistic search, SMOTE, benchmark, AutoML, threshold selection, holdout and temporal checks. | No. These are Markdown cells. |

In Part A, exploratory plots use development exams only. The log-transform list and logistic settings are fixed at their Week 2 values. The coefficient table compares Pathological with Normal. Part B fits new scaling and feature selection steps within training folds. The archived AutoML threshold of 0.17 is never applied to Week 3 predictions.

## Main Week 3 findings

| Development result | Weighted logistic | Unweighted tree | Tuned boosting |
|---|---:|---:|---:|
| Mean macro-F1 across five folds | 0.747 | 0.824 | 0.862 |
| Pathological segments detected out of 140 | 108 | 122 | 120 |
| False Pathological alerts | 70 | 21 | 14 |
| Pathological segments predicted Normal | 5 | 11 | 13 |
| Exams with at least one Pathological segment detected out of 42 | 28 | 34 | 38 |

Mean macro-F1 is the primary criterion. Fixed weighted boosting already scores 0.860. Most of the improvement comes from changing the model family. Tuned boosting misses fewer Pathological segments than logistic regression but labels more of them Normal. The uncertainty interval for the recall gain includes zero.

## Evaluation and limits

All Week 3 predictions use 1,690 development segments from 280 exams. The five outer folds keep exams together. Three inner folds compare 24 combinations of feature count, leaf limit and weighting inside each outer training set. The score of 0.862 evaluates this search procedure. The final search on all development exams selects 20 inputs, balanced weights and at most 15 leaves per tree. The final fit has no independent score.

Week 2 used the development data to choose the log transforms and baseline settings. It also evaluated the 422 segments from 72 reserved exams. Week 3 does not score those exams again. Exam IDs cannot establish patient independence. The targets are expert labels, and the data do not measure neonatal outcomes.

## Reproduce the results

Use Python 3.12. The 21 executable cells require the original [CTG.xls](CTG.xls). The notebook checks its file hash. Keep the workbook unchanged.

- **Google Colab** — Extract the ZIP, open the notebook and run the first cell. If it reports a package mismatch, copy the printed `%pip` command into a new cell, run it and restart the runtime. Run all cells and upload `CTG.xls` when prompted.
- **Jupyter** — Keep the workbook beside the notebook. Install the [pinned packages](requirements-week3.txt) in the kernel environment using `python -m pip install -r requirements-week3.txt`. Restart the kernel and run all cells.

Rerunning replaces the ten files in [week3_results](week3_results/). No cached AutoML result, Week 2 notebook or Google Drive connection is required.

## Find the evidence

| Report | Notebook part B | Files in week3_results |
|---|---|---|
| Page 1 · Model comparison | Sections 3–5 | [comparison.csv](week3_results/comparison.csv), [folds.csv](week3_results/folds.csv) |
| Page 2 · Weighting, features and tuning | Sections 3–5 and 10 | [search.csv](week3_results/search.csv), [choices.csv](week3_results/choices.csv) |
| Page 3 · Segment and exam errors | Sections 7 and 9 | [predictions.csv](week3_results/predictions.csv), [errors.csv](week3_results/errors.csv), [exam_summary.csv](week3_results/exam_summary.csv) |
| Page 4 · Consistency, uncertainty and next steps | Sections 5a, 6 and 8 | [paired_folds.csv](week3_results/paired_folds.csv), [intervals.csv](week3_results/intervals.csv), [candidate.json](week3_results/candidate.json) |

In the prediction table, 0 means Normal, 1 Suspect and 2 Pathological. `xls_row` identifies the source row and `exam` is a group index. The JSON records settings and predictors, without model weights.

## Source and earlier milestones

[UCI Cardiotocography](https://archive.ics.uci.edu/dataset/193/cardiotocography) · [Week 1 specification](https://github.com/DavidB2208/ML-Project/blob/main/ML_project_week_1.pdf) · [Original Week 2 notebook](https://github.com/DavidB2208/ML-Project/blob/main/fetal_health_week2.ipynb) · [Week 2 report](https://github.com/DavidB2208/ML-Project/blob/main/Fetal_Health_Week_2_Report.docx%20%284%29.pdf)
