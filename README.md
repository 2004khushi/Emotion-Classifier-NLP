# Emotion-Classifier-NLP

An end-to-end Natural Language Processing (NLP) pipeline designed to classify text into six emotional categories: **Sadness, Anger, Love, Surprise, Fear, and Joy**.

## 🚀 Project Overview
This project demonstrates the complete machine learning workflow for text classification. It transforms raw, messy text into a structured format and compares different vectorization and modeling techniques to achieve a high-accuracy emotion predictor.

## 📊 Key Results
* **Best Model:** Logistic Regression
* **Feature Engineering:** TF-IDF Vectorization
* **Final Accuracy:** **86.15%**

---

## 🛠️ Data Preprocessing Pipeline
To achieve high accuracy, a rigorous cleaning process was implemented to remove "noise" from the dataset:

* **Lowercasing:** Standardized all text to lowercase to ensure uniformity.
* **Noise Removal:** Custom regex-based functions were used to strip HTML tags, URLs, and website links.
* **Special Character Handling:** Removed emojis and special characters while preserving essential whitespace to prevent word concatenation.
* **Punctuation & Numbers:** Eliminated numerical digits and punctuation marks using efficient translation mapping.
* **Tokenization:** Segmented raw sentences into individual word tokens using NLTK.
* **Stopword Removal:** Filtered out common English stopwords (e.g., "the", "is", "at") using the NLTK corpus to focus on emotion-carrying words.

---

## 🧪 Model Comparison
Two primary classification algorithms were tested and compared against the target labels:

| Feature | Multinomial Naive Bayes | Logistic Regression |
| :--- | :--- | :--- |
| **Vectorization** | Bag of Words (Count) | TF-IDF |
| **Accuracy** | 76.78% | **86.15%** |

---

## 💻 Technical Stack
* **Language:** Python
* **Data Handling:** `Pandas`, `NumPy`
* **NLP Tools:** `NLTK` (Tokenization, Stopwords)
* **Machine Learning:** `Scikit-Learn` (`TfidfVectorizer`, `CountVectorizer`, `MultinomialNB`, `LogisticRegression`)
* **Visualization:** `Matplotlib`, `Seaborn`

---

## 📂 Dataset
The model was trained on a labeled dataset containing **16,000 text samples**. Each sample consists of a sentence labeled with one of six distinct emotional states: 0 (Sadness), 1 (Anger), 2 (Love), 3 (Surprise), 4 (Fear), or 5 (Joy).

---

## ⚙️ How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install pandas scikit-learn nltk matplotlib seaborn
   ```
3. Open Untitled.ipynb in your preferred Jupyter environment.
4. Run all cells to reproduce the data cleaning, vectorization, and model training steps.
