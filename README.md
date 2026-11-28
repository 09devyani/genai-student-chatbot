# Generative AI Chatbot for Student Support

A Generative AI chatbot that answers student queries and gives academic guidance.

*Academic project, B.E. in Artificial Intelligence and Data Science, DYPCOE Akurdi*

---

## 📌 Problem

Students ask the same questions again and again about courses, exams, deadlines and
procedures. Answering them by hand takes staff time, and students often wait for replies.

## 💡 Solution

A chatbot that answers common questions instantly, gives academic guidance and helps
students raise support tickets when needed.

## ✨ Features

- Answers student queries using a Generative AI model
- Prompt engineering for accurate and contextual responses
- Chat interface built in React
- Automated answers for frequently asked questions
- Guidance for raising support tickets

## 🏗️ How It Works

```mermaid
flowchart LR
    A[Student] --> B[React chat UI]
    B --> C[Python backend<br/>prompt templates]
    C --> D[LLM API]
    D --> C
    C --> B
```

## 🛠️ Tech Stack

Python · LLM API · Prompt Engineering · React.js

## 🚀 How to Run

```bash
# Backend
pip install -r requirements.txt
python app.py

# Frontend
npm install
npm start
```

_Update these commands to match your project._

## 📸 Screenshots

_Add chatbot screenshots here._
