# 🎬 Netflix Content Analysis Dashboard (Power BI)

An interactive **Power BI** dashboard that explores the Netflix catalogue: how many movies and TV shows it holds, which genres and countries dominate, how content has grown over the years, how titles are rated on IMDb, and what age certifications they carry.

![Dashboard Preview](dashboard_preview.png)

---

## 📌 Project Overview

| Item | Details |
|------|---------|
| **Tool** | Microsoft Power BI Desktop (data modelling, DAX, visual design) |
| **Titles** | 5,850 (3,744 movies and 2,106 TV shows) |
| **Credits** | 5,135 cast and crew records (actors and directors) |
| **Release years covered** | 1945 – 2022 |
| **Average IMDb rating** | ≈ 6.5 |
| **Report file** | `netflixdashboard.pbix` |

---

## 🎯 Objectives

- Compare the share of **movies vs TV shows** on the platform
- Find the most common **genres** and **production countries**
- Track how many titles were released **each year**
- Analyse **IMDb ratings**, votes and runtime
- Understand the mix of **age certifications** (TV-MA, R, TV-14, PG-13, etc.)
- Let users slice the data by **content type, genre, country and cast/character**

---

## 🗂️ Data Model

| Table | Columns |
|-------|---------|
| `titles` | id, title, type, description, release_year, age_certification, runtime, genres, production_countries, seasons, imdb_id, imdb_score, imdb_votes, tmdb_popularity, tmdb_score |
| `credits` | person_id, id, name, character, role |

The `credits` table links to `titles` through the title `id`. The table also holds the DAX measures used on the dashboard.

---

## 🧮 DAX Measures

```DAX
Total Titles = COUNTROWS(titles)

Total Movies = CALCULATE(COUNTROWS(titles), titles[type] = "MOVIE")

Total TV Shows = CALCULATE(COUNTROWS(titles), titles[type] = "SHOW")

Average IMDb Rating = ROUND(AVERAGE(titles[imdb_score]), 1)

Average Runtime = ROUND(AVERAGE(titles[runtime]), 0)

Total Countries = DISTINCTCOUNT(titles[production_countries])

Latest Release Year = MAX(titles[release_year])

Selected Content =
VAR SelectedType = SELECTEDVALUE(titles[type], "All Content")
RETURN "Showing: " & SelectedType

Dashboard Title = "Netflix Content Analysis Dashboard"
```

---

## 📊 Dashboard Components

**KPI cards**
- Total Titles · Total Movies · Total TV Shows
- Average IMDb Rating
- Total Countries
- Dynamic "Showing: …" label that reacts to filters

**Charts**
- **Movies vs TV Shows**: donut chart
- **Titles by Genre**: column chart and treemap
- **Titles by Production Country**: clustered bar chart
- **Titles by Age Certification**: donut chart
- **Titles by Release Year**: line chart
- **Title details table**: title, release year, runtime, IMDb score and votes

**Slicers**
- Content type
- Genre
- Production country
- Character (cast)

---

## 🔍 Key Insights

- The catalogue is **movie-heavy**: about 64% movies and 36% TV shows.
- **Drama** (about 2,970 titles) and **comedy** (about 2,320) are the most common genres, followed by thriller, action and romance.
- The **United States** leads production with over 2,300 titles, followed by **India**, the **UK**, **Japan** and **France**.
- Content additions **peaked around 2019 – 2021**, with roughly 790 – 840 titles released per year.
- The average IMDb score sits at about **6.5 / 10**.
- **TV-MA** is the most common age certification among rated titles, followed by R, TV-14 and PG-13.

---

## 🛠️ Skills Demonstrated

- Data loading and cleaning in **Power Query**
- Data modelling with related tables
- **DAX** measures (CALCULATE, COUNTROWS, DISTINCTCOUNT, SELECTEDVALUE, variables)
- Dashboard design with KPI cards, slicers and a variety of chart types
- Dynamic titles and labels

---

## 🚀 How to Use

1. Download `netflixdashboard.pbix`
2. Open it in **Power BI Desktop** (free from Microsoft)
3. If prompted, re-point the data source to your local copy of the dataset (**Home → Transform data → Data source settings**)
4. Use the slicers to filter by content type, genre or country

---

## 📁 Repository Structure

```
├── netflixdashboard.pbix
├── dashboard_preview.png
└── README.md
```

---

## 👩‍💻 Author

**Tanmayi Desai**
B.Sc. Information Technology, Mumbai University
Aspiring Data Analyst | Mumbai, India

📫 [LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/)

---

⭐ If you found this project useful, consider giving the repo a star!
