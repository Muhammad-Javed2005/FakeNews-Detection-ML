# Fake News Detection using NLP & Random Forest

![Project Status](https://img.shields.io/badge/Status-Completed-green)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Libraries](https://img.shields.io/badge/Libraries-Pandas,Sklearn,NLTK,Seaborn,Matplotlib-yellow)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## **Project Overview**

**This project is developed by Engr. Muhammad Javed.**

## **Project Overview**

This project detects **fake news articles** using **NLP** and **Random Forest Classifier**.  
Key highlights:

- Text preprocessing: lowercasing, punctuation removal, stopwords removal, lemmatization
- Feature extraction: TF-IDF for text and title
- Additional text-based features: body length, punctuation%, capital letters%
- Model: Random Forest Classifier
- Evaluation: accuracy, confusion matrix, ROC curve & AUC, feature importance
- Visualizations: WordClouds, correlation heatmap, feature importance plot

---

## **Dataset**

- True news: `True.csv`
- Fake news: `Fake.csv`
- Columns:
  - `title` : News title
  - `text` : News content
  - `label` : 0 = True, 1 = Fake

## **Project Structure**

Fake-News-Detection/
│
├── Dataset/
│ ├── True.csv
│ └── Fake.csv
│
├── fake_news_detection.ipynb
├── rf_fake_news_model.pkl
├── README.md
└── merged_news.csv

## **Visualizations**

- Class Distribution
- WordCloud - Fake News
- WordCloud - True News
- Feature Correlation Heatmap
- Confusion Matrix Heatmap
- ROC Curve & AUC
- Feature Importance

## **Model Performance**

---

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 95%+  |
| Precision | 0.95  |
| Recall    | 0.94  |
| F1-Score  | 0.945 |
| AUC       | 0.97  |

# **Future Improvements**

- Test other classifiers: Logistic Regression, XGBoost, SVM
- Ensemble models for higher accuracy
- Incorporate n-grams, sentiment score
- Deploy as a web app using Flask or Streamlit

# **Contact**

LinkedIn: https://www.linkedin.com/in/muhammad-javed-24b262369/

Email: muhammadjaved.tech5@gmail.com

GitHub: https://github.com/Muhammad-Javed2005
