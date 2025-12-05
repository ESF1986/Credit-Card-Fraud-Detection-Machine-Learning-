Credit Card Fraud Detection using Machine Learning
This project implements a full fraud‑detection system designed to classify credit‑card transactions as legitimate or fraudulent. The dataset reflects a highly imbalanced real‑world scenario, where fraudulent transactions represent less than 1% of all records. The focus is on building models that remain accurate despite class imbalance—a critical challenge in applied machine learning.

1. Project Motivation
Financial fraud is a major global challenge, and companies require robust ML models to detect suspicious activity in real time. This project demonstrates expertise in supervised learning, imbalanced‑dataset handling, and model evaluation—skills relevant to both industry and OsloMet’s Applied Computer and Information Technology program.

2. Workflow Overview
Data cleaning and preprocessing
Exploratory data analysis (EDA)
Handling imbalanced data using class weights
Train/test split
Feature normalization
Training a RandomForest model
Measuring precision, recall, F1, and ROC‑AUC
Discussion of false positives vs. false negatives
3. Model Details
RandomForestClassifier:

Selected for robustness in high‑dimensional, noisy datasets.

Class Weights:

Used to counteract the strong imbalance and reduce bias toward negative labels.

Evaluation Metrics:

Confusion matrix
ROC‑AUC
Classification report
4. Repository Structure
fraud_detection.py – ML pipeline
fraud_data.csv – Generated dataset
README.md – Documentation
5. Skills Demonstrated
Supervised machine learning
Working with imbalanced datasets
Evaluation metrics for rare‑event prediction
Python (pandas, scikit‑learn, matplotlib)
Understanding trade‑offs in real financial systems
This project shows competency in building practical ML solutions under realistic constraints—highly relevant for Data Science studies at OsloMet
