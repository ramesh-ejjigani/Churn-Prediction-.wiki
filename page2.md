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