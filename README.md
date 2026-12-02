# Hi, I'm Abolfazl Jahangir 👋

**AI / Machine Learning Engineer** · Computer Engineering student at Ferdowsi University of Mashhad 🇮🇷

I build ML systems end to end, from data and honest evaluation to a tested, Dockerized service. I care most about **leakage-free evaluation**, **reproducible experiments**, and reporting results as they are, including the ones where the fancy model loses to a simple baseline.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abolfazl-jahangir-a69109242/)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat&logo=telegram&logoColor=white)](https://t.me/ajahangirr)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=black)](https://leetcode.com/AbolfazlJahangir/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:jahangirabolfazl6@gmail.com)

---

## 🔭 What I work on

- 🤖 **ML pipelines & prediction:** tabular modeling with temporal splits, leakage control, calibration under drift
- 🧠 **LLM agents & RAG:** tool-calling agents, secure SQL generation, evaluation sets with reference answers
- 🎮 **Reinforcement learning:** Gymnasium environments, DQN / Double-DQN
- 🚀 **Deployment:** FastAPI, Docker, pytest, GitHub Actions CI

## ⭐ Featured projects

| Project | What it does | Highlights |
|---|---|---|
| [**Hotel Booking Cancellation Prediction**](https://github.com/Jahan-Jahan/Hotel-Booking-Demand) | End-to-end ML pipeline + API on 119K bookings | LightGBM with temporal split, **ROC-AUC 0.845** (logistic regression: 0.820). Removed leaking columns and quantified their effect (0.845 → 0.792). FastAPI, Docker, pytest, CI |
| [**Hotel Analytics Agent**](https://github.com/Jahan-Jahan/Hotel-Analytics-Agent) | LLM analyst agent answering business questions in Persian and English | Read-only SQL over PostgreSQL, prediction model and charts as tools. **3 independent security layers** for LLM-generated SQL. **21/23** correct on a self-built evaluation set (16/16 on SQL questions). Streamlit, Docker, CI |
| [**Overbooking Optimization with RL**](https://github.com/Jahan-Jahan/Hotel-Overbooking-RL) | Double-DQN agent for hotel overbooking decisions | Double-DQN **from scratch in NumPy** (gradients verified numerically). Reached 94.5% of oracle profit and beat 4 of 5 baselines, but not the best simple rule. Paired bootstrap CIs over 184 hotel-days × 3 seeds |
| [**Neshan Search CTR Prediction**](https://github.com/Jahan-Jahan/Neshan-CTR-Prediction) | Click prediction on 609K search impressions | Strictly temporal evaluation, LightGBM **ROC-AUC 0.666**, ~**5.7× lift** in the top 1% (logistic regression: 0.635 / 3.9×). Block bootstrap, calibration under drift, stateful FastAPI service with batch/online parity test |
| [**Smart Financial Assistance**](https://github.com/Jahan-Jahan/Smart-Financial-Assistance) | Personal finance assistant | Receipt OCR (Tesseract + EasyOCR), transaction classification, 50/30/20 budget risk engine, FastAPI. Preprocessing raised exact-amount accuracy from 75% to 100% on degraded receipts (synthetic data, stated openly) |

<details>
<summary><b>More projects</b></summary>

- [**Attendance System**](https://github.com/Jahan-Jahan/Attendance_System): PyQt6 desktop app with face recognition for logging pilgrim attendance, with report generation
- [**Face-Lock**](https://github.com/Jahan-Jahan/Face-Lock): face-recognition based system lock
- [**ML IMDB Recommendation**](https://github.com/Jahan-Jahan/ML_IMDB_Recommendation): movie recommendation experiments
- [**Jahan Chat**](https://github.com/Jahan-Jahan/Jahan_Chat): chat application with Django
- **RAG chatbot for university major selection:** LangChain + gpt-4o-mini over the major-selection booklet, Streamlit UI, tests
- **Quran competition registration website:** static HTML/CSS/JS site for the shrine's attendants

</details>

## 💼 Experience

- **Smart Building Intern, Evan** (2026): DQN-based recommender in PyTorch balancing occupant comfort and energy efficiency, adapting to user feedback
- **Data Analysis & Python Development Intern, Andisheh Novin Barthava Co.** (2024 – 2025): customer data analysis and reporting, Odoo ERP setup and custom Odoo modules

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2980B9?style=flat)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

## 🎓 Learning

Introduction to Machine Learning (Sharif University of Technology, WSS 9th) · Specialized Data Analysis, LLM Applications, and Advanced Algorithms & Data Structures (Quera)

## 📫 Let's connect

I'm open to AI/ML and data science opportunities. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/abolfazl-jahangir-a69109242/), [Telegram](https://t.me/ajahangirr), or [email](mailto:jahangirabolfazl6@gmail.com).
