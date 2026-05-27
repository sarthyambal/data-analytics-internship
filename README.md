# 🧹 Data Immersion & Wrangling — ApexPlanet Internship Task 1

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=flat&logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat&logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)
![Internship](https://img.shields.io/badge/ApexPlanet-Data%20Analytics%20Internship-purple?style=flat)

---

## 📌 About This Project

This is **Task 1** of my Data Analytics Internship at **ApexPlanet Software Pvt. Ltd.**

The goal was to take a raw, real-world dataset and transform it into a clean,
analysis-ready dataset — covering the full data wrangling pipeline from
profiling to feature engineering.

---

## 📂 Dataset

| Detail | Info |
|--------|------|
| **Name** | Superstore Sales Dataset |
| **Source** | [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| **Rows** | ~9,994 |
| **Columns** | 21 |
| **Domain** | Retail / E-Commerce Sales |

---

## 🛠️ Tools & Technologies

- **Python 3.x**
- **Pandas** — data manipulation & cleaning
- **OpenPyXL** — data dictionary export to Excel
- **Jupyter Notebook** — analysis environment
- **Git & GitHub** — version control

---

## 🔍 Data Issues Found

| Issue | Column(s) Affected | Action Taken |
|-------|--------------------|--------------|
| Missing values | `Postal Code` | Filled with median |
| Duplicate rows | Entire dataset | Dropped duplicates |
| Inconsistent casing | `Category`, `Sub-Category` | Converted to Title Case |
| Wrong data types | `Order Date`, `Ship Date` | Converted to datetime |
| Leading/trailing spaces | All string columns | Stripped whitespace |

---

## ⚙️ Data Cleaning Steps

1. Loaded dataset with correct encoding (`latin-1`)
2. Profiled data — shape, dtypes, missing values, duplicates
3. Removed duplicate rows
4. Filled missing `Postal Code` with column median
5. Standardized string columns (whitespace + casing)
6. Converted date columns to `datetime` format

---

## ✨ Feature Engineering — New Columns Created

| New Column | Description |
|------------|-------------|
| `Shipping Days` | Days between Order Date and Ship Date |
| `Order Year` | Year extracted from Order Date |
| `Order Month` | Month number extracted from Order Date |
| `Order Month Name` | Month name extracted from Order Date |
| `Profit Margin (%)` | `(Profit / Sales) × 100` rounded to 2 decimals |
| `Revenue Band` | Low (<100) / Medium (100–500) / High (>500) |

---

## 📁 Repository Structure

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/sarthyambal/data-wrangling-apexplanet-task1.git

# 2. Navigate into the folder
cd data-wrangling-apexplanet-task1

# 3. Install dependencies
pip install pandas openpyxl jupyter

# 4. Launch Jupyter Notebook
jupyter notebook cleaning_script.ipynb
```

---

## 🎯 Key Learnings

- Real-world datasets are never clean — profiling first is critical
- Feature engineering adds business value beyond raw data
- Documenting every step (data dictionary + comments) is a professional habit

---

## 🙋 Author

**Sarth Yambal**
B.Tech Information Technology — Walchand Institute of Technology, Solapur
📎 [LinkedIn](https://linkedin.com/in/your-profile) • 💻 [GitHub](https://github.com/sarthyambal)

---

> *"Data is the new oil — but only after it's refined."*
> 
> Built with 💙 during Data Analytics Internship @ ApexPlanet Software Pvt. Ltd.
>
> ---

## Feature Engineering

| Feature | Logic | Business Relevance |
|---------|-------|--------------------|
| `Shipping Days` | `Ship Date − Order Date` (days) | Measures delivery efficiency |
| `Order Year` | Extracted from `Order Date` | Enables year-over-year analysis |
| `Order Month` | Extracted from `Order Date` | Supports seasonality analysis |
| `Order Month Name` | Month label from `Order Date` | Improves report readability |
| `Profit Margin (%)` | `(Profit ÷ Sales) × 100` | Core profitability KPI |
| `Revenue Band` | Low / Medium / High by Sales value | Customer and product segmentation |

---

## Repository Structure

---

## Setup & Execution

```bash
# Clone the repository
git clone https://github.com/sarthyambal/data-wrangling-apexplanet-task1.git

# Navigate to project directory
cd data-wrangling-apexplanet-task1

# Install required dependencies
pip install pandas openpyxl jupyter

# Launch the notebook
jupyter notebook cleaning_script.ipynb
```

---

## Outcome

- Delivered a fully cleaned, structured dataset ready for downstream analysis
- Engineered 6 new business-relevant features from existing columns
- Produced a complete data dictionary documenting all 21 variables
- Established a repeatable, well-documented cleaning pipeline

---

## Author

**Sarth Yambal**  
B.Tech — Information Technology  
Walchand Institute of Technology, Solapur  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-sarthyambal-181717?style=flat-square&logo=github)](https://github.com/sarthyambal)

---

*Completed as part of Data Analytics Internship — ApexPlanet Software Pvt. Ltd. | May 2026*
