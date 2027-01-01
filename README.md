# Swiggy Instamart — Sales, Operations & Risk Analytics Dashboard (Power BI)

An end-to-end **4-page interactive Power BI dashboard** analyzing quick-commerce order performance, dark store efficiency, delivery partner delays, and revenue leakage across **841 orders** and **50 dark stores**.

> **Disclaimer:** This project uses a simulated/sample dataset created strictly for educational and portfolio demonstration purposes. It is not affiliated with or officially endorsed by Swiggy.

---

## Dashboard Pages

1. **Executive Overview** — High-level KPIs, order status breakdown, and monthly trends.
2. **Operations & Geo** — City-wise delay analysis (Top 10 filter), Dark Store Performance Matrix with conditional formatting, delivery partner delay rates, and hourly delivery performance.
3. **Products & Risk** — Category-wise revenue loss, Top 10 high-risk products, failed orders by payment method, and discount vs. failure rate combo chart.
4. **Summary & Insights** — A recruiter-ready executive summary highlighting the business problem, key data insights, and actionable recommendations.

---

## Key Business Metrics (Snapshot)

| Metric | Value |
| :--- | :--- |
| **Total Orders Analyzed** | `841` |
| **Total Dark Stores** | `50` |
| **Delayed Orders (>20 mins)** | `432` |
| **Delay Rate %** | `51.37%` |
| **Avg Delivery Time** | `20.52 mins` |
| **High-Risk Orders (Cancelled/Returned)** | `327` |
| **Failure Rate %** | `38.88%` |
| **Revenue Lost** | `₹461.13K` |
| **Avg Discount %** | `15.10%` |

---

## Key Insights & Recommendations

* **Delivery Bottlenecks:** More than half of all orders (**51.37%**) exceed the 20-minute delivery mark. Specific dark stores like `STORE001` (**70.00%**) and `STORE004` (**60.71%**) show peak delay rates.
* **Concentrated Revenue Leakage:** **327** cancelled/returned orders resulted in **₹461.13K** in lost revenue, with `STORE002` alone accounting for **₹22,935**.
* **The Discount Trap:** Despite an average discount of **15.10%**, several high-demand categories and top 10 products still experience high failure rates—showing that flat discounts cannot fix fulfillment issues.
* **Action Plan:** Audit underperforming dark stores for peak-hour picking/packing bottlenecks, reallocate/retrain high-delay delivery partners, resolve stockout/damage issues on the Top 10 high-risk products, and shift from flat discounting to targeted retention offers.

---

## Tools & Techniques Used

* **Power BI Desktop** — Interactive 4-page dashboard design (`1920x1080`, custom Swiggy theme `#FC8019` / `#282C3F` / `#F5F6F8`)
* **Power Query** — Data cleaning, transformation, and Star Schema modeling
* **DAX** — Custom measures (`Delay Rate %`, `Failure Rate %`, `Revenue Lost`, `Avg Discount %`, `High-Risk Orders`)
* **UX Features** — Left sidebar page navigation, global slicers (`CityName`, `OrderStatus`), dynamic Top-N filtering, and conditional formatting (data bars & gradient heatmaps)

---

## Dashboard Screenshots

<img width="1432" height="792" alt="Screenshot 2027-01-01 162058" src="https://github.com/user-attachments/assets/d68ffd70-2a33-4811-abac-ce88218e0b24" />
<img width="1437" height="802" alt="Screenshot 2027-01-01 162014" src="https://github.com/user-attachments/assets/ba407430-0396-4d08-aee9-3063a76897bd" />
<img width="1432" height="801" alt="Screenshot 2027-01-01 161936" src="https://github.com/user-attachments/assets/a54997cf-37db-46b3-8655-8d325360ad5a" />
<img width="1437" height="800" alt="Screenshot 2027-01-01 161852" src="https://github.com/user-attachments/assets/9e59b3e3-c1c1-47bc-8846-5f7445114bbe" />

---

## Author

**Abhishek Basfore**  
Aspiring Data Analyst | Excel • MySQL • Power BI • Python  
- LinkedIn: [Abhishek Basfore](https://www.linkedin.com/in/abhishek-basfore-424476220)  
- GitHub: [@abhibasfore29](https://github.com/abhibasfore29)
