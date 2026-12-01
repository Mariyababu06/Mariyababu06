<!-- Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=190&section=header&text=Mariya%20Babu&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Data%20Analyst%20%7C%20SQL%20%C2%B7%20Python%20%C2%B7%20Power%20BI%20%C2%B7%20Applied%20ML&descAlignY=58&descSize=17" alt="Mariya Babu banner" />
</p>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=2C9FBF&center=true&vCenter=true&width=640&lines=I+turn+raw+data+into+business+decisions;824K%2B+transactions+%E2%86%92+5%2C878+customer+segments;SQL+pipelines+with+built-in+reconciliation+checks;ML+models+deployed+end-to-end+on+AWS" alt="Typing animation" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mariya-babu-854331257/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://mariya-babu-portfolios.lovable.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-2C5364?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://leetcode.com/u/X25sJQOCq0/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
  <a href="mailto:mariyababuit@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

## 👩‍💻 About

Entry-level **Data Analyst** (B.Tech IT, 2026) based in Hyderabad. I like projects where the data is messy, the question is a real business one, and the result has to be **checked before it is trusted**. That is why my SQL work comes with reconciliation checks and tests, not only charts.

> **Open to:** Data Analyst · BI Analyst · Junior Data Scientist roles · relocation or remote

---

## 📊 Impact at a glance

<table align="center">
  <tr>
    <td align="center"><h2>824K+</h2>transactions analysed</td>
    <td align="center"><h2>5,878</h2>customers segmented</td>
    <td align="center"><h2>0.88</h2>R² on deployed model</td>
    <td align="center"><h2>14</h2>automated reconciliation checks</td>
    <td align="center"><h2>35</h2>tests written across projects</td>
  </tr>
</table>

---

## 🚀 Featured projects

### 1️⃣ Customer Segmentation Pipeline (RFM Analysis)
**Question:** which customers drive revenue, and who should we try to retain?
Cleaned and scored **824K+ transactions (5,878 customers)** with SQL CTEs and window functions, then segmented them with K-Means. Champions, about 20% of customers, generated the majority of revenue, which led to a retention recommendation shown in Power BI and Streamlit.

```mermaid
flowchart LR
    A[Raw transactions<br/>UCI Online Retail II] --> B[(PostgreSQL<br/>cleaning with CTEs)]
    B --> C[RFM scoring view<br/>window functions]
    C --> D[K-Means<br/>segments]
    D --> E[Power BI + DAX]
    D --> F[Streamlit app]
```

