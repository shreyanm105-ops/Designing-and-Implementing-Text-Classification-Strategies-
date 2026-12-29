# IMDb Movie Review Sentiment Analysis

## Project Overview
This project focuses on designing and implementing machine learning-based text classification strategies to analyze IMDb movie reviews.

The main objective is to classify movie reviews into two categories:
- Positive Sentiment
- Negative Sentiment

The project uses Natural Language Processing (NLP) techniques and machine learning algorithms to understand the sentiment expressed in movie reviews.

## Objectives
- Understand and preprocess text data.
- Convert text into numerical features.
- Implement different text classification techniques.
- Train and evaluate machine learning models.
- Compare model performance using evaluation metrics.
- Predict sentiment for new movie reviews.

## Dataset Description
- Dataset: IMDb Movie Reviews Dataset
- Records: Approximately 49,582 rows in the processed dataset.
- Target Column: `sentiment`
- Text Column: `cleaned_review`
- Sentiment Classes: Positive and Negative.

Dataset Source: [IMDb Large Movie Review Dataset – Stanford AI Lab](https://ai.stanford.edu/~amaas/data/sentiment/)

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Natural Language Processing (NLP)

## Text Feature Extraction Techniques

**1. Bag of Words (BoW)**

Converts text into numerical features based on the frequency of words.

**2. TF-IDF (Term Frequency–Inverse Document Frequency)**

Assigns importance to words based on their frequency in a review and across the document collection.

## Machine Learning Algorithms

**1. Multinomial Naive Bayes**

Used for sentiment classification with Bag of Words features.

**2. Support Vector Machine (SVM)**

Used for sentiment classification with TF-IDF features.

## Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- 5-Fold Cross-Validation

## Project Workflow
1. Load the IMDb dataset.
2. Explore and understand the dataset.
3. Perform data preparation.
4. Split data into training and testing sets.
5. Apply Bag of Words and TF-IDF.
6. Train Naive Bayes and SVM models.
7. Evaluate and compare model performance.
8. Test predictions on new reviews.
9. Save the trained model and vectorizer.

## Project Structure
```text
IMDb-Sentiment-Analysis-Week2/
│
├── Week2_Text_Classification.ipynb
├── README.md
│
├── Report/
│   ├── Week2_Text_Classification_Report.pdf
│   └── Week2_Text_Classification_Report.docx
│
└── Results/
    ├── Week2_Model_Results.csv
    └── Confusion_Matrix.png
```

## Results
The project compares the performance of Naive Bayes and SVM models using different evaluation metrics.

Add your actual model accuracy, precision, recall, and F1-score in the results section after running the evaluation cells.

## Learning Outcomes
Through this project, I learned how to:
- Work with real-world text datasets.
- Apply NLP feature extraction techniques.
- Implement machine learning classification algorithms.
- Evaluate and compare machine learning models.
- Perform sentiment prediction on new text data.

## Future Enhancements
- Experiment with advanced NLP techniques.
- Implement deep learning models such as LSTM.
- Improve classification performance.
- Deploy the model using Flask or FastAPI.

## Author
Shreyansh 
