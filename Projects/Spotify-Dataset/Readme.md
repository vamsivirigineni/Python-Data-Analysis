# Spotify Music Dataset Analysis

An exploratory data analysis (EDA) and data cleaning project on a Spotify tracks dataset using Python. This project covers dataset inspection, handling missing values and duplicates, feature engineering, and visualizing trends across music genres, track popularity, and audio features.

---

## Tech Stack
* **Python 3**
* **Pandas** – Data loading, cleaning, grouping, and aggregation
* **NumPy** – Numerical operations
* **Matplotlib & Seaborn** – Data visualization

---

## Dataset Overview
* **File:** `dataset.csv`
* **Raw Shape:** 114,000 rows × 21 columns
* **Cleaned Shape:** 113,550 rows × 21 columns
* **Key Features:** `track_id`, `artists`, `album_name`, `track_name`, `popularity`, `duration_ms`, `explicit`, `danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `track_genre`

---

## Workflow & Data Cleaning
1. **Initial Inspection:** Checked dataset dimensions, data types, statistical summary (`describe()`), missing values, and duplicates.
2. **Handling Missing Values:** Filled missing entries (1 each in `artists`, `album_name`, and `track_name`) with `"Unknown"`.
3. **Removing Redundant Columns:** Dropped the unnamed index column (`Unnamed: 0`).
4. **Feature Engineering:** Created a `duration_min` column by converting `duration_ms` into minutes (rounded to 2 decimal places).
5. **Text Standardization:** Stripped leading and trailing whitespace from `track_name`, `artists`, `album_name`, and `track_genre`.
6. **Duplicate Removal:** Identified and removed 450 duplicate rows after dropping the index column, resulting in 113,550 unique records with zero missing values.
7. **Range Validation:** Verified min/max bounds for `popularity` (0–100) and normalized audio features (`danceability`, `energy`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`).

---

## Key Findings & Visualizations
1. **Top 10 Music Genres by Average Popularity** *(Bar Plot)*
   * **Top Genres:** `pop-film` (59.28), `k-pop` (56.91), `chill` (53.70), `sad` (52.38), and `grunge` (49.58), followed by `indian`, `anime`, `emo`, `pop`, and `sertanejo`.
2. **Distribution of Track Popularity** *(Histogram with KDE)*
   * Popularity scores span from 0 to 100, with an average of **33.24** and a median of **35.00**, showing a noticeable concentration of tracks with a score of 0.
3. **Danceability vs. Track Popularity** *(Scatter Plot)*
   * Visualizes the relationship between a track's danceability score (0.00–0.985) and its popularity across the dataset.

---

## Project Structure
```text
Spotify-Dataset/
├── README.md
├── Spotify_Music_Dataset_Analysis.ipynb
└── dataset.csv
