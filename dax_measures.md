# 🧮 Nykaa Sales Analysis — DAX Measures Reference

## 👥 Customer & Retention Metrics

### 1. New Customers
Counts every unique customer in our scope (first order between 1 Jun – 31 Aug 2026).

```dax
New Customers =
COUNT(Customers[Customer ID])
```

> 📌 **Dashboard Result:** `2K` (`2,000`)

### 2. Repeat Customers
Finds unique customers who came back and placed a **repeat order**.

```dax
Repeat Customers =
CALCULATE(
    DISTINCTCOUNT(Orders[Customer ID]),
    Orders[Order Type] = "Repeat Order"
)
```

> 📌 **Dashboard Result:** `603`

### 3. Repeat Rate 🔁
Our **North Star KPI**! Shows the percentage of new shoppers who returned for a second order (Target: `40%`).

```dax
Repeat Rate =
DIVIDE([Repeat Customers], [New Customers], 0)
```

> 📌 **Dashboard Result:** `30.15%`

---

## 💰 Sales & Order Metrics

### 4. Sales
Total sales value across all orders in the dataset (calculated using MRP, Quantity, and Discount %).

```dax
Sales =
SUMX(
    Orders,
    Orders[Quantity] * (
        RELATED(Products[MRP (₹)]) - (RELATED(Products[MRP (₹)]) * Orders[Discount %])
    )
)
```

> 📌 **Dashboard Result:** `₹2.18M`

### 5. Total Orders 📦
Total number of orders placed across all customers and categories.

```dax
Total Orders =
COUNT(Orders[Order ID])
```

> 📌 **Used in:** *Top 5 brands based on Revenue* table & *New vs. Repeat Orders* chart.

---

## 📣 Marketing & Acquisition Metrics

### 6. CAC (Customer Acquisition Cost) 🎯
Average marketing spend required to bring in a single new shopper.

```dax
CAC =
DIVIDE(SUM(Channels[Spend Jun-Aug (₹)]), [New Customers])
```

> 📌 **Dashboard Result:** `₹298.73`

---

## 💡 Quick Note on `all_measures` Table
* **`Value` (Σ)** is the default placeholder column created by Power BI when setting up the `all_measures` table—it isn't used in any visuals and can be safely hidden or deleted.
* ✨ *Tip: Format **Repeat Rate** as a Percentage (`0.00%`), and **Sales** and **CAC** as Currency (`₹`).*