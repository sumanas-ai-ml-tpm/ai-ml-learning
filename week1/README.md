# Week 1: How Songs Changed Over the Decades 🎵

Exploratory analysis of **32K+ Spotify tracks** (TidyTuesday, Jan 2020) using Python, Pandas, NumPy and Seaborn.

![Week 1 dashboard](week1_dashboard.png)

## Key findings
- **Genres shifted sharply.** Rock was **89%** of 1970s songs in this dataset but only **~7%** in the 2010s, as EDM, pop and rap took over.
- **Songs got shorter.** Average length fell from **4.5 min** (1980s) to **3.2 min** (2020).
- **Danceability climbed** from about **0.53 to 0.67**, while energy stayed in the **0.61–0.75** range.
- **No single audio feature predicts popularity.** Every correlation is between **−0.12 and +0.09**.

## What I did
| Step | Work |
|---|---|
| Profile | `shape`, `info()`, `describe()`, missing values, duplicates |
| Investigate | Traced impossible values (tempo = 0, 4-second "song") to one non-song clip |
| Clean | Dropped missing rows and duplicate tracks, parsed mixed-format dates, converted units |
| Aggregate | `groupby`, `crosstab`, NumPy vectorization |
| Visualize | Genre mix by decade, features by year, length by decade, correlation with popularity |

⚠️ **Caveat:** songs come from 2020 playlists, so older decades include only the hits that lasted. Findings describe this dataset, not all music.

📓 [Open the notebook](Week1_Music_Pandas.ipynb)
