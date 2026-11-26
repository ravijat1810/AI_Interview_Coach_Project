# AI Interview Coach - Setup Guide for Windows / Mac / Linux

This is a complete, production-ready AI Interview Coach application built with Django and Google Gemini AI.

---

## 🚀 Quick Start (In 3 Simple Steps)

### Step 1: Open Terminal / Command Prompt
Open Command Prompt (`cmd`) or PowerShell in this project folder (where `manage.py` is located).

### Step 2: Install Dependencies
Run:
```bash
pip install -r requirements.txt
```

### Step 3: Run the Application
Run:
```bash
python manage.py runserver
```

Open your browser and navigate to:
👉 **http://127.0.0.1:8000/**

---

## 🔑 API Key Configuration (`.env`)
The `.env` file is already pre-configured in this folder:
- If you need to change your Google Gemini API key, open `.env` and replace `GEMINI_API_KEY`.
- You can get a free key anytime from [Google AI Studio](https://aistudio.google.com/).

---

## 🎯 Features Included:
- **AI Interview Practice**: 16 CSE topics (Python, Java, C++, DSA, OS, DBMS, Networks, Behavioral, etc.).
- **3 Question Modes**: MCQs with instant feedback, Written conceptual answers, and Coding simulation.
- **Resume-Tailored Questions**: Paste your resume to receive questions tailored to your experience.
- **AI Chat Coach Workspace**: Interactive real-time conversation with chat history memory.
- **PDF Report Generation**: Download scorecards and performance analysis.
- **Zero Configuration DB**: Pre-migrated SQLite database included—runs instantly without setting up PostgreSQL locally.
