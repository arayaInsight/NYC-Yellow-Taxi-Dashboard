# NYC Yellow Taxi Dashboard

This dashboard is created to analyze NYC Yellow Taxi trip data.  
Main file: `NYC Yellow Taxi.pbix` (requires Power BI Desktop to open)

---

## 🎯 Objective
This project involves creating an interactive dashboard from a real-world dataset sourced from Kaggle.  
The main goal is to visualize key trends and insights, making the data easy to explore and understand.

Additional objectives:
- Analyze Yellow Taxi trips in New York City (NYC)  
- Build an interactive dashboard to track trends and key metrics  
- Support data-driven decision-making and visual storytelling

---

## 📊 Data Source

This project uses the **NYC Yellow Taxi Trip Data** from Kaggle.  
The dataset contains detailed taxi trip records in New York City, including pickup and dropoff locations, timestamps, trip distances, fares, and other related information.

- **Source:** [Kaggle – NYC Yellow Taxi Trip Data](https://www.kaggle.com/datasets/elemento/nyc-yellow-taxi-trip-data?select=yellow_tripdata_2015-01.csv)  
- **File example:** `yellow_tripdata_2015-01.csv`  
- **Time period:** January 2015 (Dataset includes multiple months/years files)  
- **Data fields:**  
  - `pickup_datetime`, `dropoff_datetime` – timestamps of the trip  
  - `passenger_count` – number of passengers  
  - `trip_distance` – distance of the trip in miles  
  - `fare_amount`, `tip_amount`, `total_amount` – financial fields  
  - `pickup_location_id`, `dropoff_location_id` – location IDs for pickup and dropoff  
- **Notes:**  
  - The dataset is large; only relevant months/files are used in this dashboard.  
  - Please refer to Kaggle for terms of use and data license.

---

## 🛠 How to Use

### 1️⃣ Install Power BI Desktop
**Install Power BI Desktop if you don’t have it:** [Power BI Desktop Download](https://powerbi.microsoft.com/desktop/)  

### 2️⃣ Open the Dashboard
**Open `NYC Yellow Taxi.pbix` with Power BI Desktop**  

### 3️⃣ Explore and Analyze
**Explore and analyze the dashboard as needed**

---

## 📁 File Structure
```
NYC-Yellow-Taxi-Dashboard/
├─ NYC Yellow Taxi.pbix # Main Power BI dashboard file
├─ .gitattributes # Git LFS configuration
├─ README.md # This file
```

---

## ⚡ Updating the Dashboard

1️⃣ Add Updated File
```bash
git add "NYC Yellow Taxi.pbix" 
```
2️⃣ Commit Changes
```
git commit -m "Update dashboard with new analysis"
```
3️⃣ Push to GitHub
```
git push origin main
```
Git LFS handles large file storage automatically for files like .pbix.
