
# BrightPath Telecom – Customer Churn Analysis

## Project Overview

University: Aberystwyth University, Berlin Campus
Programme: MSc Applied AI
Module: Applied AI Foundation and Tools

This project investigates customer churn using Python, data analytics, supervised machine learning and responsible AI evaluation.

## Project Objectives

- Identify factors associated with customer churn.
- Develop a customer churn classification model.
- Compare model performance against a majority-class baseline.
- Evaluate model performance across demographic groups.
- Demonstrate responsible and reproducible AI practices.

## Dataset and Licence

The project uses the IBM Telco Customer Churn dataset, containing 7,043 fictional customer records and 21 original variables.

Data source:
https://github.com/IBM/telco-customer-churn-on-icp4d

The original IBM repository is distributed under the Apache License 2.0. Separate dataset-specific licensing terms have not been independently established.

The notebook retrieves the dataset directly from its original source.

## Tools and Technologies

| Software / Library | Version |
|---|---|
| Python | 3.13.18 |
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| scikit-learn | 1.6.1 |
| Matplotlib | 3.10.0 |

Development environment: Google Colab

Version control and project sharing: GitHub

## How to Run

1. Download BrightPath_Telecom_Churn_Analysis.ipynb.
2. Open https://colab.research.google.com/.
3. Upload the notebook.
4. Select Runtime > Restart session and run all.
5. Review the generated results, tables and charts.

An internet connection is required to retrieve the dataset.

## Key Results

| Evaluation Metric | Result |
|---|---:|
| Total customer records | 7,043 |
| Overall churn proportion | 26.54% |
| Decision tree accuracy | 79.27% |
| Majority-class baseline accuracy | 73.48% |
| Accuracy improvement | 5.79 percentage points |
| Churn recall | 45.61% |

## Responsible AI Evaluation

| Demographic Group | Accuracy (%) | Recall (%) | FPR (%) | FNR (%) |
|---|---:|---:|---:|---:|
| Female | 78.56 | 47.50 | 9.47 | 52.50 |
| Male | 79.96 | 43.61 | 7.75 | 56.39 |
| Non-senior | 81.15 | 44.93 | 7.79 | 55.07 |
| Senior | 69.58 | 47.54 | 14.02 | 52.46 |

The evaluation identified potential fairness concerns, particularly differences in classification accuracy between senior and non-senior customers.

## Reproducibility

A fixed random seed of 42 and a stratified 75:25 training and testing split were implemented to support consistent model evaluation.

Software versions are recorded within the notebook. The notebook was executed following a runtime restart to check sequential execution.

## Limitations

- The dataset represents fictional customers.
- Statistical associations do not establish causation.
- The model fails to identify a substantial proportion of actual churners.
- Demographic performance differences indicate potential fairness concerns.
- Future commercial implementation requires further validation, regulatory compliance and human oversight.

## Academic Purpose

This project was developed for educational purposes and is not intended for autonomous commercial decision-making.
