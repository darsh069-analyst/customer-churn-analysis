# Customer Churn Analysis

### Understanding why customers leave and what the data tells us.

## About the Project

Losing customers is one of the biggest challenges businesses face. But understanding how many customers leave is only part of the problem. The more important question is **why are they leaving?**

This project explores customer churn using Python, SQL and data visualisation techniques. The objective was to clean and analyse customer data, identify patterns in subscription cancellations, and understand how different factors relate to customer retention.

Rather than just calculating the overall churn rate, I explored customer behaviour across subscription plans, locations, customer support interactions and other available attributes.

## Tools & Technologies

- **Python:** Primary language for data analysis.
- **SQL:** Extracting and working with structured data.
- **Pandas & NumPy:** Data cleaning, manipulation and calculations.
- **Matplotlib:** Creating visualisations and identifying trends.
- **Seaborn:** Statistical visualisation and correlation analysis.
- **SQLite:** Managing and querying the database.
- **Jupyter Notebook:** Writing and executing the analysis.

## Project Workflow

### 1. Data Extraction

Started by connecting Python to an SQLite database and retrieving customer information using SQL queries.

The project works with three main tables:

- `db_customer` – Customer demographic and personal information.
- `db_subscription` – Subscription details, charges and cancellation information.
- `db_support` – Customer support interactions and escalation details.

### 2. Data Cleaning

Before analysing the data, I worked on improving its quality and consistency.

Some of the cleaning tasks included:

- Renaming columns for better readability.
- Removing unnecessary columns.
- Converting date columns into proper datetime formats.
- Standardising gender values.
- Identifying and handling missing country values.
- Removing irrelevant columns from the support dataset.

### 3. Feature Engineering

Created additional columns to make the dataset more useful for analysis.

Some important transformations included:

- **Churn Flag:** Identified customers who cancelled their subscriptions.
- **Complaint Count:** Calculated customer support complaint frequency.
- **Customer Age:** Derived age from date of birth.
- **Tenure:** Calculated how long customers stayed subscribed.
- **Churn Risk:** Categorised customers into low, medium and high-risk groups using their churn scores.
- **Escalation Flag:** Converted escalation values into numerical categories for further analysis.

The cleaned customer, subscription and support datasets were then combined into a single dataset.

### 4. Exploratory Data Analysis (EDA)

Performed several analyses to understand customer behaviour and identify potential churn patterns.

The analysis covered:

| Analysis | Purpose |
|---|---|
| Churn Rate | Percentage of customers who cancelled |
| Retention Rate | Percentage of customers retained |
| Churn by Plan | Compare churn across subscription plans |
| Churn by State | Identify geographical differences |
| Churn by Subscription Type | Compare Organic, Paid and Referral customers |
| ARPU | Calculate average monthly revenue per customer |
| Average Tenure | Understand customer subscription duration |
| Revenue at Risk | Estimate monthly charges associated with churned customers |
| Escalation Rate | Measure the frequency of escalated support cases |
| Escalation vs Churn | Explore the relationship between escalations and churn |

### 5. Data Visualisation

Used Matplotlib and Seaborn to make the findings easier to understand.

Visualisations included:

- Monthly customer churn trends.
- Churn distribution across subscription plans.
- State-wise churn comparison.
- Churn based on customer satisfaction scores.
- Correlation heatmaps to explore relationships between variables.

Also experimented with categorical encoding and pivot tables to make the data more suitable for statistical analysis.

## Key Findings

Based on the current dataset of 21 customers, the analysis produced the following results:

| Metric | Result |
|---|---:|
| Total Customers | 21 |
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Average Revenue Per User | 18.85 |
| Average Customer Tenure | 1,608.71 days |
| Revenue at Risk | 73.94 |
| Escalation Rate | 19.05% |

### Some Interesting Observations

**1. Churn by Subscription Plan**

- Basic Plan: 60%
- Standard Plan: 22.22%
- Premium Plan: 14.29%

The Basic plan has the highest observed churn rate in this dataset.

**2. Churn by Subscription Type**

- Organic: 0%
- Paid: 16.67%
- Referral: 83.33%

Referral customers show a considerably higher churn rate in the available sample.

**3. Customer Support and Churn**

The calculated correlation between customer support escalations and churn is approximately 0.77.

This indicates a positive association between the two variables in this dataset. However, correlation alone does not establish causation.

*Note: These findings are based on a small dataset and should be treated as exploratory rather than representative of a larger customer population.*

## What I Learned

Working on this project helped me practise the complete data analysis workflow, from extracting raw data to presenting meaningful findings.

Some of the key concepts I worked with were:

- Connecting SQL databases with Python.
- Cleaning and transforming real-world-style datasets.
- Handling missing values and inconsistent data.
- Joining multiple tables using Pandas.
- Creating calculated columns through feature engineering.
- Writing aggregation queries and performing group-based analysis.
- Calculating business KPIs.
- Understanding correlation and categorical encoding.
- Building visualisations to communicate findings.

## Project Structure

```text
Customer-Churn-Analysis/
│
├── churn_analysis.ipynb
│
├── customer_churn.db
│
├── exported_churn_data.csv
│
└── README.md
```

*The database and exported CSV should be included in the repository only if they are available and suitable for sharing.*

## How to Run This Project

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Navigate to the project directory.

```bash
cd Customer-Churn-Analysis
```

3. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Make sure `customer_churn.db` is available in the project directory.

5. Open the Jupyter Notebook.

```bash
jupyter notebook
```

6. Open `churn_analysis.ipynb` and execute the cells.

## Future Improvements

There is room to take this analysis further.

Some improvements I would like to explore:

- Analyse churn patterns using a larger dataset.
- Identify the strongest predictors of customer churn.
- Build an interactive dashboard using Power BI.
- Develop a machine learning model to predict customer churn.
- Explore customer retention strategies based on the findings.

---

**Project:** Customer Churn Analysis  
**Focus:** Data Analytics | SQL | Python | Exploratory Data Analysis  
**Status:** Completed – Initial Analysis
