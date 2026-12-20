# SWYNEX-Prepare-customer-history
SWYNEX Data Science Internship - Task 1: Prepare customer history for the Customer churn (simulated) project.

# SWYNEX-Prepare-customer-history

**SWYNEX Data Science Internship — Task 1: Prepare customer history**  
Project: Customer Churn (Simulated)

## Overview
This repository contains the data preparation, leakage-free feature encoding, train/test split plan, and validation evidence for **Task 1** of the SWYNEX Data Science Internship. All inputs are synthetic practice files supplied for the assignment—no real customer records, credentials, or production systems were used.

## Repository Contents
| File | Description |
| :--- | :--- |
| `practice-data.csv` | Original synthetic input dataset (160 records, 6 fields) |
| `data-dictionary.csv` | Field definitions and synthetic units |
| `validation-template.csv` | Blank validation test template provided for the task |
| `task1_prepare_customer_history.ipynb` | Jupyter Notebook with inspection, leakage-free split/encoding, and validation |
| `clean_customer_history.csv` / `.csv` | Combined cleaned dataset with encoded `contract` features and `split` label |
| `train_split.csv` / `.csv` | Training split (120 rows, 6 unique customers) |
| `test_split.csv` / `.csv` | Test split (40 rows, 2 unique customers) |
| `validation-results.csv` / `.csv` | Completed validation log for tests `T01`, `T02`, and `T03` |

## Input Data Summary
- **Shape:** 160 rows × 6 columns (`customer_id`, `tenure_months`, `monthly_charge`, `tickets`, `contract`, `churn`)
- **Missing values:** 0 across all 6 columns
- **Exact duplicate rows:** 0
- **Unique `customer_id`s:** 8 (`CUSTOMER-001` through `CUSTOMER-008`, each appearing 20 times)
- **Contract categories:** `Monthly`, `Quarterly`, `Annual`

## Assumptions, Decisions & Leakage Prevention
1. **No silent imputation:** Missing values were explicitly checked across all columns before any transformation (0 missing values found).
2. **Preventing customer leakage (`GroupShuffleSplit`):** Because each of the 8 `customer_id`s appears 20 times in `practice-data.csv`, a standard random split would place the same customer in both train and test. Splitting by `customer_id` (`GroupShuffleSplit`, `test_size=0.25`, `random_state=42`) guarantees disjoint groups:
   - **Train (120 rows):** `CUSTOMER-001`, `CUSTOMER-003`, `CUSTOMER-004`, `CUSTOMER-005`, `CUSTOMER-007`, `CUSTOMER-008`
   - **Test (40 rows):** `CUSTOMER-002`, `CUSTOMER-006`
3. **Preventing encoder leakage (`OneHotEncoder`):** `OneHotEncoder(handle_unknown="ignore", sparse_output=False)` was fit **strictly on the training split** (`contract` column) and then used to transform the test split.
4. **Traceability:** Original input files were left untouched; outputs include a `split` column (`train` / `test`) for reproducibility.

## Validation Evidence
All three required validation cases (`T01`, `T02`, `T03`) were executed programmatically in `task1_prepare_customer_history.ipynb` and recorded in `validation-results`:

| test_id | test_case | expected | observed | pass_fail | evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `T01` | Normal input | `PASS: Schema, completeness, and numeric constraints satisfied.` | `PASS: Schema, completeness, and numeric constraints satisfied.` | **PASS** | 160 rows, 6 required cols, 0 nulls, all numeric values >= 0. |
| `T02` | Missing or empty input | `FAIL: Empty dataset provided.` | `FAIL: Empty dataset provided.` | **PASS** | Passed 0-row DataFrame with valid headers; validator rejected it. |
| `T03` | Constraint violation | `FAIL: Negative value violates numeric constraint.` | `FAIL: Negative value violates numeric constraint.` | **PASS** | Synthetic test set `monthly_charge=-50` on row 0; validator caught violation. |

## Limitations
- The supplied dataset is a **small synthetic practice dataset** (160 rows, only 8 unique `customer_id`s), so it is suitable for workflow validation rather than real-world churn modeling.
- No temporal timestamp column is included in `practice-data.csv`, so grouping by `customer_id` was used instead of a time-based split.

## How to Reproduce
1. Clone or download this repository.
2. Ensure Python 3, `pandas`, and `scikit-learn` are installed.
3. Open `task1_prepare_customer_history.ipynb` in Jupyter Notebook or Google Colab.
4. Run all cells to regenerate the clean table, train/test splits, and validation results.
