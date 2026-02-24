# Interconnect Loyalty Plan

*📌 Project Overview*  
The main objective of this project is to predict customer churn using machine learning techniques to support the business in user retention through preventive actions such as personalized marketing campaigns and targeted promotions for at-risk customers.

The model assigns each customer a churn probability score, enabling the business to prioritize commercial and retention efforts more effectively.

---

## *🧠 Machine Learning Problem Type*

This project is addressed as a *binary classification problem*, where:

- *Positive class (1):* the customer churns  
- *Negative class (0):* the customer remains active  

A *supervised learning* approach is used, since the target variable is clearly defined.

---

## *📊 Data Overview*

The dataset contains historical customer information, including:

- Demographic variables  
- Service usage data  
- Customer behavior patterns  
- Billing information  

These variables are used as features to train the churn prediction model.

Before training any model, an exploratory analysis is performed to understand the structure, quality, and relevance of the data.

---

## *🔍 Exploratory Data Analysis (EDA) Strategy*

The EDA aims to identify relevant patterns, potential data quality issues, and relationships between explanatory variables and churn.

*Main EDA stages:*

- *Dataset structure review:* analysis of dataset size, variable types (numerical and categorical), and target verification.  
- *Missing values and duplicates analysis:* identification of null values and duplicate records, defining appropriate handling strategies (removal or imputation).  
- *Univariate analysis:* distribution study of numerical variables using descriptive statistics and visualizations (histograms, boxplots), and frequency analysis of categorical variables.  
- *Bivariate analysis:* evaluation of relationships between explanatory variables and churn by comparing customers who churn vs. those who remain active.  
- *Correlation analysis:* identification of relationships between numerical variables and detection of multicollinearity that may affect model performance.

This analysis provides a deeper understanding of customer behavior and guides feature selection and preprocessing decisions.

---

## *⚙️ Data Preparation and Preprocessing*

Before training the machine learning models, the following steps are performed:

- Conversion of variables to appropriate data types  
- Encoding of categorical variables (e.g., One-Hot Encoding)  
- Scaling of numerical variables when necessary  
- Dataset split into training, validation, and test sets  
- Verification of potential class imbalance and application of handling techniques if needed  

---

## *🤖 Modeling and Evaluation*

Different classification models are trained to predict customer churn. Each model is evaluated using business-oriented metrics, with special attention to the model’s ability to correctly identify customers at risk of churn.

Model performance is compared, and the model that provides the best balance between accuracy, generalization capability, and business impact is selected.

---

## *🎯 Expected Outcome*

The final expected result is a model capable of assigning a churn probability to each customer, enabling the company to:

- Identify customers at high risk of churn  
- Prioritize retention actions efficiently  
- Support strategic data-driven decision-making

- *👩‍💻 Author | Autora*  
Ángela Páez  
Junior Data Analyst
