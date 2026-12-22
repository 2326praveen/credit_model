# Credit Scoring Model

A Streamlit web app and training script that predict creditworthiness using a `RandomForestClassifier` trained on tabular applicant features.

## Features

- Trains a `RandomForestClassifier(n_estimators=200, random_state=42)` with stratified 80/20 split in `credit_model/credit_scoring_model.py`.
- Evaluates Accuracy, Precision, Recall, F1, ROC-AUC, and Confusion Matrix on the hold-out test set.
- Saves the trained artifact to `credit_model/best_credit_model.pkl` via `joblib`.
- Interactive Streamlit app (`credit_model/credit_app.py`) accepting **Age**, **Income**, **Debt**, **Credit Score**, and **Payment History** (`Bad` / `Average` / `Good`).

## Project Structure

```
credit_model/
├── best_credit_model.pkl
├── credit_app.py
├── credit_scoring_model.py
└── data.csv
```

## Quick Start

```bash
cd credit_model
pip install streamlit scikit-learn pandas numpy joblib
python credit_scoring_model.py
streamlit run credit_app.py
```

## Screenshot

[ADD: screenshot]

## Notes

- Verified live link status: `https://code-alpha-creditmodel.vercel.app` currently returns HTTP 404 — [ADD: working Streamlit deployment URL or remove homepage link].
