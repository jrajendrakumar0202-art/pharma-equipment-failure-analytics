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

