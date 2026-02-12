# nba-positional-impact-analysis
# 🏀 The NBA's Evolving Giants

**A 22-Year Analysis of the Big Man Impact Index (2000–2022)**

## Overview

This project investigates how the role and influence of NBA player positions — Centers, Power Forwards, and Guards — have evolved from 2000 to 2022. We created a custom metric called the **Big Man Impact Index** that combines points, rebounds, blocks, and field-goal efficiency to measure the traditional statistical imprint of impactful interior players.

The analysis reveals a three-chapter story: early-2000s dominance of versatile forwards, a mid-2010s dip driven by the NBA's "small-ball" revolution, and a modern resurgence of highly skilled "unicorn" big men.

![Visualisation](visualisation.png)

## Dataset

All data sourced from the [NBA Games dataset](https://www.kaggle.com/datasets/nathanlauga/nba-games) by Nathan Lauga on Kaggle, containing:

| File | Description |
|------|-------------|
| `games.csv` | All games from the 2004 season onward (dates, teams, scores) |
| `games_details.csv` | Player-level box scores per game (600K+ rows, 29 attributes) |
| `ranking.csv` | Daily NBA team rankings |
| `players.csv` | Player biographical details |
| `teams.csv` | All NBA teams |

After joining all tables, the unified dataset contained **15K+ rows** and **50+ columns**.

## Methodology

### Big Man Impact Index

```
Big Man Impact Index = PTS + 1.2 × REB + 2 × BLK + 10 × FG_PCT
```

### Position Mapping

| START_POSITION | Mapped As |
|----------------|-----------|
| C | Center |
| F | Power Forward |
| G | Guard |
| Null/Other | Unknown |

### Data Pipeline

1. Downloaded dataset via Kaggle API
2. Loaded all CSV files using **PySpark**
3. Performed multi-table joins (games → game details → players → teams → rankings)
4. Cleaned nulls (imputed zeros for stats, parsed minutes from `MM:SS` to seconds, median-imputed arena capacity)
5. Engineered the Big Man Impact Index
6. Aggregated by season and position (2000–2022)
7. Visualised with **Plotly Express**

## Key Findings

- **Early 2000s**: Power Forwards and Centers dominated the Impact Index, reflecting the era of traditional interior play
- **Mid-2010s**: A noticeable dip for big men as the "small-ball" revolution took hold across the league
- **Post-2018**: A resurgence of skilled Centers capable of perimeter shooting and playmaking — the "unicorn" era
- **Guards**: Consistently lower index values (by metric design) but remarkably steady across all years

## Tech Stack

- **PySpark** — Data processing, joins, cleaning, and aggregation
- **Pandas** — Final conversion for visualisation
- **Plotly Express** — Interactive multi-line chart with hover, zoom, and legend isolation
- **Matplotlib / Seaborn** — Exploratory static plots
- **Google Colab** — Notebook execution environment
- **Kaggle API** — Programmatic dataset retrieval

## Running the Notebook

1. Upload your `kaggle.json` API key when prompted
2. Run all cells sequentially in Google Colab
3. The notebook will automatically download the dataset, install Spark, and generate the visualisation

```bash
# Alternatively, download the dataset manually:
kaggle datasets download -d nathanlauga/nba-games
```

## Project Structure

```
├── CSC1143_Code_The_NBA_s_Evolving_Giants.ipynb   # Main analysis notebook
├── CSC1143_Report_The_NBA_s_Evolving_Giants.pdf   # Project report
└── README.md
```

## Design Choices

The final visualisation uses a basketball-themed aesthetic: a court-inspired background colour (`#F8D5BA`), brown grid lines resembling a wooden court, and a semi-transparent NBA logo watermark. The colour palette (black for Centers, orange for Forwards, blue for Guards, grey for Unknown) provides clear differentiation while staying thematically relevant.

## References

1. Nathan Lauga. [NBA Games Dataset](https://www.kaggle.com/datasets/nathanlauga/nba-games). Kaggle.
2. Stephanie Evergreen & Ann Emery. Data Visualization Checklist.
3. [Plotly Documentation](https://plotly.com/python/) — Interactivity & Design.

---

*CSC1143 Big Data Processing — Dublin City University*
