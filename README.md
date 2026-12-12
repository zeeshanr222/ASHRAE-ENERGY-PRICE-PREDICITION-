# Large-Scale Energy Market Pricing & Demand Forecasting (20M+ Rows)

End-to-end time-series data engineering, weather feature alignment, and multi-model benchmarking pipeline built on **20M+ rows** from the ASHRAE Great Energy Predictor dataset (`MSc Data Science & Analytics`, Cardiff University).

---

## Pipeline & Modelling Highlights
- **High-Volume Data Integration & Validation:** Reconciled historical meter time-series (`train.csv`), multi-site meteorological logs (`weather_train.csv` / `weather_test.csv`), and building metadata (`building_metadata.csv`) with strict missingness handling and anomaly profiling.
- **Comparative Model Benchmarking:** Trained and compared **4 distinct model families**:
  - Gradient Boosted Decision Trees (`LightGBM`) with Bayesian / Hyperopt hyperparameter search
  - Deep Sequential Neural Networks (`RNN`, `GRU`, `LSTM`) via TensorFlow / Keras
- **Measured Outcome:** Achieved a **40% decrease in Weighted Mean Absolute Error (WMAE)** on energy prediction validation sets through temporal feature engineering, outlier validation, and ensemble calibration.

---

## Tech Stack
- **Data Processing & Validation:** `Python`, `Pandas`, `NumPy`, `datetime`
- **Machine Learning & Time Series:** `LightGBM`, `Scikit-learn`, `TensorFlow / Keras (RNN, GRU, LSTM)`, `Statsmodels`, `Bayesian Optimization`, `Hyperopt`
- **Visualization & Diagnostics:** `Plotly`, `Seaborn`, `Matplotlib`, `TensorBoard`

---

## Dataset Schema Overview
| Table | Granularity | Key Fields |
| :--- | :--- | :--- |
| `train.csv` | Hourly per Building & Meter | `building_id`, `meter`, `timestamp`, `meter_reading` |
| `weather_train/test.csv` | Hourly per Site | `site_id`, `air_temperature`, `cloud_coverage`, `dew_temperature`, `wind_speed` |
| `building_metadata.csv` | Per Building | `site_id`, `building_id`, `primary_use`, `square_feet`, `year_built`, `floor_count` |

---

## Author
**Dr. Muhammad Zeeshan Raza (MBBS, MSc Data Science & Analytics — Distinction)**  
[Portfolio (arzelai.com)](https://arzelai.com) · [LinkedIn](https://www.linkedin.com/in/dr-zeeshan-raza-2689522a4) · [GitHub](https://github.com/zeeshanr222)
