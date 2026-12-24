<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Joseph%20Emad&fontSize=48&fontColor=fff&animation=fadeIn&fontAlignY=36" width="100%"/>

<a href="https://github.com/joseph-emadd"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1200&color=818CF8&center=true&vCenter=true&width=700&height=45&lines=AI+%26+Data+Science+Student;Machine+Learning+%C2%B7+Computer+Vision+%C2%B7+Big+Data;Open+to+AI+%2F+Data+Science+internships" alt="Typing SVG" /></a>

<br>

![Location](https://img.shields.io/badge/Cairo%2C_Egypt-1e293b?style=for-the-badge)
![Graduating](https://img.shields.io/badge/Graduating-Jun_2027-6366f1?style=for-the-badge)
![Open to](https://img.shields.io/badge/Open_to-AI_%2F_DS_Internships-22c55e?style=for-the-badge)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/joseph-emadd)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/josephemadd)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:joseph.emadd@gmail.com)
[![CV](https://img.shields.io/badge/Download-CV-111827?style=for-the-badge)](./Joseph_Emad_CV.pdf)

</div>

---

## 👋 About Me

Final-year B.Sc. Computer Science student at **Modern Academy**, specializing in AI & Data Science, building projects across **machine learning, computer vision, Big Data, and dashboards**. I led the team on three of the projects below, and I'm looking for an AI / Data Science internship or trainee role.

<div align="center">

![Trips](https://img.shields.io/badge/NYC_trips_cleaned-4.09M-6366f1?style=flat-square)
![Stream](https://img.shields.io/badge/Simulated_stream-~10_trips%2Fsec-8b5cf6?style=flat-square)
![Columns](https://img.shields.io/badge/Column_segmentation-test_mAP50_0.82-a855f7?style=flat-square)
![Churn](https://img.shields.io/badge/Churn_classifiers_compared-13-d946ef?style=flat-square)

</div>

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=py,cpp,java,dart" /> ![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat) |
| **ML & Vision** | <img src="https://skillicons.dev/icons?i=sklearn,tensorflow,pytorch,opencv" /> ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) |
| **Big Data** | <img src="https://skillicons.dev/icons?i=kafka,docker" /> ![Hadoop](https://img.shields.io/badge/Hadoop-FFCC00?style=flat&logo=apachehadoop&logoColor=black) ![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white) ![Flink](https://img.shields.io/badge/Flink-E6526F?style=flat&logo=apacheflink&logoColor=white) |
| **Viz & BI** | ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white) |
| **Mobile & Tools** | <img src="https://skillicons.dev/icons?i=flutter,firebase,git,github" /> |

---

## 🚀 Featured Projects

### 🏗️ Smart Vision 360 (Graduation Project, in progress)
**Computer Vision · Team Leader & AI Lead**

AI monitoring for construction sites: a 360° camera captures site visits, and the system checks columns and cracks and reports progress on a web dashboard. I trained YOLO26m-seg to segment concrete columns (mask mAP50 0.82 on 74 test photos of scenes kept out of training) and deployed it as a web demo. I also trained a YOLO11 crack segmentation model and wrote the code that measures column tilt and finds cracks per column.

`YOLO26` `YOLO11` `OpenCV` `PyTorch` `Streamlit` · Team of 5 · [**Live Demo →**](https://smart-vision-360.streamlit.app/) · [**View Repository →**](https://github.com/joseph-emadd/Smart-Vision_360)

---

### 🚕 NYC TaxiGuard
**Big Data · Team Leader**

Real-time taxi demand and anomaly detection pipeline. PySpark cleans 4.09 million trips (191K invalid records removed) and builds a historical demand baseline; Kafka + Flink compute one-minute demand windows and flag unusual trips on a simulated stream of about 10 trips per second; a live Streamlit dashboard shows an interactive taxi-zone map.

`HDFS` `Spark` `Kafka` `Flink` `Streamlit` · [**View Repository →**](https://github.com/joseph-emadd/NYC-Taxi-Big-Data)

---

### ⚽ Football Player & Referee Detection and Tracking
**Computer Vision · Team Leader**

YOLO11s trained on 600 labeled frames (9,939 boxes) to detect players, goalkeepers and referees: validation mAP50 0.87, with every class between 0.86 and 0.88. ByteTrack then follows each detection across a match video.

`YOLO11` `ByteTrack` `PyTorch` `OpenCV` · [**View Repository →**](https://github.com/joseph-emadd/Player-And-Referee-Detection)

---

### 📊 Velora Sales Dashboard
**Data Analysis · Excel**

Interactive dashboard over 8,314 order lines (2021–2024) built with 21 pivot tables, year/month slicers and a US state map. It shows that Furniture brings about a third of sales but under 8% of profit, and that Tables and Bookcases lose money.

`Excel` `Pivot Tables` `Slicers` · [**View Repository →**](https://github.com/joseph-emadd/Sales_Dashboard)

---

### 🏦 Bank Customer Churn & ANN Models
**Machine Learning · Kaggle**

Bank churn: 13 classifiers compared on 10K customers, with SMOTE applied to the training data only. CatBoost performed best (F1 0.63, precision 0.71) on 2,000 held-out customers. ANNs in Keras: heart failure prediction (88% test accuracy) and 3-class student dropout prediction on 76K rows (82%).

`Scikit-learn` `XGBoost` `CatBoost` `TensorFlow/Keras` · [**Churn →**](https://www.kaggle.com/code/josephemadd/churn-modeling-prediction-classification) · [**Heart →**](https://www.kaggle.com/code/josephemadd/heart-failure-prediction-using-ann) · [**Dropout →**](https://www.kaggle.com/code/josephemadd/academic-success-with-ann)

---

## 🧭 Journey

| When | What |
|---|---|
| Dec 2025 – Present | **AI & Data Science Diploma**, Instant Software Solutions |
| Oct 2025 – Present | **Freelance CS Tutor**, undergraduate and postgraduate students |
| Aug – Sep 2026 | **Big Data Intern**, NTI (Spark, Kafka, Flink, Hadoop, Hive), concurrent |
| Aug – Sep 2026 | **Computer Vision Intern**, IT Gate Academy (YOLO, tracking), concurrent |
| Apr – Oct 2024 | **Mobile App Developer Intern**, DEPI (Flutter, Firebase) |

---

## 💬 Ask Me About

Big Data pipelines (Spark, Kafka, Flink) · YOLO detection, segmentation and tracking · comparing ML models on tabular data · Excel dashboards · competitive programming (ICPC community)

---

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=joseph-emadd&color=6366f1&style=flat-square&label=Profile+Views)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
