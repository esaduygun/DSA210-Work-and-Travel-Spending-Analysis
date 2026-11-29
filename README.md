# Spending Habits During Work and Travel in the USA

## DSA 210 – Term Project

## 1. Project Overview

During the summer of 2026, I participated in the Work and Travel program in the United States. After completing my working period, I traveled around the country.

This project analyzes my personal spending habits to understand how my financial behavior changed between these two periods.

## 2. Research Question

How Did My Spending Habits Change Between the Working and Traveling Periods of My Work and Travel Experience in the USA?

## 3. Dataset

The dataset was created using selected transactions from my personal Chase bank statements.

It contains 129 transactions and 7 variables.

| Period | Date Range | Days | Transactions |
|---|---|---:|---:|
| Working | July 23 – September 6, 2026 | 46 | 59 |
| Traveling | September 7 – October 6, 2026 | 30 | 70 |

### Dataset Variables

- Date: Transaction date
- Amount: Transaction amount in USD
- Category: Spending category
- Period: Working or Traveling
- Day_of_Week: Day of the transaction
- Is_Weekend: Whether the transaction occurred on a weekend
- Transaction_Type: Type of transaction

Original bank statements are not included in the repository for privacy reasons.

## 4. Methodology

The following methods were used:

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Descriptive statistics
- Spending category analysis
- Daily spending analysis
- Data visualization
- One-sided Welch's t-test
- Sensitivity analysis
- Spending frequency analysis

Days without recorded transactions were assigned zero recorded spending. Daily averages were used to compare periods of different lengths.

## 5. Hypothesis Testing

**Null Hypothesis (H0):** Average daily net spending during the traveling period is less than or equal to average daily net spending during the working period.

**Alternative Hypothesis (H1):** Average daily net spending during the traveling period is greater than average daily net spending during the working period.

The significance level was set to 0.05.

## 6. Results

### Average Daily Spending

![Average Daily Spending](figures/average_daily_spending.png)

| Metric | Working | Traveling |
|---|---:|---:|
| Total Net Spending | $6,119.49 | $1,778.04 |
| Average Daily Spending | $133.03 | $59.27 |
| Median Daily Spending | $16.52 | $36.88 |
| Standard Deviation | $311.54 | $90.90 |
| Spending Frequency | 58.70% | 73.33% |

Although average daily spending was higher during the working period, spending occurred more frequently during the traveling period.

### Spending by Category

![Category Spending](figures/category_spending.png)

Accommodation and transportation were major contributors to spending during the working period. Entertainment and food-related daily spending were higher during the traveling period.

### Sensitivity Analysis

![Sensitivity Analysis](figures/spending_comparison.png)

After excluding accommodation and transportation expenses, average daily spending increased from $47.62 during the working period to $53.03 during the traveling period.

### Statistical Test Results

| Test | P-value | Decision |
|---|---:|---|
| All Expenses | 0.9317 | Fail to reject H0 |
| Excluding Accommodation and Transportation | 0.4078 | Fail to reject H0 |

Neither test provided sufficient statistical evidence that average daily spending was higher during the traveling period.

## 7. Conclusion

The analysis revealed that my recorded spending habits changed between the working and traveling periods.

While total and average daily spending were higher during the working period, median daily spending and spending frequency were higher during the traveling period.

The sensitivity analysis demonstrated that accommodation and transportation expenses substantially influenced the overall comparison.

However, the observed increase in average daily spending after excluding these categories was not statistically significant.

## 8. Limitations

- The analysis only includes selected transactions from one personal bank account.
- Cash payments and excluded transactions are not represented.
- Some travel-related expenses may have been paid in advance.
- Large individual payments may influence average spending.
- Daily observations may not be independent.
- The results cannot be generalized to other individuals.

## 9. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- Visual Studio Code

## 10. Repository Structure

- `README.md` – Project overview and findings
- `spending_data.csv` – Cleaned transaction dataset
- `spending_analysis.ipynb` – Complete data analysis
- `figures/` – Project visualizations

## 11. How to Run

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy ipykernel
```

Open `spending_analysis.ipynb` in Jupyter Notebook or Visual Studio Code and run all cells from top to bottom.