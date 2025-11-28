Welcome to the Churn-Prediction- wiki!|
📘 PAGE 1 — Home
Churn Prediction Machine Learning Project

Welcome to the official documentation for the Churn Prediction ML System, a full end-to-end machine learning project designed to identify customers likely to leave a service.

This wiki provides:

Project overview

Installation help

Dataset documentation

Training workflow

Prediction guide

CI/CD info

Future enhancements

🔍 What is Churn Prediction?

Customer churn occurs when users stop using a product or service.
Using Machine Learning, we can predict which customers are likely to churn, enabling companies to take proactive actions like discounts, offers, or personalized outreach.

🎯 Why This Project?

This project demonstrates:

Real ML workflow in production format

Automated training + prediction

CI/CD + tests

Scalable and reusable code pattern

Helpful for portfolio & resume

✔ Quick Links

[[Installation Guide]]

[[Dataset Documentation]]

[[Training the Model]]

[[Running Predictions]]

[[Project Structure]]

[[CI/CD Pipeline]]

[[Future Enhancements]]

📘 PAGE 2 — Installation Guide
Installation Guide

Follow these steps to set up the churn prediction project locally.

1. Requirements

Python 3.10 or above

Git

pip (Python package installer)

2. Clone the Repository
git clone https://github.com/yourusername/churn-prediction.git
cd churn-prediction

3. Install Dependencies
pip install -r requirements.txt


Optional advanced dependencies (if you want LightGBM/XGBoost/SMOTE):

pip install lightgbm xgboost imbalanced-learn shap

4. Run Tests (Optional)
pytest -q

5. Train a Test Model
python train.py --out_dir output


If you have your own CSV dataset:

python train.py --data data/your_data.csv --out_dir output --model random_forest