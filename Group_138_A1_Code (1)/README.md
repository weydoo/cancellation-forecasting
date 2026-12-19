# COMP5310 Assignment 1: Hotel Booking Data Readiness

## Project overview

This project compares three candidate datasets and then prepares the selected Hotel Booking dataset for later predictive modelling.

The candidate datasets are:

1. NSW Train Occupancy
2. Air Travel Delay
3. Hotel Booking

`01_dataset_audition.ipynb` performs the lightweight comparison. Hotel Booking is selected because `is_canceled` is a clear binary outcome and the dataset contains useful numerical and categorical variables available at booking time. `02_data_readiness.ipynb` then performs the detailed cleaning, data-quality checks, leakage review and exploratory data analysis.

## Research question

> Which characteristics available at the time of booking are associated with a higher likelihood that a hotel reservation will be cancelled?

## Stakeholder

The primary stakeholder is a **hotel revenue manager**. Understanding cancellation patterns can support room-availability planning, booking-policy review and more realistic capacity assumptions.

The analysis identifies associations only. It does not establish that any booking characteristic causes cancellation.

## Files

| File or folder | Purpose |
|---|---|
| `01_dataset_audition.ipynb` | Audits and compares the three candidate datasets and records the Hotel Booking selection. |
| `02_data_readiness.ipynb` | Cleans the Hotel Booking dataset, documents decisions, reviews leakage risks and performs EDA. |
| `README.md` | Provides setup, execution and reproducibility instructions. |
| `outputs/hotel_bookings_cleaned.csv` | Cleaned Hotel Booking dataset created by Notebook 02. |
| `outputs/cleaning_log.csv` | Reproducible record of the cleaning actions and justifications. |
| `outputs/data_dictionary.csv` | Variable names, types, descriptions, roles and summary information. |
| `outputs/figures/` | Four EDA figures exported by Notebook 02. |

## Required input files

For the simplest setup, place these original CSV files in the same folder as the notebooks:

```text
airline_delay.csv
train_occupancy.csv
hotel_bookings.csv
```

Notebook 01 also recognises the supplied filenames `airline_delay(1).csv` and `train_occupancy(1).csv`. However, Notebook 02 requires the hotel file to be named exactly `hotel_bookings.csv` and located either:

- beside the notebooks; or
- at `data/hotel_bookings.csv`.

Placing all three canonical CSV files beside the notebooks is therefore the recommended arrangement.

## Recommended folder structure

```text
COMP5310_Assignment1/
├── 01_dataset_audition.ipynb
├── 02_data_readiness.ipynb
├── README.md
├── airline_delay.csv
├── train_occupancy.csv
├── hotel_bookings.csv
└── outputs/                         # created by Notebook 02
    ├── hotel_bookings_cleaned.csv
    ├── cleaning_log.csv
    ├── data_dictionary.csv
    └── figures/
        ├── eda1_cancellation_by_lead_time.png
        ├── eda2_cancellation_by_deposit_type.png
        ├── eda3_cancellation_by_market_segment.png
        └── eda4_monthly_cancellation_by_hotel.png
```

## Software requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- Matplotlib

Install the required packages if necessary:

```bash
python -m pip install jupyter pandas numpy matplotlib
```

## Execution order

1. Place the three raw CSV files in the project folder using the filenames above.
2. Open `01_dataset_audition.ipynb`.
3. Select **Restart Kernel and Run All Cells**.
4. Confirm that all three datasets are detected and that Hotel Booking is selected.
5. Open `02_data_readiness.ipynb`.
6. Select **Restart Kernel and Run All Cells**.
7. Confirm that the notebook completes without errors and creates the `outputs/` folder.
8. Save both notebooks with their outputs visible.

The notebooks use relative paths, so the project can be reproduced on another computer without changing computer-specific paths.

## Notebook 01 outputs

The dataset-audition notebook provides:

- dataset dimensions and variable-type summaries;
- duplicate-row and missing-value checks;
- candidate-outcome distributions;
- data-quality warnings;
- a comparison matrix for the three datasets; and
- the documented selection of Hotel Booking.

## Notebook 02 outputs

The data-readiness notebook provides:

- an initial data-quality audit;
- categorical-value standardisation;
- justified duplicate and missing-value treatment;
- validity and unusual-value checks;
- a booking-time availability and target-leakage review;
- a cleaning log and data dictionary;
- four decision-relevant EDA analyses; and
- the cleaned Hotel Booking CSV.

The latest successful run produced a cleaned dataset containing **88,092 rows and 26 columns**, with no remaining missing values. After leakage-related columns were removed, 2,399 identical feature rows remained; these were retained because the source has no unique booking identifier and they may represent separate reservations.

One notable descriptive result was an approximately **96.0% cancellation rate for `Non Refund` bookings**. This is treated as an association requiring further investigation, not evidence that the deposit type caused cancellation.

## Leakage boundary

The intended decision point is at or near the initial booking. Notebook 02 excludes the following fields from the cleaned analytical dataset because they reveal the final outcome or may only become known after booking:

- `reservation_status`
- `reservation_status_date`
- `assigned_room_type`
- `booking_changes`
- `days_in_waiting_list`

## Reproducibility checklist

Before submission, verify that:

- both notebooks run from top to bottom after restarting the kernel;
- no cell contains an error output;
- all three raw datasets are detected by Notebook 01;
- Notebook 02 loads `hotel_bookings.csv` successfully;
- `outputs/hotel_bookings_cleaned.csv` is regenerated;
- the cleaning log, data dictionary and four figures are created;
- the raw datasets are not overwritten;
- all paths remain relative;
- both notebooks are saved with their outputs; and
- interpretations use associative rather than causal language.

## Submission filenames

Rename downloaded duplicate filenames before submission:

```text
01_dataset_audition.ipynb
02_data_readiness.ipynb
README.md
```

Include `outputs/hotel_bookings_cleaned.csv` with the notebooks and README. Include the remaining generated outputs or raw datasets only if required by the submission instructions.

Use the submission archive naming convention specified on Canvas. If no separate convention is given, use:

```text
<studentID>_COMP5310_Assignment1.zip
```
