# 📝 Text Summarizer

A text summarization web app built using **HuggingFace T5** model and **FastAPI**.

## 🚀 Features
- Fine-tuned T5-small model on SAMSum dataset
- REST API using FastAPI
- Clean web UI

## 🛠️ Tech Stack
- Python
- HuggingFace Transformers (T5-small)
- FastAPI
- PyTorch
- Jinja2

## ⚙️ How to Run

### 1. Clone the repo
git clone https://github.com/raunak-pratap/text-summarizer.git
cd text-summarizer

### 2. Install dependencies
pip install -r requirements.txt

### 3. Train the model
Run all cells in text_summarizer.ipynb

### 4. Start the server
uvicorn app:app --reload

### 5. Open browser
http://127.0.0.1:8000
