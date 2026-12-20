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

### Dev & Business Intelligence Projects

<img src="./projects-frame.svg" alt="PharmaSight POS, ChuoNest, Real Estate, KILIFAIR, Microfinance and Church ERP" width="100%" />

<p align="center">
<a href="https://pharmac.kesug.com/index.php?r=site%2Findex#home">🌐 PharmaSight POS</a> &nbsp;·&nbsp;
<a href="https://chuonest-demo-6m3u.onrender.com/sw">🌐 ChuoNest</a> &nbsp;·&nbsp;
<a href="https://mastermind-real-estate.onrender.com/">🌐 Real Estate</a> &nbsp;·&nbsp;
<a href="https://kilifair-2026-navigator.vercel.app/">🌐 KILIFAIR</a> &nbsp;·&nbsp;
<a href="https://github.com/davies-tz/Microfonance">🌐 Microfinance</a> &nbsp;·&nbsp;
<a href="https://github.com/davies-tz/Church-ERP">🌐 Church ERP</a>
</p>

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

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=davies-tz&show_icons=true&theme=tokyonight&hide_border=true&bg_color=161b22&title_color=00b4d8&icon_color=00b4d8&ring_color=00b4d8&text_color=e6edf3" width="85%" alt="David's GitHub Stats" />
</p>

<br />

<p align="center">
  <img src="https://streak-stats.demolab.com?user=davies-tz&theme=tokyonight&hide_border=true&background=161b22&ring=00b4d8&fire=00b4d8&currStreakLabel=00b4d8&sideNums=e6edf3&currStreakNum=e6edf3&dates=8b949e" width="85%" alt="David's GitHub Streak" />
</p>

<br />

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=davies-tz&layout=compact&theme=tokyonight&hide_border=true&bg_color=161b22&title_color=00b4d8&text_color=e6edf3" width="85%" alt="Top Languages" />
</p>

<br />

### GitHub Commits Graph

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=davies-tz&bg_color=161b22&color=00b4d8&line=00b4d8&point=e6edf3&area=true&hide_border=true&radius=8" width="95%" alt="GitHub Commits Graph" />
</p>
