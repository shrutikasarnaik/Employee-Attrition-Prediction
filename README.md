# Employee Attrition Prediction Using Machine Learning

## 1. Project Overview

Employee attrition refers to employees leaving an organization. High employee turnover can affect business productivity, recruitment expenses, employee engagement, and workforce stability.

This project focuses on analyzing employee data to identify patterns associated with employee attrition and applying Machine Learning techniques to predict whether an employee is likely to leave an organization.

The project follows an end-to-end analytical workflow, including data understanding, data cleaning, Exploratory Data Analysis (EDA), statistical analysis, SQL analysis, Machine Learning, and dashboard visualization.

The objective is to understand the factors associated with employee attrition and explore how data-driven insights can support employee retention strategies.

## 2. Project Objectives

- Analyze employee data to understand workforce patterns.
- Identify factors associated with employee attrition.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Apply statistical techniques to examine relationships.
- Use SQL and Python for data analysis.
- Build Machine Learning classification models.
- Evaluate and compare model performance.
- Present findings through visualizations and an interactive dashboard.

## 3. Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition & Performance

The dataset contains fictional employee information created by IBM data scientists.

| Dataset Detail | Information |
|---|---|
| Total Records | 1,470 employees |
| Total Variables | 35 |
| Problem Type | Binary Classification |
| Target Variable | Attrition |
| Target Classes | Yes / No |
| Dataset Category | HR Analytics |

The dataset includes information related to:

- Employee age and gender
- Department and job role
- Monthly income
- Job satisfaction
- Years at company
- Years in current role
- Work-life balance
- OverTime
- Business travel
- Education
- Job involvement

## 4. Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Data analysis and Machine Learning |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| SciPy | Statistical analysis |
| SQL | Data querying and analysis |
| Jupyter Notebook | Interactive analysis |
| HTML / SVG | Dashboard visualization |
| Git & GitHub | Version control |

## 5. Project Workflow

The project follows these stages:

1. Data Collection
2. Data Understanding
3. Data Quality Assessment
4. Data Cleaning and Preprocessing
5. Exploratory Data Analysis
6. Statistical Analysis
7. SQL Analysis
8. Feature Engineering
9. Machine Learning Model Development
10. Model Evaluation
11. Dashboard Development
12. Insights and Recommendations

## 6. Data Cleaning and Preprocessing

Data cleaning is performed to prepare the dataset for analysis and model development.

The original analysis includes:

- Checking missing values.
- Checking duplicate records.
- Identifying constant columns.
- Identifying unique employee identifiers.
- Removing unnecessary columns.
- Creating additional analytical features.
- Preparing the target variable for classification.

The original analysis identified four columns for removal:

- EmployeeCount
- Over18
- StandardHours
- EmployeeNumber

After removing these columns, 31 analytical columns remain.

The analysis reports no missing values, duplicate rows, or invalid ranges.

## 7. Exploratory Data Analysis (EDA)

Exploratory Data Analysis is used to understand employee characteristics and identify patterns associated with attrition.

The analysis examines:

- Attrition by overtime.
- Attrition by job role.
- Attrition by department.
- Attrition by age group.
- Attrition by income group.
- Attrition by years at company.
- Attrition by job satisfaction.
- Attrition by work-life balance.
- Relationship between education, income, and attrition.
- Relationship between distance from home and attrition.

Visualizations help identify patterns and compare attrition rates across different employee groups.

## 8. Key Performance Indicators (KPIs)

The original project reports the following workforce statistics:

| KPI | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Who Left | 237 |
| Attrition Rate | 16.1% |
| Retention Rate | 83.9% |
| Average Age | 36.9 |
| Average Monthly Income | 6,503 |
| Median Monthly Income | 4,919 |
| Average Tenure | 7.0 years |
| Overtime Rate | 28.3% |
| Average Job Satisfaction | 2.73 / 4 |
| Average Work-Life Balance | 2.76 / 4 |

## 9. Important Analytical Findings

### 9.1 Attrition and Overtime

Employees working overtime show a higher attrition rate.

| Overtime | Employees | Employees Who Left | Attrition Rate |
|---|---:|---:|---:|
| Yes | 416 | 127 | 30.5% |
| No | 1,054 | 110 | 10.4% |

The reported statistical analysis identifies overtime as the strongest single association tested.

### 9.2 Attrition and Years at Company

Employees with shorter tenure show higher attrition rates.

| Tenure | Employees | Employees Who Left | Attrition Rate |
|---|---:|---:|---:|
| 0–1 years | 215 | 75 | 34.9% |
| 2–3 years | 255 | 47 | 18.4% |
| 4–5 years | 306 | 40 | 13.1% |
| 6–10 years | 448 | 55 | 12.3% |
| 11+ years | 246 | 20 | 8.1% |

### 9.3 Attrition by Job Role

| Job Role | Attrition Rate |
|---|---:|
| Sales Representative | 39.8% |
| Laboratory Technician | 23.9% |
| Human Resources | 23.1% |
| Sales Executive | 17.5% |
| Research Scientist | 16.1% |
| Healthcare Representative | 6.9% |
| Manufacturing Director | 6.9% |
| Manager | 4.9% |
| Research Director | 2.5% |

Sales Representatives show the highest attrition rate in this analysis.

### 9.4 Other Important Patterns

