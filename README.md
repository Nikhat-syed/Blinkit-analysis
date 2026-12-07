
# 🛒 Blinkit Sales Analysis Using Python

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on Blinkit's retail sales dataset using Python. The objective is to analyse sales performance, identify product-level trends, understand outlet performance, and generate meaningful business insights through data visualisation.

The analysis uses Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn to clean, process, analyse, and visualise the dataset.

The project is implemented in an interactive Jupyter Notebook, with multiple charts representing different aspects of retail sales performance.

---

## 🎯 Problem Statement

Retail businesses generate large amounts of data related to products, sales, customer ratings, and outlet operations. Analysing this data helps businesses understand sales patterns and evaluate product and outlet performance.

The main objective of this project is to analyse Blinkit's sales dataset and answer important business questions:

- What are the overall sales and average sales?
- Which product categories generate the highest revenue?
- How do Low Fat and Regular products contribute to total sales?
- Which outlet location tier generates the highest sales?
- How does outlet establishment year relate to sales performance?
- Which outlet size contributes the most to total sales?
- How are sales distributed across different outlet locations?

---

## 📂 Dataset Information

The project uses the `blinkit_data.csv` dataset.

| Attribute | Description |
|---|---|
| Total Records | 8,523 |
| Total Columns | 12 |
| Unique Item Identifiers | 1,559 |
| Unique Outlets | 10 |
| Missing Item Weight Values | 1,463 |

### Important Dataset Attributes

- Item Identifier
- Item Fat Content
- Item Type
- Item Weight
- Sales
- Rating
- Outlet Identifier
- Outlet Establishment Year
- Outlet Size
- Outlet Location Type
- Outlet Type
- Item Visibility

---

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Interactive development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical data visualisation |

---

## 🧹 Data Cleaning & Preprocessing

Data cleaning was performed to ensure consistency in the dataset.

The following preprocessing operations were included:

1. Imported the dataset using Pandas.
2. Examined the dataset structure and dimensions.
3. Checked column names and data types.
4. Identified inconsistent values in the Item Fat Content column.
5. Standardised inconsistent categorical values.

### Data Standardisation

The following replacements were performed:

| Original Value | Standardised Value |
|---|---|
| LF | Low Fat |
| low fat | Low Fat |
| reg | Regular |

**Python Code:**

```python
df['Item Fat Content'] = df['Item Fat Content'].replace({
    'LF': 'Low Fat',
    'low fat': 'Low Fat',
    'reg': 'Regular'
})
```

---

## 📊 Key Performance Indicators (KPIs)

The project calculates the following business metrics:

| KPI | Description |
|---|---|
| Total Sales | Overall sales generated |
| Average Sales | Average sales per record |
| Number of Items Sold | Count of sales records |
| Average Rating | Average product rating |

### Python Implementation

```python
# Total Sales
total_sales = df["Sales"].sum()

# Average Sales
average_sales = df["Sales"].mean()

# Number of Items Sold
no_of_items_sold = df["Sales"].count()

# Average Rating
avg_ratings = df["Rating"].mean()

print(f"Total Sales: ${total_sales:,.0f}")
print(f"Average Sales: ${average_sales:,.1f}")
print(f"Number of Items Sold: {no_of_items_sold:,.0f}")
print(f"Average Ratings: {avg_ratings:,.1f}")
```

---

## 📈 Data Visualisation & Charts

Six major visualisation analyses were implemented in the Jupyter Notebook.

### 1. Total Sales by Item Fat Content

- Analysed sales distribution between Low Fat and Regular products.
- Used a Pie Chart to compare their contributions.
- Identified which fat-content category contributes more to total sales.

### 2. Total Sales by Item Type

- Grouped sales according to product categories.
- Used a Bar Chart to compare category-wise sales.
- Identified the highest-performing product categories.

### 3. Fat Content by Outlet Location Tier

- Compared Low Fat and Regular product sales across outlet location tiers.
- Used a Grouped Bar Chart.
- Evaluated product sales distribution across Tier 1, Tier 2, and Tier 3 outlets.

### 4. Total Sales by Outlet Establishment Year

- Analysed sales based on outlet establishment year.
- Used a Line Chart to visualise sales trends across different years.
- Identified variations in sales contribution across establishment years.

### 5. Sales by Outlet Size

- Compared sales contributions from Small, Medium, and High-sized outlets.
- Used a Pie Chart.
- Identified which outlet size contributes the largest share of sales.

### 6. Sales by Outlet Location Type

- Grouped sales according to outlet location type.
- Used a Seaborn Horizontal Bar Chart.
- Compared the overall sales contribution of different location tiers.

---

## 🔍 Key Business Insights

Based on the analysis performed on the dataset:

1. **Product Fat Content:** Low Fat products contribute approximately 64.6% of total sales.

2. **Top Product Category:** Fruits and Vegetables is the highest-selling product category, followed closely by Snack Foods.

3. **Outlet Location:** Tier 3 outlets generate the highest overall sales contribution.

4. **Outlet Size:** Medium-sized outlets contribute the largest share of total sales.

5. **Outlet Establishment:** Outlets established in 1998 have the highest aggregated sales among the establishment-year groups.

6. **Product Ratings:** The average product rating is approximately 3.97.

These insights provide an overview of product performance and outlet-level sales distribution.

---

## 📁 Project Structure

```text
Blinkit-Sales-Analysis/
│
├── blinkit_data.csv
│
├── blinkit analysis in python.ipynb
│
├── blinkit_analysis_interactive_report.html
│
├── README.md

```

---

## ⚙️ Installation & Execution

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Blinkit-Sales-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `blinkit analysis in python.ipynb` and execute the cells sequentially.

Make sure `blinkit_data.csv` is available in the same directory as the notebook.

---

## 🚀 Future Enhancements

The project can be extended with additional analytical capabilities:

- Develop an interactive Power BI dashboard.
- Perform advanced statistical analysis.
- Analyse the relationship between item visibility and sales.
- Compare sales performance across outlet types.
- Perform customer and product rating analysis.
- Develop predictive models for sales forecasting.
- Build an interactive web-based analytics dashboard.

---

## 📌 Project Objective

The main objective of this project is to demonstrate practical skills in Python-based data analysis, data cleaning, exploratory data analysis, business intelligence, and data visualisation.

It demonstrates how raw retail data can be transformed into meaningful insights that support data-driven business decisions.

---

## 👩‍💻 SAMEENA NIKHAT

**Data Analytics Project – Blinkit Sales Analysis**

**Skills Demonstrated:**
- Python Programming
- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Pandas & NumPy
- Matplotlib & Seaborn
- Business Data Analysis
- Data Visualisation

---

⭐ If you find this project useful, feel free to explore the notebook and its visualisations!
