# Amazon Prime Video — Tableau Dashboard

An interactive Tableau dashboard analyzing the Amazon Prime Video content library, covering movies and TV shows across genres, countries, ratings, and release years.

---

## Dataset

**File:** `amazon_prime_titles.csv`  
**Source:** Amazon Prime Video titles dataset  
**Records:** 9,668 titles  
**Columns:** 12 fields including title, type, director, cast, country, date added, release year, rating, duration, genre, and description

### Key stats at a glance
| Metric | Value |
|---|---|
| Total titles | 9,668 |
| Movies | 7,814 |
| TV Shows | 1,854 |
| Release year range | 1920 – 2021 |
| Top country | United States |
| Most common rating | 13+ |

---

## Dashboard File

**File:** `1st_dashboard.twbx`  
A packaged Tableau workbook (`.twbx`) — includes both the dashboard and the dataset bundled together, so it opens without needing the CSV separately.

---

## How to Open

1. Download and install **Tableau Public** (free) from [public.tableau.com](https://public.tableau.com)
2. Open Tableau Public
3. Go to **File → Open**
4. Select `1st_dashboard.twbx`
5. The dashboard will load with all visualizations ready

> No data connection setup needed — the `.twbx` file is self-contained.

---

## Dashboard Overview

The dashboard explores the Amazon Prime Video catalog through several views:

- **Content breakdown** — Movies vs TV Shows split across the library
- **Ratings distribution** — How content is rated (13+, 16+, 18+, ALL, R, etc.)
- **Top countries** — Which countries produce the most Prime Video content
- **Release year trend** — How the catalog has grown over time (1920–2021)
- **Genre analysis** — Most common genres and categories in the library

---

## Tools Used

| Tool | Purpose |
|---|---|
| Tableau Public | Dashboard creation and visualization |
| CSV dataset | Amazon Prime Video titles data |

---

## Project Structure

```
├── 1st_dashboard.twbx       # Tableau packaged workbook (open this)
├── amazon_prime_titles.csv  # Raw dataset
└── README.md                # This file
```
