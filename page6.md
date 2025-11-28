churn

📘 PAGE 6 — Project Structure
Project Structure Explained
train.py                     → Model training entrypoint
predict.py                   → Prediction CLI tool
utils.py                     → Shared utilities, preprocessing, ML pipeline
requirements.txt             → Dependencies
README.md                    → Main project documentation

models/                      → Saved models (.pkl)
output/                      → Metrics + predictions + logs
tests/test_pipeline.py       → PyTest test suite
notebook/churn_exploration.py→ Notebook-style analysis

.github/workflows/ci.yml     → GitHub Actions CI pipeline

Key Components
train.py

Handles:

Data loading

SMOTE

Model training

Hyperparameter search

Saving model + results

utils.py

Contains:

Preprocessing pipeline

Model factory

Synthetic data generator

Train & evaluate function

predict.py

Loads model and predicts churn for new customers.

CI Workflow

Runs:

Tests

Linting

Multi-version Python builds