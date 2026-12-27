# 🏅 Olympic Insights Using Data Analytics (Power BI)

An interactive **6-page Power BI navigational dashboard** and executive presentation analyzing **126+ years of Olympic Games history (1896–2022)** across 6 relational datasets. Built to help the International Olympic Committee (IOC) evaluate global medal dynamics, country efficiency, host-nation advantage, event expansion, and progress toward gender parity.

---

## 📊 Key Metrics at a Glance

| Metric | Value |
| :--- | :--- |
| **Total Medals Awarded** | 20,654 |
| **Participating Countries** | 231 (154 medal-winning) |
| **Unique Athletes Analyzed** | 155,867 (20.3% medal win rate) |
| **Total Events & Sports** | 7,394 Events across 112 Sports |
| **Host vs. Non-Host Avg. Medals** | 41.98 (Host) vs. 10.5 (Non-Host) |
| **2020 Female Participation** | 47.8% (5,539 Female vs. 6,040 Male) |

---

## 🛠️ Tech Stack & Methodology

* **Data Cleaning & Transformation (Power Query):** Integrated 6 CSV datasets (`Olympics_Country`, `Olympics_Games`, `Olympic_Athlete_Bio`, `Olympic_Athlete_Event_Results`, `Olympic_Games_Medal_Tally`, `Olympic_Results`), filtered out cancelled war-year Games, standardized data types, and engineered `Age at Games`, `Age Group`, and `Is Host` columns.
* **Data Modeling:** Designed a **Star Schema** with 6 active relationships separating dimension tables (Country, Games, Athlete Bio) from fact tables (Medal Tally, Event Results, Results).
* **DAX Engine:** Built **16+ custom DAX measures** organized in a dedicated `_Measures` table, including `Medal Efficiency (Per 100 Athletes)`, `New Events Added` (using `EXCEPT` logic), `Avg Medals (Host vs. Non-Host)`, and `Olympic Appearances`.
* **Dashboard UX:** Implemented a global **Page Navigator**, interactive Year/Country/Sport/Gender slicers, and one-click **Clear All Slicers** buttons across all 6 pages.

---

## 🖼️ Dashboard Pages

### 1. Global Medal Overview
![Global Medal Overview](images/page_1_global_overview.png)
*Tracks all-time medal growth, geographic distribution, top 10 countries, and year-wise event counts.*

### 2. Country Insights
![Country Insights](images/page_2_country_insights.png)
*Interactive country report card comparing medal efficiency (13.25 global benchmark), Gold/Silver/Bronze split, and Team (65.76%) vs. Individual (34.24%) medals.*

### 3. Athlete Spotlight
![Athlete Spotlight](images/page_3_athlete_spotlight.png)
*Highlights medal scarcity (20.3% win rate), all-time legends (Michael Phelps – 28, Larisa Latynina – 18, Marit Bjørgen – 15), career longevity (Ian Millar – 10 Games), and peak winning age (22–26).*

### 4. Sport & Event Analysis
![Sport & Event Analysis](images/page_4_sport_event_analysis.png)
*Breaks down 112 sports, country dominance (USA leads with 6.3K athlete medals), and waves of newly added events.*

### 5. Host Country Analysis
![Host Country Analysis](images/page_5_host_country_analysis.png)
*Quantifies the 4x "Home-Field Advantage" across 59 hosted Games and tracks hosted event volume.*

### 6. Gender & Demographics
![Gender & Demographics](images/page_6_gender_demographics.png)
*Visualizes female participation surging to 47.8% in 2020, athlete age cohorts (20–25 leads with 86K participants), and the 11-to-73 age span of medal winners.*

---

## 💡 Key Insights & Strategic Recommendations

1. **Support Non-Medaling Nations:** 78 of 231 participating countries have never won a medal. Targeted IOC Solidarity grants in high-efficiency individual sports can broaden global podium representation.
2. **Convert Host Momentum into Legacy:** Hosting delivers a **4x medal multiplier** (41.98 vs. 10.5 avg. medals). Tying host contracts to post-Games youth academies sustains long-term talent pipelines.
3. **Close the Final 2.2% Gender Gap:** Prioritize mixed-gender and women's quota parity in newly added sports to reach a permanent 50/50 split.
4. **Support Peak-Age Athletes:** With medal wins peaking at ages 22–26 and average participant age stabilizing at 26–27, dual-career and sports science support for the 20–30 cohort maximizes athlete longevity.

---

## 📂 Project Files

* `Olympic_Insights_Dashboard.pbix` — Interactive Power BI Desktop file
* `Olympic_Insights_Presentation.pptx` — 10-slide executive presentation
```[span_0](start_span)[span_0](end_span)
