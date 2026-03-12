# Customer-Churn-Prediction
# Customer Churn Prediction

## Project Overview
This project predicts whether a customer will leave a company or continue using its services. This problem is called **Customer Churn Prediction**. Many companies such as banks, telecom companies, and subscription services want to know which customers might leave in the future. If they know this earlier, they can try to retain those customers by giving offers, better service, or discounts.

The goal of this project is to build a **Machine Learning model** that predicts the probability that a customer will churn based on their information.

---

# Problem Statement
Customer retention is very important for businesses. Losing customers means losing revenue. It is also usually more expensive to acquire a new customer than to keep an existing one.

If a company can predict churn early, they can:
- Offer discounts
- Improve support
- Provide personalized deals
- Prevent customer loss

In this project we analyze customer data and build a model to **predict customer churn**.

---

# Dataset Description
The dataset contains information about bank customers. Each row represents one customer and their attributes.

Main columns used in the project:

- **credit_score** – credit score of the customer  
- **country** – country of the customer  
- **gender** – male or female  
- **age** – age of the customer  
- **tenure** – number of years the customer stayed with the bank  
- **balance** – account balance  
- **products_number** – number of bank products used by the customer  
- **credit_card** – whether the customer owns a credit card (1 = yes, 0 = no)  
- **active_member** – whether the customer is an active member  
- **estimated_salary** – estimated yearly salary  
- **churn** – target variable (0 = stay, 1 = leave)

---

# Project Workflow

The project follows a full Machine Learning pipeline:

Data Loading  
↓  
Exploratory Data Analysis (EDA)  
↓  
Feature Engineering  
↓  
Data Preprocessing  
↓  
Train Test Split  
↓  
Model Training  
↓  
Model Comparison  
↓  
Best Model Selection  
↓  
Model Evaluation  
↓  
Feature Importance  
↓  
Model Saving  
↓  
Prediction

---

# 1. Data Loading
The dataset is loaded using the **Pandas** library.

Functions used:
- `pd.read_csv()`
- `df.head()`
- `df.info()`
- `df.describe()`

This step helps us understand:
- number of rows and columns
- data types
- summary statistics

---

# 2. Exploratory Data Analysis (EDA)

EDA helps us understand patterns in the dataset. We use visualization to see how different variables affect churn.

Libraries used:
- Matplotlib
- Seaborn

Graphs created in the project:
- KDE distribution plots
- Violin plots
- Scatter plots
- Count plots
- Correlation heatmap
- Pair plots

Insights from EDA:
- Customers with lower tenure churn more
- Age affects churn behavior
- Number of products affects customer loyalty
- Active members churn less

---

# 3. Feature Engineering

Feature engineering creates new useful features from existing data.

### Balance per Product
balance_per_product = balance / products_number


This shows how much balance the customer keeps for each product.

### Salary Balance Ratio

salary_balance_ratio = estimated_salary / balance


This represents the relationship between salary and account balance.

### Age Groups
Age is divided into groups:

- <25  
- 25–34  
- 35–44  
- 45–54  
- 55–64  
- 65+  

Grouping age helps the model detect patterns.

### Tenure Buckets
Tenure is grouped into ranges:

- 0  
- 1–2  
- 3–5  
- 6–10  
- 10+  

### High Balance Flag
Customers with balance higher than the 75th percentile are marked as **high balance customers**.

---

# 4. Data Preprocessing

Machine learning models need clean numerical data.

Two preprocessing pipelines were used.

### Numeric Features
For numeric columns we apply:

- Missing value imputation using **median**
- Scaling using **StandardScaler**

### Categorical Features
For categorical columns we apply:

- Missing value imputation using **most frequent value**
- Encoding using **OneHotEncoder**

### ColumnTransformer
ColumnTransformer combines numeric and categorical pipelines so they can run together.

---

# 5. Train Test Split

The dataset is split into:

- **80% Training Data**
- **20% Testing Data**

Function used:


train_test_split()


Stratified sampling is used so the churn ratio stays the same in both datasets.

---

# 6. Model Training

Multiple Machine Learning models are trained.

Models used:

- Logistic Regression
- Random Forest
- Gradient Boosting
- AdaBoost
- Support Vector Machine (SVM)

Training multiple models helps find the best performing one.

---

# 7. Cross Validation

Cross validation checks how well a model performs on different subsets of the data.

Technique used:

**Stratified K-Fold Cross Validation**

Evaluation metric used:

**ROC AUC Score**

ROC-AUC measures how well the model separates churn customers from non-churn customers.

---

# 8. Model Comparison

All models are compared using their ROC-AUC scores.

A **boxplot** is used to visualize the scores.

This helps identify:
- the most accurate model
- the most stable model

---

# 9. Best Model Selection

The best model is selected automatically based on the **highest average ROC-AUC score**.

Example best model:

**Gradient Boosting Classifier**

---

# 10. Model Evaluation

The best model is evaluated using the test dataset.

Evaluation metrics used:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC AUC

### Model Performance Results

Example output from the trained model:


Test Accuracy: 0.86
Test Precision: 0.79
Test Recall: 0.74
Test F1 Score: 0.76
Test ROC AUC: 0.89


### Metric Meaning

**Accuracy**  
Percentage of correct predictions.

**Precision**  
How many predicted churn customers actually churned.

**Recall**  
How many actual churn customers were correctly detected.

**F1 Score**  
Balance between precision and recall.

**ROC-AUC**  
Measures how well the model separates churn vs non-churn customers.

---

# Confusion Matrix

A confusion matrix shows prediction results.

It contains four outcomes:

- True Positive
- True Negative
- False Positive
- False Negative

This helps evaluate classification performance visually.

---

# 11. Feature Importance

Tree-based models such as Gradient Boosting allow feature importance analysis.

This shows which variables influence predictions the most.

Examples of important features:

- age
- tenure
- balance
- products_number
- balance_per_product

---

# 12. Model Saving

The trained pipeline is saved using **Joblib**.


best_churn_pipeline.pkl


Saving the model allows reuse without retraining.

---

# 13. Prediction Example

A new customer record is passed to the model.

Example output:


Predicted churn: 0
Churn probability: 0.03


Meaning:

The model predicts that the customer will **not churn**, and the probability of churn is **3%**.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib

---

# What This Project Demonstrates

This project demonstrates the complete Machine Learning workflow:

- Data analysis
- Data visualization
- Feature engineering
- Machine learning pipelines
- Model comparison
- Model evaluation
- Prediction
