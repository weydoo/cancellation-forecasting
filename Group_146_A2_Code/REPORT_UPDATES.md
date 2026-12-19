# Report updates from the verified rerun

The corrected date cleaning changes the analytical data. Replace the old figures consistently throughout Sections 1–5, the model card and figures; do not mix runs.

## Data and partitions
Raw rows: 119,987. Cleaned rows: 87,787 (previously 88,092). Cleaned cancelled rows: 24,361; cancellation rate: 27.7501%.

| Partition | N | Cancelled | Not cancelled | Cancellation rate |
| --- | --- | --- | --- | --- |
| Development | 70086 | 19391 | 50695 | 0.276674 |
| Test | 17701 | 4970 | 12731 | 0.280775 |

## Final held-out metrics and confusion counts
| Model | Test N | Brier Score | Average Precision | Precision | Recall | Accuracy | TN | FP | FN | TP |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Historical-rate baseline | 17701 | 0.201957 | 0.280775 | 0.000000 | 0.000000 | 0.719225 | 12731 | 0 | 4970 | 0 |
| Logistic Regression | 17701 | 0.154892 | 0.600377 | 0.631895 | 0.359557 | 0.761369 | 11690 | 1041 | 3183 | 1787 |
| Decision Tree | 17701 | 0.136836 | 0.665730 | 0.605293 | 0.635010 | 0.781255 | 10673 | 2058 | 1814 | 3156 |

## Selected hyperparameters and CV scores
- Logistic regression: {'model__C': 1.0}; mean CV Brier 0.153374.
- Decision tree: {'model__max_depth': 12, 'model__min_samples_leaf': 20, 'model__min_samples_split': 50}; mean CV Brier 0.136188.
- Historical baseline: development probability 0.276674; mean CV Brier 0.200133.
- Threshold remains 0.50. Baseline CV is now implemented: remove any report statement saying it was not performed.

## Cleaning feedback
Date normalisation now precedes duplicate removal. Day-first is inferred from consistent observed format (212 first components above 12; zero second components above 12), not independently confirmed. See date_convention_audit.csv and cleaning_log.csv. Duplicate-retention sensitivity remains untested.

## Figures and diagnostics
Replace the old confusion matrices and calibration image with the newly generated versions. Reinterpret calibration from the new figure. Add a subgroup table from subgroup_error_analysis.csv with sample counts. Do not reuse the old 1,406/1,026 error differences or relative improvement percentages without recalculating from the new table.
