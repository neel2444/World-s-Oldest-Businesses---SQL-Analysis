# 🏛️ World's Oldest Businesses — SQL Analysis

> *Which businesses have survived for centuries — and why?*  
> An end-to-end Exploratory Data Analysis using SQL across 163 countries and 1,441 years of business history.

---

## 📌 Project Overview

This project analyses a dataset of the **world's oldest surviving businesses** — one per country — to uncover patterns in longevity across industries, continents, and founding eras.

The analysis is performed entirely in **SQL**, joining 3 relational tables to answer real analytical questions, and the findings are presented as a professional **PowerPoint deck** designed for stakeholder storytelling.

---

## 🎯 Key Questions Answered

- Which business has survived the longest, and how?
- What industries produce the most long-lasting businesses?
- Which continents have the oldest business traditions?
- How did the Industrial Revolution change business formation globally?
- What is the "survival formula" shared by century-old companies?

---

## 📂 Repository Structure

```
World-s-Oldest-Businesses---SQL-Analysis/
│
├── businesses.csv                   # 163 rows — business name, year founded, category & country codes
├── categories.csv                   # 19 industry categories with codes
├── countries.csv                    # Country names + continent mapping
│
├── worlds_oldest_businesses.sql     # Full SQL analysis — 8 sections, 30+ queries
└── worlds_oldest_businesses.pptx    # Professional 10-slide EDA presentation
```

---

## 🗃️ Dataset Schema

```
businesses          categories          countries
──────────────      ──────────────      ──────────────────
business            category_code (PK)  country_code (PK)
year_founded        category            country
category_code  ──►                      continent
country_code   ──────────────────────►
```

**163 businesses · 163 countries · 19 industries · 6 continents · Oldest: 578 AD**

---

## 🛠️ SQL Skills Demonstrated

| Skill | Used In |
|---|---|
| `SELECT`, `FROM`, `WHERE` | All sections |
| `ORDER BY`, `LIMIT` | Top 10 oldest businesses |
| `JOIN` (multi-table) | Enriching businesses with country + category |
| `GROUP BY`, `HAVING` | Industry & continent aggregations |
| `COUNT()`, `AVG()`, `ROUND()` | Summary statistics |
| `BETWEEN` | Filtering by founding era (e.g. 1000–1499) |
| `IN` | Multi-category filtering |
| `DISTINCT` | Unique country/category counts |
| `Subqueries` | Oldest per continent, above-average countries |
| `LIKE` | Searching brewery/distillery categories |
| `CASE WHEN` | Era bucketing (Ancient → Modern) |

---

## 📊 Key Findings

### 🏦 Banking & Finance Dominates
37 businesses (23% of the dataset) are in Banking & Finance — more than any other industry. Financial institutions benefit from regulatory protection, national trust, and capital compounding across centuries.

### 🍺 Brewing is Ancient
22 Distillers, Vintners & Breweries survive in the dataset. Brewing has deep cultural roots — Affligem Brewery (Belgium, 1074 AD) and Staffelter Hof Winery (Germany, 862 AD) both have monastic origins.

### 🌍 Africa Leads by Count, Europe Leads by Age
Africa has the most oldest businesses (50) — but most were founded post-1960 as state-owned enterprises after independence. Europe's 42 businesses have a far older average founding year (~1650 AD).

### 🏯 The World's Oldest Business
**Kongō Gumi** (Japan, **578 AD**) — a construction company specialising in Buddhist temples. It survived 1,448 years through niche specialisation and royal/religious patronage before being absorbed in 2006.

### 📈 Industrial Revolution Surge
67 businesses (41%) were founded after 1900. A clear inflection point occurs at 1800–1900 with 52 new entries — driven by industrialisation, railways, and global trade enabling mass-market enterprise.

### 🔑 The Survival Formula
> **Niche specialisation + Institutional trust + Regulatory protection + Cultural identity = Centuries of survival**

---

## 📋 SQL File Structure

```
SECTION 0 — Table Setup (CREATE TABLE)
SECTION 1 — Basic Exploration (SELECT, DISTINCT, COUNT)
SECTION 2 — Top 10 Oldest (JOIN + ORDER BY + LIMIT)
SECTION 3 — Category Analysis (GROUP BY + HAVING + AVG + ROUND)
SECTION 4 — Continental Analysis (multi-JOIN + subqueries)
SECTION 5 — Filtering (WHERE, BETWEEN, IN, LIKE)
SECTION 6 — Subqueries (scalar, correlated, nested)
SECTION 7 — Advanced Aggregations (CASE WHEN, DISTINCT, ROUND)
SECTION 8 — Data Storytelling queries (narrative-driven analysis)
```

---

## 📑 Presentation Highlights

The 10-slide PowerPoint deck includes:

| Slide | Content |
|---|---|
| 1 | Title slide with skill tags & key stats |
| 2 | Project overview & 3-table schema diagram |
| 3 | 3 real SQL queries with syntax highlighting |
| 4 | Top 10 oldest businesses — survival bar chart |
| 5 | Industry category analysis — horizontal bar chart |
| 6 | Continental & founding era distribution |
| 7 | 6 EDA deep-dive finding cards |
| 8 | Data storytelling — 3-Act narrative structure |
| 9 | 4-chart visualisation summary grid |
| 10 | Conclusion & full skills inventory |

---

## ▶️ How to Run

1. Import the 3 CSV files into your SQL environment (MySQL / SQLite / PostgreSQL)
2. Run `worlds_oldest_businesses.sql` section by section
3. Each query is labelled with the skill it demonstrates

Compatible with **MySQL**, **SQLite**, and **PostgreSQL**.

---

## 🧰 Tools Used

- **SQL** — MySQL / SQLite
- **Microsoft PowerPoint** — Data presentation & visualisation
- **Exploratory Data Analysis** — Pattern discovery & insight generation
- **Data Storytelling** — Narrative structure for business audiences

---

*Project by [neel2444](https://github.com/neel2444)*
