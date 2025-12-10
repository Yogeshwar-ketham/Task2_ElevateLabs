# Task 2: Adidas US Sales Analysis

## 🚀 Objective
The goal of this task was to design an interactive dashboard using **Tableau** to analyze Adidas sales performance across the United States. The analysis focuses on identifying high-value retailers, regional sales dominance, and product profitability.

## 🛠️ Tools Used
- **Tableau** (for visualization and dashboarding)
- **Microsoft Excel** (for initial data cleaning and formatting)
- **Dataset:** Adidas US Sales Dataset (Kaggle)

## 🧹 Data Cleaning Process
Before visualization, the raw dataset required manual preprocessing in Excel:
1. **Header Correction:** Removed non-standard header rows (logo/titles) from the top of the file to ensure Tableau read column names (`Retailer`, `Region`, `Product`) correctly.
2. **Type Validation:** Verified that `Total Sales` and `Operating Profit` were recognized as numerical measures.

## 📊 Key Business Insights

### 1. Retailer Performance (Bar Chart)
- **Visualization:** Retailer vs. Total Sales (colored by Operating Profit).
- **Insight:** **West Gear** and **Foot Locker** are the top two retailers by volume. However, Foot Locker shows a slightly higher operating margin in specific regions, making it a more profitable partner per unit.

### 2. Geographic Dominance (Map)
- **Visualization:** Sales by State.
- **Insight:** Sales are heavily concentrated in **major coastal cities** (New York, San Francisco, Miami). The Midwest region remains an untapped market with lower sales density.

### 3. Product Strategy (Bar Chart)
- **Visualization:** Sales by Product Category.
- **Insight:** **Men's Street Footwear** is the clear best-seller, outperforming apparel categories significantly.

## 📉 Final Dashboard
The dashboard combines these views to allow management to drill down into specific regions and see which retailers are driving the most profit.

![Dashboard Screenshot](Adidas_Dashboard.png)
*(Note: Ensure the file name matches your uploaded screenshot)*
