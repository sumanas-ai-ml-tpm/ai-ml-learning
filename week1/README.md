# Week 1: How Songs Changed Over the Decades 🎵

Exploratory analysis of **32K+ Spotify tracks** (28,352 unique songs after cleaning; TidyTuesday, Jan 2020) using Python, Pandas, NumPy and Seaborn.

🔗 **[Interactive dashboard](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week1/)** · 📓 [Open the notebook](Week1_Music_Pandas.ipynb)

![Week 1 dashboard](week1_dashboard.png)

## Key findings
- **Genres shifted sharply.** Rock was **88.6%** of 1970s songs in this dataset but only **6.7%** in the 2010s. R&B (33.4%) and rap (28.3%) rose in the 1990s, and EDM led the 2010s at 23.2%, with no genre above 25%.
- **Songs got sadder-sounding.** Valence (musical positivity) held near 0.6 for 40 years, then fell to about **0.47** in the 2010s.
- **Songs got shorter.** Average length peaked at **~4.5 min** (1980s) and fell to **~3.2 min** by 2020, dropping fastest after 2012.
- **Danceability climbed** from about **0.53 to 0.67**, while energy stayed in the **0.6–0.75** range. Split by genre, rock's energy rose while pop and rap drifted down in the late 2010s.
- **No single audio feature predicts popularity.** Every correlation is between **−0.14 and +0.09**, and popularity tiers overlap almost completely.

## What I did
| Step | Work |
|---|---|
| Profile | `shape`, `info()`, `describe()`, missing values, duplicates |
| Investigate | Traced impossible values (tempo = 0, 4-second "song") to one non-song clip |
| Clean | Dropped 5 rows with missing names and 4,476 duplicate tracks, parsed mixed-format dates, converted units |
| Edge cases | Reviewed 25 tracks under 1 minute (interludes, skits, live snippets): kept, under 0.1% of songs |
| Transform | Decade and popularity-tier columns, `groupby`, `.agg()`, `crosstab`, a reusable `summarize()` function |
| NumPy | Vectorized z-scores: **~179× faster** than a Python loop |
| Visualize | Features by year (smoothed), genre mix by decade, box plots by popularity tier, song length, energy-vs-loudness scatter, correlation heatmap, per-genre trends |

⚠️ **Caveat:** songs come from 2020 playlists, so older decades include only the hits that lasted, and ~70% of songs are from the 2010s. Findings describe this dataset, not all music.

