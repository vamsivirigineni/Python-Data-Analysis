# ⚡ EV Charging Station Analytics

An end-to-end Python data analysis project exploring Electric Vehicle (EV) charging session data to clean raw records, engineer useful features, uncover usage and revenue trends, and provide actionable business recommendations.

---

## 🎯 Project Objective
Analyze raw EV charging station session logs using Python libraries to:
- Clean and preprocess messy real-world data (duplicates, missing values, inconsistent labels, and invalid readings).
- Perform statistical analysis using **NumPy** and business analysis using **Pandas**.
- Visualize operational trends, revenue performance, and charging behavior using **Matplotlib** and **Seaborn**.
- Deliver clear business insights to help EV station operators improve reliability and revenue.

---

## 🛠️ Tools & Libraries Used
- **Python 3** (Google Colab)
- **NumPy** – Numerical calculations, percentiles, normalization, and correlation
- **Pandas** – Data cleaning, feature engineering, and aggregations
- **Matplotlib** – Bar charts, horizontal bar charts, line charts, pie charts, and histograms
- **Seaborn** – Count plots, box plots, bar plots, scatter plots, and correlation heatmaps

---

## 📂 Dataset Overview
- **Raw Dataset:** `EV_Charging_Sessions_Raw_Dataset.csv` (808 rows × 19 columns)
- **Cleaned Dataset:** `EV_Charging_Sessions_Cleaned.csv` (784 rows × 19 columns)

### Data Cleaning Performed
1. Removed **8 duplicate records**.
2. Standardized inconsistent text values in `City`, `Charger_Type`, `Payment_Method`, and `Session_Status`.
3. Cleaned unit symbols (`kWh`, `₹`) and converted text-stored numbers and dates into proper `float` and `datetime` types.
4. Handled missing values across `Station_Name` (20), `Vehicle_Type` (9), `Payment_Method` (15), and `Temperature_C` (28).
5. Removed **16 rows** containing invalid/impossible values (negative or >100% battery readings, negative or 999-minute durations, and extreme temperatures like -18°C or 85°C).

---

## ⚙️ Feature Engineering
Created 5 new analytical features from the cleaned data:
- `Year`, `Month`, `Month_Name` – Extracted from `Session_Date`
- `Start_Hour` – Extracted from `Start_Time`
- `Battery_Increase` – Difference between end and start battery percentage
- `Energy_Per_Minute` – Charging efficiency (`Energy_Delivered_kWh / Duration_Minutes`)
- `Time_Of_Day` – Categorized sessions into **Morning**, **Afternoon**, **Evening**, and **Night**

---

## 📊 Key Findings

### Statistical Highlights (NumPy)
- **Average Energy Delivered:** 7.13 kWh (Median: 3.16 kWh | Max: 38.19 kWh)
- **Charging Cost Percentiles:** 25th = ₹8.19 | 50th = ₹43.89 | 75th = ₹168.30
- **Above-Average Sessions:** 293 out of 784 sessions
- **Energy vs. Duration Correlation:** `0.45` (moderate positive correlation)

### Business Metrics (Pandas)
| Metric | Top Result |
| :--- | :--- |
| **City with Highest Demand** | Hyderabad (153 sessions) |
| **Highest Revenue Station (Completed)** | Hitech City Hub (₹5,755.81) |
| **Most Used Charger Type** | DC Fast (268 sessions) |
| **Highest Avg. Energy by Vehicle** | SUV (12.62 kWh/session) |
| **Highest Revenue Month** | February (₹9,275.51) |
| **Most Frequent Payment Method** | Debit Card (186), followed by UPI (165) |
| **Top Revenue Customer Segment** | Corporate (₹24,763.05) |
| **Highest Failed Session Rate** | AC Slow (21.71% failed) |
| **Peak Charging Hour** | 6:00 AM (42 sessions) |

---

## 💡 Business Recommendations
1. **Reduce Charger Failure Rates:** Roughly **20–22%** of sessions fail across all charger types (highest on AC Slow at 21.71%). Implementing preventive maintenance and real-time fault alerts can directly recover lost revenue.
2. **Expand Fast Charging in High-Demand Hubs:** Add more **DC Fast** chargers in top-performing cities like **Hyderabad** (especially Hitech City Hub), **Delhi**, and **Pune** to serve high-energy SUV and Sedan drivers faster.
3. **Introduce Off-Peak & Corporate Plans:** Since **Night** (273 sessions) and **Morning** (237 sessions) are the busiest periods and **Corporate** users drive the highest revenue, offering overnight tariff discounts and corporate fleet subscriptions can boost retention.

---

## 📁 Project Structure
```text
├── EV_Charging_Sessions_Raw_Dataset.csv      # Original raw dataset
├── EV_Charging_Sessions_Cleaned.csv          # Cleaned dataset ready for analysis
├── EV_Charging_Station_Analytics.ipynb       # Google Colab notebook (code & charts)
├── Project_Report.pdf                        # Summary report of findings & recommendations
└── README.md                                 # Project documentation
```

#🚀 How to Run This Project
Clone or download this repository.

Open EV_Charging_Station_Analytics.ipynb in Google Colab or Jupyter Notebook.

Upload EV_Charging_Sessions_Raw_Dataset.csv to the working directory.

Run all cells sequentially to reproduce the cleaned dataset, statistical outputs, and all 11 visualizations.
