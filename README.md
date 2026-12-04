# Exploratory Data Analysis: Transaction Dataset

An exploratory data analysis (EDA) Jupyter notebook examining data quality, distributions, and cardinality across 10,000 transaction records and 14 attributes.

## Overview

This project inspects a transaction dataset loaded from `data` to evaluate completeness, uniqueness, numerical distribution characteristics, and categorical frequency patterns[cite: 1]. Based on the uniform spread of `Purchase Price` (`0.00` to `99.99`) and high uniqueness across synthetic-style fields (`Address`, `Credit Card`, `IP Address`), the dataset appears to be synthetically generated[cite: 1].

## Dataset Summary

- **Rows:** 10,000[cite: 1]
- **Columns:** 14[cite: 1]
- **Missing Values:** None (`0` missing across all columns)[cite: 1]
- **Duplicate Rows:** None (`0` exact duplicates)[cite: 1]

### Columns

| Column | Dtype | Unique Values | Notes |
| :--- | :--- | :--- | :--- |
| `Address` | `str` | 10,000 | Multi-line street/city/state/ZIP strings[cite: 1] |
| `Lot` | `str` | 9,822 | Alphanumeric lot identifiers[cite: 1] |
| `AM or PM` | `str` | 2 | `PM`: 5,068 (50.68%), `AM`: 4,932 (49.32%)[cite: 1] |
| `Browser Info` | `str` | 8,287 | User-agent strings[cite: 1] |
| `Company` | `str` | 8,653 | Company names[cite: 1] |
| `Credit Card` | `int64` | 10,000 | Card numbers[cite: 1] |
| `CC Exp Date` | `str` | 121 | Expiration dates (`MM/YY`)[cite: 1] |
| `CC Security Code` | `int64` | 1,758 | Security codes[cite: 1] |
| `CC Provider` | `str` | 10 | Card networks (e.g., JCB 16 digit, VISA 16 digit, Mastercard)[cite: 1] |
| `Email` | `str` | 9,954 | Email addresses[cite: 1] |
| `Job` | `str` | 623 | Occupation titles[cite: 1] |
| `IP Address` | `str` | 10,000 | IPv4 addresses[cite: 1] |
| `Language` | `str` | 9 | Language codes (`de`, `ru`, `el`, `pt`, `en`, `fr`, `es`, `it`, `zh`)[cite: 1] |
| `Purchase Price` | `float64` | 6,349 | Transaction amounts (`0.00` to `99.99`)[cite: 1] |

## Key Findings

- **Clean Completeness:** All 14 columns contain 10,000 non-null entries with zero missing values or duplicate rows[cite: 1].
- **Purchase Price Distribution:**
  - **Mean:** `50.35` (`50.347302`)[cite: 1]
  - **Median:** `50.51` (`50.505`)[cite: 1]
  - **Mode:** `[49.73]`[cite: 1]
  - **Std. Deviation:** `29.02` (`29.015836`) | **Variance:** `841.92`[cite: 1]
  - **Min / Max:** `0.00` / `99.99`[cite: 1]
  - **IQR:** `50.62` (`Q1 = 25.15`, `Q3 = 75.77`)[cite: 1]
  - **Outliers (1.5 × IQR):** `0` outside `[-50.78, 151.70]`[cite: 1]
  - **Kurtosis:** `-1.21` (platykurtic / broadly dispersed across the `[0, 100)` range)[cite: 1]
  - **Balanced Time-of-Day Split:** Transactions are nearly evenly split between `PM` (50.68%) and `AM` (49.32%)[cite: 1].
  - **Dataset Completeness & Uniqueness:** The dataset contains **10,000 rows** and **14 columns** (`3.3 MB`) with **0 missing values** and **0 duplicate rows**. Identifier-like fields (`Address`, `Credit Card`, `IP Address`) are 100% unique, while `Email` (`9,954` unique) and `Lot` (`9,822` unique) are nearly unique.
  - **Purchase Price Behavior:** Prices span from **$0.00 to $99.99** with a mean of **$50.35**, median of **$50.51**, standard deviation of **$29.02**, and negative kurtosis (**-1.21**). Both the histogram/KDE and IQR fence analysis (`[-50.78, 151.70]`) show a broad, nearly uniform spread across `$0–$100` with **0 IQR outliers**.
  - **Time-of-Day & Categorical Balance:** Transactions are nearly split evenly between **PM (50.68%)** and **AM (49.32%)**, and the **9 language codes** are evenly represented (`1,059`–`1,155` records each).
  - **Payment & Field Quirks:** Among the 10 credit card providers, `JCB 16 digit` (`1,716`) and `VISA 16 digit` (`1,715`) occur roughly twice as often as each of the other eight providers (`767`–`868`). `CC Security Code` spans `1,758` distinct values, including values outside a standard 3-digit CVV range (such as `1` and `4479`).

## Conclusion

The exploratory analysis indicates a clean, complete dataset (`10,000` records, no nulls or exact duplicate rows) whose distributions—such as the balanced AM/PM split, uniform language counts, flat `0.00–99.99` purchase price distribution, and non-standard security code lengths—strongly point to **synthetically generated data** (such as Faker-style mock records). For downstream modeling or reporting, treat identifiers (`Address`, `Credit Card`, `IP Address`, `Email`) carefully for privacy/leakage, validate `CC Security Code` formatting if payment rules matter, and note that price patterns reflect uniform sampling rather than organic retail skewness.

## Project Structure

```text
.
├── data                  # Input dataset (10,000 rows × 14 columns)
├── analysis.ipynb        # Exploratory data analysis notebook
└── README.md             # Project documentation
