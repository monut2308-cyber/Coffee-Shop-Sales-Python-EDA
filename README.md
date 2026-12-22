# ☕ Coffee Shop Sales — Python EDA & Business Insights

## 📌 Project Overview
Analyzed **149,116 coffee shop transactions** across 3 New York locations (**Astoria, Hell's Kitchen, Lower Manhattan**) using Python to uncover revenue drivers, peak-hour behavior, and actionable business opportunities.

## 🛠️ Tools & Libraries
- **Python** (Jupyter Notebook)
- **Pandas & NumPy** (Data Cleaning, Feature Engineering, Aggregations)
- **Matplotlib** (Bar Charts, Horizontal Bar Charts, Box Plots, Subplots)

## 🧹 Data Cleaning & Feature Engineering
- Verified data health: **0 missing values**, proper datetime parsing for `transaction_date` and `transaction_time`.
- Retained bulk orders & high-ticket items (e.g., coffee beans) in `df` for accurate holistic revenue insights.
- Engineered new features: `Revenue`, `Month`, `Day of Week`, `Day Type` (Weekday vs. Weekend), `Hour`, and `Time_Slot` (Morning, Afternoon, Evening).

## 🔍 Key Findings & Hypothesis Check
- **Weekday vs. Weekend (Hypothesis False):** Average daily revenue is nearly identical on **Weekdays ($3,873.75/day)** and **Weekends ($3,827.94/day)**—confirming consistent demand across the week.
- **Peak Hours:** **Morning** generates the highest order volume and revenue compared to Afternoon and Evening.
- **Top Revenue Driver:** **Coffee** is the highest-grossing category, led by **Barista Espresso**.
- **Lowest Performing Product:** **Green beans** generate the least revenue across locations.

## 💡 Actionable Recommendations
1. **Optimize Morning Rush:** Allocate additional staff and pre-prep high-demand items (like Barista Espresso) during Morning peak hours to reduce wait times and capture more orders.
2. **Boost Afternoon Traffic:** Introduce targeted afternoon combos (coffee + bakery) to balance the dip after the morning rush.
3. **Review Low-Performing SKUs:** Evaluate reducing inventory or bundling slow-moving items like Green beans with popular coffee products.

## 📊 Visual Previews

### Weekday vs. Weekend (Average Daily Revenue)
![Weekday vs Weekend](weekday%20vs%20weekend.png)

### Top 10 Products by Revenue
![Top 10 Products](Top%2010%20product.png)

### Product Category Dashboard
![Product Dashboard](Product%20dashboard.png)
