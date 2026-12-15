# Predictive Maintenance & Business Impact Analytics for Pharmaceutical Manufacturing Equipment

**Machine Learning | Predictive Maintenance | Business Intelligence | Pharmaceutical Manufacturing**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Technical_Implementation-Completed-success)

---

## 1. Executive Summary

This project develops a machine learning and business analytics proof of concept for industrial equipment failure classification and maintenance decision support, with potential applications in pharmaceutical manufacturing.

The project combines exploratory data analysis, feature engineering, machine learning, classification threshold optimization and simulated financial impact analysis to investigate how data-driven maintenance decisions could improve operational efficiency.

Developed as my final Data Science project at **WBS Coding School, Germany**.

### Key Project Results

| Key Performance Indicator | Result |
|---|---:|
| Equipment observations analyzed | 10,000 |
| Machine learning configurations evaluated | 9 |
| Independent test observations | 2,000 |
| Classification threshold combinations | 909 |
| Cost-sensitive threshold combinations | 2,727 |
| Equipment failure recall | 92.65% |
| Equipment failures detected | 63 out of 68 |
| Simulated maintenance cost reduction | €11,000 |
| Simulated percentage cost reduction | 9.05% |
| Gradient Boosting ROC-AUC | 0.9710 |
| Consolidated validation checks passed | 246/246 |
| Final completion checks passed | 26/26 |
| Analytical visualizations | 54 |
| Structured CSV result files | 56 |

The results are based on synthetic industrial data and hypothetical financial assumptions. They do not represent actual pharmaceutical manufacturing performance or realized financial savings.

---

## 2. Project Motivation

With seven years of pharmaceutical and biotechnology industry experience as a Product Specialist and Key Account Manager, I aim to combine my industry knowledge with Data Science, Machine Learning and Business Intelligence capabilities.

This project reflects my interest in applying data-driven solutions to pharmaceutical manufacturing challenges, particularly equipment reliability, operational efficiency, maintenance planning and business decision-making.

My objective is to bridge the gap between technical model performance and practical business requirements.

---

## 3. Business Problem

Unexpected equipment failures in pharmaceutical manufacturing can result in:

- Unplanned production downtime.
- Increased maintenance and operational costs.
- Reduced manufacturing efficiency.
- Production and supply chain disruptions.
- Potential product quality risks.
- Increased operational and regulatory challenges.

Traditional reactive maintenance approaches address equipment problems after they occur.

Machine learning-based maintenance decision support could help organizations identify failure conditions, prioritize inspections and allocate maintenance resources more effectively.

However, detecting more failures can also increase false maintenance alerts. This project investigates that operational and financial trade-off.

---

## 4. Project Objectives

- Analyze industrial operating conditions and equipment failure patterns.
- Identify variables associated with machine failures.
- Develop and compare multiple machine learning classification models.
- Address class imbalance using appropriate modeling techniques.
- Evaluate models using statistical and operational performance metrics.
- Optimize classification thresholds.
- Simulate the financial impact of maintenance classification decisions.
- Evaluate selected models using an independent test dataset.
- Develop visualizations to communicate technical and business insights.
- Develop an interactive Tableau dashboard as a subsequent project deliverable.

---

## 5. Research Questions

1. Which operating conditions are most strongly associated with equipment failure?
2. Can machine learning effectively classify equipment failure conditions?
3. Which machine learning model provides the strongest statistical performance?
4. How does classification threshold optimization influence failure detection?
5. How can maintenance error costs influence model selection?
6. What are the operational trade-offs between missed failures and false maintenance alerts?
7. How can Business Intelligence dashboards support maintenance decision-making?

---

## 6. Dataset

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset | AI4I 2020 Predictive Maintenance Dataset |
| Source | UCI Machine Learning Repository |
| Total observations | 10,000 |
| Original columns | 14 |
| Failure observations | 339 |
| Non-failure observations | 9,661 |
| Overall failure rate | 3.39% |
| Dataset type | Synthetic industrial data |
| Target variable | Machine failure |
| License | CC BY 4.0 |

**Dataset source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i)

