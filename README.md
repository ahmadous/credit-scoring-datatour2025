# Credit Scoring — DataTour 2025 🏦🤖

## Credit Default Risk Prediction with LightGBM

### Competition
DataTour 2025 — Credit Scoring Challenge

### Objective
Predict credit default risk using machine learning
on a dataset of 17.6 million observations.

### Approach
- **Model:** LightGBM (Gradient Boosting)
- **Features:** 62 variables including payment history
- **Metric:** ROC AUC
- **Data:** 17,659,833 training rows | 654,068 test rows

### Technical Features
- RAM-friendly batch loading (Parquet format)
- Memory optimization with downcast
- Stratified K-Fold cross-validation
- Class imbalance handling (scale_pos_weight)
- CPU-only pipeline (<4 GB memory usage)

### Tech Stack
Python | LightGBM | Pandas | Scikit-learn | 
PyArrow | Matplotlib | Seaborn

### Author
Papa Ahmadou Seydou SOW
paseydou.sow@univ-thies.sn
Yaatal Digital — Senegal 🇸🇳
