# 📊 Salesforce Churn Predictor

**Difficulty: 5/10 — Real business framing, imbalanced data**

A telecom customer churn prediction system built with machine learning. This project demonstrates feature engineering, handling imbalanced datasets, and building an interactive prediction app.

## Project Overview

This project uses a telecom churn dataset to engineer features from usage patterns and account history, then builds a binary classifier to predict customer churn. The core challenge is optimizing for recall vs precision based on the real business cost of missing a churning customer.

## Tech Stack

- Python, pandas, scikit-learn, imbalanced-learn, Matplotlib/Seaborn, Streamlit

## What You Learn

- Advanced feature engineering techniques for transactional and behavioral data
- Addressing class imbalance: Understanding metrics beyond accuracy (precision, recall, F1-score)
- Threshold optimization and the precision-recall tradeoff in production models
- Implementing SMOTE and other resampling techniques
- Building interactive ML applications with Streamlit for business stakeholders

## How to Run

```bash
# From the project root directory
pip install -r requirements.txt
streamlit run app.py
```

## Data Sources

The app tries these sources in order:

1. **Local CSV** — Place the CSV file at `04_churn_predictor/data/churn.csv`
2. **Kaggle** — Automatically downloads the [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) dataset if Kaggle credentials are configured (`~/.kaggle/kaggle.json` or `KAGGLE_USERNAME`/`KAGGLE_KEY` env vars)
3. **Synthetic data** — Generates ~7 000 realistic rows (~26 % churn rate) as a fallback
