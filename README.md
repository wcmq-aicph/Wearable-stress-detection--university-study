# Stress detection from wearable data, personality traits and exam period

Analysis code for: Aziz S, et al. Personality-Augmented Stress Detection from
Wearable Data Using Explainable Machine Learning in University Students:
A Prospective Feasibility Study With a Null Result. JMIR Formative Research.
(manuscript #106070, under review)

## Contents

- `Hypothesis_2_Part_13_3_round2.ipynb` — the full pipeline, executed, with outputs:
  preprocessing, day-specific feature extraction, three-method consensus feature
  selection, XGBoost model development and evaluation, ablation analyses,
  SHAP analysis, linear mixed-effects and within-person models of the continuous
  DASS-21 score, a participant-level label-permutation test, and sensitivity analyses.

## Reproducibility

All random seeds and the participant-level train/test split definitions are set in
the notebook. Model selection, imputation, scaling and feature selection are fitted
within training partitions only; the test set is evaluated once.

## Data

The underlying Fitbit records and questionnaire responses are not included. They are
potentially re-identifiable and were collected under institutional review board
approvals at Qatar University and Weill Cornell Medicine-Qatar. De-identified data
may be shared with qualified researchers on reasonable request to the corresponding
author, subject to the approvals and data sharing agreements of both institutions.

## Environment

Python 3.11 with pandas, numpy, scikit-learn, xgboost, shap, statsmodels, matplotlib.

## Contact

Sarah Aziz — saa4038@qatar-med.cornell.edu
