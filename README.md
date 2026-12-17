# MindGap-ML-Project
<h1 align="center">MindGap</h1>

<p align="center">
  <strong>Predicting the Confidence–Performance Gap in the Age of AI</strong>
</p>

<p align="center">
  Machine Learning Project | French University in Armenia (UFAR)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Machine%20Learning-Supervised%20Regression-254B62" alt="Machine Learning">
  <a href="https://colab.research.google.com/drive/106cfGrHwXyW8H72MyerJD4zw2-ZpM7Ar">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
  </a>
</p>

**Authors:** Meri Hovsepyan and Astghik Karapetyan  
**Supervisors:** Varazdat Avetisyan and Varujan Baghdasaryan

---

| Original Dataset | MindGap Observations | ML Sample | RMSE Improvement |
|:---:|:---:|:---:|:---:|
| 1,166 students | 5,166 | 689 students | **23.66%** |

## Project Overview

MindGap investigates the difference between students' perceived confidence and their actual performance when solving problems independently of AI.

The project explores how previous performance, confidence calibration, AI usage, cognitive offloading, and student characteristics can help predict this gap at a later point in time.

The objective is to develop a predictive machine learning model rather than establish a causal relationship between AI usage and academic performance.

## Problem Formulation

**MindGap = Confidence − Performance**

- Positive MindGap: Overconfidence
- Negative MindGap: Underconfidence
- Zero MindGap: Perfect calibration

This project uses supervised regression to predict the MindGap in Wave 6 based on historical information from Waves 1–5.

## Data Sources

| Data Source | Description |
|---|---|
| [Harvard Dataverse](https://doi.org/10.7910/DVN/QKL3Q6) | Main longitudinal dataset containing 1,166 students, 146 variables and six measurement waves |
| [Item Response Warehouse](https://itemresponsewarehouse.org/tables/shi_2026_ai_offloading/) | Supplementary documentation collected through web scraping |
| [Mendeley Data](https://doi.org/10.17632/9v9rtzch8g.2) | Supplementary exploratory analysis of 557 survey respondents |

The datasets were analyzed separately because they represent different participants and measurement designs.

## Methodology

1. Data collection using API requests and web scraping
2. Data cleaning and validation
3. Missing value and outlier analysis
4. Exploratory Data Analysis (EDA)
5. Feature engineering and selection
6. One-Hot Encoding and Standardization
7. Train, Validation and Test splitting
8. Machine Learning model comparison
9. Hyperparameter optimization
10. Final evaluation and model interpretation

## Exploratory Data Analysis

![Confidence vs Performance](figures/MindGap_Confidence_vs_Performance.png)

The exploratory analysis examines confidence, independent performance, AI cognitive offloading, and their relationships with MindGap.

## Machine Learning Models

The following regression models were trained and compared:

- Dummy Regressor (Baseline)
- Linear Regression
- K-Nearest Neighbors Regression
- Decision Tree Regression
- Random Forest Regression

### Dataset Splitting

| Dataset | Percentage | Students |
|---|---:|---:|
| Training | 70% | 482 |
| Validation | 15% | 103 |
| Testing | 15% | 104 |
| **Total** | **100%** | **689** |

## Model Comparison

![Model Comparison](figures/MindGap_Model_Comparison.png)

Random Forest demonstrated the lowest validation RMSE and was selected for further optimization.

## Hyperparameter Optimization

GridSearchCV with 5-fold cross-validation was applied to identify the optimal model hyperparameters.

![Optimization Comparison](figures/MindGap_Optimization_Comparison.png)

### Best Random Forest Parameters

| Parameter | Value |
|---|---:|
| n_estimators | 200 |
| max_depth | 5 |
| min_samples_leaf | 2 |
| random_state | 42 |

## Final Results

The optimized Random Forest model was retrained using the combined training and validation datasets and evaluated on the independent test set.

| Evaluation Metric | Result |
|---|---:|
| MAE | 10.9748 |
| MSE | 176.7498 |
| RMSE | 13.2947 |
| R² | 0.4131 |
| Baseline RMSE | 17.4145 |
| **RMSE Reduction** | **23.66%** |

## Actual vs Predicted Values

![Actual vs Predicted](figures/MindGap_Actual_vs_Predicted.png)

The model explains approximately 41.31% of the variance in the test target and reduces prediction error compared with the mean-based baseline.

## Key Findings

- The average observed MindGap was approximately +6.61 percentage points.
- AI cognitive offloading showed a weak positive correlation with MindGap.
- Historical performance and previous MindGap values were among the useful predictors.
- Random Forest provided the best validation RMSE among the compared models.
- The final model reduced test RMSE by 23.66% compared with the baseline.

Correlation does not imply causation.

## Limitations

- Missing observations and participant attrition may introduce selection bias.
- The model was evaluated on students from the same longitudinal study rather than an external dataset.
- Individual predictions remain uncertain.
- The project does not establish a causal relationship between AI usage and confidence calibration.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Requests
- BeautifulSoup
- Joblib

## How to Run the Project

1. Open the notebook in Google Colab.
2. Select **Runtime → Run all**.
3. The notebook automatically installs dependencies and prepares the data.
4. Run the analysis, model training, optimization and evaluation.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/106cfGrHwXyW8H72MyerJD4zw2-ZpM7Ar)

## Conclusion

MindGap demonstrates how longitudinal educational data and machine learning can be used to predict future confidence–performance calibration.

The results highlight the predictive value of historical learning patterns while emphasizing the importance of responsible interpretation and methodological limitations.

---

<p align="center">
  Developed by Meri Hovsepyan and Astghik Karapetyan<br>
  French University in Armenia (UFAR) | 2026
</p>
