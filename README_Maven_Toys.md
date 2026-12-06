# Maven Toys Sales Dashboard (Power BI)

An interactive Power BI dashboard that tracks sales performance for **Maven Toys**, a chain of toy stores. It covers revenue, profit, and order volume over time and by product category, with slicers for drilling into specific categories and stores.

> **File:** `maven_dashboard.pbix`

---

## Overview

The dashboard helps answer:

- How much **revenue** and **profit** is the business generating, and how are they trending month by month?
- How many **orders** are placed, and which **product categories** drive them?
- How do results change for a specific **store** or **product category**?

## Key Numbers

Calculated from the data loaded in the model (Jan 1, 2022 to Sep 30, 2023):

| KPI | Value |
|---|---|
| Total Revenue | $14,444,572 |
| Total Profit | $4,014,029 (about 27.8% margin) |
| Total Orders | 829,262 |
| Units Sold | 1,090,565 |
| Products | 35 across 5 categories |
| Stores | 50 across 29 cities |

### Results by Product Category

| Category | Orders | Revenue | Profit |
|---|---|---|---|
| Toys | 221,227 | $5,093,241 | $1,079,527 |
| Art & Crafts | 220,673 | $2,705,364 | $753,354 |
| Games | 157,006 | $2,226,836 | $673,993 |
| Sports & Outdoors | 131,331 | $2,172,360 | $505,718 |
| Electronics | 99,025 | $2,246,771 | $1,001,437 |

**Highlights**
- **Toys** is the largest category by both orders and revenue.
- **Electronics** has the fewest orders, but it earns nearly as much profit as Toys ($1.00M vs. $1.08M), so it has the highest margin.
- **Art & Crafts** matches Toys in order volume but brings in about half the revenue.

## Dashboard Page

**Page 1** (1280 x 720)

| Visual | Type | Fields |
|---|---|---|
| Total Orders | KPI with trend line | `Total orders`, trend by `Start of Month` |
| Total Profit | KPI with trend line | `Total profit`, trend by `Start of Month` |
| Total Revenue | KPI with trend line | `Total Revenue`, trend by `Start of Month` |
| Orders by Category | Column chart | `Product_Category` vs. `Total orders` |
| Revenue & Profit over Time | Line chart | Date hierarchy (Date / Quarter) vs. `Total Revenue`, `Total profit` |
| Product Category | Slicer | `Product_Category` |
| Store Name | Slicer | `Store_Name` |

## Data Model

Star schema with `sales` as the fact table.

```
 products ──┐                  ┌── stores
            │  M:1        M:1  │
            ├──── sales ───────┤
            │                  │
 calendar ──┘                  └── (inventory also links to
              (M:1 on Date)          products and stores)
```

| Table | Description | Key Columns |
|---|---|---|
| **sales** (fact) | One row per sale | `Sale_ID`, `Date`, `Store_ID`, `Product_ID`, `Units` |
| **products** | Product catalog | `Product_ID`, `Product_Name`, `Product_Category`, `Product_Cost`, `Product_Price` |
| **stores** | Store details | `Store_ID`, `Store_Name`, `Store_City`, `Store_Location`, `Store_Open_Date` |
| **calendar** | Date dimension | `Date`, `Start of Month`, `Start of Week`, `Year`, `Quarter` |
| **inventory** | Stock levels | `Store_ID`, `Product_ID`, `Stock_On_Hand` |

**Relationships (all many-to-one, single direction)**
`sales[Store_ID]` → `stores[Store_ID]`, `sales[Product_ID]` → `products[Product_ID]`, `sales[Date]` → `calendar[Date]`, `inventory[Store_ID]` → `stores[Store_ID]`, `inventory[Product_ID]` → `products[Product_ID]`

## DAX

**Measures**

```dax
Total Revenue = SUM(sales[Revenue])
Total profit  = SUM(sales[Profit])
Total orders  = DISTINCTCOUNT(sales[Sale_ID])
```

**Calculated columns in `sales`**

```dax
price   = RELATED(products[Product_Price])
cost    = RELATED(products[Product_Cost])
Revenue = sales[Units] * sales[price]
Profit  = sales[Revenue] - (sales[cost] * sales[Units])
```

## Data Preparation (Power Query)

- All five tables are loaded from CSV files (`sales`, `products`, `stores`, `inventory`, `calendar`).
- Headers are promoted and data types are set (dates, integers, and currency for product cost and price).
- The `calendar` table gets extra columns: **Start of Month**, **Start of Week**, **Year**, and **Quarter**.

## Dataset

The data is the **Maven Toys** sample dataset published by [Maven Analytics](https://mavenanalytics.io/data-playground) (Toy Store Sales data), a fictional toy store chain operating in Mexico.

## How to Use

1. Open `maven_dashboard.pbix` in **Power BI Desktop**.
2. Use the **Product Category** and **Store Name** slicers to filter every visual.
3. To refresh with your own data, open **Transform data → Data source settings** and point each query to the folder containing the CSV files. The original file paths are local (`F:\data\Maven+Toys\Maven Toys Data\`).

## Tools & Skills Demonstrated

- Power BI Desktop and Power Query
- Star-schema data modeling
- DAX measures and calculated columns
- KPI cards, trend visuals, and slicers
- Business metrics: revenue, profit, margin, order volume

## Author

**Abdallah Salah**