**DOI:** [10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C)

### Input Features

| Feature | Description |
|---|---|
| Type | Product quality category |
| Air temperature [K] | Environmental operating temperature |
| Process temperature [K] | Process operating temperature |
| Rotational speed [rpm] | Equipment rotational speed |
| Torque [Nm] | Rotational force |
| Tool wear [min] | Accumulated tool wear |

### Engineered Features

- Temperature difference [K]
- Mechanical power [W]
- Wear-load interaction [min Nm]

Identifier columns and individual failure-mode labels were excluded from the predictive input features to reduce the risk of target leakage.

---

## 7. Tools and Technologies

| Technology | Application |
|---|---|
| Python | Data analysis and machine learning |
| Jupyter Notebook | Development and documentation |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Preprocessing, modeling and evaluation |
| Joblib | Preprocessor serialization |
| Git | Version control |
| GitHub | Project repository |
| GitHub Desktop | Repository management |
| Tableau | Planned interactive business dashboard |

---

## 8. Project Methodology

The project follows an end-to-end Data Science workflow.

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Inspection]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Stratified Train-Test Split]
    E --> F[Preprocessing and Model Development]
    F --> G[Five-Fold Cross-Validation]
    G --> H[Model Comparison]
    H --> I[Classification Threshold Optimization]
    I --> J[Cost-Sensitive Business Analysis]
    J --> K[Final Model Selection]
    K --> L[Independent Test Evaluation]
    L --> M[Visualizations and Result Exports]
    M --> N[Technical Validation]
    N --> O[Business Dashboard and Presentation]
