# Support Ticket Classification & Prioritization using Machine Learning

## Project Overview
This project uses Natural Language Processing (NLP) and Machine Learning to automatically classify IT support tickets into different categories. After predicting the ticket category, the system assigns a priority level based on predefined business rules, with an accuracy of 85% using Logistic Regression with TF-IDF features, helping organizations organize support requests and improve response times.


## Objective
The objective of this project is to:
- Automatically classify IT support tickets into predefined categories
- Preprocess and clean text data
- Convert text into numerical features using TF-IDF
- Assign priority levels to predicted ticket categories
- Demonstrate an end-to-end NLP workflow


## Dataset
IT Service Ticket Classification Dataset
Source: https://www.kaggle.com/datasets/adisongoh/it-service-ticket-classification-dataset

The dataset contains processed IT support tickets grouped into multiple categories including:
- Hardware
- HR Support
- Access
- Miscellaneous
- Storage
- Purchase
- Internal Project
- Administrative Rights


## Technologies Used
- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Joblib


## Machine Learning Workflow
- Load Dataset
- Data Cleaning
- Text Preprocessing
- Feature Engineering
- TF-IDF Vectorization
- Train Logistic Regression Model
- Model Evaluation
- Category Prediction
- Priority Assignment


## Text Preprocessing
The following preprocessing steps were applied:
- Lowercase conversion
- URL removal
- Number removal
- Punctuation removal
- Stopword removal
- Lemmatization


## Features Created
- Cleaned_Text
- Word_Count
- Character_Count


## Model Used:
TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert ticket text into numerical feature vectors for machine learning.


## Machine Learning Model
Algorithm Used: Logistic Regression
- Performs well on text classification tasks.
- Efficient with TF-IDF features.
- Simple and interpretable.
- Produces strong classification performance.


## Model Performance
Category Classification Accuracy: 85%


## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report


## Priority Assignment
Since the dataset does not include ticket priority labels, priorities were assigned using predefined business rules based on the predicted ticket category.

Example:
        Category          Priority
- Hardware               :	High
- Storage	             :  High
- Administrative Rights  :	High
- Access	             :  Medium
- HR Support	         :  Medium
- Purchase	             :  Medium
- Internal Project       :	Low
- Miscellaneous          :	Low


## Project Files
- all_tickets_processed_improved_v3.csv
- original_dataset.csv
- cleaned_dataset.csv
- feature_engineered_dataset.csv
- tfidf_features.csv
- train_data.csv
- test_data.csv
- category_predictions.csv
- category_priority_predictions.csv
- sample_predictions.csv

- ticket_classifier_model.pkl

- classification_report.txt
- model_results.txt

- Support_Ticket_Classification.ipynb
- README.md
- requirements.txt


## Visualizations
- Ticket Category Distribution
- Ticket Length Distribution
- Top 20 Most Frequent Words
- Confusion Matrix

## Sample Prediction
Input: Laptop is not turning on.

Output:
Predicted Category : Hardware
Predicted Priority : High


## Future Improvements
- Experiment with Linear SVM and Random Forest.
- Fine-tune TF-IDF parameters
- Deploy the model using Streamlit or Flask
- Explore transformer-based models such as BERT for improved performance


## Author
Amal Abdul Azeez