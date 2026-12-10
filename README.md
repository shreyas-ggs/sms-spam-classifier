# SMS Spam Classifier

A beginner machine learning project that classifies SMS messages as **spam** or **ham** (not spam).

## Dataset
UCI SMS Spam Collection: 5,574 labelled text messages (about 13% spam).
Source: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

## What this project does
1. Loads and explores the data
2. Builds simple features (message length, capital letters, digits, links)
3. Splits the data into training (80%) and testing (20%)
4. Converts text to numbers using TF-IDF
5. Trains Naive Bayes and Logistic Regression models
6. Evaluates them with precision, recall, F1 and a confusion matrix
7. Analyses the mistakes and tests custom messages

## Key findings
- Spam messages tend to be longer and have more capital letters and digits.
- Accuracy alone is misleading because the data is imbalanced (only ~13% spam).
- The model struggles on modern-style spam that is unlike the training data.

## How to run
1. Open `spam_classifier.ipynb` in Google Colab.
2. Upload `SMSSpamCollection` to the Colab files panel.
3. Run all cells from top to bottom.

## Tools used
Python, pandas, scikit-learn, matplotlib
