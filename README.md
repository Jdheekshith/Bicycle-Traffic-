# Fremont Bridge Bicycle Traffic Analysis & Forecasting

An advanced data analytics, feature engineering, and machine learning project dedicated to understanding, visualizing, and predicting daily bicycle traffic on Seattle's iconic **Fremont Bridge**.

---

## 📌 Project Overview
Using historic cross-sectional bicycle count data from **January 1, 2023, to November 30, 2026**, this project explores the temporal patterns, seasonal sensitivity, and commuter behaviors of cyclists. Ultimately, we leverage state-of-the-art Gradient Boosting Regressors (**LightGBM** & **CatBoost**) combined with deterministic **Fourier terms** and historical autoregressive **lags** to forecast future traffic volumes.

## 📊 Key Analytical Insights
* **Commuter Dominance:** Average weekday volume (~3,150 crossings) is **54.2% higher** than weekend volumes (~2,042 crossings), showing heavy commuter-driven usage.
* **Midweek Peaks:** Tuesdays and Wednesdays represent the highest average weekly traffic, highlighting hybrid work patterns.
* **High Seasonality:** Summer daily traffic (July/August average: ~4,000+) is nearly **3.5x larger** than deep winter traffic (January average: ~1,000).
* **Mathematical Cycles:** Fourier Transforms (Discrete Fourier Transform) and ACF/PACF identify incredibly strong, dominant periodicities at **7-day (weekly)** and **365.25-day (annual)** cycles.

---

## 🛠️ Feature Engineering Pipeline
To predict future daily bicycle traffic, we avoided look-ahead leakages and constructed robust, high-signal features:
1. **Autoregressive Lags:** $t-1, t-2, t-3, t-7, t-14, t-21, t-28, t-365$
2. **Shifted Rolling Window Statistics:** 7-day and 30-day moving averages and standard deviations, shifted by $t-1$.
3. **Deterministic Seasonal Markers:** First and second-order sine/cosine Fourier components representing weekly and annual cycles.
4. **Calendar Attributes:** Weekday names, Month, and Weekend binary indicators.

---

## 🏆 Predictive Performance & Benchmark

We evaluated our models on a strict chronological 365-day holdout set, testing against a standard **Seasonal Naive (Lag 7)** baseline:

| Model | Mean Absolute Error (MAE) | Root Mean Squared Error (RMSE) | R² Score |
| :--- | :---: | :---: | :---: |
| **LightGBM Regressor** | **578.64** | **757.07** | **0.7418** |
| **CatBoost Regressor** | **588.60** | **747.96** | **0.7480** |
| **Random Forest** | **576.46** | **766.38** | **0.7354** |
| *Seasonal Naive (Baseline)* | *820.77* | *1111.10* | *0.4438* |

### 🔮 Out-of-Sample Forecast (1 Dec – 7 Dec 2026)

Using our finalized LightGBM architecture, the projected daily totals for the first week of December 2026 are:
* **2026-12-01 (Tuesday):** 2,016.4 crossings
* **2026-12-02 (Wednesday):** 2,275.9 crossings
* **2026-12-03 (Thursday):** 3,138.5 crossings
* **2026-12-04 (Friday):** 1,734.4 crossings
* **2026-12-05 (Saturday):** 1,376.1 crossings
* **2026-12-06 (Sunday):** 1,184.2 crossings
* **2026-12-07 (Monday):** 1,875.2 crossings

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3.8+ installed along with the required analytical libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm catboost statsmodels
```

### Running the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Open and run the main Jupyter Notebook to regenerate the data cleaning, visualizations, and forecast predictions.

## 📂 File Structure
* `Task_1_Data_Insights_Report.md`: Full statistical writeup of Fremont Bridge traffic patterns.
* `Task_2_Forecasting_Report.md`: Technical methodology, evaluation metrics, and out-of-sample forecast.
* `fremont_bridge_analysis.ipynb`: Complete Python source code, diagrams, and machine learning pipelines.

---
```
