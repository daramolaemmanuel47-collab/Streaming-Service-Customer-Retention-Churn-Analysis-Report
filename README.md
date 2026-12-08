# Streaming-Service-Customer-Retention-Churn-Analysis-Report
Data Analytics project showcasing Streaming Service Customer Retention and Churn using Ms Excel and Power BI
# 🎬 Streaming Service Customer Retention & Churn Analysis

An end-to-end data analytics project investigating the behavioural, financial, and content-related drivers behind customer churn for a subscription streaming service. This repository covers the full analytics lifecycle—from Python exploratory data analysis (EDA) and SQL querying to interactive Power BI dashboarding and executive reporting.

---

## 📌 Overview
Customer churn directly erodes monthly recurring revenue (MRR). The objective of this project is to identify why subscribers cancel their accounts, quantify the revenue at risk, and recommend targeted retention strategies. 

Across **963 customer records** generating **£11,935.01 in MRR**, the analysis uncovered an **overall churn rate of 17.55%**, representing **£2,304.50 (19.31%)** in lost monthly revenue.

---

## 📂 Dataset
* **Source:** Subscription Service Churn Dataset (`Subscription_Service_Churn_Dataset.csv`)
* **Dimensions:** 963 rows × 21 columns
* **Key Attributes:**
  * **Account & Billing:** `CustomerID`, `AccountAge`, `SubscriptionType` (Basic, Standard, Premium), `MonthlyCharges`, `TotalCharges`, `PaymentMethod`
  * **Engagement & Usage:** `ViewingHoursPerWeek`, `AverageViewingDuration`, `ContentDownloadsPerMonth`, `DeviceRegistered`
  * **Content & Satisfaction:** `ContentType` (Movies, TV Shows, Both), `GenrePreference`, `UserRating`, `SupportTicketsPerMonth`
  * **Target Variable:** `Churn` (`1` = Churned, `0` = Retained)

---

## 🛠️ Tools & Technologies
* **Power Query (M) & DAX:** ETL pipeline automation, custom tier binning, and dynamic KPI measure creation.
* **Microsoft Power BI:** Interactive executive dashboard with custom theme colours, slicers, and semantic visuals.
* **Microsoft Word & Gamma:** Executive written report and stakeholder presentation deck.

---

## 🔄 Project Steps

### 1. Exploratory Data Analysis & Cleaning (Python & Power Query)
* **Missing Charge Imputation:** Backfilled missing `MonthlyCharges` using `TotalCharges / AccountAge` and imputed remaining nulls using mean monthly charges grouped by `SubscriptionType`, then recalculated `TotalChargesnew`.
* **Standardization:** Replaced blank entries across `SubscriptionType`, `PaymentMethod`, `DeviceRegistered`, and `GenrePreference` with `"Unknown"`.
* **Feature Engineering:** Created categorical tiers for continuous variables to simplify reporting:
  * `ViewingHoursCategories`: *Light Viewer* (< 10 hrs), *Moderate Viewer* (10–24.9 hrs), *Heavy Viewer* (25+ hrs).
  * `UserRatingCategories`: *Not Rated* (nulls), *Low* (< 2.5), *Average* (2.5–3.9), *High* (4.0+).

### 3. Data Modelling & Visualization (Power BI)
* Built custom DAX measures (`Overall Churn Rate`, `Total Monthly Revenue`, `Revenue Lost to Churn`).
* Designed an interactive report featuring KPI cards, dynamic slicers (`ContentType`, `SubscriptionType`), clustered bar charts, and engagement scatter plots.

### 4. Reporting & Presentation (Word & Gamma)
* Compiled methodology, data tables, and strategic recommendations into a formal executive report (`.docx` / `.pdf`).
* Generated an executive slide deck using **Gamma** to communicate insights to non-technical stakeholders.

---

## 📊 Dashboard
![Power BI Dashboard Preview](assets/dashboard_preview.png)
*(Note: Replace the path above with your dashboard screenshot location in the repository, or view the interactive `.pbix` file in the `/powerbi` folder.)*

### Dashboard Highlights
* **Executive KPI Strip:** Tracks Total Customers (`963`), Monthly Revenue (`£11.9K`), Average Support Tickets (`4`), Average Tenure (`57.52 months`), Average Weekly Viewing (`21.03 hrs`), and Overall Churn Rate (`17.55%`).
* **Interactive Slicers:** Filter all visuals dynamically by **ContentType** and **SubscriptionType**.
* **Behavioural Breakdowns:** Compares churn across viewing tiers, rating categories, content formats, monthly downloads, and genre preferences.

---

## 🔍 Key Results & Insights
1. **Disproportionate Revenue Loss:** Churned users make up **17.55%** of customers but account for **19.31% (£2,304.50)** of monthly revenue, indicating higher cancellation rates among higher-paying plans.
2. **Weekly Engagement Protects Retention:** **Heavy Viewers** (25+ hrs/week) maintain the lowest churn rates (**~10%–16%**), whereas Light and Moderate viewers exceed **20% churn** on Basic and Standard tiers.
3. **Offline Downloads Drive Loyalty:** Retained subscribers generate **~20,000 monthly downloads** evenly across Movies and TV Shows, while churned users show negligible download activity.
4. **Targeted Genre & Rating Risks:** Low-rated **Premium Comedy** and **Premium Drama** subscribers represent the largest high-value churn pockets, while **Basic Sci-Fi** viewers show the highest relative churn rate (**~29%**).

---

## 🚀 How to Run

### Prerequisites
* Microsoft Power BI Desktop

### Setup Instructions
1. **Clone the Repository:**
   ```bash
   git clone https://github.com
   cd streaming-churn-analysis
   ```
2. **Explore the Power BI Dashboard:**
   * Open `powerbi/Streaming_Churn_Dashboard.pbix` in **Power BI Desktop**.
   * Update the data source path under **Transform data > Data source settings** if prompted, then click **Refresh**.
3. **View Reports & Presentation:**
   * Access the full written report in `reports/Streaming_Customer_Churn_Report.pdf` and the Gamma presentation link/deck in `reports/presentation.pdf`.

---

## 📬 Contact
**[Emmanuel Daramola]** – Data Analyst  
[LinkedIn](https://linkedin.com/in/emmanuel-daramola-6a4075a9) | [Portfolio Website](https://yourportfolio.com) | [Email](mailto:daramolaemmanuel47@gmail.com)
