![David Munuo • Data Scientist, Developer and Founder • MastermindNetm](./banner.svg)

## Hey there 👋 I'm David Munuo

I'm a **Data Scientist and Full-Stack Developer** building tools for Tanzanian businesses. I use machine learning to flag unusual mobile money transactions and forecast daily revenue.

- 🎓 Third-year Data Science student at **EASTC** · Former ICT intern at **TMDA**
- 🌍 Based in Dar es Salaam, Tanzania
- 🚀 Founder of **PharmaSight POS** and **ChuoNest**
- 🖥️ Explore my [M.U.N.U.O portfolio](https://munuo-platform.safemural1.chatgpt.site)
- 🤝 Open to freelance work and collaborations in data science and web development

### Skills

<img src="https://skillicons.dev/icons?i=python,r,sklearn,postgres,mysql,git,docker,linux,fastapi,js,ts,react,nextjs,tailwind" height="36" alt="Python, R, scikit-learn, PostgreSQL, MySQL, Git, Docker, Linux, FastAPI, JavaScript, TypeScript, React, Next.js and Tailwind CSS">

![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

### Socials

[![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/davies-munuo/) [![GitHub](https://skillicons.dev/icons?i=github)](https://github.com/davies-tz)

### Live Projects

[![PharmaSight POS](https://img.shields.io/badge/PharmaSight_POS-172434?style=for-the-badge&logo=googlechrome&logoColor=CCFF00)](https://pharmac.kesug.com/index.php?r=site%2Findex#home)
[![ChuoNest](https://img.shields.io/badge/ChuoNest-172434?style=for-the-badge&logo=googlechrome&logoColor=CCFF00)](https://chuonest-demo-6m3u.onrender.com/sw)
[![Real Estate](https://img.shields.io/badge/Real_Estate-172434?style=for-the-badge&logo=googlechrome&logoColor=CCFF00)](https://mastermind-real-estate.onrender.com)
[![KILIFAIR](https://img.shields.io/badge/KILIFAIR-172434?style=for-the-badge&logo=googlechrome&logoColor=CCFF00)](https://kilifair-2026-navigator.vercel.app/)

**Data science** · [Fraud detection](https://github.com/davies-tz/MOBILE_MONEY_FRAUD_DETECTION_SYSTEM) · [Revenue forecasting](https://github.com/davies-tz/TANZANIA-MOBILE-MONEY-REVENUE-FORECASTING-SYSTEMs)  
**Business systems** · [Church ERP](https://github.com/davies-tz/Church-ERP) · [Microfinance](https://github.com/davies-tz/Microfonance)

<details>
<summary>🧪 Mobile money fraud scoring · Python example</summary>

A customer withdraws TZS 4,850,000 at 2 a.m. and leaves TZS 50,000 in the account. This example uses a simulated risk score.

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

### My GitHub Stats

<img src="https://github-readme-stats.vercel.app/api?username=davies-tz&show_icons=true&theme=tokyonight" alt="David's GitHub stats" height="165" /> <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=davies-tz&layout=compact&theme=tokyonight" alt="Top Languages" height="165" />

[View contribution history ↓](https://github.com/davies-tz#js-contribution-activity-description)
