# Predictive Maintenance System (AI4I 2020)

Machine learning project to predict industrial machine failures on the synthetic **AI4I 2020 Predictive Maintenance** dataset (`data/raw/ai4i2020.csv`).

## Project Structure

```text
Predictive_Maintenance_System/
├── data/
│   └── raw/
│       └── ai4i2020.csv          # Raw AI4I 2020 dataset (10,000 rows, 14 columns)
├── notebooks/
│   ├── 01_eda.ipynb              # Exploratory data analysis, leakage check, feature ideas
│   ├── 02_baseline.ipynb         # Naive & Logistic Regression baselines (raw vs. engineered)
│   └── 03_modelling.ipynb        # CV model comparison, RF tuning, threshold optimization
├── .gitignore
├── requirements.txt
└── README.md
```

## Key Findings & Results

- **Class Imbalance:** Only **3.39%** of samples (`339 / 10,000`) are machine failures, so models are evaluated using **PR-AUC**, **F1**, **Precision**, and **Recall** rather than accuracy.
- **Leakage Prevention:** Failure-mode indicator columns (`TWF`, `HDF`, `PWF`, `OSF`, `RNF`) and IDs (`UDI`, `Product ID`) are excluded from model features.
- **Domain Features:** Adding `Temp_diff [K]`, `Power [Nm.rpm]`, and `Wear_torque [Nm.min]` consistently improved linear baseline performance.

### Test Set Performance (20% Stratified Hold-Out)

| Model | PR-AUC | Precision | Recall | F1 |
| --- | :---: | :---: | :---: | :---: |
| Naive Baseline (All-Zero) | — | n/a | 0.0000 | 0.0000 |
| Logistic Regression (Raw Features) | 0.3817 | 0.1418 | 0.8235 | 0.2419 |
| Logistic Regression (Engineered Features) | 0.4296 | 0.1796 | 0.8824 | 0.2985 |
| Tuned Random Forest (`threshold = 0.40`) | **0.8763** | **0.8382** | **0.8382** | **0.8382** |

## Setup & Usage

1. Create and activate a Python environment, then install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the notebooks in order using Jupyter or VS Code:
   - `notebooks/01_eda.ipynb`
   - `notebooks/02_baseline.ipynb`
   - `notebooks/03_modelling.ipynb`
