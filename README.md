# Coffee Sales Dynamic Excel Dashboard

## 📌 Project Overview
This project delivers an end-to-end **Coffee Sales Dashboard** built entirely within **Microsoft Excel**. The analysis tracks retail Coffee Bean sales globally across three countries (US, UK, and Ireland). By gathering fragmented data using advanced lookup formulas and processing it through dynamic pivot tables, this project provides stakeholders with an interactive, self-service reporting tool to monitor seasonal sales trends, customer loyalty impacts, and product performance.

---

## 🛠️ Tech Stack & Tools
* **Software:** Microsoft Excel
* **Data Gathering & ETL:** Advanced Formulas (`XLOOKUP`, Dynamic `INDEX-MATCH`)
* **Data Processing:** Excel Pivot Tables & Power Query
* **User Interface & Interactivity:** Pivot Charts, Timelines, and Interactive Slicers

---

## 💡 Business Case Analysis (STAR Framework)

### 1. Situation (The Context)
A global coffee bean distributor sells four coffee types (**Arabica, Excelsa, Liberica, and Robusta**) across multiple regions. However, the business data was highly fragmented, sitting across three separate transactional tables: *Orders*, *Customers*, and *Products*. Management lacked a unified view to answer critical retail questions: Who are our top customers? Which roast type sells best? Does our loyalty card program actually drive higher revenue?

### 2. Task (The Goal)
My objective was to act as the Data & Analytics Analyst to:
1. **Consolidate and gather** the fragmented data into a single master dataset.
2. **Transform raw logs** into analytical metrics.
3. **Build a dynamic 1-page Excel dashboard** that allows non-technical stakeholders to slice and dice data seamlessly.

### 3. Action (Our Approach)
* **Advanced Data Gathering:** 
  * Populated missing customer attributes (Customer Name, Email, Country) using the modern **`XLOOKUP`** formula.
  * Extracted product parameters dynamically by deploying a traditional, scalable **`INDEX-MATCH`** combination formula to ensure full columns populated in a single swift workflow.
* **Data Aggregation:** Engineered multiple Pivot Tables to calculate complex aggregations, isolating sales over time, regional performance, and top-performing client profiles.
* **UI/UX Dashboard Engineering:** Designed a clean visual interface utilizing coordinated **Pivot Charts** (Line and Bar charts) and connected them to interactive filtering elements to guarantee synchronization across all graphs.

---

## 📊 Interactive Dashboard Features & Slicers

The completed **Coffee Sales Dashboard** includes the following components:

### 📈 1. Visual Reports
* **Total Sales Over Time (Line Chart):** Chronological trend line broken down by the 4 coffee types (Arabica, Excelsa, Liberica, Robusta) to identify seasonality.
* **Sales by Country (Bar Chart):** Clean geographical breakdown comparing market shares between the US, UK, and Ireland.
* **Top 5 Customers Leaderboard:** Identifies the highest-value individual buyers to help the marketing team target VIP rewards.

### 🎛️ 2. Dynamic Controls (Slicers & Timelines)
* **Interactive Timeline Slicer:** Allows stakeholders to dynamically scroll and select specific monthly or yearly date ranges.
* **Roast Type Name Slicer:** Filters the entire dashboard instantly by *Dark, Light, or Medium* roasts.
* **Package Size Slicer:** Segregates performance based on bean packaging volumes (*0.2kg, 0.5kg, 1.0kg, and 2.5kg*).
* **Loyalty Card Slicer:** A binary filter (*Yes / No*) to visually analyze behavioral differences between loyal subscribers and regular walk-ins.

---

## 📸 Dashboard Preview & Interaction
> 💡 *Below is the visual showcase of the fully dynamic and interactive Coffee Sales Dashboard built in Excel.*

![Coffee Sales Dashboard Preview](coffee_dashboard_preview.png)
