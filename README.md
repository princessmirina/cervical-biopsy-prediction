# Can Risk Factors Alone Predict a Positive Cervical Biopsy, or Are Screening Tests Needed?

Data science project (P170M121), Kaunas University of Technology
Author: Mariam Mutwingima

## Overview

This project tests whether a patient's risk factors are enough to predict a positive cervical biopsy, or whether screening test results are also needed. The same Logistic Regression model is trained twice on the same patients:

- **Model A:** risk factors only (28 features)
- **Model B:** the same risk factors plus three screening tests: Hinselmann, Schiller and cytology (31 features)

## Results

| Information used | Cross-validated ROC-AUC | Test ROC-AUC | Positive test patients found | False alarms |
|---|---|---|---|---|
| Risk factors only | 0.64 | 0.60 | 3 of 11 | 26 |
| Risk factors + screening tests | 0.94 | 0.90 | 9 of 11 | 5 |
| Screening tests only | 0.93 | 0.94 | 9 of 11 | 4 |

**Conclusion:** in this dataset, risk factors alone are not enough to predict a positive biopsy. Screening tests are needed. Only 55 of the 858 patients had a positive biopsy, so the result should be confirmed on more data.

## Files

| File | Description |
|---|---|
| `Cervical_Biopsy_Risk_Factors_vs_Screening_Tests.ipynb` | All code, results and charts |
| `risk_factors_cervical_cancer.csv` | The dataset |

## How to run

1. Download both files into the same folder.
2. Install the libraries: `pip install numpy pandas scipy matplotlib seaborn scikit-learn joblib notebook`
3. Open the notebook in Jupyter and choose **Run All**.

## Data source

Fernandes, K., Cardoso, J. and Fernandes, J. (2017). *Cervical Cancer (Risk Factors)* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5Z310

This is a student project and is not intended for medical use.
