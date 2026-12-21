# Curriculum: Python for Open Economic Data

A free two-day beginner Python workshop for 30 university students in Tashkent (15–16 May 2027, dates to be confirmed).
Students clean real World Bank data for Uzbekistan and its Central Asian neighbours with pandas and turn it into charts with Matplotlib.
No programming experience is needed.

Workshop page: https://said01karate29-cyber.github.io/economicspy/

## Format

- 2 days, **6 hours of hands-on learning each day** (12 hours in total), 09:30–16:30 with a 1-hour break.
- Work in pairs or small teams, with 1 mentor for every 10 students.
- Every session: a short live demo, then exercises (`# TODO` cells), then the solutions to compare with.
- Taught in Uzbek; Python terms and data labels stay in English.

## Materials

| File | What it is |
|---|---|
| [`day1_clean_data.ipynb`](day1_clean_data.ipynb) | Day 1: Python basics, loading World Bank data, missing values, saving a clean table |
| [`day2_analysis_charts.ipynb`](day2_analysis_charts.ipynb) | Day 2: analysis with pandas, two labelled charts, a written conclusion, final skills check |
| [`data/world_bank_central_asia_2000_2024.csv`](data/world_bank_central_asia_2000_2024.csv) | Snapshot of 7 World Bank indicators for 5 countries, 2000–2024 (875 rows, downloaded December 2026), so the workshop works offline |

Open them in Google Colab with no installation:
[Day 1](https://colab.research.google.com/github/said01karate29-cyber/economicspy/blob/main/curriculum/day1_clean_data.ipynb) ·
[Day 2](https://colab.research.google.com/github/said01karate29-cyber/economicspy/blob/main/curriculum/day2_analysis_charts.ipynb)

Or locally: `pip install pandas matplotlib jupyter`, then `jupyter notebook` in this folder.

## Schedule and learning outcomes

### Day 1: from raw open data to a clean table

| Time | Session | Students practise |
|---|---|---|
| 09:30–11:00 | Python basics in a notebook | variables, types, lists, dictionaries, `for` loops, functions |
| 11:00–13:00 | Load World Bank indicators for Uzbekistan | `read_csv`, inspecting columns and types, filtering rows, long vs wide format, `pivot`, the World Bank API |
| 13:00–14:00 | Break | |
| 14:00–15:30 | Find and document missing values | `isna`, counting gaps per indicator and country, why gaps are not zeros, recording decisions |
| 15:30–16:30 | Save a clean analysis table | renaming columns, units, derived columns (`pct_change`), `to_csv` |

Result: a clean dataset and a note about its gaps.

### Day 2: analysis, charts and a conclusion

| Time | Session | Students practise |
|---|---|---|
| 09:30–11:00 | Simple analysis with pandas | `describe`, period averages with `cut`, comparing countries with `groupby` |
| 11:00–13:00 | Two clearly labelled charts per team | Matplotlib line and bar charts, titles that state the finding, axis units, source notes, showing gaps honestly |
| 13:00–14:00 | Break | |
| 14:00–15:30 | A short written conclusion with one limitation | question, finding, comparison, limitation, next question |
| 15:30–16:30 | Final skills check | five short tasks checked with `assert` |

Result: two charts, a written conclusion, and a certificate of completion for students who attend both days and pass the check.

## Indicators

| Code | Indicator |
|---|---|
| NY.GDP.MKTP.KD.ZG | GDP growth (annual %) |
| NY.GDP.PCAP.CD | GDP per capita (current US$) |
| FP.CPI.TOTL.ZG | Inflation, consumer prices (annual %) |
| SL.UEM.TOTL.ZS | Unemployment (% of labour force, ILO estimate) |
| BX.TRF.PWKR.DT.GD.ZS | Personal remittances received (% of GDP) |
| NE.EXP.GNFS.ZS | Exports of goods and services (% of GDP) |
| SP.POP.TOTL | Population, total |

Source: World Bank, World Development Indicators, https://data.worldbank.org (CC BY 4.0).

## Further reading for students

- W3Schools Python tutorial: https://www.w3schools.com/python/
- W3Schools Pandas tutorial: https://www.w3schools.com/python/pandas/
- W3Schools Matplotlib tutorial: https://www.w3schools.com/python/matplotlib_intro.asp
- pandas "10 minutes to pandas": https://pandas.pydata.org/docs/user_guide/10min.html
- Matplotlib tutorials: https://matplotlib.org/stable/tutorials/index.html
- World Bank API documentation: https://datahelpdesk.worldbank.org/knowledgebase/articles/889392
