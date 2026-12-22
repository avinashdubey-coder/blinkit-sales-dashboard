# BlinkIT Grocery Sales Analysis

**Student:** Avinash Dubey (`@avinashdubey-coder`)  |  **Tool used:** Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook / Google Colab

## 1. Project overview
This project analyzes BlinkIT grocery sales data to give Sapphire IQ management a clear view of overall sales performance, product category drivers, outlet efficiency, and data quality. The analysis turns raw store-level records into practical findings and recommendations for inventory planning and store optimization.

## 2. Dataset
- **Source file:** `BlinkIT Grocery Data.xlsx` (sheet: `BlinkIT Grocery Data`)
- **Size:** 8,523 rows × 12 columns
- **Scope:** 1,559 unique items across 16 product categories (`Item Type`) and 10 outlets (`Outlet Identifier`) established between 2011 and 2022
- **Brief objectives covered:**
  1. Understand the business and its overall sales performance
  2. Verify data reliability (missing values, duplicates, outliers, inconsistent labels)
  3. Identify what drives better sales across products, outlets, and locations
  4. Provide practical business recommendations for management

## 3. Data preparation
- **Missing values:** 1,463 missing values in `Item Weight` (17.17%); 0 missing values in all other 11 columns. After cleaning, 0 missing values remain.
- **Duplicates:** 0 exact duplicate rows found.
- **Outliers & anomalies (IQR check):**
  - `Sales`: range 31.29 to 266.89, 0 IQR outliers.
  - `Item Weight`: range 4.555 to 21.35, 0 IQR outliers.
  - `Item Visibility`: range 0.0000 to 0.3284, 526 zero-visibility records, and 144 IQR outliers above 0.1960. Zero-visibility records were cleaned (0 remaining after cleaning).
- **Label standardization:** Standardized inconsistent `Item Fat Content` labels (`LF` [316] and `low fat` [112] → `Low Fat`; `reg` [117] → `Regular`), resulting in `Low Fat`: 5,517 records and `Regular`: 3,006 records.
- **Derived field:** Added `Fat_Category_Cleaned` to separate non-edible categories (`Health and Hygiene`, `Household`, `Others`) as `Non-Edible`.
- **Cleaned export:** Notebook exports the cleaned dataset to `BlinkIT_Grocery_Data_Cleaned.csv`.

## 4. KPI definitions
- **Total Sales** = sum of `Sales` across all 8,523 records (`1,201,681.49`)
- **Average Sales per Record** = mean of `Sales` (`140.99`; median: `143.01`)
- **Average Customer Rating** = mean of `Rating` (`3.97 / 5.00`; median: `4.00`)
- **Sales Share %** = `(Category or Outlet Total Sales / Overall Total Sales) × 100`
- **Unique Items / Categories / Outlets** = distinct counts of `Item Identifier` (1,559), `Item Type` (16), and `Outlet Identifier` (10)

## 5. Analysis preview
### Sales by Item Type & Outlet Identifier
![Sales by Item Type and Outlet Identifier](sales_by_item_and_outlet.png)

### Sales by Outlet Type & Location Tier
![Sales by Outlet Type and Location Tier](sales_by_outlet_type_and_tier.png)

### Correlation Heatmap of Numeric Features
![Correlation Heatmap](correlation_heatmap.png)

## 6. Key findings
1. **Top categories drive over 40% of sales:** **Fruits and Vegetables** (`178,124.08`, 14.82%), **Snack Foods** (`175,433.92`, 14.60%), and **Household** (`135,976.53`, 11.32%) together contribute **40.74%** of total sales, while **Seafood** (`9,077.87`, 0.76%) and **Breakfast** (`15,596.70`, 1.30%) are the smallest categories.
2. **Low Fat dominates sales volume:** Standardized **Low Fat** items account for **64.60%** of total sales (`776,319.69` across 5,517 records) compared with **35.40%** for **Regular** items (`425,361.80` across 3,006 records), with both averaging a **3.97** rating.
3. **Supermarket Type1 leads outlet revenue:** The 6 **Supermarket Type1** outlets generate **65.54%** of total sales (`787,549.89`). **Supermarket Type2** (`131,477.78`, 10.94%) and **Supermarket Type3** (`130,714.67`, 10.88%) perform similarly per store to individual Type1 outlets (`129,103.96`–`133,103.91`).
4. **Grocery Stores trail sharply in total volume:** **OUT010** (`78,131.57`, 555 records, 6.50% share) and **OUT019** (`73,807.58`, 528 records, 6.14% share) generate roughly 40% less total revenue than supermarket outlets (~926–935 records), even though their average sales per record (`140.78` and `139.79`) and ratings (`3.98` and `4.00`) stay strong.
5. **Tier 3 and Tier 2 drive 72% of revenue:** **Tier 3** (`472,133.03`, 39.29%) and **Tier 2** (`393,150.65`, 32.72%) together deliver **72.01%** of total sales, ahead of **Tier 1** (`336,397.81`, 27.99%). Numeric correlations with `Sales` are very weak (`Item Weight`: `0.0260`, `Rating`: `0.0113`, `Item Visibility`: `-0.0060`, `Outlet Establishment Year`: `-0.0007`), showing outlet count and product assortment matter more than linear visibility or weight.

## 7. Recommendations
1. **Protect stock on top categories:** Keep high availability and prominent placement for **Fruits and Vegetables** (14.82%), **Snack Foods** (14.60%), and **Household** (11.32%), since they generate over 40% of revenue.
2. **Grow assortment in Grocery Stores (OUT010 & OUT019):** Because average item sales and ratings are already strong (`139.79–140.78` avg sales, `3.98–4.00` rating), expanding high-turn daily essentials in **OUT010** and **OUT019** can lift total volume toward supermarket levels.
3. **Prioritize Tier 3 & Tier 2 inventory planning:** Focus replenishment capacity and **Low Fat** SKU depth on **Tier 3** (39.29%) and **Tier 2** (32.72%) outlets, which together produce **72.01%** of revenue.

## 8. How to use this repository
1. Open [`BlinkIT_Grocery_Sales_Analysis.ipynb`](BlinkIT_Grocery_Sales_Analysis.ipynb) in Jupyter Notebook or Google Colab to review every cleaning step, KPI calculation, table, and chart.
2. To re-run the notebook end-to-end, place the raw `BlinkIT Grocery Data.xlsx` dataset in the same directory and execute all cells; the notebook writes `BlinkIT_Grocery_Data_Cleaned.csv`.
3. View the exported analysis charts directly at the repository root (`sales_by_item_and_outlet.png`, `sales_by_outlet_type_and_tier.png`, and `correlation_heatmap.png`).

## 9. Limitations
- The dataset does not include order dates/timestamps, profit/cost figures, or unit quantities, so time-series trends and profit margins cannot be calculated.
- Correlation results reflect linear relationships only and do not establish causation.
- The original `BlinkIT Grocery Data.xlsx` workbook should be added manually if required alongside the notebook and charts (browser automation restricts uploading `.xlsx` files directly).
