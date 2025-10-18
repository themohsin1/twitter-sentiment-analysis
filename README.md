# 🧠 Twitter Sentiment Analysis using Machine Learning

## 📖 Overview
This project performs sentiment analysis on tweets using the **Sentiment140** dataset.  
It classifies tweets as **Positive 😊** or **Negative 😡** using **TF-IDF** and **Logistic Regression**.

---

## ⚙️ Workflow
1. Load & clean tweet data  
2. Convert text to numerical vectors (TF-IDF)  
3. Train a Logistic Regression model  
4. Evaluate model using precision, recall, F1-score  
5. Test model on custom tweets  
6. Save the trained model for future use  

---

## 📊 Dataset
**Source:** [Kaggle - Sentiment140 Dataset](https://www.kaggle.com/datasets/kazanova/sentiment140)

- **target** → 0 = negative, 4 = positive  
- **text** → tweet content  

---

## 📈 Results
| Metric | Score |
|--------|--------|
| Accuracy | 85% |
| F1 Score | 0.84 |

---

## 🧠 Tools Used
- Python  
- Pandas  
- Scikit-learn  
- TF-IDF Vectorizer  
- Logistic Regression  
- Matplotlib & Seaborn  

---

## 🚀 How to Run
```bash
git clone https://github.com/themohsin1/twitter-sentiment-analysis.git
cd twitter-sentiment-analysis
pip install -r requirements.txt
jupyter notebook twitter_sentiment_analysis.ipynb
