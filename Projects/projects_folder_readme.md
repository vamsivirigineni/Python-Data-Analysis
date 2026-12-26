# Data Analysis Projects

Welcome to the **Projects** directory of my Python Data Analysis portfolio. This folder contains end-to-end exploratory data analysis (EDA), data cleaning, and visualization projects built using Python.

---

## Projects Overview

| Project | Description | Key Tools & Techniques | Folder |
| :--- | :--- | :--- | :--- |
| **Spotify Music Dataset Analysis** | Exploratory data analysis and cleaning of 114,000+ Spotify tracks to uncover trends in genre popularity, track duration, and audio features like danceability. | Python, Pandas, NumPy, Matplotlib, Seaborn, Data Cleaning, Feature Engineering | [View Project](./Spotify-Dataset) |
| **EV Charging Station Analytics** | End-to-end data cleaning and analytics on EV charging sessions, examining charging behavior, energy consumption, station utilization, and session patterns. | Python, Pandas, NumPy, Matplotlib, Seaborn, Data Cleaning, EDA | [View Project](./EV-Charging-Analytics) |

---

## Project Details

### 1. [Spotify Music Dataset Analysis](./Spotify-Dataset)
* **Focus:** Cleaning raw music metadata (114,000 rows × 21 columns → 113,550 unique records) and visualizing popularity trends across genres and audio features.
* **Key Highlights:** Handled missing values and duplicates, engineered duration in minutes, and visualized top 10 genres by average popularity, popularity distribution, and danceability vs. popularity.

### 2. [EV Charging Station Analytics](./EV-Charging-Analytics)
* **Focus:** Transforming raw EV charging session logs into a clean, analysis-ready dataset and extracting actionable insights on charging station usage.
* **Key Highlights:** Raw-to-cleaned data pipeline (`EV_Charging_Sessions_Raw_Dataset.csv` → `EV_Charging_Sessions_Cleaned.csv`) and visual analysis of EV charging patterns.

---

## Core Tech Stack
* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Google Colab / Jupyter Notebook

---

## How to Use
1. Click on any project folder above to view its dedicated `README.md`, Jupyter Notebook (`.ipynb`), and dataset files.
2. Open the `.ipynb` file in **Google Colab** or **Jupyter Notebook** and run the cells sequentially to reproduce the analysis.