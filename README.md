# 🎬 Netflix Content \& Streaming Strategy Analytics

!\[Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python\&logoColor=white)
!\[Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas\&logoColor=white)
!\[Excel](https://img.shields.io/badge/Excel-QA%20Validation-217346?logo=microsoftexcel\&logoColor=white)
!\[Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi\&logoColor=black)

## 📌 Project Overview \& Business Problem

Streaming platforms face rising content production costs and intense subscriber competition. To guide future content commissioning and licensing decisions, this end-to-end project analyzes **8,807 titles** across the global Netflix catalog (`netflix\_titles.csv`) to answer **10 core business questions** covering catalog composition, regional production strengths, genre concentration, release-to-acquisition lag, and runtime optimization.

## 📊 Dashboard Preview

### Page 1: Executive Catalog Overview

!\[Executive Catalog Overview](dashboard/screenshots/page1\_executive\_overview.png)
*(Replace the path above with your exported screenshot of Page 1)*

### Page 2: Content Strategy \& Deep Dive

!\[Content Strategy \& Deep Dive](dashboard/screenshots/page2\_content\_strategy.png)
*(Replace the path above with your exported screenshot of Page 2)*

\---

## 📂 Repository Structure

```text
netflix-analytics/
├── data/
│   ├── netflix\_titles.csv          # Raw Kaggle dataset (8,807 records)
│   ├── netflix\_cleaned.csv         # Cleaned main fact table (8,797 records)
│   ├── bridge\_genres.csv           # Exploded many-to-many genre dimension
│   ├── bridge\_countries.csv        # Exploded many-to-many country dimension
│   └── bridge\_directors.csv        # Exploded many-to-many director dimension
├── notebooks/
│   └── 01\_cleaning\_and\_eda.ipynb   # Python cleaning, bridge table generation \& EDA
├── dashboard/
│   ├── netflix\_strategy.pbix       # Two-page interactive Power BI report
│   └── screenshots/                # High-resolution dashboard exports
└── README.md
```

\---

## 🛠️ Tech Stack \& Methodology

1. **Data Cleaning \& Transformation (`Python` / `Pandas`):**

   * Imputed missing metadata (`director`, `cast`, `country`, `rating`) and removed 10 records missing `date\_added` to ensure accurate time-series analysis.
   * Parsed `date\_added` into `year\_added`, `month\_added`, and computed `added\_lag\_years` (`year\_added - release\_year`).
   * Split `duration` into numeric `movie\_minutes` and `tv\_seasons` features.
   * Normalized comma-separated multi-value columns (`listed\_in`, `country`, `director`) into three bridge tables (`bridge\_genres`, `bridge\_countries`, `bridge\_directors`) to prevent double-counting in BI aggregations.
2. **Quality Assurance (`Microsoft Excel`):**

   * Cross-checked aggregated catalog splits, yearly addition counts, and average runtimes using Pivot Tables prior to BI modeling.
3. **Data Modeling \& Visualization (`Power BI` / `DAX`):**

   * Built a **Star Schema** linking `netflix\_cleaned\[show\_id]` (`1:\*` bi-directional cross-filter) to the three bridge tables.
   * Engineered custom DAX measures (`Total Titles`, `Movies Count`, `TV Shows Count`, `% Movies`, `% TV Shows`, `Avg Movie Duration (Min)`, `Top Producing Country`, and `Primary Genre`) alongside dynamic 15-minute duration bins and season-count cohorts.

\---

## 🔍 Key Analytical Findings (10 Business Questions Answered)

1. **Catalog Split (Movies vs. TV Shows):** Movies account for **\~70%** (\~6,126 titles) of the catalog, while TV Shows make up **\~30%** (\~2,671 titles).
2. **Dominant Category Growth:** While Movies dominate overall volume, TV Show additions grew at a faster rate between 2016 and 2020 as Netflix pivoted toward episodic retention.
3. **Top Content-Producing Countries:** The **United States** leads by a wide margin, followed by **India**, the **United Kingdom**, **Japan**, and **South Korea**.
4. **Most Popular Genres:** *International Movies*, *Dramas*, and *Comedies* represent the highest-volume genres across the catalog.
5. **Catalog Expansion Trends:** Content additions accelerated sharply from **2016 to 2019** (peaking in 2019 with over 2,000 titles added), followed by a plateau in 2020–2021 due to pandemic production slowdowns and increased competition from rival streaming services.
6. **Peak Release vs. Addition Years:** Most catalog titles were released between **2017 and 2020**, with third-party licensed movies showing a multi-year acquisition lag compared to day-and-date Netflix Originals.
7. **Movie Duration Distribution:** Feature film runtimes follow a normal distribution centered between **90 and 115 minutes** (mean \~99.6 minutes), with sharp drop-offs past 130 minutes.
8. **Regional Production Specialization:** Production mix varies sharply by market—**India** skews heavily toward feature films, whereas **South Korea** and **Japan** specialize predominantly in TV series and anime.
9. **Most Prolific Directors:** **Rajiv Chilaka**, **Raúl Campos \& Jan Suter**, and **Marcus Raboy** lead the catalog in total title volume.
10. **TV Show Season Retention:** Approximately **67% of TV shows** have only **1 season**, reflecting a heavy concentration of limited series and single-season cancellations.

\---

## 💡 Strategic Business Recommendations

|Data Insight|Strategic Recommendation|Expected Business Impact|
|-|-|-|
|**Rapid growth in non-US viewership \& international tags**|Expand **"Local-for-Local" original productions** in high-growth hubs (South Korea, India, UK, Spain, Latin America).|Drives domestic subscriber acquisition while creating globally scalable crossover hits.|
|**67% of TV shows last only 1 season; Movies represent 70% of volume**|Shift budget from mid-tier standalone films toward **tightly plotted limited series and multi-season franchises**.|Extends subscriber engagement windows and lowers monthly churn.|
|**`TV-MA` \& `TV-14` dramas/thrillers dominate catalog engagement**|Concentrate original commissioning on **adult crime dramas, thrillers, and true-crime documentaries**, using third-party licensing for family/kids gaps.|Optimizes original production ROI on core audience demographics.|
|**Movie runtimes cluster tightly around 90–115 minutes**|Enforce a **90–115 minute runtime benchmark** for commissioned feature films.|Controls post-production costs and maximizes viewer completion rates.|

\---

## 🚀 How to Run This Project

1. Clone this repository and download `netflix\_titles.csv` from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) into `data/`:

```bash
   git clone https://github.com/ZohraFathima0603/netflix-analytics.git
   ```

2. Run `notebooks/01\_cleaning\_and\_eda.ipynb` to generate `netflix\_cleaned.csv` and the three `bridge\_\*.csv` files inside `data/`.
3. Open `dashboard/netflix\_strategy.pbix` in **Power BI Desktop** and click **Refresh** to load the generated datasets and explore the interactive visuals.

