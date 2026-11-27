# NYC Yellow Taxi Fare Prediction — EDA

## 🎯 Overview
Exploratory Data Analysis (EDA) of the 2017 NYC Yellow Taxi dataset ($22,699$ records, $18$ features) for the **New York City Taxi and Limousine Commission (NYC TLC)** as part of the Automatidata project. The goal is to clean data, identify anomalies, and lay the groundwork for a fare prediction model.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy
* **Methodology:** PACE (Plan, Analyze, Construct, Execute)

## 📊 Key Findings & Anomalies
* **Data Integrity:** Zero missing values across primary structural columns; data types validated for numerical ingestion.
* **Outliers & Errors:** Discovered negative fares/totals (down to $-\$120.30$, representing refunds or disputed rides) and extreme high-end spikes ($\$1,200.29$), alongside $0.00$-mile trips with positive charges.
* **Payment Behavior:** Credit card transactions dominate recorded tips ($\$2.72$ average tip across $15,265$ rides), whereas cash tips ($7,267$ rides) are systematically unlogged by the taximeter ($\$0.00$).

## 📂 Project Structure
* `notebooks/` — Complete Jupyter Notebook (`.ipynb`) with Pandas transformation steps.
* `reports/` — Stakeholder documentation:
  * `Course_1_PACE_Strategy_Document_Completed.docx` — Analytical decision log.
  * `Automatidata_Executive_Summary_Course_1.docx` — One-page executive summary for leadership.