`PostgreSQL` `SQL` `Python` `K-Means` `Power BI` `DAX` `Streamlit` `Docker`
🔗 [Repository](https://github.com/Mariyababu06/customer-segmentation-using-rfm-analysis)

---

### 2️⃣ SaaS Revenue Bridge: MRR and ARR Pipeline
**Question:** can the revenue numbers be proven correct, not just calculated?
A SQL layer that de-duplicates input and **rejects bad rows with a recorded reason** (duplicates, bad dates, negative amounts). **14 data-quality and reconciliation checks** must match an independent pandas calculation, and the run fails if any check fails. 14 pytest tests, CI on GitHub Actions.

```mermaid
flowchart LR
    A[Raw billing events<br/>with planted defects] --> B[SQL layer<br/>de-dupe and reject with reason]
    B --> C{14 data-quality and<br/>reconciliation checks}
    C -- pass --> D[MRR / ARR bridge]
    C -- fail --> X[Run stops]
    B -. independent calculation .-> E[pandas check]
    E --> C
```

`SQL` `DuckDB` `Python` `pytest` `GitHub Actions`
🔗 [Repository](https://github.com/Mariyababu06/saas-revenue-bridge-mrr-arr) · *Synthetic data with deliberately planted defects*

---

### 3️⃣ Real-Time Fraud Detection A/B Engine
**Question:** is the new fraud rule actually better, or is the gap just noise?
Compares two fraud rule sets on detection rate, false positives and precision using a **two-proportion z-test, confidence intervals and a chi-square sample-ratio check**. Includes event validation, CI checks and 21 tests.

```mermaid
flowchart LR
    A[PaySim-format events] --> B[Kafka]
    B --> C[Event validation]
    C --> D[(ClickHouse)]
    D --> E[A/B statistics<br/>z-test · CI · SRM check]
    E --> F[Streamlit dashboard]
```

`Python` `Kafka` `ClickHouse` `Streamlit` `pytest`
🔗 [Repository](https://github.com/Mariyababu06/realtime-fraud-ab-engine) · *Synthetic PaySim-format data*

---

### 4️⃣ Student Performance Indicator
**Question:** which model predicts student scores best, and can it run as a live app?
Analysed 1,000+ records, compared **10+ regression models**, tuned hyperparameters and deployed **CatBoost (R² = 0.88)** as a Flask app on AWS Elastic Beanstalk with a CodePipeline CI/CD pipeline.

```mermaid
flowchart LR
    A[Dataset<br/>1,000+ records] --> B[Compare 10+<br/>regression models]
    B --> C[CatBoost<br/>tuned R² 0.88]
    C --> D[Flask app]
    D --> E[AWS Elastic Beanstalk<br/>CodePipeline CI/CD]
```

`Python` `Pandas` `Scikit-learn` `CatBoost` `Flask` `AWS`
🔗 [Repository](https://github.com/Mariyababu06/ML_Project)

---

### 5️⃣ Sales Forecast and KPI Dashboard
Power BI and DAX dashboard tracking sales KPIs and forecasts.
🔗 [Repository](https://github.com/Mariyababu06/Sales-Forecast-KPI-Dashboard)

---

## 🛠️ Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

**Statistics:** A/B testing · z-test · confidence intervals · chi-square · regression · K-Means

---

## 💼 Experience

**Data and Machine Learning Intern** · Shamgar Software Solutions · *Jan 2025 – Apr 2025*
Wrote reusable Python and Pandas scripts to clean and validate 10+ recurring datasets, and converted 5+ manual reports into dashboards.

## 🎓 Education and certifications

B.Tech, Information Technology · KKR & KSR Institute of Technology and Sciences · CGPA 7.19 · 2022–2026

HackerRank SQL (Advanced) · HackerRank Python (Basic) · IBM Data Analysis with Python · IBM AI Fundamentals · DeepLearning.AI and Stanford Online (Unsupervised Learning, Recommenders, Reinforcement Learning)

---

## 📈 GitHub activity

<p align="center">
  <a href="https://github.com/Mariyababu06?tab=followers"><img src="https://img.shields.io/github/followers/Mariyababu06?style=for-the-badge&logo=github&color=2C5364" /></a>
  <a href="https://github.com/Mariyababu06/customer-segmentation-using-rfm-analysis"><img src="https://img.shields.io/github/last-commit/Mariyababu06/customer-segmentation-using-rfm-analysis?style=for-the-badge&label=RFM%20last%20commit&color=2C5364" /></a>
  <a href="https://github.com/Mariyababu06/saas-revenue-bridge-mrr-arr"><img src="https://img.shields.io/github/last-commit/Mariyababu06/saas-revenue-bridge-mrr-arr?style=for-the-badge&label=SaaS%20bridge%20last%20commit&color=2C5364" /></a>
  <a href="https://github.com/Mariyababu06/realtime-fraud-ab-engine"><img src="https://img.shields.io/github/last-commit/Mariyababu06/realtime-fraud-ab-engine?style=for-the-badge&label=Fraud%20engine%20last%20commit&color=2C5364" /></a>
</p>

---

## 🤝 Let's connect

I am looking for a Data Analyst or Junior Data Scientist role where careful, tested analysis matters.
📩 [mariyababuit@gmail.com](mailto:mariyababuit@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/mariya-babu-854331257/) · 🌍 [Portfolio](https://mariya-babu-portfolios.lovable.app/)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,100:0F2027&height=100&section=footer" />
</p>
