<div align="center">

# Hi, I'm Ali Jawad 👋

### Machine Learning · NLP · AI Automation

**I turn machine learning theory into working, explainable code — from first-principles implementations to end-to-end applications.**

[![GitHub](https://img.shields.io/badge/GitHub-alijawad8585-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alijawad8585)

</div>

---

## About Me

- I like to understand how things work under the hood — implementing algorithms from scratch and verifying them against established libraries.
- I build end-to-end ML and NLP projects: data preparation, model training, evaluation, explainable results, and simple interfaces.
- I build AI-powered automation that connects real tools — Gmail, Trello, Google Calendar, and Slack — with LLM workflows.
- Currently sharpening my skills in kernel methods, classical machine learning, NLP, and LLM-based agents.

---

## Tech Stack

**Languages & Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Machine Learning & NLP**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence%20Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square&logo=ultralytics&logoColor=white)

**Web & Automation**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

---

## Featured Projects

### 1. Support Vector Machines — From Scratch

`Python` · `NumPy` · `SciPy` · `scikit-learn` · `Jupyter`

A beginner-to-advanced study of Vapnik's Statistical Learning Theory, with a complete dual soft-margin SVM solver and 17 custom diagrams.

- Built `ScratchSVM` with SciPy SLSQP and verified **100% prediction agreement** with `sklearn.svm.SVC` for linear and RBF kernels.
- Visualized the kernel trick by explicitly lifting concentric circles from 2D to 3D and separating them with a flat plane — **1.000 accuracy** with only **3 support vectors**.
- Covered hinge loss, slack variables, C × gamma tuning, `GridSearchCV`, multiclass SVM, and SVR in an executed notebook.

[→ View Repository](https://github.com/alijawad8585/SVM-from-scratch-vapnik-theory)

---

### 2. Job Agent — AI Job Application Tracker

`TypeScript` · `Node.js` · `Express` · `OpenAI API` · `Gmail API` · `Trello` · `Google Calendar` · `Slack`

A personal automation backend that turns job-email chaos into organised follow-ups.

- Watches Gmail for recruiter and hiring-system replies, classifies them into **9 categories**, and extracts company, role, dates, deadlines, links, and suggested replies using the OpenAI Responses API.
- Creates Trello cards with checklists and labels, schedules Google Calendar reminders, and sends Slack alerts.
- Built with a modular TypeScript architecture and a documented setup workflow.

[→ View Repository](https://github.com/alijawad8585/Job_Agent)

---

### 3. Smart Resume–Job Matcher

`Python` · `Sentence Transformers` · `Streamlit` · `PyMuPDF`

An explainable NLP tool that measures how well a resume fits a job description.

- Extracts text from uploaded PDF resumes and detects technical skills with alias mapping.
- Combines keyword skill matching with semantic similarity from `all-MiniLM-L6-v2` in a transparent weighted score (**60% skills · 40% semantic**).
- Reports matched skills, missing skills, and a clear recommendation in a Streamlit interface.

[→ View Repository](https://github.com/alijawad8585/resume-job-nlp-matcher)

---

### 4. KNN Text Classification — TF-IDF from First Principles

`Python` · `scikit-learn` · `Jupyter`

A beginner-friendly, end-to-end text classification project that separates Sports and Technology news headlines.

- Explains how raw text becomes **303 TF-IDF features**, step by step.
- Trains a K-Nearest Neighbors classifier and evaluates it with accuracy, precision, recall, F1, confusion matrix, and accuracy-vs-K curves.
- Achieves **0.833 accuracy** on a held-out test split, with clear visualizations and notes.

[→ View Repository](https://github.com/alijawad8585/KNN_Text_Classification)

---

## More Projects

| Project | What it does | Stack |
|---|---|---|
| [News Classification Pipeline](https://github.com/alijawad8585/New_Classification_Capstone) | End-to-end news workflow: collection, cleaning, BART summarization, semantic clustering (K-Means / DBSCAN / HDBSCAN), labeling, and model training | Python, Transformers, scikit-learn, Jupyter |
| [YOLOv8 Pothole Detection](https://github.com/alijawad8585/ML_Project) | One-class pothole detector with CLAHE preprocessing, training and evaluation scripts, and experiment outputs | Python, Ultralytics YOLOv8 |
| [Polynomial Logistic Regression — Repair](https://github.com/alijawad8585/Repair) | Logistic regression on noisy concentric-circle data with polynomial features, scaling, pipelines, and error analysis | scikit-learn, NumPy, Jupyter |
| [Resume–Job Match Analyzer using spaCy](https://github.com/alijawad8585/AI-Job-Description-and-Resume-Match-Analyzer-using-spaCy) | Experiments in resume/job matching with DeBERTa fine-tuning, K-Means clustering, and MCP notebooks | Python, Transformers, Jupyter |
| [Internship Tasks Collection](https://github.com/alijawad8585/Complete_intenship_Taask) | Web scraping, preprocessing, PostgreSQL integration, clustering, CNN / RNN / LSTM basics, DQN maze solver, and LLM agent examples | Python, PostgreSQL, SQLite, Jupyter |
| [Modern Business Website](https://github.com/alijawad8585/modern-business-website) | Responsive business website with service pages, contact form, and WhatsApp integration | React, Next.js, Tailwind CSS |
| [Language Translation Tool](https://github.com/alijawad8585/language-translation-tool) | Translation app with source/target language selection, copy, and optional text-to-speech | Next.js, TypeScript, Tailwind CSS |

---

## Current Focus

- Writing clean, reproducible notebooks with executed outputs and clear explanations.
- Going deeper into ML fundamentals — optimization, kernels, model evaluation, and generalization.
- Building practical NLP pipelines and agentic automation workflows.

---

## Let's Connect

I'm open to collaborating on machine learning, NLP, and AI automation projects. Feel free to explore the repositories above or reach out on GitHub.

[![GitHub](https://img.shields.io/badge/GitHub-alijawad8585-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alijawad8585)

---

<div align="center">

*Thanks for visiting — feel free to explore the pinned repositories.*

</div>
