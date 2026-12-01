# 📊 Sales Forecasting & Business Intelligence System

## 📌 Project Overview

The **Sales Forecasting & Business Intelligence System** is a Python-based data analytics project designed to analyze historical sales data, identify business trends, visualize sales performance, and predict future sales.

This project uses Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn for data cleaning, data analysis, statistical calculations, data visualization, and sales forecasting.

The main objective is to transform raw sales data into meaningful business insights that help understand sales performance and support better business decisions.

## 🎯 Project Objectives

- Clean and preprocess raw sales data.
- Analyze overall sales and profit performance.
- Identify top-performing product categories.
- Compare regional sales performance.
- Analyze monthly and yearly sales trends.
- Visualize business insights using different charts.
- Forecast future sales using NumPy-based statistical methods.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
| ---------- | -------------------------------------- |
| Python     | Programming language                   |
| Pandas     | Data cleaning and manipulation         |
| NumPy      | Numerical calculations and forecasting |
| Matplotlib | Data visualization                     |
| Seaborn    | Statistical data visualization         |

## 📂 Dataset Information

**Dataset:** Superstore Sales Dataset

The dataset contains historical sales transaction records.

### Dataset Columns

- Order Date
- Region
- State
- Category
- Sub-Category
- Segment
- Sales
- Profit
- Quantity

## ⚙️ Project Features

### 1. Data Cleaning

- Identify and handle missing values.
- Detect and remove exact duplicate records.
- Convert date columns into datetime format.
- Handle numeric data types.
- Create additional date-related columns.

### 2. Exploratory Data Analysis (EDA)

- Total sales analysis.
- Total profit analysis.
- Quantity analysis.
- Region-wise sales analysis.
- Category-wise sales analysis.
- Year-wise sales analysis.
- Monthly sales analysis.
- Top 10 selling sub-categories.

### 3. Data Visualization

The project includes:

- Bar Charts
- Line Charts
- Pie Charts
- Histogram
- Correlation Heatmap

### 4. Sales Forecasting

- Prepare monthly sales data.
- Divide historical data into training and testing periods.
- Build a trend and seasonal forecasting model using NumPy.
- Predict sales for the next 6 months.
- Evaluate predictions using MAE, RMSE, and MAPE.

## 📊 Visualizations

The project generates charts for:

- Region-wise Sales
- Category-wise Sales
- Monthly Sales Trends
- Year-wise Sales
- Profit Analysis
- Top 10 Selling Sub-Categories
- Sales Distribution
- Correlation Heatmap
- Actual vs Predicted Sales
- Future Sales Forecast

## 📁 Project Structure

```text
Sales-Forecasting-Business-Intelligence/
│
├── superstore_sales.csv
├── sales_forecasting.py
├── README.md
│
└── output/
    ├── cleaned_sales.csv
    ├── monthly_sales.csv
    ├── sales_forecast.csv
    ├── region_report.csv
    ├── category_report.csv
    ├── year_report.csv
    │
    └── charts/
        ├── region_sales.png
        ├── category_sales.png
        ├── monthly_sales.png
        ├── yearly_sales.png
        ├── profit_analysis.png
        ├── top_products.png
        ├── sales_distribution.png
        ├── correlation.png
        ├── actual_vs_predicted.png
        ├── future_forecast.png
        ├── category_sales_pie.png
        ├── region_sales_pie.png
        ├── segment_sales_pie.png
        └── profit_pie.png
```

## 🚀 Installation & Execution

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project folder

```bash
cd Sales-Forecasting-Business-Intelligence
```

### Step 3: Install required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### Step 4: Run the Python project

```bash
python sales_forecasting.py
```

## 📈 Forecasting Evaluation Metrics

The forecasting model is evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Measures prediction error while penalizing larger errors.
- **MAPE (Mean Absolute Percentage Error):** Measures average percentage prediction error.

## 💡 Business Insights

This project helps identify:

- Which region generates the highest sales.
- Which product category contributes more revenue.
- How sales change over time.
- Which sub-categories perform best.
- How profit varies across categories.
- What future monthly sales might look like.

## 🔮 Future Enhancements

- Develop an interactive Power BI dashboard.
- Add customer-level analysis using a customer ID dataset.
- Implement advanced forecasting models.
- Build an interactive web application.
- Add real-time sales data integration.

## 👨‍💻 Author

**Prakash G**

Portfolio: [https://prakashg.vercel.app/](https://prakashg.vercel.app/)

## ⭐ Acknowledgement

This project was developed as a practical learning project to strengthen Python programming, data analytics, statistical analysis, and business intelligence skills.

If you find this project useful, feel free to give it a ⭐ on GitHub!
