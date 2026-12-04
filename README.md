
# 📊 Superstore Sales & Profit Analysis Dashboard


## 📌 Project Overview

The **Superstore Sales & Profit Analysis Dashboard** is an interactive **Business Intelligence** project built with **Microsoft Power BI**. It analyzes the **Sample Superstore** dataset to give a clear view of:

- 💰 Sales and profit performance
- 📦 Quantity sold
- 🏷️ Discounts applied
- 🗃️ Product category performance
- 🌍 Regional performance

The report combines **KPI cards**, **charts**, **slicers**, and **filters** with a **custom theme**, so users can explore the data themselves instead of reading static tables. A dedicated **Order Details** page provides a drill-down view of the underlying records.

> 🎓 **Academic Context:** Developed by **Om Joshi**, an Information Technology student, as a college project in Business Intelligence & Data Analytics.

---

## 🎯 Project Objectives

| # | Objective |
|---|-----------|
| 1 | Build an interactive Power BI dashboard from the Sample Superstore dataset |
| 2 | Track key business metrics: **Sales, Profit, Quantity, and Average Discount** |
| 3 | Compare **sales across product categories** |
| 4 | Compare **profit across regions** |
| 5 | Enable dynamic exploration using **slicers** and **cross-filtering** |
| 6 | Highlight the **Top 5 Sub-Categories by Sales** using a visual-level filter |
| 7 | Provide an **Order Details** report page for transaction-level review |
| 8 | Apply a **custom theme** and professional formatting for a polished look |

---

## 🛠️ Tools & Technologies

| Category | Tool / Technology | Purpose |
|----------|-------------------|---------|
| 📊 BI Tool | **Microsoft Power BI Desktop** | Dashboard design and report development |
| 🗄️ Data Source | **CSV file** (Sample Superstore) | Raw retail transaction data |
| 🔧 Version Control | **Git & GitHub** | Project hosting and commit history |
| 📝 Documentation | **Markdown** | Project README |

---

## 🗂️ Dataset Information

| Property | Details |
|----------|---------|
| **Dataset Name** | Sample Superstore |
| **File** | `dataset/Sample-Superstore.csv` |
| **Subject** | Orders, products, customers, sales, profit, and discounts |

### 🔑 Important Columns

The columns below are those in the standard Sample Superstore dataset that are relevant to this dashboard.

| Column | Description | Used In |
|--------|-------------|---------|
| `Category` | Product category | Sales by Category chart, Category slicer |
| `Sub-Category` | Product sub-category | Top 5 Sub-Categories by Sales filter |
| `Region` | Sales region | Profit by Region chart, Region slicer |
| `Sales` | Revenue from the order line | Total Sales KPI |
| `Profit` | Profit from the order line | Total Profit KPI, Profit by Region chart |
| `Quantity` | Units sold | Total Quantity KPI |
| `Discount` | Discount applied | Average Discount KPI |

> 📌 *Additional columns (such as Order ID, Order Date, Customer Name, City, State) appear in the Order Details page. Column names may vary slightly depending on your copy of the file.*

---

## ✨ Dashboard Features

| | Feature | Description |
|---|---------|-------------|
| 💰 | **Total Sales KPI** | Card showing overall sales |
| 📈 | **Total Profit KPI** | Card showing overall profit |
| 📦 | **Total Quantity KPI** | Card showing total units sold |
| 🏷️ | **Average Discount KPI** | Card showing the average discount |
| 📊 | **Sales by Category** | Bar chart comparing categories by sales |
| 🌍 | **Profit by Region** | Bar chart comparing regions by profit |
| 🎛️ | **Region Slicer** | Filter the whole page by region |
| 🎛️ | **Category Slicer** | Filter the whole page by category |
| 🔗 | **Interactive Cross-Filtering** | Selecting a visual element filters the other visuals |
| 🧰 | **Page-Level Filters** | Filters that apply to every visual on the page |
| 🥇 | **Top 5 Sub-Categories by Sales** | Top N filter to focus on the best performers |
| 📋 | **Order Details Report Page** | Separate page with detailed order records |
| 🎨 | **Custom Dashboard Theme** | Custom JSON theme for consistent branding |
| 🏷️ | **Data Labels & Formatting** | Clear labels and professional visual formatting |

