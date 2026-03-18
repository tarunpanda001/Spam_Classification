# 📩 SMS Spam Classification using NLP

## 📌 Overview

This project builds a **Natural Language Processing (NLP) model** to classify SMS messages as **Spam or Ham (Not Spam)**. It demonstrates the complete ML pipeline from **text preprocessing to model evaluation**.

---

## 🎯 Objective

* Classify SMS messages into **spam or ham**
* Analyze **word frequency patterns** in both classes
* Build an accurate and efficient **text classification model**

---

## 📂 Dataset

* Total messages: **5,572 SMS messages**
* Classes:

  * **Ham (Legitimate messages)**
  * **Spam (Unwanted messages)**

---

## ⚙️ Workflow

### 1. Data Understanding

* Separated messages into **ham and spam categories**
* Analyzed **most frequent words** in each class to understand patterns

### 2. Text Preprocessing

* Converted text to **lowercase**
* Cleaned and prepared text for modeling

### 3. Train-Test Split

* Split dataset into **training and testing sets**

### 4. Feature Engineering

* Applied **CountVectorizer** for text feature extraction
* Converted text data into a **sparse matrix representation**

### 5. Model Building

* Used **Multinomial Naive Bayes (MultinomialNB)**
* Applied **GridSearchCV with 5-fold cross-validation** for hyperparameter tuning

### 6. Evaluation

* Tested model on **unseen data**
* Achieved **97.7% accuracy**

---

## 🛠️ Tech Stack

* **Python**
* **Scikit-learn**
* **NLTK**
* **Pandas, NumPy**

---

## 📈 Results

* Achieved **97.7% accuracy on test data**
* Efficient classification of spam vs ham messages
* Demonstrated strong performance using a **probabilistic model (Naive Bayes)**

---

## 👨‍💻 Author

**Tarun Panda**

---
* ⭐ Convert into **deployed project (huge boost for placements)** 🚀
