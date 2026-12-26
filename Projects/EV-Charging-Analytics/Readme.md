⚡ EV Charging Station Analytics Project

📌 Project Overview

This project analyzes Electric Vehicle (EV) charging session data using core Python data science libraries. The objective is to clean raw operational data, engineer meaningful features, perform statistical analysis, and uncover actionable business insights through data visualizations.

🛠️ Tools & Libraries Used

Python 3 (Google Colab)

Pandas – Data cleaning, preprocessing, and aggregation

NumPy – Statistical calculations, percentiles, normalization, and correlation

Matplotlib – Foundational charts (bar, horizontal bar, line, pie, histogram)

Seaborn – Statistical visualizations (countplot, boxplot, barplot, scatterplot, heatmap)

📂 Project Structure & Deliverables

EV_Charging_Sessions_Raw_Dataset.csv – Original raw dataset (808 rows, 19 columns)

EV_Charging_Sessions_Cleaned.csv – Preprocessed and cleaned dataset (784 rows, 19 columns)

EV_Charging_Analytics.ipynb – Google Colab notebook containing all code, analysis, and visualizations

README.md – Project documentation and key findings

🔄 Workflow Summary

1. Data Cleaning & Preprocessing

Removed 8 duplicate records.

Standardized inconsistent text formatting across City, Charger_Type, Payment_Method, and Session_Status.

Converted text-formatted numerical columns (Energy_Delivered_kWh, Charging_Cost_INR) to float and parsed mixed date formats in Session_Date to datetime.

Imputed missing values using business-appropriate strategies (mode for categorical columns, median for Temperature_C, and "Unknown Station" for missing station names).

Filtered out 16 invalid records containing impossible battery percentages, durations, or extreme temperatures.

2. Feature Engineering

Created five new features to deepen the analysis:

Year, Month, and Month_Name from Session_Date

Start_Hour from Start_Time

Battery_Increase (End_Battery_Percent - Start_Battery_Percent)

Energy_Per_Minute (Energy_Delivered_kWh / Duration_Minutes)

Time_Of_Day (Morning, Afternoon, Evening, Night)

📊 Key Findings & Insights

Statistical Highlights (NumPy)

Average Energy Delivered: 7.13 kWh (Median: 3.16 kWh | Max: 38.19 kWh)

Charging Cost Percentiles: 25th: ₹8.19 | 50th: ₹43.89 | 75th: ₹168.30

Above-Average Sessions: 293 out of 784 sessions delivered more than the average energy.

Energy vs. Duration Correlation: 0.45 (moderate positive correlation).

Business Metrics (Pandas)

Highest Demand City: Hyderabad (153 sessions), followed by Delhi and Pune (135 each).

Top-Earning Station: Hitech City Hub (₹5,755.81 from completed sessions).

Most Used Charger Type: DC Fast (268 sessions).

Highest Energy-Consuming Vehicle: SUV (12.62 kWh average per session).

Peak Revenue Month: February (₹9,275.51 from completed sessions).

Most Frequent Payment Method: Debit Card (186 sessions), followed by UPI (165).

Top Revenue Customer Segment: Corporate (₹24,763.05).

Highest Failure Rate: AC Slow chargers (21.71% failed sessions), with all charger types hovering around 20–22%.

Peak Charging Hour: 6:00 AM (42 sessions), with Night and Morning being the busiest periods overall.

💡 Business Recommendations

Reduce Charger Failure Rates: Roughly 1 in 5 sessions fail across all charger types (especially AC Slow). Implementing preventive maintenance and real-time fault alerts can directly recover lost revenue.

Expand Fast-Charging Capacity in High-Demand Hubs: Add more DC Fast units in Hyderabad (especially around Hitech City), Delhi, and Pune to serve high-consumption SUV and Sedan drivers more efficiently.

Launch Targeted Pricing & Corporate Plans: Introduce discounted overnight charging tariffs and dedicated corporate fleet packages to maximize utilization during peak Night and Morning windows.

🚀 How to Run This Project

Open Google Colab.

Upload the .ipynb notebook and EV_Charging_Sessions_Raw_Dataset.csv to your Colab workspace.

Run all cells in sequence to reproduce the cleaned dataset, statistical outputs, and all 11 Matplotlib and Seaborn visualizations.
