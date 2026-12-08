## 🧅 Onion & Agricultural Market Analysis in Maharashtra Using Python

## 📌 Project Overview
This project focuses on analyzing onion prices and arrival quantities across different agricultural markets in Maharashtra using Python.

The main objective is to understand market-wise and district-wise price variations, identify major onion trading markets, analyze arrival quantities, and generate meaningful insights from agricultural market data.

Exploratory Data Analysis (EDA), statistical analysis, and data visualization techniques are used to understand the market conditions.

## 🎯 Project Objectives
- Analyze onion prices across agricultural markets in Maharashtra.
- Identify markets with the highest and lowest onion prices.
- Analyze district-wise onion arrival quantities.
- Compare onion prices across different districts.
- Study the relationship between onion arrival quantity and modal price.
- Calculate district-wise weighted average onion prices.
- Generate useful insights for farmers, traders, and agricultural stakeholders.


  ## 📂 Project Structure

  Onion-Agricultural-Market-Analysis/
│
├── data/
│   └── onion_market_data.csv
│
├── notebooks/
│   └── Onion_Market_Analysis.ipynb
│
├── images/
│   ├── top_10_price_markets.png
│   ├── top_10_arrival_markets.png
│   ├── district_wise_prices.png
│   ├── district_wise_arrivals.png
│   ├── price_arrival_scatterplot.png
│   ├── correlation_heatmap.png
│   ├── district_price_boxplot.png
│   ├── weighted_average_price.png
│   └── top_bottom_market_comparison.png
│
├── requirements.txt
└── README.md

##  🛠️ Technologies Used

### Technology	                                               Purpose
Python	                                                 Programming language
Pandas	                                              Data cleaning and manipulation
NumPy	                                                     Numerical operations
Matplotlib	                                                Data visualization
Seaborn	                                                  Statistical visualization
Jupyter Notebook	                                        Data analysis environment


## 📊 Dataset Description
- The dataset contains agricultural market information for onion across Maharashtra.
### Dataset attributes:

- State/UT
- District
- Market
- Commodity Group
- Commodity
- Year
- Arrival Quantity
- Arrival Unit
- Modal Price
- Price Unit

The report covers the period from 01 January 2026 to 01 December 2026.

## 🔍 Project Methodology
### 1. Data Collection
Imported the agricultural market report in CSV format using Pandas.

### 2. Data Understanding
- Displayed the first and last records.
- Checked dataset dimensions.
- Examined column names.
- Identified data types.
- Checked missing values and duplicate records.
  
## 3. Data Cleaning
- Removed unnecessary report footer rows.
- Checked and handled duplicate records.
- Verified missing values.
- Prepared the dataset for analysis.

## 4. Data Preprocessing
- Renamed columns for easier analysis.
- Converted numerical columns into appropriate data types.
- Prepared arrival quantity and modal price variables.

## 5. Descriptive Statistics
### Calculated:

- Mean
- Median
- Standard deviation
- Minimum
- Maximum
- Quartiles

## 6. Exploratory Data Analysis (EDA)
### Performed the following analyses:

- Top 10 markets by onion price.
- Top 10 markets by onion arrival quantity.
- District-wise average onion prices.
- District-wise total onion arrivals.
- Relationship between arrival quantity and modal price.
- Correlation analysis.
- District-wise price distribution using box plots.
- District-wise weighted average onion prices.
- Comparison of top 10 and bottom 10 markets.

  ### 📈 Visualizations
The project includes:

1. Top 10 Maharashtra Markets by Onion Price – Horizontal Bar Chart.
2. Top 10 Maharashtra Markets by Onion Arrivals – Horizontal Bar Chart.
3. Average Onion Price by District – Bar Chart.
4. Total Onion Arrivals by District – Horizontal Bar Chart.
5. Onion Arrivals vs Modal Prices – Scatter Plot.
6. Correlation Heatmap.
7. District-wise Onion Price Distribution – Box Plot.
8. District-wise Weighted Average Onion Price – Horizontal Bar Chart.
9. Top 10 vs Bottom 10 Market Price Comparison.

## 💡 Key Findings
Based on the analysis:

- Total markets analyzed: 103.
- Total districts analyzed: 21.
- Total reported onion arrivals: 7,481,408.03 metric tonnes.
- Overall average modal price: ₹1,814.03 per quintal.
- Highest modal price: ₹3,161.64 per quintal at APMC Vita, Sangli.
- Lowest modal price: ₹565.58 per quintal at APMC Barshi, Solapur.
- Highest onion arrival market: APMC Solapur.
- Highest arrival district: Nashik.
- Highest district-wise average modal price: Nagpur.
- Highest district-wise weighted average price: Beed.
- Lowest district-wise weighted average price: Dharashiv.

 ##  Correlation Analysis
- The correlation coefficient between onion arrival quantity and modal price is 0.013.
- This indicates an almost negligible linear relationship between the two variables in the analyzed dataset.

  ## 📌 Conclusion
- This project provides an overview of onion prices and arrival quantities across agricultural markets in Maharashtra.

- The analysis identifies variations in market prices, district-wise arrival patterns, and differences between simple and weighted average prices.

- The findings can help farmers, traders, and other agricultural stakeholders understand market-level differences and support informed decision-making.

- The dataset represents an aggregated reporting period, so it does not independently establish seasonal price trends or predict future prices.

  ## 👩‍💻 Author

### Snehal Palve
Aspiring Data Analyst | BE Information Technology

### Project: 
- Onion & Agricultural Market Analysis in Maharashtra

### Technologies Used:
- Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

### Skills Demonstrated:
- Data Cleaning, Data Preprocessing, Exploratory Data Analysis (EDA), Data Visualization, Statistical Analysis and Insight Generation.

### GitHub: 
- SnehalPalve06

- This project was developed as part of my learning journey in Data Analytics, with the goal of exploring agricultural market trends and extracting meaningful insights from real-world data.