```

### Data Preparation

- Dataset inspection and quality assessment.
- Missing-value and duplicate checks.
- Exploratory analysis of operating conditions.
- Feature engineering.
- Numerical feature scaling.
- Categorical feature encoding.
- Target leakage prevention.

### Training and Evaluation Strategy

| Dataset | Observations | Failure observations |
|---|---:|---:|
| Training dataset | 8,000 | 271 |
| Independent test dataset | 2,000 | 68 |
| Total | 10,000 | 339 |

Five-fold stratified cross-validation was applied to the training dataset.

Preprocessing was performed within cross-validation pipelines to reduce data leakage.

Model and threshold selection were performed using training out-of-fold predictions. The independent test dataset was reserved for final evaluation.

---

## 9. Exploratory Data Analysis

The exploratory analysis identified substantial class imbalance and differences in operating conditions between failure and non-failure observations.

### Key Findings

- Equipment failures represent only 3.39% of the dataset.
- Failure observations have approximately 26.6% higher average torque.
- Failure observations have approximately 34.8% higher average tool wear.
- Torque has the strongest individual linear correlation with machine failure among the five original numerical operating features.
- Product category L has the highest observed failure rate.
- Accuracy alone is insufficient for evaluating equipment failure classification.

### Failure Distribution

![Machine Failure Distribution](reports/figures/machine_failure_distribution.png)

### Operating Conditions and Equipment Failure

![Failure vs Non-Failure](reports/figures/failure_vs_non_failure_boxplots.png)

### Feature Correlation Analysis

![Correlation Heatmap](reports/figures/correlation_heatmap.png)

These findings represent associations within the synthetic dataset rather than established causal relationships.

---

## 10. Machine Learning Model Development

Nine machine learning configurations were evaluated.

| Model | Configuration |
|---|---|
| Dummy Classifier | Majority-class baseline |
| Logistic Regression | Standard |
| Logistic Regression | Class-balanced |
| Decision Tree | Standard |
| Decision Tree | Class-balanced |
| Random Forest | Standard |
| Random Forest | Class-balanced |
| Gradient Boosting | Standard |
| Gradient Boosting | Sample-weighted |

Class weighting and sample weighting were investigated to address the imbalance between failure and non-failure observations.

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- Specificity
- F1-score
- Balanced accuracy
- Confusion matrix
- ROC-AUC
- Average Precision
- False positive rate
- False negative rate

Operational evaluation additionally considered detected failures, missed failures and false maintenance alerts.

---

## 11. Machine Learning Model Comparison

The following results were obtained using training out-of-fold predictions at the default classification threshold of 0.50.

| Model | Precision | Recall | F1-score | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|
| Gradient Boosting | 0.9693 | 0.8155 | 0.8858 | 0.9759 | 0.9055 |
| Decision Tree | 0.9414 | 0.8303 | 0.8824 | 0.9602 | 0.8793 |
| Random Forest | 0.9688 | 0.8007 | 0.8768 | 0.9811 | 0.9005 |
| Random Forest (Balanced) | 0.7112 | 0.8450 | 0.7723 | 0.9807 | 0.8885 |
| Gradient Boosting (Weighted) | 0.5556 | 0.8856 | 0.6828 | 0.9794 | 0.9001 |
| Decision Tree (Balanced) | 0.4035 | 0.9336 | 0.5635 | 0.9473 | 0.8628 |
| Logistic Regression | 0.7727 | 0.2509 | 0.3788 | 0.9133 | 0.4958 |
| Logistic Regression (Balanced) | 0.1615 | 0.8413 | 0.2709 | 0.9223 | 0.4552 |
| Dummy Classifier | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.0339 |

Gradient Boosting achieved the highest default-threshold F1-score and Average Precision, while Random Forest achieved the highest ROC-AUC.

The balanced Decision Tree achieved the highest default-threshold failure recall.

### ROC Curve Comparison

![ROC Curve Comparison](reports/figures/roc_curve_comparison.png)

### Precision-Recall Curve Comparison

![Precision Recall Curve Comparison](reports/figures/precision_recall_curve_comparison.png)

---

## 12. Classification Threshold Optimization

Classification thresholds from 0.00 to 1.00 were evaluated in increments of 0.01.

- Model configurations: 9
- Thresholds per model: 101
- Total classification threshold combinations: 909
- Total cost-sensitive threshold combinations: 2,727

Two optimization objectives were investigated:

1. Maximize statistical F1-score.
2. Minimize simulated maintenance error costs.

The results demonstrate that the model with the strongest statistical performance is not necessarily the most suitable model for a particular business objective.

![Threshold Optimization](reports/figures/f1_score_across_thresholds.png)

### Final Model Selection

| Selection objective | Selected model | Threshold |
|---|---|---:|
| Statistical performance | Gradient Boosting | 0.74 |
| Simulated business cost optimization | Decision Tree | 0.06 |

Both models and their classification thresholds were selected before independent test evaluation.

---

## 13. Independent Test Evaluation

The selected models were trained using the complete training dataset and evaluated on 2,000 independent test observations.

### Primary Business Model — Decision Tree

| Performance metric | Result |
|---|---:|
| Optimized classification threshold | 0.06 |
| Recall | 92.65% |
| Precision | 34.24% |
| F1-score | 0.5000 |
| Actual equipment failures | 68 |
| Detected failures | 63 |
| Missed failures | 5 |
| False maintenance alerts | 121 |
| Correct non-failure classifications | 1,811 |
| Total maintenance alerts | 184 |

The optimized Decision Tree identified most failure observations but generated a substantial number of false maintenance alerts.

This demonstrates the trade-off between failure detection and maintenance workload.

### Statistical Reference Model — Gradient Boosting

| Performance metric | Result |
|---|---:|
| Optimized classification threshold | 0.74 |
| F1-score | 0.8852 |
| ROC-AUC | 0.9710 |
| Average Precision | 0.9021 |

Gradient Boosting demonstrated strong statistical classification performance on the held-out synthetic dataset.

### Final Executive Performance Dashboard

![Final Executive Dashboard](reports/figures/final_executive_performance_dashboard.png)

### Final Model Comparison

![Final Selected Models](reports/figures/final_selected_model_summary.png)

---

## 14. Business Impact Analysis

A hypothetical maintenance cost framework was developed to evaluate the financial consequences of missed failures and false maintenance alerts.

### Maintenance Cost Scenarios

| Scenario | Cost per missed failure | Cost per false alert |
|---|---:|---:|
| Low Cost | €5,000 | €500 |
| Medium Cost | €10,000 | €500 |
| High Cost | €25,000 | €500 |

The Medium Cost scenario was selected as the primary business evaluation scenario.

### Cost Calculation

Total simulated maintenance error cost:

**(Missed failures × Cost per missed failure) + (False alerts × Cost per false alert)**

### Independent Test Financial Results

| Financial metric | Amount |
|---|---:|
| Decision Tree default-threshold cost | €121,500 |
| Decision Tree optimized-threshold cost | €110,500 |
| Simulated cost reduction | €11,000 |
| Percentage cost reduction | 9.05% |

The optimized Decision Tree reduced simulated maintenance error costs compared with the same model at its default threshold.

### Business Interpretation

- Higher failure recall may reduce the number of missed failure conditions.
- Lower classification thresholds can increase maintenance alert workload.
- False alerts introduce additional inspection and operational costs.
- Appropriate model selection depends on business priorities and realistic maintenance cost assumptions.
- Statistical performance and operational efficiency should be evaluated together.

![Operational Impact Comparison](reports/figures/final_operational_impact_comparison.png)

All financial results are hypothetical simulations and do not represent actual company savings.

---

## 15. Technical Validation and Reproducibility

The project incorporates structured validation checks throughout the machine learning workflow.

| Validation metric | Result |
|---|---:|
| Consolidated validation sections | 13 |
| Consolidated validation checks | 246 |
| Passed consolidated checks | 246 |
| Failed consolidated checks | 0 |
| Final completion checks | 26/26 |
| Analytical visualizations | 54 |
| CSV result files | 56 |
| Total analytical output files | 110 |
| Empty output files | 0 |

Validation covered:

- Dataset integrity.
- Model training.
- Probability predictions.
- Classification performance.
- Confusion matrix analysis.
- Threshold optimization.
- Business cost calculations.
- Training and test performance comparison.
- Exported file integrity.

These checks establish internal technical consistency. They do not constitute pharmaceutical regulatory validation or independent external model validation.

---

## 16. Repository Structure

```text
pharma-equipment-failure-analytics/
│
├── data/
│   ├── raw/
│   │   └── ai4i2020.csv
│   └── processed/
│       ├── X_train.csv
│       ├── X_test.csv
│       ├── y_train.csv
│       ├── y_test.csv
│       ├── X_train_processed.csv
│       └── X_test_processed.csv
│
├── models/
│   └── preprocessor.joblib
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_data_preprocessing_feature_engineering.ipynb
│   └── 04_machine_learning_model_development.ipynb
│
├── reports/
│   ├── figures/
│   ├── results/
│   └── project_log.md
│
├── .gitattributes
├── .gitignore
└── README.md
```

### Notebook Overview

| Notebook | Purpose |
|---|---|
| 01 — Data Exploration | Dataset understanding and initial inspection |
| 02 — Exploratory Data Analysis | Failure patterns and operating condition analysis |
| 03 — Data Preprocessing and Feature Engineering | Data preparation, feature engineering and dataset splitting |
| 04 — Machine Learning Model Development | Model comparison, threshold optimization, business analysis and independent evaluation |

---

## 17. Installation and Execution

### Clone the Repository

```bash
git clone https://github.com/jrajendrakumar0202-art/pharma-equipment-failure-analytics.git
cd pharma-equipment-failure-analytics
```

Access permission is required while the repository remains private.

### Install Core Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib notebook
```

