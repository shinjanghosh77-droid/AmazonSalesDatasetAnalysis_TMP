# Amazon Sales Data Analysis

An exploratory data analysis of 100,000 Amazon orders placed between 2020 and 2024. The project examines sales patterns across product categories, brands, payment methods, order statuses, countries and time.

## Contents

- [Objectives](#objectives)
- [Dataset](#dataset)
- [Analysis framework](#-analysis-framework-5-phase-approach)
- [Key findings](#-key-findings-and-insights)
- [Technical implementation](#️-technical-implementation)
- [Recommendations](#-strategic-recommendations)
- [Getting started](#-getting-started)
- [Executive summary](#-executive-summary)

## Objectives

- Check the quality of the order data
- Describe the distribution of orders and order amounts
- Study how order amount relates to quantity, price, category, payment method and order status
- Track sales over years, months and days
- Turn the findings into business recommendations

## Dataset

| Item | Detail |
|---|---|
| File | `Dataset/Amazon.csv` |
| Records | 100,000 orders |
| Columns | 20 |
| Period | January 2020 to December 2024 |
| Missing values | None |
| Duplicate records | None |

### Features

| Group | Columns |
|---|---|
| Order | `OrderID`, `OrderDate`, `OrderStatus` |
| Customer | `CustomerID`, `CustomerName` |
| Product | `ProductID`, `ProductName`, `Category`, `Brand`, `SellerID` |
| Value | `Quantity`, `UnitPrice`, `Discount`, `Tax`, `ShippingCost`, `TotalAmount` |
| Payment | `PaymentMethod` |
| Location | `City`, `State`, `Country` |

The data covers 6 categories, 10 brands, 6 payment methods, 5 order statuses and 5 countries. The notebook also derives `Year`, `Month`, `MonthName` and `Day` from `OrderDate`.

## 🔍 Analysis framework: 5-phase approach

### 📋 Phase 1: Data foundation and quality assessment

**Objective:** Confirm the data is complete and usable.

- Load and inspect the data
- Check data types, missing values and duplicates
- Explore the unique values in categorical columns

**Deliverable:** A validated dataset

### 📊 Phase 2: Univariate analysis

**Objective:** Understand each variable on its own.

- Statistical summary of numerical columns
- Orders by category, payment method, order status and country
- Sales by brand
- Distribution of order amounts

**Deliverable:** Descriptive profile of the orders

### 🔗 Phase 3: Bivariate analysis

**Objective:** Examine relationships between pairs of variables.

- Yearly and monthly sales trends
- Correlation heatmap
- Order amount by category, payment method and order status
- Order amount against quantity and unit price

**Deliverable:** Trends and relationships behind order value

### 🧩 Phase 4: Multivariate analysis

**Objective:** Study several variables together.

- Unit price, quantity and order amount by category
- Average order amount by category and payment method
- Order status by payment method
- Monthly sales by category
- Order amount by category and order status

**Deliverable:** Comparisons across combined segments

### 📅 Phase 5: Time-pattern analysis

**Objective:** Look for day and month patterns.

- Sales by day of the week
- Order volume by calendar month

**Deliverable:** A view of when customers order

## 📈 Key findings and insights

### 💰 Overall performance

- Total order value is **₹91.83 million**, an average of about **₹918** per order
- This total includes all order statuses, including cancelled and returned orders

### 🛍️ Categories and brands

| Category | Orders | Order value |
|---|---:|---:|
| Electronics | 16,853 | ₹15.58M |
| Sports & Outdoors | 16,804 | ₹15.35M |
| Books | 16,752 | ₹15.26M |
| Clothing | 16,439 | ₹15.25M |
| Toys & Games | 16,542 | ₹15.22M |
| Home & Kitchen | 16,610 | ₹15.16M |

- Demand is evenly spread, with no dominant category
- **CoreTech** leads brand sales (₹9.34M) and **HomeEase** is lowest (₹9.05M)

### 💳 Payment methods

| Method | Share of orders |
|---|---:|
| Credit Card | 35.0% |
| Debit Card | 20.0% |
| UPI | 15.1% |
| Amazon Pay | 15.0% |
| Net Banking | 9.9% |
| Cash on Delivery | 4.9% |

### 📦 Order status

- **74.6%** delivered and **15.2%** shipped
- **4.1%** pending, **3.0%** returned and **3.0%** cancelled
- Order amounts look similar across all five statuses

### 🌍 Markets

The United States has **70.1%** of orders, followed by India (15.1%), Canada (5.8%), the United Kingdom (4.9%) and Australia (4.1%).

### 🔑 Drivers of order amount

| Variable | Correlation with `TotalAmount` |
|---|---:|
| Tax | 0.78 |
| Unit price | 0.72 |
| Quantity | 0.59 |
| Shipping cost | 0.04 |
| Discount | -0.11 |

Unit price and quantity are the main drivers. Tax is likely to rise with order value rather than cause it.

### 📅 Trends over time

- Yearly order value stayed between **₹18.17M and ₹18.53M**
- **2020** was the highest year and **2024** the lowest, about 2% apart
- Monthly sales fluctuate with no consistent upward or downward trend
- January had the most orders and February the fewest, which may partly reflect month length

## 🛠️ Technical implementation

**Language:** Python 3, in Jupyter Notebook

| Library | Use |
|---|---|
| pandas, numpy | Data handling and aggregation |
| matplotlib, seaborn | Visualisation |

### Project structure

```text
Amazon_Dataset_Analysis/
├── Amazon_Data_Analysis.ipynb   # Main analysis notebook
├── README.md                    # Project documentation
├── Dataset/
│   └── Amazon.csv               # Raw order data
└── Output/                      # Saved charts
```

## 🎯 Strategic recommendations

### Priority 1: Immediate actions (0–30 days)

- Find out why orders are cancelled or returned (6,077 orders, 6.1%)
- Review the 4,103 pending orders for fulfilment delays

### Priority 2: Short-term initiatives (1–3 months)

- Test bundles and multi-buy offers to raise quantity per order
- Compare return and cancellation rates by product, seller and payment method

### Priority 3: Long-term strategy (3–12 months)

- Plan growth tests in India, Canada, the United Kingdom and Australia
- Add cost and profit data to measure profitability, not only order value
- Build a sales forecast and compare it with actual results

## 💰 Expected impact

An illustrative scenario, not a forecast: preventing **20% of cancellations and returns** would retain about **1,215 orders**, worth roughly **₹1.12 million** at the average order amount across the five years. The analysis does not show what reduction is achievable.

## 📊 Key performance indicators

- Order value and order count by month
- Average order value and quantity per order
- Cancellation, return and pending rates
- Sales by category, brand and country

## 🚀 Getting started

### Prerequisites

```bash
python --version
pip install pandas numpy matplotlib seaborn jupyter
```

### Execution guide

1. Put `Amazon.csv` in a `Dataset/` folder next to the notebook.
2. Create an empty `Output/` folder so charts can be saved.
3. Open the notebook with `jupyter notebook Amazon_Data_Analysis.ipynb`.
4. Run all cells in order.


## ⚠️ Limitations

- No cost or profit data
- No reason is recorded for cancellations or returns
- The analysis is descriptive, with no hypothesis tests or predictive model
- Associations do not show cause and effect
- Currency is shown as ₹, following the notebook's chart labels


## 📄 License

This project is intended for educational and research purposes.


## 🏁 Executive summary

This project analyses 100,000 orders worth ₹91.83 million from 2020 to 2024. Sales are stable over time and balanced across categories and brands. Most orders come from the United States and most are paid digitally. Unit price and quantity are the main drivers of order amount. The clearest next steps are to investigate cancellations and returns and to test ways of raising quantity per order.
