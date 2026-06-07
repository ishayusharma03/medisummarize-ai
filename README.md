# 🏥 MediSummarize AI – Intelligent Medical Document Understanding System

> Transforming complex medical discharge summaries into patient-friendly insights using state-of-the-art NLP and Explainable AI.

---

## 📌 Overview

MediSummarize AI is an end-to-end AI-powered platform designed to help patients and clinicians make sense of medical documents. It combines clinical NLP, retrieval-augmented Q&A, and readmission risk prediction into a single unified dashboard.

---

## ✨ Features

- 📄 **Clinical Summarization** – Simplifies discharge summaries using transformer-based models (PRIMERA)
- 🔍 **Medical Q&A** – Retrieval-augmented question answering via FAISS vector search on PubMedQA knowledge bases
- 🧬 **Named Entity Recognition** – Extracts medical entities (drugs, diagnoses, procedures) using DistilBERT
- 📝 **Abbreviation Expansion** – Automatically decodes clinical abbreviations
- ⚠️ **Readmission Risk Prediction** – XGBoost model trained on MIMIC-III data with SHAP explainability (AUROC: **0.622**)
- 💊 **Medication Analysis** – Identifies and summarizes prescribed medications
- 📅 **Follow-up Planning** – Generates structured follow-up recommendations
- 🖥️ **Streamlit Dashboard** – All modules integrated into a clean, interactive UI

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| NLP Models | PRIMERA, DistilBERT, Hugging Face Transformers |
| Vector Search | FAISS |
| ML | XGBoost, Scikit-Learn |
| Explainability | SHAP |
| Data | MIMIC-III, PubMedQA |
| UI | Streamlit |

---

## 📊 Results

| Module | Metric | Score |
|--------|--------|-------|
| Readmission Risk Prediction | AUROC | 0.622 |
| Abbreviation Expansion | Accuracy | — |
| NER | F1 Score | — |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/ishayu-sharma/medisummarize-ai.git
cd medisummarize-ai

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

---

## 📁 Project Structure

```
medisummarize-ai/
├── app.py                  # Main Streamlit dashboard
├── summarizer/             # Summarization pipeline
├── qa_engine/              # FAISS-based Q&A module
├── ner/                    # Named entity recognition
├── risk_prediction/        # XGBoost readmission model
├── medication_analysis/    # Medication extraction
├── requirements.txt
└── README.md
```

---

## 👤 Author

**Ishayu Sharma**  
[LinkedIn](https://linkedin.com/in/ishayu-sharma-567a252b2) · [Email](mailto:ishayusharma03@gmail.com)
