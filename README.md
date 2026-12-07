# Spotify Chart Project

IS 4487 Business Analytics team project. Which tracks ranked 51–200 on Spotify’s Global Weekly chart will reach the Top 50 within the next four weeks? A weekly shortlist could help Spotify’s music editors decide which five tracks to review for broader playlist placement.

Group Members: Flynn McConneloug, Jake Haskins, Victor Vazquez, Yewon Jeon

- **Final notebook:** [spotify-chart-analysis.ipynb](spotify-chart-analysis.ipynb)
- **Presentation video:** [Watch the team presentation on YouTube](https://youtu.be/XVfe1PtL-jM)

`Spotify_Analysis.ipynb` was the team’s first Colab setup file. The full analysis is in `spotify-chart-analysis.ipynb`.

## Data

- 107 weekly [Spotify Global Weekly chart](https://charts.spotify.com/charts/view/regional-global-weekly/latest) exports from January 4, 2024 to January 15, 2026 (21,399 rows), downloaded from a [pinned public archive](https://github.com/evadatadev/musiktrends-spotify/tree/63d0741445ed9b8f725ab5760ee5273f1140d30a/data/raw).
- Each candidate row is one track in one week at ranks 51–200, giving 15,000 rows. The outcome is whether that track reaches the Top 50 within the next four weeks.
- [Spotify’s explanation of chart stream counts](https://support.spotify.com/us/artists/article/understanding-spotify-charts/)

## Results

Each method picked five tracks per week for 23 held-out test weeks, July 3 to December 18, 2025.

| Method | Correct picks | Precision at five |
|---|---:|---:|
| Current rank (ranks 51–55) | 55 of 115 | 47.8% |
| Logistic regression | 55 of 115 | 47.8% |
| Random forest | 59 of 115 | 51.3% |

Recommendation: keep current rank for routine use and run the random forest beside it for 12 newer weeks before changing the process.

## Deliverables

- Project proposal
- Documented Python notebook comparing two models with a rank baseline
- Link to an 8–10 minute team presentation video
