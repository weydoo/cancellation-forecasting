# Group 146 Assignment 2 — executed code and data

## Status and run order
Both notebooks completed in separate fresh kernels on the supplied Canvas CSV using Python 3.12. The input and cleaned files are included. Install `pip install -r requirements.txt` in a Python 3.12 environment and open the notebooks using JupyterLab or VS Code from this folder.
1. Run all of `01_data_pipeline.ipynb`. Input: `data/hotel_bookings.csv`. Output: `outputs/hotel_bookings_cleaned.csv`, cleaning log, dictionary, date audit, EDA figures and metadata.
2. Run all of `02_modelling_evaluation.ipynb`. It reads the cleaned CSV and generates tables, figures, fold indices and metadata under `model_outputs/`.
3. The modelling notebook also exports model_outputs/brier_bootstrap_comparison.csv using 5,000 paired predictor-group resamples (seed 42). No separate script or manual step is needed.

## Runtime and reproducibility
The pipeline took approximately 4 seconds in this environment. The modelling notebook, including the paired group bootstrap, completed in approximately 43 seconds in this environment. Times vary by hardware. Search uses two workers and seed 42: 4 logistic and 18 tree configurations, each using four development CV folds, plus final refits. Use the same input, environment and row order for reproduction. Exact installed dependencies are in environment-tested.txt. Source/data fingerprints and selected settings are saved in metadata JSON files. No model or threshold was retuned in response to test diagnostics.

## Date and duplicate handling
Dates are normalised before full-row duplicate removal. Of 352 DD-MM-YYYY-style dates, 212 have first component >12 and none second component >12. A consistent day-first format is inferred and explicitly recorded as an assumption, not confirmation from external documentation. The pipeline rejects unsupported/invalid dates. Category and date normalisation precede duplicate detection; the cleaned set now has 87,787 rows. No unique booking identifier exists, so duplicate removal is still an assumption. A retained-duplicate modelling sensitivity analysis is not implemented.

## Model evaluation
The same predictor set, search grids and grouped split algorithm were retained. The date correction changes row membership and therefore the splits and scores. The historical-rate baseline now also has development-fold CV results. Brier score selects hyperparameters; threshold 0.50 is a fixed reference, not a financial optimum. Learned preprocessing is fitted within folds. No predictor group crosses development/test or training/validation boundaries. This split is not a future-period evaluation.

## Diagnostics
Calibration bins use quantiles with tied predictions kept together; fewer than ten bins may result. The constant baseline is shown as a single point. Counts and cancellations are exported in calibration_bins.csv. subgroup_error_analysis.csv reports hotel type and fixed lead-time bands, counts and errors for each model; undefined precision/recall is missing and small groups are flagged. These diagnostics are not a complete fairness audit. Impurity importance is not causal evidence and can favour continuous/high-cardinality inputs.

## Remaining limitations
Booking-time availability of deposit_type, agent and customer_type needs verification. No duplicate-retention sensitivity or temporal validation is performed. Financial benefits and operational thresholds have not been evaluated. Keep customer-level predictions appropriately restricted. The report must acknowledge permitted AI assistance and the checks the group actually performed.

## Submission
This archive includes the two required notebooks, raw and cleaned CSVs, README, requirements, generated figures and supporting logs. Use Group_138_A2_Code.zip and submit the separately updated report as Group_138_A2_Report.pdf. Human review, contribution agreement and final report integration remain the group's responsibility.
