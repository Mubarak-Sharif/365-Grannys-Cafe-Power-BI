<div align="center">

# ☕ 365 Granny's Cafe
### Power BI Analytics for a Meal-Kit Subscription Business

*From 11 raw data sources to one interactive report: cleaned in Power Query, modeled, and analyzed with DAX.*

[Overview](#-overview) • [Key Results](#-key-results) • [Report Pages](#-report-pages) • [Data Model](#-data-model--preparation) • [How to Use](#-how-to-use)

</div>

---

![Executive Dashboard](executive-dashboard.png)

---

## 🎯 Overview

365 Granny's Cafe sells meal kits through subscription plans. This project cleans and models data on customers, meal kits, payments, shipments, reviews and subscription plans, then presents it in a **3-page Power BI report** for executive, regional and plan-level decisions.

📄 The full project brief is in [`Project_Brief.pdf`](Project_Brief.pdf).

## 📈 Key Results

| 💰 Revenue | 📦 Meal Kits | 🚚 Shipments | ⭐ Avg Rating |
|:---:|:---:|:---:|:---:|
| **$4.32M** | **144.12K** | **56.14K** | **4.51** |

### 💡 Insights

- 🗺️ **Northeast leads** with **$1.71M** (about 40% of revenue), followed by West ($1.12M) and Midwest ($0.88M). **South is the lowest** at $0.60M.
- 📈 Monthly meal kits grow steadily and **peak in December (~22K)**.
- 🥇 Top subscription plan by revenue: **4 meal kits / 3 servings ($867.88K)**.
- ⭐ Average rating of **4.51** is just below the **4.70 target**, a clear area to improve.
- 📊 **Latest month vs previous month:** revenue **$463.73K vs $419.19K (+10.62%)** and meal kits **16.84K vs 12,764 (+31.96%)**.

## 📑 Report Pages

| Page | What it shows |
|---|---|
| 🏠 **Dashboard** | KPIs, monthly meal kits, revenue by region, month-over-month cards, rating gauge, revenue by subscription plan |
| 🧭 **Division Level** | Region selector, SLA achievement gauge, revenue by state, cuisine-wise meal kits and ratings, monthly revenue trend |
| 🗺️ **Map** | Revenue by state and region on an interactive map |

## 🧩 Data Model & Preparation

A star-schema style model with **11 tables**, including a dedicated Measure Table for all DAX measures.

**🧹 Power Query**

- Merged cuisine types into meal kits
- Appended the 2020 and 2021 payments files from a folder
- Grouped shipping details to find the most popular meal kit
- Built a calendar table (Year, Month, Month Name, Start of Month, Quarter, Day Name, Start of Week)

<details>
<summary><b>🧮 DAX columns and measures (click to expand)</b></summary>

<br>

**Calculated columns**

- `DaysInTransit`, `ExtendedTransit`, `DaysInTransitBucket`
- `ProcessingLag`, `ShippedWithinSLA`
- `Total` (subtotal + 7% tax on subtotal + shipping)
- `SubscriptionPlanDesc`, `LoyaltyMember`

**Measures**

- Revenue, # Meal Kits, # of Shipments, Average Rating
- Target Rating, SLA Target, Within SLA %
- Previous Month Revenue, Previous Month # Meal Kits

</details>

<details>
<summary><b>🗂️ Data sources (click to expand)</b></summary>

<br>

| File | Content |
|---|---|
| `Customers`, `States` | Customers and their states / regions |
| `Meal Kits`, `Cuisine Types` | Meal kits and cuisine types |
| `Subscription Plans` | Subscription plans |
| `Payments 2020`, `Payments 2021` | Payments, combined from a folder |
| `Shipments`, `Shipping Details` | Shipments and the meal kits in each |
| `Reviews` | Customer reviews and ratings |
| `Calendar` | Date table |

</details>

## 📁 Repository Structure

| Path | Description |
|---|---|
| `365-Grannys-Cafe-Power-BI-Project.pbix` | Power BI report |
| `Dataset/` | Source datasets |
| `Project_Brief.pdf` | Project brief |
| `executive-dashboard.png` | Dashboard preview |

## 🚀 How to Use

1. ⬇️ Download the `.pbix` file
2. 💻 Open it in **Power BI Desktop** (the data is already loaded)
3. 🔍 Explore the pages and filters. To refresh data, point Power Query to the `Dataset/` folder

## 🛠️ Tools

`Power BI Desktop` • `Power Query` • `DAX` • `Data Modeling`

---

## 👤 Author

**Mubarak Sharif**  
Data Analyst | Power BI • SQL • Excel • Python

🔗 [LinkedIn](https://www.linkedin.com/in/mubarak-sharif) • 💻 [GitHub](https://github.com/Mubarak-Sharif)
