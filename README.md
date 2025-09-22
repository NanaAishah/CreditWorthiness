# Creditworthiness Prediction Model  

## Overview  
This project was created during a hackathon with the goal of building a machine learning model capable of predicting the creditworthiness of loan applicants. The model uses demographic and financial features to determine whether an applicant is likely to be approved for a loan. By applying data science techniques, the project demonstrates how machine learning can support financial institutions in reducing default risk while making fairer lending decisions.  

## Dataset  
The dataset provided during the hackathon contained information about loan applicants, including gender, marital status, dependents, education, self-employment, applicant and co-applicant income, loan amount, loan term, credit history, and property area. The target variable represented the creditworthiness outcome (approved or not approved).  

## Methodology  
The work began with data preprocessing, where missing values were handled, categorical features were encoded, and numerical values were scaled to prepare the dataset for modeling. A new feature, total income, was also engineered to better capture the applicants’ financial strength.  

Exploratory data analysis was then carried out to identify important trends, correlations, and class imbalances within the dataset. Visualizations were used to better understand how different features influenced the target outcome.  

Several classification algorithms were implemented, including logistic regression, decision trees, random forests, and XGBoost. Each model was evaluated using performance metrics such as accuracy, precision, recall, F1-score, and ROC-AUC. After comparing results, the best performing model was selected as the final solution.  

## Results  
The final model achieved strong predictive performance and highlighted the most important factors that influence loan approval. The project successfully delivered a prototype that demonstrates how data-driven methods can improve credit risk assessment.  

## Technology Stack  
This project was built using Python and Jupyter Notebook. The libraries used include Pandas and NumPy for data preprocessing, Matplotlib and Seaborn for visualization, and Scikit-learn and XGBoost for model building and evaluation.  
