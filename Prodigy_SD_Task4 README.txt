Sentiment Analysis on Twitter Data (Prodigy Task-04)
Project Overview

This project is part of Prodigy InfoTech Data Science Internship (Task-04).
The goal is to perform Sentiment Analysis on Twitter data and classify tweets into Positive, Negative, or Neutral categories.

We used the provided training and validation datasets (twitter_training prodigy.txt and twitter_validation prodigy.txt) and built a Machine Learning model to predict sentiments.

Dataset:

twitter_training prodigy.txt → Training dataset
twitter_validation prodigy.txt → Validation dataset
Each dataset contains 4 columns:
ID, Topic, Sentiment, Text

Steps Performed:

Data Cleaning
Removed URLs, hashtags, mentions, numbers, and special characters
Converted text to lowercase
Removed stopwords
Lemmatized words

Exploratory Data Analysis (EDA):

Visualized sentiment distribution using bar plots
Generated Word Clouds for positive and negative tweets

Feature Engineering:

Converted text into numerical vectors using TF-IDF Vectorizer

Model Training:

Trained a Logistic Regression classifier
Evaluated using classification report and confusion matrix

Visualizations:

Sentiment Distribution (Bar Chart)
WordClouds for Positive and Negative sentiments
Confusion Matrix of model performance

How to Run:
1. Clone the repository:
git clone https://github.com/your-username/sentiment-analysis-prodigy.git
cd sentiment-analysis-prodigy

2. Install dependencies:
pip install -r requirements.txt

3. Run the script:
python sentiment_analysis.py

Results

The model achieves good accuracy in classifying sentiments.
Most frequent positive words → love, great, happy, amazing
Most frequent negative words → bad, worst, hate, broken

Tech Stack:

Python 3
Pandas, NumPy → Data handling
NLTK → Text preprocessing
Scikit-learn → ML model training
Matplotlib, Seaborn → Visualizations
WordCloud → Word visualization