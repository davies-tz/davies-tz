![David Munuo • Data Scientist, Developer and Founder • MastermindNetm](./banner.svg)

## Hey there 👋 I'm David Munuo

I'm a **Data Scientist and Full-Stack Developer** based in Dar es Salaam, Tanzania. I build machine learning models and turn their predictions into dashboards and web apps people can use.

- 🎓 Third-year Data Science student at **EASTC**
- 🚀 Founder of **PharmaSight POS** and **ChuoNest**
- 📊 Focused on fraud detection, revenue forecasting and business analytics
- 💻 Former ICT intern at **TMDA**
- 🤝 Open to freelance work and collaborations in **Python, machine learning, FastAPI and Next.js**
- ⚡ What keeps me up at night? Turning raw data into tools for Tanzanian businesses.

### Skills

![Python, R, scikit-learn, PostgreSQL, MySQL, Git, Docker, Linux, FastAPI, JavaScript, TypeScript, React, Next.js and Tailwind CSS](https://skillicons.dev/icons?i=python,r,sklearn,postgres,mysql,git,docker,linux,fastapi,js,ts,react,nextjs,tailwind)

![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

### Data Science Projects

- 📊 **[Mobile Money Fraud Detection](https://github.com/davies-tz/MOBILE_MONEY_FRAUD_DETECTION_SYSTEM)** — A Streamlit dashboard flags risky transactions and explains the factors behind each score.
- 📈 **[Tanzania Mobile Money Revenue Forecasting](https://github.com/davies-tz/TANZANIA-MOBILE-MONEY-REVENUE-FORECASTING-SYSTEMs)** — I compare linear regression and decision trees using MAE, MSE and R² to evaluate daily revenue forecasts.

### Socials

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/davies-tz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/davies-munuo/)

### My GitHub Stats

<img src="https://github-readme-stats.vercel.app/api?username=davies-tz&show_icons=true&theme=tokyonight" alt="David's GitHub stats" height="165" /> <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=davies-tz&layout=compact&theme=tokyonight" alt="Top Languages" height="165" />

### GitHub Commits Graph

[![GitHub activity graph](https://github-readme-activity-graph.vercel.app/graph?username=davies-tz&theme=tokyo-night)](https://github.com/davies-tz)

### 🧪 Mobile Money Fraud Scorer

A customer withdraws **TZS 4,850,000** at 2 a.m., leaving just **TZS 50,000**. What would trigger a review?

<details>
<summary>View the Python example and simulated result</summary>

This illustrative example uses a fictional transaction and a simulated score. The README does not run a live model.

```python
from fraud_model import RiskScorer

model = RiskScorer.load("mobile_money_xgb_v2.pkl")
tx = {
    "type": "CASH_OUT",
    "amount_tzs": 4_850_000,
    "time_hour": 2,
    "old_balance": 4_900_000,
    "new_balance": 50_000,
}
print(model.predict(tx))
```

```json
{
  "risk_score": 0.94,
  "status": "HIGH RISK — FLAGGED FOR REVIEW",
  "top_drivers": [
    "99.0% of the balance withdrawn (+0.48)",
    "Off-peak transaction at 02:00 (+0.29)",
    "Amount exceeds 3.2 times the assumed 30-day average (+0.17)"
  ]
}
```

</details>

### 🚀 Featured Products & Platforms

| Platform | What it does | Status / Stack | Link |
| :--- | :--- | :--- | :--- |
| **PharmaSight POS** | Pharmacy sales and inventory management with barcode scanning, drug search and English/Swahili support. | Live · PHP · MySQL | [Visit site](https://pharmac.kesug.com/index.php?r=site%2Findex#home) |
| **ChuoNest** | Connects Tanzanian university students with campus sellers and services. *Usipoteze muda mtaani. Kila kitu kipo hapa.* | Active · Full-stack | — |
| **MASTERMIND Real Estate** | Tracks property listings, rental requests and sales with role-based access and Excel reports. | Active · Full-stack | — |
| **KILIFAIR Navigator** | Helps visitors find exhibitors, navigate venues and explore event schedules. | Active · Web app | — |
| **Church-ERP** | Manages church membership, administration and financial records. | Active · ERP | [GitHub](https://github.com/davies-tz/Church-ERP) |
| **Microfinance System** | Tracks loans, clients and microfinance operations. | Active · FinTech | [GitHub](https://github.com/davies-tz/Microfonance) |
