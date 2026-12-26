# 🎵 Spotify Tracks Data Analysis

An end-to-end Python exploratory data analysis (EDA) project analyzing **114,000 Spotify tracks** across **114 music genres** to clean raw data, engineer features, and uncover patterns in track popularity, genres, and audio characteristics.

---

## 🎯 Project Objective
Analyze Spotify track metadata and audio features using Python libraries to:
- Inspect and clean a large real-world music dataset (missing values, unwanted columns, whitespace, and duplicate rows).
- Engineer readable features such as track duration in minutes.
- Explore genre performance, popularity distributions, and audio feature relationships using **Pandas**, **Matplotlib**, and **Seaborn**.

---

## 🛠️ Tools & Libraries Used
- **Python 3** (Google Colab)
- **NumPy** – Numerical operations
- **Pandas** – Data loading, cleaning, feature engineering, and aggregations
- **Matplotlib** – Plot customization and layout
- **Seaborn** – Bar plots, histograms with KDE, and scatter plots

---

## 📂 Dataset Overview
- **Raw Dataset:** `dataset.csv` (**114,000 rows × 21 columns**)
- **Cleaned Dataset:** **113,550 rows × 21 columns** (0 missing values, 0 duplicates)
- **Total Genres Analyzed:** **114** unique genres (`track_genre`)

### Data Cleaning Performed
1. **Handled Missing Values:** Replaced missing entries in `artists` (1), `album_name` (1), and `track_name` (1) with `'Unknown'`.
2. **Removed Unwanted Column:** Dropped the redundant index column `Unnamed: 0`.
3. **Standardized Text:** Stripped leading and trailing whitespace from `track_name`, `artists`, `album_name`, and `track_genre`.
4. **Removed Duplicates:** Identified and dropped **450 duplicate rows** after removing the index column.
5. **Validated Feature Ranges:** Confirmed all audio features fall within expected bounds (`popularity`: 0–100, `danceability`: 0–0.985, `energy`: 0–1.0, `valence`: 0–0.995).

---

## ⚙️ Feature Engineering
- **`duration_min`:** Converted `duration_ms` (milliseconds) into minutes (`(duration_ms / 60000).round(2)`) for easier interpretation.

---

## 📊 Key Findings

### Dataset Statistics
- **Average Popularity Score:** `33.24` / 100 (Median: `35.0` | Max: `100`)
- **Average Track Duration:** `3.80` minutes (`228,029 ms` | Median: `3.55` minutes)
- **Average Danceability:** `0.57` (Median: `0.58`)
- **Average Energy:** `0.64` (Median: `0.69`)
- **Average Valence (Positivity):** `0.47`
- **Average Tempo:** `122.15 BPM`

### Top 10 Music Genres by Average Popularity
| Rank | Genre | Average Popularity |
| :---: | :--- | :---: |
| 1 | `pop-film` | **59.28** |
| 2 | `k-pop` | **56.91** |
| 3 | `chill` | **53.70** |
| 4 | `sad` | **52.38** |
| 5 | `grunge` | **49.58** |
| 6 | `indian` | **49.53** |
| 7 | `anime` | **48.77** |
| 8 | `emo` | **48.13** |
| 9 | `pop` | **47.90** |
| 10 | `sertanejo` | **47.87** |

---

## 📈 Visualizations Included
1. **Top 10 Music Genres by Average Popularity** – Horizontal bar chart highlighting the most popular genres (`pop-film` and `k-pop` lead the chart).
2. **Distribution of Spotify Track Popularity** – Histogram with KDE curve showing how track popularity scores are spread across the catalog.
3. **Danceability vs. Track Popularity** – Scatter plot examining whether more danceable tracks achieve higher popularity scores.

---

## 💡 Key Takeaways
1. **Global & Mood-Based Genres Lead:** Film pop (`pop-film`), `k-pop`, `chill`, and `sad` rank highest in average popularity, showing strong listener demand for both international pop and mood-driven playlists.
2. **Standard Track Length:** Most tracks average around **3.5 to 3.8 minutes** with an upbeat average tempo of **~122 BPM**.
3. **Danceability Alone Isn't Everything:** While many popular tracks have moderate-to-high danceability (`0.5–0.8`), high danceability alone does not guarantee high popularity—genre, artist reach, and mood also play major roles.

---

## 📁 Project Structure
```text
├── dataset.csv                       # Original Spotify tracks dataset (114,000 rows)
├── Spotify_Data_Analysis.ipynb       # Google Colab notebook (cleaning, EDA & charts)
└── README.md                         # Project documentation
```
#🚀 How to Run This Project
Clone or download this repository.

Open the .ipynb notebook in Google Colab or Jupyter Notebook.

Upload dataset.csv to /content/dataset.csv (or update the file path in the notebook).

Run all cells sequentially to reproduce the data cleaning steps, summary statistics, and visualizations.
