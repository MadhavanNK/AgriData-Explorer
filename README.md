# 🌾 AgriData Explorer: Understanding Indian Agriculture with EDA

## 📘 Project Overview
**AgriData Explorer** is a data analytics and visualization project aimed at understanding India's agricultural performance through **Exploratory Data Analysis (EDA)**, **SQL queries**, and **interactive Power BI dashboards**.  
The project focuses on **crop production, yield, and cultivation area** across Indian states and districts — helping farmers, policymakers, and researchers make data-driven decisions.

---

## 🧠 Skills You’ll Learn
- Python scripting and data cleaning  
- Exploratory Data Analysis (EDA)  
- SQL database integration and querying  
- Power BI data visualization and dashboard creation  

---

## 🌍 Domain
**Agriculture** — focused on crop production statistics, yields, and farming area across India.

---

## ❗ Problem Statement
India's agricultural sector, though crucial to its economy, faces challenges due to **complex, fragmented, and hard-to-access datasets**.  
Stakeholders such as farmers, policymakers, and researchers often struggle to analyze trends or make data-driven decisions.  

This project builds a **data visualization platform** that integrates agricultural data from Indian states and districts.  
It provides insights into **crop production, yields, and cultivation areas**, identifying trends, gaps, and regional disparities to support:
- Farmers in optimizing crop choices  
- Policymakers in designing effective interventions  
- Researchers in studying agricultural trends  

---

## 💼 Business Use Cases

### 👩‍🌾 Farmers
- Explore historical crop production/yield data to decide which crops to cultivate.
- Analyze regional productivity and identify improvement areas (soil, irrigation, etc.).

### 🏛️ Policymakers
- Identify low-productivity regions and allocate resources accordingly.
- Analyze yield fluctuations for better **crop insurance and risk management**.

### 🔬 Researchers
- Study the impact of **climate, soil, and irrigation** on crop yields.
- Identify regions suitable for **agricultural innovation** and high-yielding varieties.

---

## 🧩 Approach

### 1️⃣ Data Collection and Cleaning
- Gathered datasets from **government sources and agricultural surveys**.  
- Cleaned and standardized data using **Pandas** (handled missing values, standardized units, and unified column names).

### 2️⃣ Data Analysis (EDA)
- Explored trends, patterns, and correlations between crops, yields, and regions.  
- Identified **top-performing crops, states, and production trends**.

### 3️⃣ Visualization (Python + Matplotlib)
Created charts such as:
- **Bar Charts** – Top producing states for Rice, Wheat, Oilseeds, etc.  
- **Line Graphs** – Sugarcane and Millet production trends over 50 years.  
- **Pie Charts** – Wheat production share by top states.  
- **Scatter Plots** – Relationship between cultivation area and production.  
- **Comparative Plots** – Rice vs. Wheat yield across states.

### 4️⃣ SQL Integration
- Imported cleaned data into **MySQL** (`agri_db`) with a structured schema.  
- Wrote **SQL queries** to analyze and extract insights (listed below).  

### 5️⃣ Power BI Dashboard
- Designed an interactive **Power BI dashboard** for exploring agricultural data dynamically.  
- Added filters, slicers, maps, and charts for region-, crop-, and year-based analysis.

---

## 🧮 SQL Analysis Questions
Below analytical questions were solved and visualized in Power BI:

1. Year-wise Trend of Rice Production Across States (Top 3)  
2. Top 5 Districts by Wheat Yield Increase Over the Last 5 Years  
3. States with Highest Growth in Oilseed Production (5-Year Growth Rate)  
4. District-wise Correlation Between Area and Production (Rice, Wheat, Maize)  
5. Yearly Production Growth of Cotton in Top 5 States  
6. Districts with Highest Groundnut Production in 2020  
7. Annual Average Maize Yield Across All States  
8. Total Area Cultivated for Oilseeds in Each State  
9. Districts with the Highest Rice Yield  
10. Compare Wheat vs Rice Production for Top 5 States (10-Year Period)

---

## 💻 Tech Stack
| Tool | Purpose |
|------|----------|
| **Python (Pandas, Matplotlib)** | Data Cleaning & EDA |
| **MySQL** | Database creation, queries, and integration |
| **Power BI** | Interactive visualization & dashboards |
| **Excel / CSV** | Raw data source |
| **Plotly (optional)** | Interactive Python charts |

---

## 📊 EDA Highlights
- **Top 7 Rice Producing States** – Bar chart  
- **Top 5 Wheat Producing States** – Bar + Pie chart  
- **Top 5 Oilseed States** – Bar chart  
- **Sunflower Production by Top 7 States** – Bar chart  
- **Sugarcane Production (50 Years)** – Line chart  
- **Rice vs Wheat (Last 50 Years)** – Line chart  
- **Groundnut & Soybean Production Trends**  
- **Rice vs Wheat Yield Across States** – Comparative bar chart  

---

## 🧰 Project Workflow
1. **Load dataset** using Pandas from Excel.  
2. **Clean columns**, remove unnecessary fields, handle missing values.  
3. **Create MySQL database (`agri_db`)** and import data.  
4. **Perform EDA** using Matplotlib and Pandas.  
5. **Visualize insights** in Power BI for advanced reporting.  

---

## 🪄 Future Scope
- Integrate **machine learning models** for yield prediction and crop recommendation.  
- Expand Power BI dashboard with **climate and rainfall data**.  
- Build a **web-based interactive platform** for farmers and policymakers.

---

## 📂 Project Structure
```
AgriData_Explorer/
│
├── data/
│   └── ICRISAT-District Level Data.xlsx
│
├── notebooks/
│   └── agri_data_cleaning_and_eda.ipynb
│
├── powerbi/
│   └── agri_dashboard.pbix
│
├── sql/
│   └── agri_queries.sql
│
├── agri_data_cleaned.csv
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ How to Run
1. Clone the repository  
   ```bash
   git clone https://github.com/MadhavanNK/AgriData-Explorer.git
   cd AgriData-Explorer
   ```
2. Install dependencies  
   ```bash
   pip install pandas matplotlib mysql-connector-python
   ```
3. Run the script  
   ```bash
   python agri_data_eda.py
   ```
4. Open the Power BI file (`.pbix`) to explore interactive visuals.

---

## 🧑‍💻 Author
**Madhavan.N.K**  
📍 Data Enthusiast | Python | Power BI | SQL  

---
 
