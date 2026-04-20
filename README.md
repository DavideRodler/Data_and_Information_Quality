# Data Quality & Cleaning Pipeline

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A complete data quality and cleaning pipeline applied to the official registry of **public establishments** (bars, restaurants, cafes) in the **Municipality of Milan**.

Developed for the **Data and Information Quality (DIQ)** course at **Politecnico di Milano** — transforming "dirty" administrative data into a high-quality dataset ready for reliable statistical analysis.

---

## Table of Contents

- [Authors](#authors)
- [Dataset](#dataset)
- [Pipeline Overview](#pipeline-overview)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Key Results](#key-results)
- [Getting Started](#getting-started)

---

## Authors

| Name | GitHub |
|------|--------|
| **Eric Piotti** | [@ericpiotti](https://github.com/ericpiotti) |
| **Davide Rodler** | [@daviderodler](https://github.com/daviderodler) |

> Politecnico di Milano — Academic Year: 2025–2026

---

## Dataset

| Property | Value |
|----------|-------|
| **Source** | [Milan Open Data Portal](https://dati.comune.milano.it/) |
| **Domain** | Public establishments (bars, restaurants, cafes) |
| **Records** | 6,904 |
| **Initial Issues** | Encoding errors, ~49% missing business names, address/zone inconsistencies |

---

## Pipeline Overview

The pipeline targets two primary quality dimensions: **Completeness** and **Consistency**.

### 1. Profiling & Assessment
- Automated profiling with `ydata-profiling` to identify corrupted headers (encoding issues like `þÿ`) and map missing value distributions.

### 2. Normalization & Standardization
- **Text Cleaning** — lowercase conversion, whitespace trimming
- **Encoding Fixes** — character corruption repair across categorical columns
- **Category Wrangling** — grouped complex business descriptions into macro-categories (e.g., "Bar", "Restaurant")

### 3. Error Detection & Correction
- **Regex Extraction** — recovered missing house numbers from street name strings
- **KNN Imputation** — estimated missing "Surface Area" values using geographic location and business type as features (`scikit-learn`)
- **Functional Dependencies** — verified zip code / street number → administrative zone mappings

### 4. Data Deduplication
- **Sorted Neighborhood Method (SNM)** — windowed comparison to optimize duplicate detection
- **String Similarity Scoring** — flagged potential duplicates (e.g., "Pizzeria Da Mario" vs. "Pizz. Da Mario")
- **Record Fusion** — merged duplicates by prioritizing the record with highest completeness score

---

## Project Structure

```
├── 1_Data_Profiling_Quality_Assessment.ipynb    # Initial profiling & quality assessment
├── 2a_Data_Transformation_Standardization.ipynb # Text cleaning & normalization
├── 2b_Error_Detection_Correction.ipynb          # Imputation & functional dependency checks
├── 2c_Data_Deduplication.ipynb                  # Duplicate detection & record fusion
├── 3_Final_Data_Profiling.ipynb                 # Post-cleaning validation profiling
├── Report.ipynb                                 # Summary report
├── MILANO_cleaned.csv                           # Final cleaned dataset
├── Dataset/
│   └── Comune-di-Milano-Pubblici-esercizi.csv   # Original raw dataset
└── notebooks/                                   # Exploratory & development notebooks
```

---

## Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` / `numpy` | Core data manipulation & cleaning |
| `scikit-learn` | KNN imputation for missing numerical values |
| `ydata-profiling` | Automated data profiling reports |
| `regex` (`re`) | Pattern matching & string extraction |
| `fuzzywuzzy` / `Levenshtein` | String similarity for deduplication |

---

## Key Results

| Metric | Before | After |
|--------|--------|-------|
| Missing business names | ~49% | Reduced via imputation |
| Encoding errors | Widespread | Fully resolved |
| Duplicate records | Present | Detected & merged |
| Address–zone consistency | Inconsistent | Validated via functional dependencies |

---

## Getting Started

### Prerequisites

```bash
pip install pandas numpy scikit-learn ydata-profiling fuzzywuzzy python-Levenshtein
```

### Usage

Run the notebooks **in order**:

1. `1_Data_Profiling_Quality_Assessment.ipynb` — assess raw data quality
2. `2a_Data_Transformation_Standardization.ipynb` — normalize and standardize
3. `2b_Error_Detection_Correction.ipynb` — detect and correct errors
4. `2c_Data_Deduplication.ipynb` — remove duplicates
5. `3_Final_Data_Profiling.ipynb` — validate final data quality

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