| Factor | Higher Attrition | Lower Attrition |
|---|---:|---:|
| Income Band | Below 3k: 28.6% | 10k+: 8.9% |
| Stock Option Level | Level 0: 24.4% | Level 2: 7.6% |
| Job Involvement | Low: 33.7% | Very High: 9.0% |
| Work-Life Balance | Bad: 31.2% | Better: 14.2% |
| Marital Status | Single: 25.5% | Divorced: 10.1% |
| Age Group | 18–25: 35.8% | 36–45: 9.2% |

These findings represent associations in the dataset and do not establish that any individual factor directly causes attrition.

## 10. Machine Learning Implementation

The project approaches employee attrition as a binary classification problem.

The target variable is:

- Yes: Employee left the organization.
- No: Employee stayed in the organization.

### Algorithms Used

**1. Logistic Regression**

A classification algorithm used to estimate the probability of an employee leaving the organization.

**2. Decision Tree**

A tree-based algorithm that makes predictions using decision rules based on input features.

**3. Random Forest**

An ensemble learning algorithm that combines multiple decision trees to produce predictions.

### Model Development Process

- Data preprocessing
- Feature engineering
- Categorical feature encoding
- Training and testing split
- Feature scaling for Logistic Regression
- Model training
- Cross-validation
- Performance evaluation
- Model comparison

The original methodology reports an 80/20 stratified train-test split, 58 encoded features, and five-fold stratified cross-validation.

## 11. Model Evaluation and Results

The original project reports the following model performance:

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 0.765 | 0.823 |
| Precision | 0.375 | 0.442 |
| Recall | 0.702 | 0.404 |
| F1-Score | 0.489 | 0.422 |
| ROC-AUC | 0.829 | 0.785 |
| PR-AUC | 0.525 | 0.419 |
| 5-Fold CV ROC-AUC | 0.830 ± 0.022 | 0.807 ± 0.028 |

### Understanding the Results

- Accuracy measures the proportion of correct predictions.
- Precision measures how many predicted attrition cases were actually attrition cases.
- Recall measures how many actual attrition cases were identified.
- F1-score balances precision and recall.
- ROC-AUC measures the model's ability to distinguish between the two classes.
- PR-AUC summarizes the precision-recall trade-off.

### Model Comparison

The original analysis selects Logistic Regression based on its higher recall and ROC-AUC.

Although Random Forest reports higher accuracy, Logistic Regression identifies approximately 70.2% of employees who left, compared with 40.4% for Random Forest.

This comparison highlights why accuracy alone is not sufficient when evaluating classification models with imbalanced classes.

## 12. Dashboard and Visualizations

The project includes dashboard-related files and analytical visualizations to present important findings.

The visualizations cover:

- Overall employee attrition.
- Attrition by job role.
- Attrition by overtime.
- Attrition by tenure.
- Attrition by income.
- Model ROC curves.
- Feature importance.

The dashboard provides a visual overview of employee analytics and helps communicate findings.

## 13. Business Recommendations

Based on the reported analytical findings, the original project suggests:

| Priority | Area | Suggested Recommendation |
|---|---|---|
| 1 | Overtime | Review employee workload and overtime patterns. |
| 2 | Job Role | Examine job responsibilities in high-attrition roles. |
| 3 | Early Tenure | Improve onboarding and mentoring programs. |
| 4 | Stock Options | Review employee stock option eligibility. |
| 5 | Income | Examine compensation levels. |
| 6 | Commute Distance | Evaluate flexible and hybrid working options. |

These recommendations are exploratory and should be validated with additional organizational information.

## 14. Repository Structure

```text
Employee-Attrition-Prediction/
│
├── dashboard/
│   └── dashboard.html
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│
├── images/
│   └── Analysis Charts
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_statistical_analysis.ipynb
│   └── 05_attrition_model.ipynb
│
├── python/
│   ├── 01_data_loading.py
│   ├── 02_data_cleaning.py
│   ├── 03_eda.py
│   ├── 04_statistical_analysis.py
│   ├── 05_attrition_model.py
│   └── full_pipeline.py
│
├── reports/
│   ├── 01_data_dictionary.md
│   ├── 02_data_quality_report.md
│   ├── 03_methodology.md
│   ├── 04_findings.md
│   ├── 05_model_report.md
│   └── 06_recommendations.md
│
├── sql/
│   ├── 01_exploration.sql
│   ├── 02_kpis.sql
│   ├── 03_attrition_analysis.sql
│   ├── 04_advanced_analysis.sql
│   └── 05_reconciliation.sql
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## 15. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd Employee-Attrition-Prediction
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Environment

For Windows:

```bash
.venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Open Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks folder and execute the notebooks in the appropriate order.

Alternatively, if the Python scripts and input data are present, the analysis pipeline can be run using:

```bash
python python/full_pipeline.py
```

## 16. Learning Outcomes

This project provides an opportunity to develop practical knowledge of:

- Python for data analysis.
- Data cleaning and preprocessing.
- Pandas and NumPy.
- Exploratory Data Analysis.
- Statistical analysis.
- Data visualization.
- SQL queries.
- Classification algorithms.
- Machine Learning model evaluation.
- Interpreting analytical results.
- Communicating data-driven insights.

## 17. Important Limitations

- The dataset contains fictional employee information.
- The reported findings represent patterns in this particular dataset.
- Statistical associations do not establish causation.
- Model performance may differ on real-world employee data.
- Predictions should not be used as automatic termination, disciplinary, redundancy, or promotion decisions.

**Project Focus:** Data Analysis | Python | SQL | Machine Learning | Classification | HR Analytics