A version-pinned requirements file will be added to improve environment reproducibility.

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks from the `notebooks` directory and execute them sequentially:

1. `01_data_exploration.ipynb`
2. `02_exploratory_data_analysis.ipynb`
3. `03_data_preprocessing_feature_engineering.ipynb`
4. `04_machine_learning_model_development.ipynb`

Executing the notebooks in sequence ensures that the required processed datasets and analytical outputs are generated.

Clean-environment reproducibility testing remains recommended.

---

## 18. Tableau Business Intelligence Dashboard

An interactive Tableau dashboard is planned to communicate the project's technical and business findings.

### Planned Dashboard Components

- Equipment failure overview.
- Operating condition analysis.
- Equipment failure-mode distribution.
- Machine learning performance comparison.
- Maintenance alert analysis.
- Classification threshold comparison.
- Simulated financial impact.
- Executive KPI dashboard.

**Status:** Planned — development pending.

---

## 19. Project Limitations

- The dataset contains synthetic industrial observations rather than real pharmaceutical manufacturing equipment data.
- Only 339 observations represent machine failures.
- The independent test dataset contains 68 failure observations.
- Maintenance cost assumptions are hypothetical.
- The primary business model generates a substantial number of false maintenance alerts.
- The dataset does not establish advance failure prediction or remaining useful life.
- External validation using real manufacturing equipment data has not been performed.
- The solution has not been deployed or validated against pharmaceutical regulatory requirements.