---

## 🖼️ Screenshot Gallery


### 📊 Dashboard Home Page

<div align="center">

<img width="2730" height="1536" alt="Home Page Of Dashboard" src="https://github.com/user-attachments/assets/c002e2e6-f233-435e-be44-01e885098683" />

</div>

### 📊 Main Dashboard

<div align="center">

<img width="2752" height="1536" alt="Superstore Sales Dashboard" src="https://github.com/user-attachments/assets/cbe53536-24c6-484e-92bf-307fc2f01672" />


</div>

### 📋 Order Details Page

<div align="center">

<img width="2584" height="1632" alt="Dataset Of Superstore" src="https://github.com/user-attachments/assets/a9f5cc40-a90b-4ccf-a629-dce120664084" />


</div>

---

## 📈 KPI Explanation

| KPI | What It Shows | Why It Matters |
|-----|---------------|----------------|
| 💰 **Total Sales** | Sum of sales for the current filter selection | Measures overall revenue |
| 📈 **Total Profit** | Sum of profit for the current filter selection | Shows how much of the revenue turned into profit |
| 📦 **Total Quantity** | Sum of units sold | Indicates sales volume |
| 🏷️ **Average Discount** | Average discount applied to orders | Helps assess how discounting relates to profit |

> ℹ️ All KPI cards respond to the slicers and cross-filtering, so the numbers update for any Region or Category selection.

---

## 💹 Sales & Profit Analysis

### 📊 Sales by Category
A bar chart compares **sales across product categories**, showing which categories contribute most to revenue. Data labels make exact values easy to read.

### 🌍 Profit by Region
A bar chart compares **profit across regions**, showing where the business earns the most and where profit lags.

### 🥇 Top 5 Sub-Categories by Sales
A **Top N filter** limits the view to the five best-selling sub-categories, keeping the dashboard focused.

> 💡 Combine **Sales by Category** with **Profit by Region** and the **Average Discount** KPI to compare revenue, profit, and discounting side by side.

---

## 🎛️ Slicers & Cross-Filtering

| Feature | Behavior |
|---------|----------|
| **Region Slicer** | Choose one or more regions; all visuals and KPI cards update |
| **Category Slicer** | Choose one or more categories; all visuals and KPI cards update |
| **Cross-Filtering** | Click a bar in one chart to filter the other visuals |
| **Clear Selection** | Click the selected bar again (or use the slicer's clear option) to reset |

---

## 🔍 Filters & Report Pages

### 🧰 Filter Types Used

| Filter Level | Usage in This Project |
|--------------|-----------------------|
| **Page-Level Filters** | Apply to all visuals on a report page |
| **Visual-Level Filter (Top N)** | Shows only the Top 5 Sub-Categories by Sales |

### 📄 Report Pages

| Page | Content |
|------|---------|
| 📊 **Dashboard** | KPI cards, Sales by Category, Profit by Region, slicers |
| 📋 **Order Details** | Detailed order-level records for deeper analysis |

---



| Path | Description |
|------|-------------|
| `README.md` | Project documentation |
| `Superstore_Sales_Analysis.pbix` | Original Power BI report file |
| `dataset/` | Original Sample Superstore dataset |
| `screenshots/` | Dashboard and report page screenshots |

---

## 🚀 How to Use the Dashboard

1. **View the KPIs** at the top for Total Sales, Total Profit, Total Quantity, and Average Discount.
2. **Use the Region slicer** to focus on one or more regions.
3. **Use the Category slicer** to focus on specific product categories.
4. **Click a bar** in Sales by Category or Profit by Region to cross-filter the other visuals.
5. **Review the Top 5 Sub-Categories** to see the best sellers by sales.
6. **Open the Order Details page** from the page tabs at the bottom to review individual orders.
7. **Reset filters** by clearing the slicer selections or clicking the selected bar again.

---

## 🎬 Project Demonstration
  <a href="https://drive.google.com/file/d/1BY7k366yy5UR9xbKaptdY6kr0KsXhRBR/view?usp=sharing">
    <img src="https://img.shields.io/badge/🎬%20Project%20Video-success?style=for-the-badge">
  </a>
</p>

---

