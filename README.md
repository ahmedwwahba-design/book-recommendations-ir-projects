# 📚 AI Book Recommendation System (IR + NLP + Streamlit Production App)

## 🚀 Overview
This project is an **AI-powered Book Recommendation & Information Retrieval System** built using web scraping, NLP, embeddings, and a full Streamlit production dashboard.

It scrapes books from Project Gutenberg, processes and cleans the dataset, then builds an intelligent search + recommendation engine powered by **Sentence Transformers + Cosine Similarity**.

The system is deployed as a full interactive web app using **Streamlit + Ngrok**.

---

## ✨ Key Features

### 📡 Data Collection (Web Scraping)
- Scrapes books from Project Gutenberg
- Extracts:
  - Titles
  - Authors
  - Categories
  - Metadata (downloads, subjects, language, etc.)
- Ethical crawling with `robots.txt` check
- Controlled request rate (rate limiting)

---

### 🧹 Data Processing
- Text cleaning & normalization
- Duplicate removal
- Feature engineering:
  - title length
  - author split (first/last name)
- Data quality analysis report

---

### 🧠 NLP & AI Engine

#### 🔍 Semantic Search
- SentenceTransformer (`all-MiniLM-L6-v2`)
- Cosine similarity ranking
- Natural language book search

#### 🤖 Recommendation System
- Item-based similarity recommendations
- "More like this book" engine

#### 😊 Sentiment Analysis
- HuggingFace pipeline-based sentiment scoring

#### 🧠 Text Summarization
- FLAN-T5 small model for book summaries

---

### 📊 Analytics Dashboard (Streamlit)
Interactive AI dashboard including:

- 📚 Dataset overview metrics
- 👨‍💻 Top authors analysis
- 📈 Download distribution
- 🧠 Topic/subject insights
- 🔥 Top books ranking table

---

### 🎨 UI/UX Features
- Modern Netflix-style UI
- Glassmorphism design cards
- Animated buttons & hover effects
- Sidebar navigation system
- Favorites system (session-based memory)

---

## ⚙️ Tech Stack

- Python 🐍
- Streamlit
- Pandas / NumPy
- BeautifulSoup (Web Scraping)
- SentenceTransformers
- Scikit-learn
- HuggingFace Transformers
- Plotly
- PyTorch
- Ngrok (for deployment tunneling)

---

## 🏗️ Project Pipeline
Web Scraping → Data Cleaning → Preprocessing → Embeddings →
Semantic Search → Recommendation Engine → Streamlit Dashboard
---

## 📦 Dataset Pipeline

1. Scrape Gutenberg categories
2. Extract book metadata
3. Build raw dataset
4. Clean & preprocess
5. Remove duplicates
6. Save as:FINAL_FULL_DATASET.json
   
---

## 🔍 AI Features

### 1. Semantic Search
Search books using natural language queries:"romantic novels with strong female lead"
---

### 2. Recommendation Engine
Find similar books based on embeddings similarity.

---

### 3. Sentiment Analysis
Analyze book content sentiment:
- Positive 😊
- Negative 😔

---

### 4. Summarization
Generate short summaries of books using:google/flan-t5-small
---

## 📊 Evaluation Metrics
- Relevance scoring based on download popularity
- Cosine similarity ranking
- Median-based evaluation function

---

## 🌐 Deployment
The app is deployed using:

- Streamlit server (port 8501)
- Ngrok tunnel for public access

---

## ▶️ How to Run Locally

### 1. Install dependencies
```bash
pip install streamlit sentence-transformers faiss-cpu plotly transformers torch beautifulsoup4 requests
2. Run Streamlit app
streamlit run app.py

Project Structure:
book-recommendations-ir-projects/
│
├── app.py
├── scraper.py
├── FINAL_FULL_DATASET.json
├── notebooks/
├── outputs/
│   ├── charts/
│   ├── analytics/
│
├── README.md

System Architecture
User Query
   ↓
Sentence Transformer Embedding
   ↓
Cosine Similarity Search
   ↓
Top-K Book Results
   ↓
Streamlit UI (Ranking + Visualization)Future Improvements
🔥 Replace cosine similarity with FAISS indexing
🤖 Add LLM-based recommendation explanations
📱 Mobile-friendly UI
🌍 Multi-language book support
⚡ Real-time scraping pipeline
📦 Docker deployment
👨‍💻 Author

Ahmed Walid
GitHub: https://github.com/ahmedwwahba-design
⭐ If you like this project

Give it a ⭐ on GitHub and feel free to contribute!

---

## 🔥 بصراحة (مهم)
المشروع ده لو اتحط على LinkedIn صح ممكن يعمل:
- portfolio قوي جدًا
- internship attention
- recruitment level project

---

## 💬 لو عايز next level
أقدر أعملك:
- 💥 :contentReference[oaicite:0]{index=0}
- 💥 :contentReference[oaicite:1]{index=1}
- 💥 :contentReference[oaicite:2]{index=2}
- 💥 أو :contentReference[oaicite:3]{index=3}

قولّي 👍
