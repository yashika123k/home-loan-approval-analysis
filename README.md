# Home Loan Approval Analysis

Exploratory analysis, feature engineering and hypothesis testing on 614 home loan applications.

The project asks a practical question: which applicant attributes are associated with loan approval, and can features built from the raw columns reveal relationships that the raw columns hide? It also includes a validation step that caught a flaw in one of my own engineered features before it could be reported as a finding.

## Business context

A housing finance company reviews home loan applications from urban, semi-urban and rural customers. Understanding what moves the approval decision helps speed up screening and shows where decisions may be inconsistent. Each row in the dataset is one application, and the target is `Loan_Status` (approved or not approved).

## Dataset

- **Source:** the public Loan Prediction practice problem (Dream Housing Finance scenario), originally published on Analytics Vidhya. Check the original source for its terms of use before redistributing the data.
- **Size:** 614 applications, 13 columns (12 usable after dropping `Loan_ID`).
- **Units:** incomes are monthly, `LoanAmount` is in thousands and `Loan_Amount_Term` is in months. The source does not state a currency.

| Variable | Description |
|---|---|
| Loan_ID | Unique loan reference (dropped) |
| Gender, Married, Dependents, Education, Self_Employed | Applicant profile |
| ApplicantIncome, CoapplicantIncome | Monthly income |
| LoanAmount, Loan_Amount_Term | Amount (thousands) and term (months) |
| Credit_History | 1 = meets credit guidelines, 0 = does not |
| Property_Area | Rural, Semiurban or Urban |
| Loan_Status | Target: Y = approved, N = not approved |

## Approach

1. Inspect data types, summary statistics and missing values.
2. Describe distribution shape using skewness and kurtosis.
3. Run univariate analysis on the target and on applicant income.
4. Compare income across outcomes with an independent t-test.
5. Bin applicant income and test band against outcome with a chi-square test of independence.
6. Engineer new features: total household income, loan term in years, a rough EMI and an affordability flag.
7. Test each engineered feature against the outcome, then validate the affordability flag.
8. Export the resulting feature set to `updated_loan.csv`.

All tests use a 5% significance level.

## Key findings

- **Target:** 422 of 614 applications (68.7%) were approved.
- **Data quality:** seven of the 12 columns have missing values. `Credit_History` is the most affected (50 rows, 8.1%).
- **Distribution shape:** `ApplicantIncome`, `CoapplicantIncome` and `LoanAmount` are strongly right-skewed (skewness 6.5, 7.5 and 2.7) with heavy tails. Mean applicant income (5,403) is well above the median (3,812).
- **Applicant income alone does not explain approval:** mean income is almost identical for approved and rejected applicants (5,384 vs 5,446, t-test p = 0.91), and approval stays between 63% and 71% across eight income bands (chi-square p = 0.99).
- **Total household income gives a weak hint:** applicants under 3,000 were approved 57% of the time against 68% to 71% elsewhere, but the result is not significant (p = 0.33) and the band holds only 47 applicants.
- **The EMI affordability flag did not survive validation.** It first appeared significant (p = 0.035), but 36 of the 40 applicants flagged as unable to pay were flagged only because `LoanAmount` or the loan term was missing. On rows where EMI can be computed, only 4 applicants fail the 30% test and there is no significant association (p = 0.75).

## Limitations

- Missing values are not imputed, and the affordability flag is kept as originally built so the issue can be shown and explained.
- The EMI approximation ignores interest, and the 30% affordability threshold is an assumption.
- The data is observational and there is no hold-out set, so associations should not be read as causes.
- The t-test is applied to skewed data, and some chi-square cells are sparse.
- Gender and marital status are present in the data. Any model built on it should be reviewed for fairness and regulatory concerns.

## Next steps

1. Test `Credit_History` against `Loan_Status`.
2. Rebuild the affordability feature: handle missing EMIs explicitly, include interest, and test a continuous EMI-to-income ratio.
3. Use Mann-Whitney U for the income comparison and Fisher's exact test where counts are small.
4. Check whether missing loan details carry information (those applications were approved less often, 53% against 70%).
5. Impute, encode and fit a baseline logistic regression with cross-validation.

## Repository structure

```
.
├── Home_Loan_Approval_Case_Study.ipynb   # full analysis with outputs
├── updated_loan.csv                      # feature set produced by the notebook
└── README.md
```

`updated_loan.csv` is created when the last cell of the notebook runs.

## How to run

**Google Colab (simplest):** open the notebook in Colab and run all cells. The first data cell downloads the dataset and saves it as `/content/loan.csv`.

**Locally:**

1. Place the dataset in your working folder and change the path in the data loading cell from `/content/loan.csv` to your local path. Skip the `!wget` cell.
2. Install the dependencies:

```
pip install pandas numpy scipy seaborn matplotlib jupyter
```

3. Run `jupyter notebook` and open the notebook.

The outputs in the notebook were generated with pandas 3.0, numpy 2.5, scipy 1.18, seaborn 0.13 and matplotlib 3.11. The code also runs on pandas 2.x.

## Tools

Python, pandas, NumPy, SciPy (`ttest_ind`, `chi2_contingency`), seaborn, matplotlib, Jupyter.
