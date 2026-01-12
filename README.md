# 🧠 NLP Wonder Dashboard

An **interactive, end-to-end NLP dashboard** built using **Streamlit**, designed to **explore, compare, and understand the complete Natural Language Processing (NLP) pipeline** in a clean, human-friendly, and interview-ready way.

This project focuses on **learning by interaction**, not just theory.

---

## 🚀 Key Highlights

✅ Chat-style text input (Enter / Send works)  
✅ Submit & Clear buttons  
✅ Auto-run NLP pipeline  
✅ Clear UX with tabs & sections  
✅ Explicit library usage (NLTK, spaCy, scikit-learn, gensim)  
✅ Safe handling of real-world edge cases  
✅ GitHub & deployment ready  

---

## 🔁 NLP Pipeline Covered

Raw Text
↓
Tokenization
↓
Text Cleaning
↓
Normalization
├─ Stemming (Porter, Lancaster)
└─ Lemmatization
↓
POS Tagging & NER
↓
Vectorization
├─ Bag of Words
├─ TF-IDF
└─ Word2Vec

yaml
Copy code

---

## 🧪 What This Dashboard Demonstrates

### 🔤 Tokenization
**Comparison of tokenizers**
- Python `split()` (baseline)
- NLTK `word_tokenize`
- spaCy tokenizer  

👉 Shows how punctuation handling and language awareness differ.

---

### 🧹 Text Cleaning
- Lowercasing
- Emoji removal
- URL & email removal
- Special character filtering  

---

### 🌱 Normalization

**Stemming (NLTK)**
- Porter Stemmer
- Lancaster Stemmer  

**Lemmatization (NLTK WordNet)**  
👉 Side-by-side comparison for better understanding of word normalization.

---

### 🧠 Linguistic Analysis (spaCy)
- POS Tagging (Part-of-Speech)
- Named Entity Recognition (NER)

---

### 📊 Vectorization (Feature Engineering)
- Bag of Words (scikit-learn)
- TF-IDF (scikit-learn)
- Word2Vec embeddings (gensim)

---

## ⚙️ Libraries Used (Clearly Separated)

| NLP Task | Library Used |
|--------|-------------|
| Tokenization | Python, NLTK, spaCy |
| Stopwords | NLTK |
| Stemming | NLTK (Porter, Lancaster) |
| Lemmatization | NLTK (WordNet) |
| POS Tagging | spaCy |
| NER | spaCy |
| BoW / TF-IDF | scikit-learn |
| Word2Vec | gensim |
| UI | Streamlit |

---

## 💼 Real-World Use Cases Simulated

- Sentiment Analysis  
- Resume Screening  
- Chatbot Understanding  
- Spam Detection  
- Search Engine Text Processing  

---

## 🛠️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/nlp-wonder-dashboard.git
cd nlp-wonder-dashboard
2️⃣ Create virtual environment (recommended)
bash
Copy code
python -m venv nlppenv
nlppenv\Scripts\activate   # Windows
3️⃣ Install dependencies
bash
Copy code
pip install -r requirements.txt
4️⃣ Download spaCy model
bash
Copy code
python -m spacy download en_core_web_sm
5️⃣ Run the app
bash
Copy code
streamlit run app.py
🌐 Deployment (Streamlit Cloud)
Push this project to GitHub

Go to 👉 https://streamlit.io/cloud

Click New App

Select your repository

Set app.py as the entry point

In Advanced settings, add:

bash
Copy code
python -m spacy download en_core_web_sm
Deploy 🚀

