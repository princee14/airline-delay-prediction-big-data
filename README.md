# ✈️ Big Data Airline Delay Prediction & Modeling

## 🚀 Overview
This project demonstrates an end-to-end big data pipeline for processing and analyzing large-scale airline flight data using AWS and distributed computing tools. It covers the full workflow from raw data ingestion to machine learning-based delay prediction.

---

## 📊 Dataset
- Full-year airline dataset (2007)
- Millions of flight records
- Stored and managed using AWS S3 as a data lake

---

## ⚙️ Tech Stack
- AWS S3 (Data Lake)
- AWS EMR
- Hadoop
- Hive
- Python
- Machine Learning (Scikit-learn)

---

## 🏗️ Architecture & Workflow

1. **Data Ingestion**
   - Uploaded raw airline dataset to AWS S3

2. **Distributed Processing**
   - Used AWS EMR with Hadoop & Hive to process large-scale data
   - Designed and validated Hive tables and schemas

3. **Data Preparation**
   - Queried millions of records using Hive
   - Created sampled datasets (10K records per contributor)
   - Combined into a 50K+ dataset for modeling

4. **Feature Engineering**
   - Created target variable: **Delayed (Y/N)** based on arrival/departure delays

5. **Modeling & Evaluation**
   - Trained multiple ML models
   - Selected **Logistic Regression** as best performer

---

## 📈 Results
- Accuracy: **93.19%**
- Precision: **96%**
- Successfully validated model on unseen flight records

---

## 🧠 Key Learnings
- Big Data pipelines start with **data ingestion and validation**
- Distributed systems require **debugging, patience, and iteration**
- **Feature engineering and evaluation metrics** are critical
- Real-world data projects involve **handling failures and refining pipelines**

## 📌 Future Improvements
- Add real-time data pipeline (Kafka / Spark Streaming)
- Deploy model using API (FastAPI)
- Build dashboard for delay insights (Power BI / Streamlit)



---

⭐ If you found this project useful, consider giving it a star!
