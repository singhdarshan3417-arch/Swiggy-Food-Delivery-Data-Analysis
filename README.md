# Swiggy Food Delivery Data Analysis

**Student:** Darshan Singh | **Tools used:** Python (Pandas, NumPy, Matplotlib, Seaborn)

## 1. Project overview
This project presents an end-to-end Exploratory Data Analysis (EDA) for **Swiggy** (prepared for management at Swiggy and SapphireIQ) to uncover customer ordering habits, city and restaurant performance, food category demand, delivery efficiency, and drivers of customer satisfaction. Using Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), the analysis evaluates 15,000 orders across 10 Indian cities to translate operational metrics into practical business recommendations.

## 2. Dataset
- **Source file:** [`data/Swiggy Food Delivery Data Analysis.csv`](data/Swiggy%20Food%20Delivery%20Data%20Analysis.csv) (kept completely unedited from the original brief)
- **Dimensions:** **15,000 rows × 15 columns**
- **Date & time range:** **January 1, 2025 – December 31, 2025** (365 days; order timestamps from `10:00` to `23:59`)
- **Coverage:** 12,981 unique customers, 10 cities (`Ahmedabad`, `Bengaluru`, `Chennai`, `Delhi`, `Hyderabad`, `Jaipur`, `Kolkata`, `Lucknow`, `Mumbai`, `Pune`), 40 restaurants, 10 food categories, 5 payment methods, and 3 order statuses (`Delivered`, `Cancelled`, `Returned`).
- **Brief alignment:** Addresses all four project objectives:
  1. Overall order and customer patterns (spend distribution, popular categories/restaurants, city volume, ratings, payments, order status).
  2. Relationships between order value, delivery time, distance, customer ratings, cities, and food categories.
  3. Business performance comparisons across cities, restaurants, categories, and customer segments.
  4. Hourly, daily, and monthly ordering trends with operational recommendations.

## 3. Data preparation
- **Checks done:**
  - Confirmed **0 missing values** across all 15 columns and **0 duplicate rows** or duplicate `Order_ID` entries.
  - Parsed `Order_Date` (`datetime64`) and `Order_Time` (`%H:%M`) with **0 invalid/null timestamps**.
  - Validated numeric ranges: `Rating` between `1.7` and `5.0`, `Order_Value` between `₹ 109.48` and `₹ 2,280.42`, `Delivery_Time` between `12.0` and `90.0` min, `Distance_km` between `0.5` and `20.0` km, and **0 negative** `Discount` or `Delivery_Fee` values.
- **Fields created:** On a working copy (`data = df.copy()`), engineered `Year`, `Month`, `Day`, `Hour`, `Day_Period` (`Morning`: 10–11, `Lunch`: 11–14, `Afternoon`: 14–17, `Dinner`: 17–21, `Late Night`: 21–24), and `Order_Value_Category` (`Low`, `Medium`, `High`, `Very High` quartiles), along with distance buckets (`Distance_Category`) and customer repeat segments (`One-Time Customer` vs `Repeat Customer`).
- **How cancelled and returned orders were treated:**
  - All **15,000 records** are retained in the exploratory analysis so cancellation/return rates, demand spikes, and fulfilment bottlenecks remain visible across cities, categories, and time windows.
  - Out of 15,000 orders, **14,083 (`93.89%`) were Delivered** (`₹ 86.29 L` gross), **697 (`4.65%`) were Cancelled** (`₹ 4.20 L`), and **220 (`1.47%`) were Returned** (`₹ 1.30 L`). Separating gross order demand from realized delivered sales highlights **`₹ 5.50 L` (`5.99%`)** in unrealized gross order value.

## 4. KPI definitions
All headline KPIs reconcile directly against `data/Swiggy Food Delivery Data Analysis.csv`:
- **Gross Order Value** = `SUM(Order_Value)` = **`₹ 91,78,830.26` (`₹ 91.79 L`)** across 15,000 orders
- **Realized Delivered Sales** = `SUM(Order_Value WHERE Order_Status = 'Delivered')` = **`₹ 86,28,691.75` (`₹ 86.29 L`)** (`94.01%` of gross)
- **Net Delivered Food Value** = `SUM((Order_Value - Discount) WHERE Order_Status = 'Delivered')` = **`₹ 82,30,782.58` (`₹ 82.31 L`)**
- **Average Order Value (AOV)** = `SUM(Order_Value) / COUNT(Order_ID)` = **`₹ 611.92`** (Median: `₹ 558.46`; Delivered-only AOV: `₹ 612.70`)
- **Fulfilment Rate %** = `(COUNT(Order_Status = 'Delivered') / COUNT(Order_ID)) × 100` = **`93.89%`**
- **Cancellation Rate %** = `(COUNT(Order_Status = 'Cancelled') / COUNT(Order_ID)) × 100` = **`4.65%`** (`697` orders, `₹ 4,19,639.29`)
- **Return Rate %** = `(COUNT(Order_Status = 'Returned') / COUNT(Order_ID)) × 100` = **`1.47%`** (`220` orders, `₹ 1,30,499.22`)
- **Average Delivery Time** = `MEAN(Delivery_Time)` = **`43.23 minutes`**
- **Average Customer Rating** = `MEAN(Rating)` = **`3.99 / 5.0`** (`3.9857`)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

