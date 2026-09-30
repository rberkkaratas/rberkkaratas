<div align="center">

# R. Berk Karataş

**Football Analytics × Software Engineering**

I turn match event data into scouting and recruitment tools, and ship them as real products.

<a href="https://linkedin.com/in/rberkkaratas"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:rberkkaratas@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://seria-chance-creators.streamlit.app/"><img src="https://img.shields.io/badge/SquadLens-Live_App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="SquadLens live app" /></a>
<a href="https://public.tableau.com/app/profile/berk.karatas/viz/rsfbref_tableau_v1/DashboardV1"><img src="https://img.shields.io/badge/Tableau-Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau dashboard" /></a>

</div>

---

## ⚽ What I do

- **Scouting & recruitment analytics:** per-90 metrics, position-group percentiles and role scores built from WhoScored, FBref, StatsBomb and Transfermarkt data.
- **Data pipelines:** scraping → parsing → clean, analysis-ready tables that can be re-run every season.
- **Visualisation:** radars, percentile profiles and interactive dashboards (mplsoccer, Streamlit, Tableau).
- **Product engineering:** I also build production web and mobile products in TypeScript, so analysis doesn't stay in a notebook.

## 📌 Featured projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| **[SquadLens](https://github.com/rberkkaratas/seria-chance-creators)** · [live](https://seria-chance-creators.streamlit.app/) | Player & team scouting across **10 European leagues (2025/26)**. WhoScored events → per-90 metrics → sample-adjusted percentiles → role scores for 20+ tactical roles, enriched with ClubElo league strength and Transfermarkt. | `Python` `SeleniumBase` `pandas` `Streamlit` |
| **[Recruitment Support](https://github.com/rberkkaratas/recruitment-support)** · [dashboard](https://public.tableau.com/app/profile/berk.karatas/viz/rsfbref_tableau_v1/DashboardV1) | FBref recruitment pipeline: role-based scoring, ranked shortlists, comparable-player search and Tableau-ready data marts. Tested and packaged. | `soccerdata` `scikit-learn` `Typer` `Tableau` |
| **[FM24 Squad Intelligence Hub](https://github.com/rberkkaratas/FM24-Squad-Intelligence-Hub)** | Parses Football Manager 24 exports into player-season tables with role scores, percentiles and a Streamlit squad hub (Serie A). | `pandas` `scikit-learn` `Streamlit` |
| **[Transfermarkt Pipeline](https://github.com/rberkkaratas/Web-Scraping-Data-Parsing-Pipeline)** | Acquire → parse → normalise pipeline turning raw Transfermarkt data into a clean Serie A player table (market values, contracts, positions) plus EDA. | `ScraperFC` `pandas` `pyarrow` |
| **[Player Radar Builder](https://github.com/rberkkaratas/Player-Radar-Profile-Builder)** | Multi-season per-90 radars against positional peers, plus an auto-generated written scouting summary. | `mplsoccer` `soccerdata` |
| **[League Season Explorer](https://github.com/rberkkaratas/League-Season-Explorer)** | Clean FBref dataset and EDA for a league season: points race, xG vs points, goals for/against. | `soccerdata` `pandas` `seaborn` |

## 🛠 Toolkit

| | |
| :--- | :--- |
| **Analytics** | `Python` `pandas` `NumPy` `scikit-learn` `Jupyter` |
| **Football data** | `WhoScored` `FBref / soccerdata` `StatsBomb / statsbombpy` `Transfermarkt` `ClubElo` |
| **Visualisation** | `mplsoccer` `Matplotlib` `Plotly` `Streamlit` `Tableau` |
| **Engineering** | `TypeScript` `NestJS` `Angular` `Vue` `Supabase` `PostgreSQL` `Docker` |

## 🌍 Open source

Currently working my way into the open-source football analytics ecosystem, starting with **[kloppy](https://github.com/PySport/kloppy)** and **[soccerdata](https://github.com/probberechts/soccerdata)**, the libraries my own pipelines rely on.
