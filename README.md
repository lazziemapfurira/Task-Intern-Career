# YouTube Top 1,000 Streamers Analysis (Intern Career task)

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20Seaborn-3776AB?logo=python&logoColor=white)

An exploratory analysis of the **top 1,000 YouTube channels**, completed as an internship task. It looks at which content categories dominate, how engagement metrics relate to each other, and which creators outperform on every metric.

## Questions answered
1. Which content categories are most popular among top streamers?
2. Is there a relationship between subscribers, visits, likes and comments?
3. How are audiences distributed by country, and do countries prefer particular categories?
4. Which categories and creators perform exceptionally?

## Key findings
- **Music and dance** (*Música y baile*) is the most common category among top channels and the favourite in the four largest audience markets: the United States, India, Brazil and channels with no country listed.
- **Visits and likes move together** (correlation 0.85). Subscriber count is only weakly linked to likes (0.21) and visits (0.25), so a large subscriber base does not guarantee current engagement.
- **Category leaders differ by metric:** toys lead on subscribers, gaming and humour on visits and comments, and design/art and beauty on likes.
- Creators such as **Dude Perfect** and **Taylor Swift** sit above average on all four metrics, which makes them benchmark accounts for brand partnerships.

## Approach
- **Data quality checks:** shape, data types, duplicates (none), missing categories (306 of 1,000) and a corrected column name (*Suscribers* to *Subscribers*)
- **Outlier detection** with box plots and z-scores
- **Analysis:** trends, audience distribution, performance metrics, category comparison and benchmarking

## Files
| File | Description |
|---|---|
| [`Streamer Analysis.ipynb`](Streamer%20Analysis.ipynb) | Full analysis notebook |

The Global Terrorism Power BI task from the same internship now lives in its own repository: [Global-Terrorism-Analysis](https://github.com/lazziemapfurira/Global-Terrorism-Analysis).

## Tech stack
Python · pandas · NumPy · Matplotlib · Seaborn · SciPy

## Author
**Lazarus Mapfurira**: Data Analyst, Harare · [GitHub](https://github.com/lazziemapfurira) · [LinkedIn](https://www.linkedin.com/in/lazarusmapfurira10/)
