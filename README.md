# TastyBites Product Pricing & Profitability Analysis

An Excel-based analysis of TastyBites' orders to find which products earn real profit, how discounts affect margins, and where prices and promotions can be improved without losing customers.

## Business Problem

TastyBites sells thousands of items across multiple cities, yet several best-selling products earn very little profit. Heavy discounts and promotions are cutting margins, and management needs to know where.

## Project Objectives

- Find high- and low-profit products and categories
- Measure the impact of discounts on margins
- Spot high-sales, low-profit items
- Find products that are safe to reprice
- Recommend promotions and bundles to lift profit

## Dataset

**File:** `tastybites_orders.csv`

| Detail | Value |
| --- | --- |
| Orders | 5,200 |
| Order lines | 10,715 |
| Products | 16 |
| Categories | 6 |
| Cities | 8 |
| Period | Nov 2024 - Nov 2026 |

**Columns:** Order_ID, Order_Date, City, Customer_ID, Category, Product, Quantity, Unit_Price, Unit_Cost, Discount_Pct, Promo_Type, Revenue, Total_Cost

## Data Cleaning

- **Discount_Pct missing in 469 rows (4.4%):** recovered from Revenue / (Quantity x Unit_Price)
- **Category had 25 spellings in 641 rows:** standardized to 6 names

## Key KPIs

- Revenue per Product
- Profit Margin = Profit / Revenue x 100
- Units Sold
- Discount Impact
- Profit Contribution
- Average Order Value (AOV)

## Tools Used

- Microsoft Excel (Pivot Tables, formulas, charts, dashboard)

## Dashboard Highlights

| Revenue | Profit | Margin | Units Sold | AOV | Discount Loss |
| --- | --- | --- | --- | --- | --- |
| Rs. 31.6L | Rs. 13.1L | 41.6% | 16,960 | Rs. 607 | Rs. 2.0L |

## Key Findings

1. **Revenue and profit:** Main Course leads with 32.6% of total profit. Burgers bring 16% of revenue but only 8% of profit. Pepperoni Pizza earns the most revenue (Rs. 4.68L) but ranks 5th in profit.
2. **Discount impact:** Margin falls from 49.3% with no discount to 17.0% at 25% off. Discounts gave away Rs. 2.0L, about 13% of potential profit.
3. **High sales, low profit:** Classic Veg Burger sells the most (1,853 units) at only 18.6% margin. Chicken Burger and Pepperoni Pizza also sell heavily at 20.5% and 23.6% margin.
4. **Repricing:** 6 products show 5% or less volume lift even at 15%+ discounts, so a 5-8% price rise is unlikely to hurt volume.
5. **Promotions and bundles:** Burgers and Pepperoni respond strongly to discounts (36-47% lift), so their prices should not be raised.

## Recommendations

- Raise prices 5-8% on the 6 low-response items (Butter Chicken Bowl, French Fries, Gulab Jamun, Chocolate Brownie, Ice Cream Sundae, Mango Shake)
- Cap discounts at 10% on Burgers and Pepperoni Pizza
- Launch a Burger + Fries + Drink combo at 10% off
- Move promotions to high-margin Beverages, Desserts, and Sides
- A/B test changes in 2 cities first

| Action | Estimated Profit Uplift |
| --- | --- |
| Price +8% on 6 items | Rs. 49K |
| Cap deep discounts | Rs. 36K |
| Burger combo | Rs. 30K |
| **Total** | **Rs. 1.15L (+8.8%)** |

**Note:** Estimates assume 3% volume loss on repriced items, 10% volume loss when deep discounts are capped, and higher fries and drink attach on burger orders.

## Repository Structure

```
TastyBites_Pricing_Profitability/
├── data/
│   └── tastybites_orders.csv
├── TastyBites_Pricing_Profitability.xlsx
├── TastyBites_Pricing_Profitability.pptx
├── images/
│   └── dashboard.png
└── README.md
```

## How to Use

1. Download or clone the repository.
2. Open `TastyBites_Pricing_Profitability.xlsx` in Microsoft Excel.
3. Explore the dashboard and filter results by product, category, city, and discount level.

## Author

**Kuldeep Kumar**
[LinkedIn](https://www.linkedin.com/in/kuldeep-kumar-a82833269/) | [GitHub](https://github.com/Kuldeep225301) | [Portfolio](https://portfolio-profile-navy.vercel.app/)
