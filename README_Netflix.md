# 🎬 Netflix Content Strategy Analysis
## Content Library Intelligence — Trends, Genres & Global Reach

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557c) ![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-4C72B0) ![No ML Required](https://img.shields.io/badge/Focus-EDA_%26_Storytelling-E50914)

---

> *With over 220 million subscribers globally, Netflix's content decisions are not made by gut instinct — they are driven by data. This project analyses Netflix's full content library to decode the platform's content strategy, uncover global production patterns, identify audience targeting signals, and reveal how the platform's catalogue has evolved over time.*

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Analysis Sections](#-analysis-sections)
- [Key Findings](#-key-findings)
- [Tools & Libraries](#-tools--libraries)
- [How to Run](#-how-to-run)

---

## 🎯 Overview

Netflix's content catalogue is one of the most studied in the entertainment industry — and for good reason. Every title added, every genre expanded, every country invested in tells a story about the platform's strategic priorities. This project applies data analytics to decode that strategy from the outside in, using the full library of 8,807 Movies and TV Shows to answer the questions that matter to media analysts, content strategists, and entertainment investors.

**What this analysis uncovers:**
- How the **ratio of Movies to TV Shows** has shifted over time and what it signals about content strategy
- Which **countries and regions** are driving international content growth
- How **audience targeting** (ratings, genres) has evolved as Netflix expanded from US-centric to global
- What the **genre landscape** looks like across both content types and how it has grown
- Which **directors and cast members** appear most frequently across the catalogue

The result is a comprehensive **content intelligence brief** that mirrors the kind of analysis produced by media industry research teams, streaming consultancies, and entertainment analytics platforms.

---

## 📊 Dataset

| Attribute | Details |
|-----------|---------|
| **Source** | [Netflix Movies and TV Shows — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **Records** | 8,807 titles |
| **Features** | 12 columns |
| **Content Types** | 6,131 Movies · 2,676 TV Shows |
| **Countries** | 748 unique production countries |
| **Release Years** | 1925 – 2021 |
| **Key Features** | Title · Type · Director · Cast · Country · Date Added · Release Year · Rating · Duration · Genre(s) · Description |

---

## 🗂️ Project Structure

```
netflix-content-analysis/
│
├── netflix_content_analysis.ipynb      # Fully executed analysis notebook
├── netflix_titles.csv                  # Netflix content library dataset
│
├── charts/
│   ├── content_overview.png            # Library overview & content trends
│   ├── genre_analysis.png              # Genre & category deep-dive
│   ├── global_content.png              # Country & global strategy
│   └── strategy_deepdive.png          # Content strategy dashboard
│
└── README.md
```

---

## 🔍 Analysis Sections

### 1️⃣ Content Library Overview
Movies vs TV Shows split, annual content addition trend by type, top 15 content-producing countries, full rating distribution, month-by-month content addition patterns, and release year distribution showing the concentration of recent content.

### 2️⃣ Genre & Category Analysis
Top 20 genres across the full catalogue, genre split comparing Movies vs TV Shows side by side, top 5 genre growth trajectories over time, movie duration distribution, TV show season count breakdown, and a rating × content type heatmap revealing audience targeting strategy.

### 3️⃣ Global Content Strategy
Top 20 content-producing countries, US vs International content addition trend over time, Movies vs TV Shows by top 10 countries, the 15 most prolific directors on the platform, the gap between release year and Netflix addition, and quarterly content addition growth during the originals era (2015–2021).

### 4️⃣ Content Strategy Deep-Dive
Rating evolution since 2015 (tracking the shift toward mature content), average movie duration by country, quarterly content addition stacked bar chart, audience target mix (Mature/Teen/Family) as a percentage over time, top 15 most-appearing cast members, and a country × content type heatmap for the top 15 producing nations.

---

## 💡 Key Findings

### 🎬 Netflix is a Movie Platform First — But Shifting
> **69.6% of Netflix's catalogue is Movies** — but TV Show additions have grown faster since 2018, reflecting the platform's strategic pivot toward serialised content that drives daily engagement and reduces monthly churn.

### 🌍 International Content is Netflix's Growth Engine
The United States accounts for nearly 3,000 titles — more than the next 10 countries combined. But since 2016, international content from India, South Korea, Japan, Spain, and the UK has grown dramatically, driven by the breakout global success of titles like *Money Heist*, *Squid Game*, and *Sacred Games*. **International originals are now a core retention tool in local markets and a surprise crossover hit driver globally.**

### 🔞 Netflix Targets Adults — Deliberately
TV-MA and TV-14 ratings account for over **60% of all content** on the platform. This is a deliberate differentiation strategy from family-focused competitors like Disney+. The share of mature-rated content has grown consistently since 2015, suggesting Netflix is doubling down on the adult audience rather than competing for family subscribers.

### 📅 January is the Biggest Content Month
More titles are added to Netflix in January than any other month — reflecting post-holiday catalogue refreshes, new season premieres, and award season positioning. December is the second busiest, aligned with holiday binge-viewing demand.

### 🎭 Dramas and Comedies Dominate — International TV is Rising Fast
The top genres across the full catalogue are International Movies, Dramas, and Comedies. Notably, **International TV Shows** have grown to become one of the fastest-rising categories, confirming that non-English content is no longer a niche offering but a core strategic pillar.

### 📺 Most TV Shows Have Only 1 Season
The overwhelming majority of TV Shows on Netflix have just one season. This reflects the platform's strong preference for **limited series and anthology formats** — which reduce production cost, limit commitment risk, and give the platform the ability to tell complete stories without multi-year production cycles.

### ⏱️ The Average Film Arrives on Netflix 2 Years After Release
The median gap between a film's theatrical release and its appearance on Netflix is approximately 2 years — a mix of near-new acquisitions through studio deals and legacy catalogue licensing. This pattern has shortened as Netflix has invested more in day-and-date or near-day-and-date releases for its originals.

### 📈 Content Additions Peaked in 2019–2020
Netflix reached peak annual content addition volume in 2019–2020, before the COVID-19 pandemic disrupted production globally. The slowdown in 2021 additions reflects both production delays and a strategic shift toward quality over volume.

---

## 🛠️ Tools & Libraries

| Library | Application |
|---------|------------|
| **Pandas** | Data loading, cleaning, date parsing, genre exploding, feature engineering |
| **NumPy** | Numerical computations and array operations |
| **Matplotlib** | Multi-panel dashboards, time series plots, bar charts, pie charts, area charts (24+ visualisations) |
| **Seaborn** | Heatmaps and statistical visualisations |
| **Collections.Counter** | Efficient genre and cast frequency counting across multi-value fields |

---

## ▶️ How to Run

1. Clone the repository and navigate to the project folder
2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn
```
3. Place `netflix_titles.csv` in the same directory as the notebook
4. Open and run the notebook:
```bash
jupyter notebook netflix_content_analysis.ipynb
```

> ✅ All cells are pre-executed with embedded outputs. No re-running required.

---

*Part of a 16-project data analytics portfolio spanning HR analytics, financial forecasting, NLP, e-commerce, supply chain intelligence, public health, real estate prediction, credit risk modelling, aviation operations, and media analytics.*
