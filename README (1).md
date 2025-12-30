# 🎯 Problem Statement
To analyze refrigerator products available on Flipkart and identify:

- Pricing trends
- Impact of capacity and features on price
- Popular product categories
- Distribution of product specifications
This analysis helps businesses understand market behavior, customer preferences, and pricing strategies.
# 🧰 Tools & Technologies Used

- Python
- BeautifulSoup & Requests – Web scraping
- Pandas & NumPy – Data cleaning and analysis
- Matplotlib & Seaborn – Visualization
# 📊 Dataset Description

The dataset was scraped from Flipkart Refrigerator Section and contains the following columns:

## 🔹 Categorical Columns

- Brand
- Number of Doors
- Stabilizer Type

## 🔹 Numerical Columns

- Rating
- Original Price
- Discounted Price
- Capacity (Liters)
# 🧹 Data Cleaning Steps

The following preprocessing steps were performed:

- Removed ₹ symbol and converted prices to numeric values
- Extracted numeric values from text columns
- Handled missing values
- Removed duplicate records
- Standardized column formats
- Converted categorical values into meaningful labels
- Verified data consistency before analysis

# 📈 Exploratory Data Analysis (EDA)
## ✅ Univariate Analysis

### Histogram + KDE for Numerical Columns:

- Price
- Capacity
- Ratings

### Count plots for categorical Columns:

- Brand
- Number of doors
- Stabilizer type

# ✅ Bivariate Analysis

- Scatter plot:
 Capacity vs Discounted Price

- Bar charts:
 Brand vs Door Type
 Correlation heatmap for numerical features

# ✅ Key Observations

- Price increases with refrigerator capacity
- Most products fall in the 200–400L range
- Multi-door refrigerators are costlier
- Discounts vary significantly by brand
- Premium models exist as clear outliers

# 💡 Business Insights

- Mid-capacity refrigerators dominate the market
- Price strongly depends on capacity and features
- Premium models exist but serve niche users
- Brands use competitive discount strategies
- Consumers prefer 2-door and 3-door models

# 📌 Conclusion

This project demonstrates a complete data analysis workflow, starting from:
- Web scraping
- Data cleaning
- Exploratory data analysis
- Visualization
- Business insight generation
