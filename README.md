# Ethiopia Financial Inclusion Forecasting (Finance-Ready Capstone)

[![CI](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)

**Author**: Rediet Degu (add LinkedIn URL)

## Business problem (finance framing)
Ethiopia’s financial inclusion is shaped by mobile money adoption (e.g., Telebirr), infrastructure, and policy shocks. Regulators, operators, and DFIs need a **trustworthy, explainable forecast** to plan investments, rollout, and consumer protection interventions.

This project delivers a **reproducible forecasting + driver attribution pipeline** with a **stakeholder dashboard** designed for non-technical decision makers.

## Solution overview
- **Forecasting**: time-based split, baseline vs improved model, deterministic seeds.
- **Explainability**: SHAP-based driver attribution (global + local).
- **Reliability**: unit + integration tests, CI on every push/PR, clear failure modes via validation/logging.
- **Stakeholder dashboard**: Streamlit app with plain-language insights, scenarios, and data reliability checks.

## Key results (fill after training)
- Holdout MAE: TBD
- Holdout MAPE: TBD
- Decision use case examples:
  - “If agent density grows by X%, what is the expected inclusion trajectory?”
  - “Which drivers most explain recent changes, and how stable are they?”

## Quickstart
### 1) Install

```bash
python -m pip install -r requirements.txt
```

### 2) Train a model (writes artifacts/)

```bash
python -m src.main train
```

### 3) Predict (writes artifacts/predictions.csv)

```bash
python -m src.main predict
```

### 4) Explain (writes reports/shap_*.png)

```bash
python -m src.main explain
```

### 5) Run the dashboard

```bash
streamlit run app/streamlit_app.py
```

## Project structure
```text
.
├─ .github/workflows/ci.yml
├─ app/
│  ├─ streamlit_app.py
│  └─ assets/
├─ artifacts/                # models, metrics, predictions (created at runtime)
├─ reports/
│  └─ technical_report.md
├─ src/
│  ├─ config.py
│  ├─ constants.py
│  ├─ data/
│  ├─ features/
│  ├─ models/
│  ├─ utils/
│  └─ main.py
└─ tests/
```

## Demo (add screenshots)
Add screenshots to `app/assets/` and link them here once the dashboard is running.

## Explainability summary (SHAP)
- **Global drivers**: the top drivers across the full dataset (bar plot).
- **Local explanation**: why the model predicts a specific month’s outcome.
- **Risk notes**:
  - Potential leakage risk: any feature built using future information.
  - Instability risk: driver importance changing over time.
  - Data limitations: missingness, proxy variables, and mitigation steps.

## Reproducibility & reliability
- Time-based split to prevent leakage.
- Deterministic seeds.
- Validation checks before training/prediction.
- Automated tests + CI on every push/PR.

## Future improvements
- Replace synthetic demo dataset with real indicator series (NBE, GSMA, World Bank, operator KPIs).
- Add conformal prediction intervals for better uncertainty calibration.
- Add drift monitoring and model versioning (MLflow).