- **PDF Export:** [screenshots/dashboard.pdf](screenshots/dashboard.pdf)
- **Full Python EDA Notebook:** [notebook/Swiggy_Food_Delivery_Analysis.ipynb](notebook/Swiggy_Food_Delivery_Analysis.ipynb)

## 6. Key findings
1. **Dinner and Late-Night Drive Nearly 70% of Revenue:** **Dinner** (`5 PM–9 PM`) contributes **40.97%** (`₹ 37.60 L`, `6,148` orders) and **Late Night** (`9 PM–12 AM`) contributes **27.97%** (`₹ 25.67 L`, `4,190` orders), totaling **68.94%** of gross order value. Orders peak at **8 PM** (`1,886` orders, `₹ 11.34 L`), while **Morning** (`10–11 AM`) contributes just **2.70%** (`₹ 2.48 L`).
2. **Delivery Time Directly Hurts Customer Ratings (While Order Size Does Not Slow Delivery):** `Delivery_Time` correlates strongly with `Distance_km` (`r = 0.835`) and negatively with `Rating` (`r = -0.389`). Deliveries under **25 minutes** average **4.25★**, whereas deliveries taking **65+ minutes** drop to **3.58★**. Average delivery time climbs from **39.41 min** in the Morning to **45.98 min** Late Night, whereas `Order_Value` has virtually zero relationship with delivery time (`r = 0.001`).
3. **North Indian & Biryani Lead Category Volume; Hyderabad Leads Cities:** **North Indian** (`2,402` orders / `16.01%`, `₹ 14.88 L`) and **Biryani** (`1,986` orders / `13.24%`, `₹ 12.30 L`) dominate demand, led by top restaurants **Punjabi Tadka** (`634` orders, `₹ 3.91 L`), **The Curry House** (`600` orders, `₹ 3.68 L`), and **Delhi Darbar** (`591` orders, `₹ 3.66 L`). **Hyderabad** leads all cities (`1,574` orders, `₹ 9.61 L`), **Chennai** posts the highest AOV (`₹ 618.70`), and **Lucknow** records the longest average delivery time (`43.89 min` vs `42.77 min` in Mumbai).
4. **UPI Dominates Payments & Non-Fulfilment Costs ₹ 5.50 L:** Digital payments make up **87.95%** of orders, led by **UPI** at **41.84%** (`6,276` orders, `₹ 38.39 L`), followed by Credit Card (`22.04%`) and Debit Card (`16.35%`). Meanwhile, **6.11%** of orders (`4.65%` Cancelled + `1.47%` Returned) fail to complete, representing **`₹ 5.50 L`** in lost gross sales.
5. **High First-Time Acquisition but Low Repeat Retention:** Monthly revenue peaks in **March (`₹ 8.06 L`)** and **August (`₹ 8.05 L`, highest AOV `₹ 636.69`)** and dips in **February (`₹ 7.06 L`)**. One-time customers generate **74.42%** (`₹ 68.31 L`) of total order value, and the top 10 customers contribute only **0.35%**, showing a broad customer base with strong potential for repeat-order retention.

## 7. Recommendations
1. **Rebalance Peak-Hour Rider Supply & Long-Distance Dispatch (7 PM–10 PM):** Increase delivery partner coverage during Dinner/Late Night and prioritize dispatch efficiency in slower markets like **Lucknow (`43.89 min`)** and **Chennai (`43.72 min`)** to keep deliveries below 35 minutes where ratings stay above **4.14★**.
2. **Convert One-Time Buyers Using UPI-Linked Repeat Offers:** Since **74.42%** of order value comes from one-time customers and **41.84%** of orders are paid via **UPI**, launch targeted second-order cashback or free-delivery nudges on UPI checkouts to lift repeat purchase frequency.
3. **Stimulate Off-Peak Demand & Reduce Cancellations/Returns:** Introduce morning/afternoon combo offers to grow the underutilized **Morning (`2.70%`)** window and **February** dip, while auditing the **6.11%** cancelled/returned orders (`₹ 5.50 L` leakage) to identify restaurant prep delays or distance-related drop-offs.

## 8. How to use this repository
1. View the executive visual summary directly via [`screenshots/dashboard.png`](screenshots/dashboard.png) or [`screenshots/dashboard.pdf`](screenshots/dashboard.pdf).
2. Open [`notebook/Swiggy_Food_Delivery_Analysis.ipynb`](notebook/Swiggy_Food_Delivery_Analysis.ipynb) in Jupyter Notebook / JupyterLab / VS Code to inspect all 205 cells, data checks, and 70 Matplotlib/Seaborn charts.
3. To re-run the notebook locally, ensure Python 3 with `pandas`, `numpy`, `matplotlib`, and `seaborn` is installed and run all cells from the `notebook/` directory (it automatically loads `../data/Swiggy Food Delivery Data Analysis.csv`).

## 9. Limitations
- **No cost/COGS data:** The dataset includes `Order_Value`, `Discount`, and `Delivery_Fee`, but lacks restaurant food cost, rider payout, or platform commission fields, so net profit margin cannot be calculated directly.
- **No cancellation/return reason codes or rider telemetry:** While cancellation (`4.65%`) and return (`1.47%`) rates are measured, root causes (stockouts, late delivery, customer change of mind) are not recorded.
- **Time window coverage:** Recorded orders span `10:00` to `23:59` across 2025 only, so early-morning (`00:00–09:59`) demand and multi-year trends are outside the dataset scope.
