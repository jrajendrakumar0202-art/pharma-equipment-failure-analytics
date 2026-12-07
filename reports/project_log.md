# Project Development Log

## Day 1 - December 1, 2026

### Objective

Project setup, documentation and initial data inspection.

### Tasks Completed

* Created GitHub repository.
* Created project folder structure.
* Prepared README documentation.
* Downloaded AI4I 2020 dataset.
* Created Jupyter Notebook.
* Imported Python libraries.
* Loaded and inspected the dataset.
* Identified class imbalance.
* Configured relative dataset path.

### Key Findings

* Total observations: 10,000
* Total columns: 14
* Missing values: 0
* Duplicate rows: 0
* Machine failures: 339
* Non-failure observations: 9,661
* Failure rate: 3.39%

### Challenges and Solutions

* Corrected README formatting.
* Resolved Jupyter working directory issue.
* Replaced absolute path with relative path.

### Key Learnings

* Git and GitHub version control.
* Data inspection using Pandas.
* Reproducible file paths.
* Understanding class imbalance.

### Next Steps

* Detailed data quality checks.
* Product category analysis.
* Equipment failure mode analysis.
* Exploratory data analysis.
* Machine learning preparation.



---

## Day 2 - Exploratory Data Analysis (EDA)

### Objective

Understand equipment failure patterns, operating conditions and potential business implications.

### Tasks Completed

- Performed detailed data quality checks.
- Created a data dictionary.
- Analyzed machine failure distribution.
- Investigated product category failure rates.
- Analyzed equipment failure modes.
- Explored numerical feature distributions.
- Compared failure and non-failure conditions.
- Performed correlation analysis.
- Documented business insights and limitations.
- Exported and verified eight visualizations.

### Key Findings

- Total observations: 10,000.
- Machine failures: 339.
- Overall failure rate: 3.39%.
- Category L had the highest failure rate (3.92%).
- Heat dissipation failure was the most frequently recorded failure mode.
- Average torque was 26.6% higher in failure observations.
- Average tool wear was 34.8% higher in failure observations.
- Torque had the highest individual linear correlation with machine failure (0.1913).
- Significant class imbalance was identified.

### Business Implications

Predictive maintenance could potentially support:

- Improved equipment reliability.
- Reduced unplanned downtime.
- Better maintenance planning.
- Improved operational efficiency.
- Reduced maintenance costs.

### Limitations

- The AI4I 2020 dataset is synthetic.
- Correlation does not imply causation.
- Findings require validation using real pharmaceutical manufacturing equipment data.

### Key Learnings

- Exploratory data analysis using Pandas.
- Data visualization using Matplotlib and Seaborn.
- Understanding equipment failure patterns.
- Correlation analysis and feature relationships.
- Translating analytical findings into business insights.

### Deliverables

- 02_exploratory_data_analysis.ipynb
- Eight PNG visualizations in reports/figures/

### Next Steps - Day 3

- Data preprocessing.
- Feature selection.
- Feature engineering.
- Train-test split.
- Address class imbalance.
- Prepare data for machine learning.

### Status

Exploratory Data Analysis completed.

---

## Day 3 – Data Preprocessing and Feature Engineering

### Objective

Prepare the dataset for machine learning by
performing feature selection, feature engineering,
data transformation and class imbalance analysis.

### Tasks Completed

- Validated dataset quality and consistency.
- Removed unnecessary identifier columns.
- Excluded failure mode indicators to prevent
  direct target leakage.
- Created three domain-inspired engineered features.
- Analyzed engineered feature distributions.
- Compared failure and non-failure observations.
- Separated input features and target variable.
- Performed a stratified 80:20 train-test split.
- Analyzed class imbalance.
- Calculated balanced class weights.
- Implemented numerical feature scaling.
- Implemented categorical feature encoding.
- Developed a reusable preprocessing transformer.
- Exported training and testing datasets.
- Saved and verified the fitted preprocessor.
- Exported three additional visualizations.
- Documented findings and business implications.

### Key Findings

- Total observations retained: 10,000.
- Original input features: 6.
- Newly engineered features: 3.
- Input features before transformation: 9.
- Input features after transformation: 11.
- Training observations: 8,000.
- Testing observations: 2,000.
- Training failure observations: 271.
- Testing failure observations: 68.
- Class imbalance ratio: 28.52:1.

Compared with non-failure observations:

- Temperature difference was 6.16% lower.
- Mechanical power was 16.63% higher.
- Wear-load interaction was 70.58% higher.

### Business Implications

The engineered features may help identify
equipment failure patterns and potentially support
maintenance planning, equipment reliability,
downtime reduction and operational efficiency
in pharmaceutical manufacturing.

Their predictive value will be evaluated during
machine learning model development.

### Deliverables

- 03_data_preprocessing_feature_engineering.ipynb
- X_train.csv
- X_test.csv
- y_train.csv
- y_test.csv
- X_train_processed.csv
- X_test_processed.csv
- preprocessor.joblib
- engineered_feature_distributions.png
- engineered_feature_boxplots.png
- class_distribution_comparison.png

### Cumulative Project Deliverables

- Three completed Jupyter notebooks.
- Six exported training and testing CSV files.
- One reusable fitted preprocessing transformer.
- Eleven high-resolution visualizations.

### Limitations

The AI4I 2020 dataset is synthetic and does not
represent actual pharmaceutical manufacturing
equipment.

The findings represent associations rather than
causal relationships.

The project remains a proof of concept and
requires validation using real industrial data.

### Next Steps – Day 4

- Establish a baseline classification model.
- Train Logistic Regression.
- Train Decision Tree.
- Train Random Forest.
- Explore additional classification models.
- Evaluate class weighting strategies.
- Perform stratified cross-validation.
- Compare model performance metrics.
- Analyze confusion matrices.
- Identify the most suitable classification model.

Preprocessing will be fitted within each
cross-validation training fold to prevent
preprocessing-related data leakage.

The held-out test dataset will be reserved
for final model evaluation.

### Status

Data preprocessing and feature engineering
completed successfully.

Ready for machine learning model development.

## Day 5 – Technical Finalization and Tableau Data Preparation
**Date: 07.12.2026**

### Activities Completed
- Completed threshold optimization and cost-sensitive model selection.
- Evaluated the final models on the independent test dataset.
- Completed business impact and financial analysis.
- Updated GitHub documentation and validated project dependencies.
- Reviewed and successfully re-executed all four existing notebooks.
- Created Notebook 05 and generated seven validated Tableau-ready datasets.

### Key Achievements
- Achieved 92.65% failure recall using the optimized Decision Tree.
- Identified 63 out of 68 test failure observations.
- Demonstrated a simulated cost reduction of €11,000 (9.05%).
- Successfully executed all five project notebooks in the existing environment.

### Next Steps
- Develop interactive Tableau dashboards.
- Prepare the final project report and presentation.