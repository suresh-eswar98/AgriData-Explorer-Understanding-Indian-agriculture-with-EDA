# 📊 AgriData Explorer: Understanding Indian Agriculture with EDA  

## 📌 Project Overview  
India's agricultural sector is vital for the economy, but managing agricultural data remains a challenge due to its fragmented nature and lack of easy access.  
This project aims to build a **data visualization and analytics platform** for agricultural statistics in India — focusing on crop production, yields, and cultivated area.  

The solution integrates **Python (EDA + data cleaning), SQL (database design & queries), and Power BI (dashboards)** to provide actionable insights for **farmers, policymakers, and researchers**.  

---

## 🎯 Objectives  
- Collect, clean, and organize agricultural datasets.  
- Perform **exploratory data analysis (EDA)** to understand production trends and yield patterns.  
- Develop **interactive dashboards** in Power BI for state, district, and crop-level insights.  
- Support **business use cases**:  
  - 📌 Farmers: Crop choice optimization.  
  - 📌 Policymakers: Regional productivity analysis, subsidy allocation.  
  - 📌 Researchers: Trend analysis, climate/crop impact studies.  

---

## 🛠️ Skills Gained  
- Python scripting for **data cleaning and EDA**  
- SQL for **database design, querying, and analysis**  
- Power BI for **data visualization and dashboarding**  
- Data preprocessing and handling missing/inconsistent values  
- Domain understanding in **agricultural data & crop statistics**  

---

## 📂 Dataset  
**Source:** [ICRISAT District Level Data]  

### Key Fields  
- `Dist Code` | `State Code` | `State Name` | `Dist Name` | `Year`  
- Crop-wise: `AREA (1000 ha)` | `PRODUCTION (1000 tons)` | `YIELD (Kg/ha)`  
- Major crops: Rice, Wheat, Maize, Oilseeds, Sugarcane, Cotton, Groundnut, Sunflower, Soybean, etc.  
- Additional: Fruits, Vegetables, Pulses, Fodder  

---

## 🧹 Data Preparation  
- Handle **missing values**.  
- Standardize **units** (hectares, tons, kg/ha).  
- Normalize tables in SQL with **primary keys** (`State Code`, `Dist Code`, `Year`).  
- Create relationships for Power BI analysis.  

---

## 🔍 Exploratory Data Analysis (EDA)  
Sample Plots:  
- 📊 Top 7 rice-producing states (Bar chart)  
- 📊 Top 5 wheat-producing states & % share (Bar + Pie chart)  
- 📊 Oilseed production by top 5 states  
- 📊 Sunflower production by states  
- 📈 Sugarcane production over 50 years (Line chart)  
- 📈 Rice vs Wheat production trends (50 years)  
- 📊 Rice production by West Bengal districts  
- 📊 Top 10 wheat production years in Uttar Pradesh  
- 📊 Millet, Sorghum, Soybean, and Groundnut production insights  

---

## 📑 SQL Business Questions  
Queries designed to extract insights:  
1. Year-wise trend of rice production (Top 3 states)  
2. Top 5 districts by wheat yield growth (last 5 years)  
3. States with highest oilseed growth rate (5 years)  
4. District-wise correlation: area vs production (Rice, Wheat, Maize)  
5. Yearly cotton production growth (Top 5 states)  
6. Highest groundnut-producing districts (2020)  
7. Annual average maize yield (all states)  
8. Total oilseeds area cultivated (state-wise)  
9. Highest rice yield districts  
10. Wheat vs Rice production comparison (Top 5 states, 10 years)  

---

## 📊 Power BI Dashboard Features  
- **Geographical Heatmaps** – Crop yields by state/district.  
- **Trend Lines** – Historical production/yield analysis.  
- **Bar/Column Charts** – Crop comparisons across states.  
- **Scatter Plots** – Correlation (area vs yield, inputs vs output).  
- **KPI Indicators** – Target vs actual yields.  
- **Interactive Filters & Slicers** – Crop, region, year.  

---

## 📈 Results & Insights  
- ✅ Identified **high vs low productivity regions**.  
- ✅ Tracked **50-year production/yield trends**.  
- ✅ Provided **recommendations** for farmers on crop selection.  
- ✅ Supported policymakers in subsidy allocation and yield improvement.  

---

## 📏 Project Evaluation Metrics  
- **Accuracy of visualizations** (clear, consistent, correct).  
- **Performance of dashboards** (fast, responsive).  
- **User engagement** (interactive slicers, charts).  
- **Completeness of dataset** (all relevant fields included).  
- **User satisfaction** (feedback from farmers, researchers, policymakers).  

---

## 📦 Deliverables  
- 🐍 Python scripts for **data cleaning & EDA**  
- 🗄️ SQL database with **normalized tables & queries**  
- 📊 Power BI dashboards for **interactive insights**  
- 📄 Documentation (process, challenges, solutions)  

---

## 🏷️ Tech Stack  
- **Python** (pandas, matplotlib/plotly)  
- **SQL** (PostgreSQL / MySQL)  
- **Power BI**  
- **Excel/CSV** (raw data sources)  

---

## 📜 License  
This project is developed for **educational purposes**. Data belongs to **ICRISAT** and respective government sources.  
