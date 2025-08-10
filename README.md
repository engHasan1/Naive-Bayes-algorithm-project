# SMS Spam Detection with Naive Bayes

## 📌 Overview
This project is a **practical implementation** of the **Naive Bayes** algorithm as part of my journey in learning **Artificial Intelligence** from scratch.  
I am currently focused on **Machine Learning** and studying different algorithms.  
This project demonstrates how Naive Bayes can be applied to **text classification** using a real-world dataset of SMS messages.

---

## 🎯 Project Goal
- Apply **Naive Bayes** for spam detection in SMS messages.
- Learn the **end-to-end workflow** of a Machine Learning project:
  - Data loading & exploration
  - Data preprocessing
  - Model training
  - Model evaluation
- Understand how Naive Bayes works with **text data**.

---

## 📂 Dataset
**Name:** SMS Spam Collection Dataset  
**Source:** [Kaggle](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)  
**Description:**  
- 5,572 SMS messages labeled as:
  - `ham` → legitimate message
  - `spam` → unwanted/advertising message

---

## 🛠 Technologies Used
- Python 3.x
- [Pandas](https://pandas.pydata.org/) — Data manipulation
- [Scikit-learn](https://scikit-learn.org/) — Machine learning models & metrics
- Google Colab — Development environment

---

## 🚀 Project Workflow
1. **Import Libraries** — Pandas, Scikit-learn, Matplotlib
2. **Load Dataset** — `spam.csv`
3. **Preprocessing**  
   - Rename columns to `label` and `message`
   - Encode labels (`ham` → 0, `spam` → 1)
   - Train-test split
4. **Vectorization** — Convert text to numerical features using:
   - `CountVectorizer`
5. **Model Training** — Multinomial Naive Bayes
6. **Model Evaluation**  
   - Accuracy
   - Classification report (Precision, Recall, F1-score)
   - Confusion matrix

---

## 📊 Results
**Model Accuracy:** `98%`

**Classification Report:**
| Class | Precision | Recall | F1-score |
|-------|-----------|--------|----------|
| ham   | 0.98      | 1.00   | 0.99     |
| spam  | 0.98      | 0.88   | 0.93     |

**Confusion Matrix:**
```
[[1199    3]
 [  22  169]]
```

---

## 💡 Learning Outcomes
- Gained hands-on experience in applying **Naive Bayes** to text data.
- Learned how to process and vectorize text for machine learning.
- Understood evaluation metrics and model performance interpretation.

---

## 📥 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/engHasan1/Naive-Bayes-algorithm-project.git
   ```
2. Navigate to the folder:
   ```bash
   cd Naive-Bayes-algorithm-project
   ```
3. Open the notebook in Google Colab or Jupyter:
   ```bash
   NaiveBayes_algorithm.ipynb
   ```
4. Upload the dataset (`spam.csv`) when prompted.

---

## 📎 References
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Naive Bayes Algorithm Explanation](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
- [Dataset Source on Kaggle](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

---

## 🧾 Author
This project was executed by **Hasan ELRECEB** as part of a self-learning journey in AI and ML.

📧 Contact: `elrecephasan@gmail.com`
