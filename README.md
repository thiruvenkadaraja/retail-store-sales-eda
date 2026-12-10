# Retail Store Sales — Exploratory Data Analysis (EDA)

**Author:** Thiruvenkadaraja K K  
**Institution:** Anna University Regional Campus, Tirunelveli

## Overview

This project explores a retail store sales dataset using Python. The notebook is organised into three stages:

1. **Inspect** the dataset structure, columns, data types, summary statistics, missing values, duplicates, and selected records.
2. **Clean** missing values using targeted calculations and lookups, while documenting which values are estimates.
3. **Analyse** sales by category, sales channel, and payment method; explore correlations and pairwise relationships; and examine time-series trends and potential anomalies.

## Dataset

- **Dataset:** Retail Store Sales — dirty dataset for data cleaning
- **Source:** [Retail Store Sales on Kaggle](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning/data)
- **File used by the notebook:** `retail_store_sales.csv`
- **Original dataset size:** 12,575 rows and 11 columns

**Dataset redistribution note:** The Kaggle dataset page could not be independently verified for its current license terms during preparation. To avoid redistributing a dataset without confirmed permission, the CSV is **not included** in this GitHub project. Download `retail_store_sales.csv` from the Kaggle source above and place it beside the notebook before running it. Follow the license and attribution terms displayed on the Kaggle dataset page.

## Tools and Libraries

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn

## Repository Structure

```text
retail-store-sales-eda/
├── README.md
├── EDA_Project_1.ipynb
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone or download this repository.
2. Download `retail_store_sales.csv` from the Kaggle dataset link above and place it beside the notebook.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `EDA_Project_1.ipynb` and run the cells from top to bottom.

The notebook expects `retail_store_sales.csv` in the same directory as the notebook.

## Data Cleaning

The original file contains missing values in `Item`, `Price Per Unit`, `Quantity`, `Total Spent`, and `Discount Applied`. The cleaning steps are:

| Field / operation | Rows affected | Method and interpretation |
|---|---:|---|
| `Item` | 1,213 missing values | Filled using the first observed item for the matching `Category` and `Price Per Unit`. The lookup filled all 1,213 values in this dataset. |
| `Price Per Unit` | 609 missing values | Calculated as `Total Spent / Quantity` where both values were available. These are calculated values, not directly observed prices. |
| `Quantity` | 604 rows | Both `Quantity` and `Total Spent` were missing in these rows. Quantity was estimated using the median quantity for the same item. |
| `Total Spent` | 604 rows | For those same 604 rows, estimated as `Price Per Unit × estimated Quantity`. These are estimates, not recovered original values. |
| `Discount Applied` | 4,199 missing values | Filled with the mode, `True`. Before filling, there were 4,219 `True` values and 4,157 `False` values, so the observed counts were nearly equal. Assigning all 4,199 missing values to `True` makes the final `True` count 8,418 and `False` count 4,157. The resulting distribution is strongly affected by imputation and should not be treated as the original observed distribution. |

After the targeted item, price, quantity, and spending steps, those four fields had no remaining missing values in this dataset. The final mode fill was only needed for `Discount Applied`. The notebook does not use this imputed column to draw the sales-story conclusions; however, it is included in the numeric correlation matrix, so correlations involving it should be interpreted cautiously.

The original dataset has **0 duplicate rows**. Transaction dates are converted to datetime values.

## Key Findings

Figures below are calculated from the notebook's cleaned data.

### Sales by product category

- **Highest total:** Butchers — **217,206.50**
- **Lowest total:** Milk Products — **189,087.00**

The other six categories fall between these totals.

### Online versus in-store sales

| Channel | Total spent | Share of the two-channel total |
|---|---:|---:|
| Online | 829,065.50 | 50.8% |
| In-store | 802,086.25 | 49.2% |

The channel split is almost even. Online sales are higher by **26,979.25**; the difference should not be described as a large channel imbalance.

### Payment methods

| Payment method | Transactions | Share |
|---|---:|---:|
| Cash | 4,310 | 34.3% |
| Digital Wallet | 4,144 | 33.0% |
| Credit Card | 4,121 | 32.8% |

Payment methods are nearly evenly distributed. Cash leads by only a small margin; no method dominates.

### Time-series analysis

- The data spans **1 January 2022 through 18 January 2025**.
- Annual total spending was **538,325.75** in 2022, **513,727.00** in 2023, **552,239.00** in 2024, and **26,860.00** from 1–18 January 2025. The 2025 figure covers only part of the year and is not directly comparable with full-year totals.
- Averaged across the complete years 2022–2024, January had the highest monthly total at **52,054.00**. The other monthly averages ranged from **41,835.08** (October) to **45,957.83** (July).

### Correlation and anomaly detection

- Correlation between `Quantity` and `Total Spent`: approximately **0.71**.
- Correlation between `Price Per Unit` and `Total Spent`: approximately **0.64**.
- Correlation between `Price Per Unit` and `Quantity`: approximately **0.01**.
- No pair of numeric variables crossed the notebook's absolute-correlation threshold of **0.8**. This threshold check is a limited diagnostic, not a complete test of every possible multicollinearity issue.
- The 7-day rolling mean ± two-standard-deviation rule flagged **17 days** as potential anomalies. Examples include a high daily total of **3,332.00** and low flagged totals of **500.00** on 27 October 2022 and **260.50** on 14 September 2024. These are statistical flags, not confirmed data errors.

Correlation describes association, not causation. In particular, total spending is inherently linked to purchase quantity and unit price, so the correlations do not establish an independent causal effect. This project does not analyse customer-level drivers or establish why sales vary.

## Limitations

- Some values are estimated during cleaning, especially the 604 rows where both quantity and total spending were missing.
- Mode imputation makes the `Discount Applied` distribution unsuitable for interpreting the original True/False balance.
- The January 2025 sales total covers only the first 18 days of that month.
- The anomaly rule identifies unusual values relative to a rolling statistical band; further investigation is needed before deciding whether a flagged day represents an error or a real sales event.
