# Zippto Night Owl: Late-Night Delivery Analysis

**Live Dashboard:** [Add your Power BI / Looker Studio / Tableau Public / Streamlit link]  
**Full Report:** [Add your public Google Doc or `report/zippto_report.pdf` link]  
**CFO Memo (1-page):** `report/m6_cfo_memo.pdf`

## Executive Summary
* **Decision:** [Keep / Pause / Modify night delivery in selected cities]
* **Night Contribution Margin/Order:** ₹[X.XX] (vs. Day: ₹[Y.YY])
* **Experiment Lift (Free Delivery vs. Control):** [+Z.Z]% night orders/user (p = [value])

## Project Structure
* **M1 (Data Quality):** `notebooks/01_m1_data_cleaning.ipynb`
* **M2 (Unit Economics):** `notebooks/02_m2_unit_economics.ipynb`
* **M3 (12 Business Questions):** `notebooks/03_m3_12_questions.ipynb`
* **M4 (Experiment Readout):** `notebooks/04_m4_experiment.ipynb`
* **M5 (Dashboard):** `dashboard/`
* **M6 (CFO Memo):** `report/m6_cfo_memo.pdf`
* **M7 (AI Judgment):** `report/m7_ai_judgment.md`

## How to Reproduce
1. Download the dataset from the official challenge link.
2. Open the notebooks in Google Colab or Jupyter in numbered order (`01` → `04`).
3. Ensure `experiment_assignment.csv`, `orders.csv`, and the cost sheet are uploaded to your runtime.
