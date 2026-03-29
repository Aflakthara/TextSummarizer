# 🧠 Text Summarizer App

A FastAPI-based web application that generates summaries from dialogue text using a fine-tuned T5 Transformer model.

---

## 🚀 Features

* Summarizes long dialogue into concise text
* Built using FastAPI
* Uses T5 Transformer model (Hugging Face)
* Simple UI with Jinja2 templates

---

## 🛠️ Tech Stack

* FastAPI
* PyTorch
* Transformers (Hugging Face)
* Jinja2

---

## 📂 Project Structure

```
TEXTSUMMARIZERAPP/
│
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── saved_summary_model/ (ignored in git)
```

---

## ⚙️ Setup Instructions

1. Create virtual environment:

```
python3 -m venv venv
source venv/bin/activate
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the app:

```
uvicorn app:app --reload
```

4. Open in browser:

```
http://127.0.0.1:8000
```

---

## ⚠️ Note

Model files are not included in the repository. Add your trained model in:

```
./saved_summary_model
```

---


