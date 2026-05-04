# Modular Upgrade Plan

This plan proposes independent, low-coupling modules so the team can accept or reject each change without forcing a full refactor.

| Module | Goal | Rubric category improved | Files touched | Risk | Effort | Acceptance criteria | Independent? | Dependencies |
|---|---|---|---|---|---|---|---|---|
| 1. Reproducibility Baseline | Add package requirements and setup/run instructions | Documentation, full DS process | `requirements.txt`, `README.md` | Safe | Small | Requirements capture notebook imports; README has environment setup and run steps; analysis logic unchanged | Yes | None |
| 2. Data Dictionary & Sources | Document each dataset, key columns, and limitations | Data wrangling, documentation | `DATA_DICTIONARY.md`, `README.md` | Safe | Small | All `data/` files documented; key columns explained; unknown URLs marked TODO | Yes | None |
| 3. Notebook Narrative Scaffold | Add report-like markdown flow without changing computations | Insight, documentation | `teamX.ipynb` | Safe | Small-Medium | Adds sections (title, question, data, wrangling, EDA, modeling, clustering, inference, conclusion); code outputs preserved | Yes | None |
| 4. Missingness + Merge Audit | Add transparent missing-data and merge retention checks | Data wrangling | `teamX.ipynb` | Safe | Small | Missingness table for key columns; country-retention table after merges; markdown note on country-name risk | Yes | None |
| 5. Regression Validation | Add train/test modeling with evaluation metrics and diagnostic plot | Regression/modeling | `teamX.ipynb` | Medium | Medium | Train/test split; at least one regression model; MAE/RMSE/R²; predicted-vs-actual plot; interpretation text | Yes | None |
| 6. Statistical Inference Block | Add formal hypothesis testing and inferential outputs | Statistical inference | `teamX.ipynb` | Medium | Medium | Explicit H0/H1; Pearson + Spearman with p-values; OLS inference if statsmodels present; non-causal disclaimer | Yes | None |
| 7. Clustering Interpretation | Make k-means defensible with validation and profile summaries | Clustering | `teamX.ipynb` | Medium | Medium | Elbow/silhouette analysis; cluster profile table; human-readable cluster interpretation | Yes | None |
| 8. PCA Cluster View | Add 2D PCA projection for cluster communication | Clustering, visualization | `teamX.ipynb` | Medium | Medium | PCA scatter colored by cluster; explained variance displayed; interpretation markdown | Yes | None |
| 9. Visualization Captions | Add one-sentence takeaway under major charts and improve labels | Visualization, insights | `teamX.ipynb` | Safe | Small-Medium | Captions for major visuals; safer titles/labels; no modeling logic changes | Yes | None |
| 10. Report Draft Scaffold | Create a near-final report markdown shell | Insights, documentation | `report_draft.md` | Safe | Small | Required section headings + placeholders for figures/tables/references | Yes | None |
| 11. Submission Structure Scaffold | Create expected packaging folder without moving originals | Documentation, submission readiness | `TeamX-Project/**` | Safe | Small-Medium | `TeamX-Project` with `data/`, notebook placeholder/copy, readme, draft report; existing project unchanged | Yes | None |
| 12. Originality & Attribution Cleanup | Rewrite generic text and add explicit attribution/limitations | Insight, documentation, integrity | `README.md`, `report_draft.md`, markdown cells in `teamX.ipynb` | Safe | Medium | Attribution/source section; limitations; project-specific language; TODO markers for unknown citations | Yes | None |

## Initial implementation priority (lowest risk + highest immediate value)
1. Module 1 — Reproducibility Baseline
2. Module 2 — Data Dictionary & Sources
3. Module 4 — Missingness + Merge Audit
4. Module 5 — Regression Validation
5. Module 6 — Statistical Inference Block
