# NBA Finals & MVP Analysis (1950–2018)

Exploratory data analysis of every NBA Finals from 1950 to 2018 and of the regular-season MVP award from 1956 to 2018, using **pandas** and **matplotlib**.

## About this project. 

This is my first data analysis project, and I chose a topic close to my heart: basketball is one of my passions, so exploring the history of the NBA felt like the natural place to start. I built it to practise the core steps of working with a real dataset in Python: loading and cleaning the data, handling missing values, grouping and aggregating, and turning the results into charts.
The notebook answers a few simple questions:

- Which franchises have won the most championships?
- Which players have won the most MVP awards?
- Which position produces the most MVPs?
- Do MVPs usually win the title in the same season?
- How tall is the typical MVP?

## Dataset

`data/nba_finals_mvp.csv` contains one row per season (69 seasons, 14 columns):

| Column | Description |
|---|---|
| `Year` | Season |
| `Western Champion`, `Eastern Champion` | Conference champions |
| `Result` | Finals series result (e.g. 4–2) |
| `NBA Champion`, `NBA Vice-Champion` | Finals winner and runner-up |
| `Final Sweep ?` | Whether the Finals ended 4–0 |
| `MVP Name`, `MVP Team`, `MVP Nationality` | Regular-season MVP |
| `MVP Height (m)`, `MVP Height (ft)` | MVP height |
| `MVP Position` | Center, Forward or Guard |
| `MVP status` | How the MVP's team finished: Champion, Vice-Champion or Not reached Final |

The MVP award was introduced in 1956, so MVP fields are empty for 1950–1955.

Source: [Kaggle](https://www.kaggle.com/datasets) (public NBA Finals & MVP dataset)

## Key findings

**Championships.** The Boston Celtics (17) and Los Angeles Lakers (15) together account for almost half of all titles, followed by the Chicago Bulls (6), San Antonio Spurs (5) and Golden State Warriors (4).

![Titles by team](images/titles_by_team.png)

**MVP winners.** Kareem Abdul-Jabbar leads with 6 awards, ahead of Michael Jordan and Bill Russell (5 each), Wilt Chamberlain and LeBron James (4 each).

![MVP awards by player](images/mvp_by_player.png)

**Position.** Centers have won the most MVPs (41%), followed by guards (30%) and forwards (29%).

![MVP by position](images/mvp_by_position.png)

**MVP and the title.** Winning the MVP rarely means winning the championship: only 23 of 63 MVPs (37%) also won the title that season, while about half (31) saw their team miss the Finals entirely.

![MVP status](images/mvp_by_status.png)

**Height.** The average MVP is 2.05 m tall.

![MVP height distribution](images/mvp_height_boxplot.png)

## Project structure

```
nba-finals-mvp-analysis/
├── data/
│   └── nba_finals_mvp.csv
├── images/            # charts used in this README
├── nba_finals_mvp.ipynb
└── README.md
```

## How to run

```bash
pip install pandas matplotlib numpy jupyter
jupyter notebook nba_finals_mvp.ipynb
```

## Tools

Python · pandas · NumPy · matplotlib · Jupyter
