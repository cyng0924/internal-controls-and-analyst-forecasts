# Internal Control Weaknesses, Restatements, Earnings Management, and Analyst Forecasts

**Question.** Do audit-related outcomes—specifically internal control material weaknesses (MW) and financial statement restatements—reveal lower-quality financial reporting and greater difficulty for sell-side analysts?

## Data
Merged panel of 52,441 U.S. firm-years (7,843 firms) from fiscal years 2008–2022, using:
- **Audit Analytics** (SOX 404 internal control and restatement files)
- **Compustat North America** (financial fundamentals)
- **CRSP** (stock returns)
- **I/B/E/S** (analyst forecasts)
*Note: The licensed raw data is not included in this repository. See the code for details on data construction.*

## Method
1. Estimated absolute discretionary accruals using a performance-adjusted modified Jones model.
2. Ran OLS regressions with industry and fiscal-year fixed effects, clustering standard errors by firm.
3. Trained a LASSO logistic regression model to predict material weaknesses out-of-sample.

## Key Findings
- **Earnings Management:** Absolute discretionary accruals are 0.0158 higher for MW firm-years (p < 0.001).
- **Analysts:** Analyst forecast errors are significantly larger for MW firms (p < 0.001).
- **Market Returns:** Over the 12 months after the SOX 404 report, MW firms earn market-adjusted returns that are 11.46 percentage points lower (p < 0.001).
- **Prediction:** A logit model trained on data up to 2016 successfully identifies later ineffective-ICFR conclusions with an out-of-sample AUC of 0.843.

## Files
- `final_project_poster.Rmd`: The R code used to clean the data and run the analysis.
- `final_project_poster.pdf`: The final knitted poster showing the charts and tables.
- `final_report.Rmd`: The R code used to clean the data and run the analysis.
- `final_report.pdf`: The final knitted report showing the charts and tables.