The project should therefore be considered a proof of concept for failure-state classification and maintenance decision support rather than a production-ready predictive maintenance system.

---

## 20. Future Recommendations

- Collect real pharmaceutical manufacturing equipment sensor data.
- Incorporate historical maintenance records and failure events.
- Develop time-series models for early failure detection.
- Investigate remaining useful life prediction.
- Explore advanced algorithms such as XGBoost and LightGBM.
- Implement explainable AI techniques such as SHAP.
- Establish realistic maintenance and downtime cost assumptions.
- Develop interactive Tableau dashboards.
- Investigate cloud deployment and automated data pipelines.
- Implement model monitoring and data drift detection.
- Address applicable GMP, data integrity and computerized system validation requirements.

---

## 21. Project Timeline

| Milestone | Target date |
|---|---|
| Project start | December 1, 2026 |
| Minimum Viable Product (MVP) | December 8, 2026 |
| Presentation rehearsal | December 16, 2026 |
| Final presentation | December 17, 2026 |

---

## 22. Project Status

| Project milestone | Status |
|---|---|
| Project planning | Completed |
| Data collection and inspection | Completed |
| Exploratory data analysis | Completed |
| Data preprocessing | Completed |
| Feature engineering | Completed |
| Machine learning development | Completed |
| Model comparison | Completed |
| Classification threshold optimization | Completed |
| Business impact analysis | Completed |
| Independent test evaluation | Completed |
| Technical validation | Completed |
| Analytical result exports | Completed |
| GitHub repository update | Completed |
| Professional documentation | Completed |
| Dependency version documentation | Completed |
| Tableau Operational Analytics dashboard | Completed |
| Tableau ML Performance Analytics dashboard | Completed |
| Interactive Business Impact Analytics dashboard | Completed |
| Final project report | Completed |
| Final seven-slide PowerPoint presentation | Completed |
| Five-minute speaking script | Completed |
| Technical and business Q&A preparation | Completed |
| Final presentation delivery | Scheduled – 17 December 2026 |

---

## 23. Conclusion

This project demonstrates how machine learning and business analytics can be combined to support industrial equipment maintenance decision-making.

The optimized Decision Tree achieved a failure recall of 92.65% and identified 63 out of 68 failure observations in the independent test dataset.

Under the predefined Medium Cost scenario, classification threshold optimization reduced the simulated maintenance error cost by €11,000, equivalent to 9.05%.

Gradient Boosting demonstrated strong statistical performance, achieving an F1-score of 0.8852 and a ROC-AUC of 0.9710.

The results highlight the importance of evaluating machine learning models using both statistical performance and business objectives.

Further research using real pharmaceutical manufacturing equipment data is required before practical implementation.

---

## 24. Dataset Attribution

AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository.

DOI: [10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C)

Dataset license: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

The original dataset was used for analysis, preprocessing, feature engineering and machine learning model development.

---

## 25. Author

**Jitendra Rajendra Kumar**

Data Science | Machine Learning | Business Analytics | Pharmaceutical Industry

Final Data Science Project — WBS Coding School, Germany.

Combining seven years of pharmaceutical industry experience with Data Science and Business Intelligence to develop data-driven solutions for industrial and business challenges.

**GitHub:** [jrajendrakumar0202-art](https://github.com/jrajendrakumar0202-art)
