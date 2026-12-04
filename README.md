![Portuguese Bank Marketing Project Banner](./project-banner.png)

# Portuguese Bank Marketing -- Customer Subscription Prediction

An end-to-end data science capstone project that analyzes Portuguese
bank direct-marketing campaign data and develops machine-learning models
to predict whether a customer will subscribe to a term deposit.

## Project Information

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  Candidate                           Manasi Kolhal

  Team ID                             PTID-AIE-MAR-26-11144

  Project Code                        PRCP-1000

  Certification                       IABAC -- Certified Data Scientist
                                      (CDS)

  Project Type                        Data Science Capstone

  Domain                              Banking and Financial Services

  Sub-domain                          Banking Analytics and Direct
                                      Marketing

  Technical Area                      Data Science, Machine Learning and
                                      Predictive Analytics

  Problem Type                        Supervised Binary Classification

  Target Variable                     `y` -- Term Deposit Subscription
                                      (`yes` / `no`)

  Main Language                       Python

  Development Environment             Jupyter Notebook
  -----------------------------------------------------------------------

## Business Problem

Banks use direct-marketing campaigns to promote term deposits.
Contacting every customer can consume substantial time and marketing
resources. This project explores whether historical customer, campaign,
and economic information can help identify customers with a higher
estimated likelihood of subscribing.

The intended use case is **pre-campaign customer prioritization**.
Features that would only become available after the current call or
during the current campaign are excluded from the primary model
according to the notebook's feature-availability decisions.

## Dataset

The project uses the Portuguese Bank Marketing dataset supplied for the
IABAC capstone.

-   Original dataset size: **41,188 records and 21 columns**
-   Duplicate records identified and removed: **12**
-   Records retained after duplicate removal: **41,176**
-   Target: `y`, indicating whether the customer subscribed to a term
    deposit
-   Class distribution: approximately **88.73% `no`** and **11.27%
    `yes`**

The dataset includes customer demographic and employment details,
financial and loan-related information, contact and previous campaign
history, and socioeconomic/economic indicators.

**Dataset source:** [IABAC Portuguese Bank Marketing capstone dataset
(ZIP)](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1000-ProtugeseBank.zip)

Please review the dataset's original terms before redistributing it. The
dataset itself is not included in this repository; download it from the
source above and place it in the location expected by the notebook.

## Project Workflow

1.  Business understanding and problem definition
2.  Dataset loading and data understanding
3.  Data cleaning and quality assessment
4.  Exploratory data analysis (EDA)
5.  Statistical analysis and hypothesis testing
6.  Feature engineering
7.  Feature selection and prediction-time data-leakage review
8.  Train-test split and preprocessing
9.  Class-imbalance handling
10. Model development
11. Model evaluation and comparison
12. Hyperparameter tuning and stratified cross-validation
13. Explainable AI using SHAP
14. Business recommendations
15. Challenges and solutions
16. Model saving and deployment workflow planning

## Machine-Learning Models

The notebook develops and compares the following classifiers:

-   Logistic Regression
-   Decision Tree
-   Random Forest
-   Gradient Boosting
-   Support Vector Machine (SVM)
-   K-Nearest Neighbors (KNN)
-   XGBoost (included when the package is available)

Class-weighted training and random oversampling are explored to address
the imbalanced target. Oversampling is applied to training data rather
than the held-out test data. The notebook also uses preprocessing
pipelines for numerical and categorical variables.

## Evaluation Strategy

The models are assessed using:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   Balanced accuracy
-   ROC-AUC
-   Average Precision
-   Confusion matrix and classification reports

Hyperparameter tuning uses `RandomizedSearchCV` with stratified 5-fold
cross-validation and positive-class F1-score as the tuning metric.

## Model-Tuning Result

Among the tuned models reported in the notebook, the **Random Forest**
achieved the highest mean cross-validation F1-score:

**Mean 5-fold cross-validation F1-score: 0.4816**

The selected configuration was:

-   `n_estimators`: 300
-   `max_depth`: 10
-   `min_samples_split`: 5
-   `min_samples_leaf`: 4
-   `class_weight`: `balanced_subsample`

This is the leading tuned candidate in this project, not a claim of
production-ready performance. The notebook's earlier test-set
comparisons and later cross-validation results are different evaluation
stages and should not be treated as directly interchangeable.

## Explainability with SHAP

SHAP is used to examine the features contributing to the selected Random
Forest model's predictions. The notebook identifies these among the
influential features:

-   `nr.employed` -- number of employees
-   `euribor3m` -- Euribor 3-month rate
-   `emp.var.rate` -- employment variation rate
-   Contact-channel indicators
-   Previous campaign outcome information

SHAP describes model behaviour and feature contributions; it does not
establish that these variables cause customers to subscribe.

## Business Recommendations

The analysis proposes that a bank's marketing team could:

-   Use predicted subscription scores to help prioritize outreach.
-   Consider economic indicators when reviewing campaign timing and
    performance.
-   Use previous campaign outcomes as one input to targeting decisions.
-   Compare contact channels using actual conversion rates, customer
    engagement, and operating costs.
-   Monitor precision, recall, F1-score, conversion rates, and changes
    in the data.
-   Review targeting practices for fairness and responsible handling of
    customer information.

These are recommendations based on the analysis, not measured claims of
improved campaign outcomes.

## Repository Structure

``` text
portuguese-bank-marketing-prediction/
├── notebooks/
│   └── Portuguese_Bank_Marketing_Analytics.ipynb
├── reports/
│   └── project_analysis.md
├── results/
│   └── model_evaluation.csv
├── models/
│   └── README.md
├── README.md
├── requirements.txt
└── .gitignore
```

The `reports/`, `results/`, and `models/` folders are suggested
organization. Add the files only after generating and verifying them
from the notebook. Do not create empty result files or include model
artifacts that have not been generated.

## How to Run

1.  Clone or download this repository.
2.  Create and activate a Python virtual environment.
3.  Install the dependencies listed in `requirements.txt`.
4.  Download the dataset from the source link above.
5.  Place the dataset where the notebook's data-loading cell expects it,
    or update that path.
6.  Open `notebooks/Portuguese_Bank_Marketing_Analytics.ipynb` in
    Jupyter Notebook or JupyterLab.
7.  Run the notebook cells in order.

The notebook may require adjustment of file paths and compatible package
versions depending on the local environment.

## Limitations and Future Work

-   Validate the selected model on a completely untouched dataset before
    making a final generalization claim.
-   Reconcile model comparisons using a consistent evaluation protocol.
-   Select a classification threshold based on campaign capacity,
    contact cost, and business value.
-   Assess probability calibration before interpreting model scores as
    reliable probabilities.
-   Confirm that all economic and customer features are available at the
    real prediction time.
-   Monitor data drift, model performance, and fairness after
    deployment.
-   Consider packaging the validated pipeline behind an API for
    integration with a marketing workflow.

## Technologies

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn,
Scikit-learn, Imbalanced-learn, XGBoost (optional), SHAP, and Joblib.

## Author

**Manasi Kolhal**

-   GitHub: [ManasiKOLHAL](https://github.com/ManasiKOLHAL)
-   LinkedIn: [Manasi
    Kolhal](https://www.linkedin.com/in/manasi-kolhal/)

------------------------------------------------------------------------

*Developed as part of the IABAC Certified Data Scientist capstone
project.*
