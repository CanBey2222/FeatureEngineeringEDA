# Google Play Store - Feature Engineering & EDA

This project presents a complete **data cleaning**, **feature engineering**, and **exploratory data analysis (EDA)** workflow using Google Play Store app data.

The notebook demonstrates how to transform raw, inconsistent values into a structured dataset suitable for reliable analysis and downstream modeling.

---

## About the Project

This study focuses on converting real-world messy fields (such as `Installs`, `Price`, and `Size`) into machine-readable numeric formats, then exploring trends across categories and app-level metrics.

Main goals:

- Prepare raw data for trustworthy analysis
- Demonstrate practical feature engineering steps
- Explore numerical and categorical distributions
- Analyze install behavior across Google Play categories

---

## Dataset

- **File:** `17-googleplaystore.csv`
- **Content:** Metadata of Google Play applications
- **Initial shape:** `10841 x 13`
- Example columns:
  - `App`, `Category`, `Rating`, `Reviews`, `Size`
  - `Installs`, `Type`, `Price`
  - `Last Updated`, `Content Rating`, `Genres`

---

## Tech Stack

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure

```text
.
├── 17-FeatureEngineeringEDA.ipynb   # EDA + Feature Engineering workflow
└── 17-googleplaystore.csv           # Raw dataset
