# Python Data Analysis Projects

A collection of end-to-end data cleaning, exploratory data analysis (EDA), and data visualization projects built using Python.

---

## Projects

### 1. [Spotify Music Dataset Analysis](./Spotify-Dataset)
* **Objective:** Clean and explore a Spotify tracks dataset (114,000 raw records → 113,550 cleaned records) to analyze track popularity, top music genres, and audio features.
* **Key Tasks:** Handling missing values, removing duplicates, converting duration from milliseconds to minutes, text standardization, and visual analysis of genre popularity and danceability.
* **Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn
* **Files:** [`Spotify_Music_Dataset_Analysis.ipynb`](./Spotify-Dataset/Spotify_Music_Dataset_Analysis.ipynb) | [`README.md`](./Spotify-Dataset/README.md)

---

### 2. [EV Charging Station Analytics](./EV-Charging-Analytics)
* **Objective:** Clean and analyze EV charging session data (808 raw records → 784 cleaned records) to uncover city-wise demand, station revenue, charger performance, and customer behavior.
* **Key Tasks:** Data cleaning, standardizing categories, handling invalid values, feature engineering, NumPy statistical operations, Pandas aggregations, and 11 Matplotlib/Seaborn visualizations.
* **Tools Used:** Python, NumPy, Pandas, Matplotlib, Seaborn
* **Files:** [`EV_Charging_Project.ipynb`](./EV-Charging-Analytics/EV_Charging_Project.ipynb) | [`README.md`](./EV-Charging-Analytics/README.md)

---

## Folder Structure

```text
Projects/
├── README.md
├── Spotify-Dataset/
│   ├── README.md
│   ├── Spotify_Music_Dataset_Analysis.ipynb
│   └── dataset.csv
└── EV-Charging-Analytics/
    ├── README.md
    ├── EV_Charging_Project.ipynb
    ├── EV_Charging_Sessions_Raw_Dataset.csv
    └── EV_Charging_Sessions_Cleaned.csv
