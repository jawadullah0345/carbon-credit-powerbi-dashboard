# Carbon Credit Projects Dashboard (Power BI)

An interactive two-page dashboard to monitor carbon credit projects: credits issued and retired, CO2e impact, and project risk.

> **Note:** This project uses dummy data created for demonstration. It does not describe any real company or project.

## Dashboard Preview

![Overview](images/overview.png)

![Risk and Anomaly Deep Dive](images/risk-analysis.png)

## Business Questions
- How many credits have been issued, retired and are still pending?
- Which projects carry high risk?
- Which project types and countries contribute most to CO2e reduction?

## Features
- **Overview page:** KPI cards, risk levels, credits by project, CO2e by country and project type, project details table
- **Risk page:** feature deviation, methodology, validator and anomaly flags
- **Filters:** country, project, risk level, credibility status, VCS status, issuer, crediting year

## Tools
Power BI, DAX, Power Query, Excel

## Process
1. Organised the data in Excel tables
2. Loaded and cleaned it in Power Query
3. Built the data model
4. Created DAX measures
5. Designed the two report pages

## Files
| File | Description |
|---|---|
| `carbon_credit_dashboard.pbix` | Power BI report |
| `data/sample_carbon_data.xlsx` | Dummy dataset |
| `images/` | Dashboard screenshots |

## Key Insights
- 79.8% of issued credits have been retired (597,378 of 749,042 VCUs), leaving 151,664 pending.
- Demo Forest Project A accounts for about 33% of total annual CO2e reduction (3.73M of 11.4M tCO2e).
- 3 of 6 projects (A, B and E) are rated high risk and should be reviewed first.

## Author
**Jawad Ullah**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/jawad--ullah)
