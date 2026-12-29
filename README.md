# Credit Card Default Risk Analysis | Power BI

## Project Overview

This project analyses credit card customer data to identify default patterns, evaluate repayment behaviour and uncover factors associated with credit risk.

Using Microsoft Power BI, I developed an interactive three-page dashboard to assess portfolio performance, investigate customer default rates and analyse repayment patterns. The goal is to generate actionable insights that can support credit risk monitoring and better lending decisions.

## Business Objectives

- Evaluate the overall credit card portfolio and customer default rate.
- Identify customer segments with higher default rates.
- Investigate the relationship between payment delays and credit default.
- Analyse customer billing and repayment behaviour.
- Provide data-driven recommendations to support credit risk management.

## Dataset

**Source:** [UCI Machine Learning Repository – Default of Credit Card Clients](https://doi.org/10.24432/C55S3H)

The project uses the Default of Credit Card Clients dataset, originally collected from a Taiwanese credit card issuer.

| Dataset Attribute | Description |
|---|---|
| Records | 30,000 customer observations |
| Features | 23 explanatory variables and 1 target variable |
| Geographic Coverage | Taiwan |
| Data Categories | Demographics, credit limits, repayment history, billing and payments |
| Target Variable | Default payment next month |

The dataset contains customer demographic information, credit limits, six months of repayment status, bill statements and payment records.

## Tools & Technologies

- **Microsoft Power BI Desktop:** Data modelling, interactive visualisations and dashboard development.
- **Power Query:** Data cleaning, transformation and preparation.
- **DAX:** Calculated measures, KPIs and analytical calculations.

## Dashboard Structure

The dashboard consists of three analytical pages.

### 1. Portfolio Overview

Provides a high-level assessment of the credit card portfolio, including:

- Total customers and defaulters.
- Overall default rate.
- Total and average credit limits.
- Payment delay rate.
- Customer distribution by gender, age, education and marital status.
- Customer distribution across credit limit bands.

### 2. Default Analysis

Investigates default patterns across customer demographics, credit limits and repayment behaviour.

Key analyses include:

- Default rate by gender.
- Default rate across age groups.
- Default rate by marital status.
- Default rate by education level.
- Default rate by payment-delay segment.
- Default rate across credit limit bands.

### 3. Repayment Behaviour

Examines customer billing and payment patterns to understand repayment behaviour and its relationship with default.

Key analyses include:

- Total billed amount and total payment amount.
- Repayment ratio.
- Customer distribution by repayment status.
- Monthly billing and payment trends.
- Default rates by repayment status.
- Comparison of defaulters and non-defaulters across repayment categories.

## Key Findings

The analysis of 30,000 customer records revealed the following:

1. **Portfolio Default Rate:** Approximately 22.1% of customers defaulted, representing 6,636 customers.

2. **Gender Differences:** Male customers recorded a higher default rate of 24.2%, compared with 20.8% among female customers.

3. **Payment Delays:** Customers with two months of payment delays recorded a 69.1% default rate, compared with 13.8% among customers with no payment delays.

4. **Credit Limit:** Customers with credit limits below NT$50,000 had the highest default rate at 36.1%, while customers with credit limits of NT$500,000 and above recorded 11.2%.

5. **Age Segments:** Customers below 25 years recorded a default rate of 27.2%, while customers aged 55–64 recorded 26.8%.

6. **Education:** Customers with high school education recorded a 25.2% default rate, compared with 19.2% among graduate school customers.

7. **Repayment Behaviour:** Default rates increased substantially among customers experiencing repeated payment delays, reaching 75.8% among customers with exactly three months of delays.

## Business Recommendations

Based on the findings, the following actions are recommended:

- **Early-Warning Systems:** Implement monitoring mechanisms to identify customers showing early signs of repayment difficulties.
- **Risk-Based Customer Segmentation:** Incorporate repayment history, credit limits and demographic characteristics into customer risk segmentation.
- **Proactive Repayment Interventions:** Prioritise customers with repeated payment delays for targeted repayment reminders and support.
- **Credit Limit Reviews:** Review credit exposure among higher-risk customer segments.
- **Continuous Portfolio Monitoring:** Track repayment patterns and default rates regularly to identify emerging credit risks.

## Project Limitations

- The dataset represents credit card customers from a Taiwanese financial institution and may not reflect customer behaviour in other markets.
- The analysis identifies associations between customer characteristics, repayment behaviour and default; it does not establish causation.
- The dataset is historical and may not capture current lending conditions or customer behaviour.
- The findings are descriptive and do not represent a deployed credit default prediction model.

## Project Files

| File | Description |
|---|---|
| `Credit Card Default.pbix` | Interactive Power BI dashboard |
| `Credit Card Default.pdf` | Three-page dashboard export |

## Dataset Reference

Yeh, I. (2009). *Default of Credit Card Clients* [Dataset]. UCI Machine Learning Repository.

https://doi.org/10.24432/C55S3H

## Conclusion

This project demonstrates the application of business intelligence and data analytics to credit risk management. By examining customer demographics, credit limits and repayment behaviour, the dashboard identifies customer segments associated with higher default rates and highlights opportunities for proactive risk monitoring.

The
