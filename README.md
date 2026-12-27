# Support Ticket Classification

## Project Overview

This project focuses on developing a Machine Learning system to automatically classify customer support tickets and assign priority levels using Natural Language Processing (NLP).

The project aims to help customer support teams reduce manual effort, identify urgent issues, and improve response times.

## Problem Statement

Companies receive hundreds of customer support tickets every day. Manually categorizing and prioritizing these tickets can be time-consuming and inefficient.

This project explores how Machine Learning can automate this process.

## Objectives

- Analyze customer support ticket data.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess customer complaint text.
- Convert text into numerical features using TF-IDF.
- Build a Machine Learning classification model.
- Evaluate model performance.
- Explore automatic ticket priority prediction.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- NLTK
- Scikit-learn
- Google Colab

## Machine Learning Algorithm

**Logistic Regression**

The model uses TF-IDF vectorization to convert customer support ticket text into numerical features for classification.

## Dataset Information

- Total Records: 8,469
- Original Columns: 17
- Data Type: Customer Support Ticket Data
- Training Data: 80%
- Testing Data: 20%

## Ticket Categories

The dataset contains five ticket categories:

- Billing Inquiry
- Cancellation Request
- Product Inquiry
- Refund Request
- Technical Issue

## Priority Levels

- High
- Medium
- Low

The original dataset also contains Critical priority, which was grouped under High during preprocessing.

## Project Workflow

1. Dataset Collection
2. Data Loading and Inspection
3. Data Cleaning
4. Exploratory Data Analysis
5. Text Preprocessing
6. Tokenization and Stop Word Removal
7. TF-IDF Vectorization
8. Model Training
9. Model Evaluation

## Model Performance

| Model | Accuracy |
|---|---:|
| Baseline Classifier | 19.56% |
| Logistic Regression | 19.39% |

The Logistic Regression model achieved an accuracy of 19.39%, which was slightly below the baseline.

## Key Findings

- Customer support descriptions contain repeated text templates.
- Similar ticket subjects appear across multiple categories.
- Ticket subjects have a weak relationship with category labels.
- The classification model performed close to random guessing.
- Dataset quality and label consistency are important for improving model performance.

## Challenges

- Repeated and generic complaint descriptions.
- Weak relationship between ticket text and category labels.
- Low classification accuracy.
- Missing values in some non-predictive columns.

## Future Improvements

- Use a more reliable customer support dataset.
- Improve text preprocessing.
- Experiment with Naive Bayes and Support Vector Machines.
- Develop and evaluate a priority prediction model.
- Build an interactive ticket classification interface.
- Improve model accuracy and reliability.

## Project Scope

This project is an educational NLP and Machine Learning project that explores automatic customer support ticket classification. Further dataset improvements and model validation are required before real-world deployment.

## Author

**Dhanush Chamada**

## Conclusion

This project provided practical experience in Natural Language Processing, data preprocessing, exploratory data analysis, text vectorization, machine learning classification, and model evaluation using Python.

The project also highlights the importance of dataset quality in building reliable Machine Learning systems.
