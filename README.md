# What Predicts a Popular Song on Spotify?

A statistical analysis of 32,833 Spotify tracks: do audio features separate popular songs from the rest, and can they predict popularity?

**Short answer:** not much. Popular and other songs overlap heavily, and a model that looks 95% accurate falls apart once duplicate songs are handled correctly. Finding that out (and fixing my own first version) is the main result of this project.

## Business question
Can a streaming platform or artist team use basic audio features (danceability, energy, tempo, valence) to predict which tracks will be popular?

## Dataset
- [Spotify Songs, TidyTuesday 2020-01-21](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-01-21)
- 32,833 rows, 28,356 unique songs (the same song appears once per playlist)
- "Popular" = `track_popularity > 70` (a popularity score, not a measure of virality)

## Approach
1. **Data quality:** found 4,477 duplicate rows (same `track_id` in several playlists).
2. **Hypothesis tests:** Mann-Whitney U test plus Cohen's d effect sizes, one row per song.
3. **Modelling:** Random Forest and Logistic Regression, compared under a random split and a song-level split (`GroupShuffleSplit`, `GroupKFold`).
4. **Extension:** all audio features plus genre, with grouped cross-validation.

## Key findings
| | Result |
|---|---|
| Effect of danceability, energy, tempo, valence | All **negligible** (\|Cohen's d\| 0.03 to 0.18) |
| Tempo | No significant difference (p = 0.87) |
| Energy | Popular songs have slightly **lower** energy |
| Random split (duplicates leak) | 94.9% accuracy, looks great |
| Song-level split (no leakage) | 85.2% accuracy, **below** the 87.3% "always say not popular" baseline |
| Recall of popular songs (song-level) | 5.2% |
| ROC AUC (song-level, 4 features) | 0.58 (0.5 = guessing) |
| ROC AUC, all audio features + genre (5-fold grouped CV) | 0.71 |

**Why the first version looked so good:** only 13.5% of rows are popular, so predicting "not popular" every time is already 86.5% accurate. And because duplicate songs ended up on both sides of the random train/test split, the model was partly memorising songs. Popular songs are duplicated more (13.5% of rows but only 8.2% of unique songs), so the leak helped most exactly where it mattered.

## Figures
![Feature distributions](images/feature_distributions.png)
![Confusion matrix](images/confusion_matrix.png)
![Feature importance](images/feature_importance.png)

## Limitations
- Popularity is a single 2020 snapshot, and the 70 cutoff is arbitrary.
- Audio features cannot capture artist reach, playlist placement, marketing or timing, which likely drive popularity.
- This describes associations, not a recipe for making a hit.

## Repository contents
- `spotify_viral_analysis_v2.ipynb`: the corrected, leak-free analysis (start here)
- `spotifyviralanalysis.ipynb`: my original first version, kept for transparency (its 94.4% accuracy and "viral formula" claims are superseded by the above)
- `images/`: figures used in this README

## How to run
```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn jupyter
jupyter notebook spotify_viral_analysis_v2.ipynb
```
The notebook downloads the dataset directly from the TidyTuesday repository.

## Author
Sreyalakshmi M K, M.Sc. Applied Statistics & Data Analytics, Amrita School of Arts and Sciences, Kochi
