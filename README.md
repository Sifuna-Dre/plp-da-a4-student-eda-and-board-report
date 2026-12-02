# PLP Data Analysis Assignment 4
## Student Performance EDA and Duka Electronics Board Report

This repository contains two data analysis engagements completed using Python, pandas, NumPy, Matplotlib, Seaborn and Looker Studio.

---

# Engagement 1: Student Performance Exploratory Data Analysis

## Objective
Explore student performance data to identify patterns associated with academic outcomes and develop evidence-based recommendations.

## Dataset
- 1,200 student records
- Six counties
- Public and private schools
- Attendance rate and study hours
- Mathematics, English and Science scores

## Five Key EDA Insights

1. **Overall student performance:** The average student score was 72.01. Of 1,200 students, 672 (56%) were in the Meeting band, 429 (35.75%) were Exceeding, and 99 (8.25%) were At Risk.

2. **Study hours and academic performance:** Study hours had a strong positive correlation with average scores (r = 0.704), compared with attendance rate (r = 0.359). This indicates a stronger linear association between study hours and scores in this generated dataset.

3. **Study-hours trend:** The fitted regression line had a slope of 2.117 score points per additional study hour and an R-squared of 0.495. Study hours explain approximately 49.5% of the variation in average scores under this linear model.

4. **County performance differences:** Kisumu recorded the highest average score (73.07), while Turkana recorded the lowest (70.97), a difference of 2.10 points.

5. **School-type comparisons:** Private schools had higher average scores than public schools across all attendance bands and study-hour quartiles. For example, in the high-attendance band, the averages were 78.99 for private schools and 73.96 for public schools.

## Recommendations

- Investigate the needs of the 99 students in the At Risk category and develop targeted academic support.
- Encourage structured study habits and monitor their relationship with academic performance.
- Investigate factors contributing to county-level differences, particularly in Turkana.
- Examine differences between public and private schools before making resource-allocation decisions.
- Use attendance and study-hour segmentation to guide targeted interventions.

## Limitations

- The dataset is generated and does not represent verified real-world student records.
- Correlation does not prove causation.
- The regression model is linear and may not capture more complex relationships.
- County and school-type averages may conceal individual differences.
- Further investigation using real student records is required before making actual budgeting decisions.

## Analysis Performed
- Dataset structure and data quality checks
- Univariate analysis
- Bivariate analysis and correlation
- Multivariate analysis and pivot tables
- Study-hours trend analysis, slope and R-squared
- Findings, recommendations and limitations

---

# Engagement 2: Duka Electronics Sales Board Report

## Objective
Analyse sales performance from January to June 2026 and communicate key business findings to management.

## Key Performance Indicators
- Total Revenue: KSh 71,792,500
- Total Orders: 1,000
- Total Units Sold: 3,012
- Average Order Value: KSh 71,792.50

## Main Findings
- Nairobi is the leading branch.
- Laptop is the leading product by revenue.
- In-store is the leading sales channel.
- Monthly revenue trends provide a view of sales performance over time.

## Board Report

![Duka Electronics Board Report](reports/duka_board_report.png)

## Interactive Dashboard

[Open the Duka Electronics Looker Studio Dashboard](https://datastudio.google.com/s/sbdxR43m8-Q)

The dashboard includes revenue scorecards, monthly revenue trends, branch and product breakdowns, sales channel analysis, and interactive filters.

---

# Board Summary (150 Words)

Duka Electronics recorded 1,000 orders and KSh 71,792,500 in revenue across the January–June 2026 reporting period. Customers purchased 3,012 units, generating an average order value of KSh 71,792.50. The dashboard highlights performance across five branches, five product categories and three sales channels. Nairobi is the leading branch, Laptops are the leading product by revenue, and In-store is the leading sales channel. These results indicate that management should protect its strongest revenue drivers while investigating the factors behind differences among branches, products and channels. Management should review stock availability for high-value products, assess branch-level sales patterns, and continue monitoring channel performance. Monthly revenue trends should be used to identify changes that may require operational action, while filters allow managers to examine specific segments. The analysis is based on a generated dataset rather than audited transactions; therefore, findings demonstrate the reporting approach and should not be treated as evidence of actual business performance.

---

# Repository Files

- `generate_data.py` – original data generators for both engagements.
- `student_eda.ipynb` – student performance exploratory data analysis.
- `board_report.ipynb` – Duka Electronics sales analysis and board report.
- `figures/` – exported exploratory and presentation charts.
- `reports/` – final one-page board report.
- `dashboard.md` – dashboard documentation and link.
- `requirements.txt` – Python dependencies.

# How to Run

1. Install Python 3.
2. Install dependencies using:

   `pip install -r requirements.txt`

3. Run `generate_data.py` to generate both datasets.
4. Open `student_eda.ipynb` and run all cells.
5. Open `board_report.ipynb` and run all cells.

## Tools Used
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab and Looker Studio.

## Data Limitations
The datasets are generated for this assignment. Results demonstrate analytical methods and should not be interpreted as verified real-world student or business records.
