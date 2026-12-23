# 💄✨ Nykaa Sales & Customer Retention Analysis (Power BI)

<img width="1107" height="629" alt="image" src="https://github.com/user-attachments/assets/6d1a6d70-573e-4905-891d-a3727bbe3d79" />

## 🎯 1. Business Problem
New customers are not placing a second order at the desired rate. This project analyzes customer acquisition, welcome offers, product categories, and order behavior to help the **Growth Manager and CMO** decide the **January–March (Q1) budget**—specifically which channels and offers to prioritize.

* **Main KPI:** Repeat Rate = `Customers with 2+ orders ÷ New customers`
* **Current vs. Target:** **30.15%** current vs. **40%** target
* **Scope:** 2,000 new customers (first order: 1 Jun – 31 Aug 2026; orders tracked through 31 Oct 2026)

---

## 🧪 2. Three Hypotheses Tested

| # | Hypothesis | Proposed By | Test Method | Key Finding / Result |
|---|---|---|---|---|
| **H1** | Influencer customers come back less than customers from other channels | Ishaan, Growth | Repeat rate by acquisition channel | **Confirmed ✅** — Referral (**39.93%**) & Organic (**34.96%**) outperform Instagram Influencer (**30.65%**) in repeat rate, while Influencer has the highest CAC (**₹423.73**). |
| **H2** | The 40% welcome offer brings deal hunters who buy once | Neha, CRM | Repeat rate by welcome offer | **Confirmed ✅** — Customers with **No Offer** repeat at **45.62%**, compared to **33.57%** (20% Off) and just **15.48%** (40% Off). |
| **H3** | Skincare buyers come back more than makeup buyers | Product / Growth Team | Order type split by category | **Confirmed ✅** — **Skincare** (**48.46%** repeat share) and **Haircare** (**45.99%**) lead in repeat order share, while **Makeup** (**15.78%**) and **Fragrance** (**11.56%**) are mostly one-time buys. |

---

## 📊 3. Dashboard Overview & Key KPIs
* **New Customers:** `2K` (`2,000`)
* **Repeat Customers:** `603`
* **Total Sales:** `₹2.18M` (`₹0.76M` / **34.97%** First Order vs. `₹1.42M` / **65.03%** Repeat Order)
* **Repeat Rate:** `30.15%`
* **CAC (Cost per New Customer):** `₹298.73`
* **Top 5 Brands by Revenue:**
  * Dot & Key (`₹3,01,175.75` | 430 orders)
  * L'Oreal Paris (`₹1,97,149.80` | 211 orders)
  * Nykaa Cosmetics (`₹1,26,025.70` | 285 orders)
  * Nykaa Naturals (`₹1,10,560.20` | 209 orders)
  * Plum (`₹98,265.75` | 201 orders)

### Interactive Filters
* **City Tier:** Metro, Tier 2, Tier 3
* **Brand:** Multi-select brand slicer
* **Order Date:** `01 June 2026 – 31 October 2026`

---

## 🗂️ 4. Data Model
Built using a star-schema style model across 4 CSV files:
* **`Channels.csv`** *(4 rows)*: `Acquisition Channel`, `Channel Type`, `Spend Jun-Aug (₹)`, `What the money paid for`
* **`Customers.csv`** *(2,000 rows)*: `Customer ID`, `First Order Date`, `City`, `City Tier`, `Age Group`, `Acquisition Channel`, `Welcome Offer`
* **`Orders.csv`** *(3,028 rows)*: `Order ID`, `Order Date`, `Customer ID`, `Product ID`, `Quantity`, `Discount %`, `Order Value (₹)`, `Product Cost (₹)`, `Order Type`
* **`Products.csv`** *(29 rows)*: `Product ID`, `Product Name`, `Brand`, `Category`, `Brand Type`, `MRP (₹)`

---

## 🧮 5. DAX Measures (`all_measures`)
All 6 core metrics—`New Customers`, `Repeat Customers`, `Repeat Rate`, `Sales`, `Total Orders`, and `CAC`—are stored inside a dedicated `all_measures` table.

👉 **[View the full DAX formulas and formatting notes in `dax_measures.md`](dax_measures.md)**

---

## 🛠️ Tools Used
Power BI Desktop • Excel / CSV • GitHub

## 🙏 Acknowledgments
This project was inspired by and built while following a guided case study/tutorial by **WsCube Tech**, with custom dashboard design, and documentation added for portfolio presentation.

## 📄 License
Licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## 📁 Repository Structure
```text
├── Data/
│   ├── Channels.csv
│   ├── Customers.csv
│   ├── Orders.csv
│   └── Products.csv
├── dashboard_preview.png
├── dax_measures.md
├── LICENSE
├── Nykaa Analysis Dashboard Report.pdf
├── Nykaa Dashboard.pbix
└── README.md
