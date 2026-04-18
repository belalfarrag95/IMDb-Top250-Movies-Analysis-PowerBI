# 🎬 IMDb Top 250 Movies — Power BI Dashboard

![Dashboard Overview](2.png)

> An interactive Power BI dashboard analyzing IMDb's Top 250 rated movies — exploring ratings, decades, views, and durations across cinema history from the 1920s to the 2020s.

---

## 📌 Project Overview

This project analyzes IMDb's Top 250 movies dataset (scraped using Python) and visualizes it through an interactive Power BI dashboard — enabling film enthusiasts and analysts to explore the greatest movies ever made by decade, rating, views, and runtime.

| Detail | Info |
|---|---|
| **Tool** | Microsoft Power BI |
| **Data Source** | IMDb Top 250 (Python web scraping) |
| **Movies** | 250 |
| **Rating Range** | 8.00 – 9.30 |
| **Average Rating** | 8.31 |
| **Period Covered** | 1920s – 2020s |

---

## 📊 Dashboard Screenshots

### Full Overview — All 250 Movies
![Full Overview](2.png)
Complete Top 250 picture: **250 movies**, **8.31 avg rating**, **9.30 max** (The Shawshank Redemption), **8.00 min**. The 2000s lead with 47 films, followed by the 2010s with 45. Top 10 rankings visible with views and exact ratings.

---

### Scrolled View — Mid-Rankings (186–197)
![Mid Rankings](3.png)
Films ranked 186–197 including My Neighbor Totoro, Hacksaw Ridge, Blade Runner, and Ratatouille — all rated 8.10. Dataset covers a wide variety of genres and origins.

---

### Filtered — 2000s Decade Only
![2000s Filter](4.png)
The 2000s deep-dive: **47 movies**, **8.31 avg rating**, **9.10 max** (The Dark Knight). Top entries include The Dark Knight, both Lord of the Rings entries, City of God, Spirited Away, and The Pianist.

---

### Filtered — 2020s Decade Only
![2020s Filter](5.png)
The 2020s in the Top 250: **15 movies**, **8.35 avg rating**, **8.70 max** (12th Fail). Includes Oppenheimer, Dune: Part Two, Top Gun: Maverick, Spider-Man: No Way Home, and Demon Slayer (2025).

---

## 💡 Key Insights

- 🏆 **The Shawshank Redemption (1994)** holds the top spot with a **9.30 rating** and **3.1M views**
- 🎥 **The 2000s** produced the most Top 250 films — **47 movies** including The Dark Knight (9.10)
- 📅 **The 2020s** are already representing with **15 films** and the highest average rating decade (**8.35**)
- 👁️ **The Dark Knight** and **The Shawshank Redemption** both have **3.1M views** — the most-viewed films in the list
- 🕰️ **The 1920s–1930s** contribute only **6 films each** but remain culturally significant
- 🌍 The list includes international films: City of God (Brazil), Spirited Away (Japan), 12th Fail & Jai Bhim (India)
- ⏱️ Longest film in the list: The Godfather Part II at **3h 22m**

---

## 🛠️ Tools & Techniques

- **Python** — Web scraping IMDb Top 250 data (BeautifulSoup / Requests)
- **Microsoft Power BI** — Interactive dashboard with cross-filtering
- **DAX** — Calculated measures for ratings averages, decade grouping, and KPIs
- **Visualizations** — Bar chart (decades), Pie charts (top/bottom decades), Ranked table with ratings
- **Filters** — Decade cross-filtering via bar chart clicks

---

## 📁 Files in This Repo

| File | Description |
|---|---|
| `IMDB_Top_250.pbix` | Full Power BI report file |
| `1.png` | IMDb logo |
| `2.png` | Full dashboard — all 250 movies |
| `3.png` | Scrolled view — rankings 186–197 |
| `4.png` | Filtered — 2000s decade |
| `5.png` | Filtered — 2020s decade |

---

## 🚀 How to Use

1. Download `IMDB_Top_250.pbix`
2. Open in **Microsoft Power BI Desktop** (free download from Microsoft)
3. Click on any **decade bar** in the left chart to filter the entire dashboard
4. Scroll through the **ranked movie table** on the right to explore all 250 films
5. KPI cards update dynamically based on selected decade

---

## 👤 Author

**Belal Farrag** — Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/belal-farrag-b976b01a4/)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat&logo=github)](https://github.com/belalfarrag95)
