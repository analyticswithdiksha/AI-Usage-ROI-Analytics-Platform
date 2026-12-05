# AI Usage & ROI Analytics Platform

An end-to-end data analytics and workflow automation project that tracks AI usage, operational costs, productivity improvements, and business value across seven business departments.

## Project Overview

Organizations are increasingly adopting AI tools, but measuring their actual business value can be challenging.

This project aims to analyze AI usage, monitor associated costs, measure productivity improvements, and calculate department-wise Return on Investment (ROI).

It also automates the generation and delivery of weekly analytics reports.

## Business Objectives

- Track AI usage and associated costs.
- Measure completed business tasks.
- Analyze productivity gains and hours saved.
- Estimate business benefits across departments.
- Calculate department-wise ROI.
- Identify departments with the highest ROI.
- Automate weekly analytics reporting.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data generation and preparation |
| Google Colab | Data analysis and processing |
| PostgreSQL | Database management |
| Neon | Cloud PostgreSQL hosting |
| SQL | Data querying and analytical views |
| JavaScript | Metrics aggregation and report generation |
| Activepieces | Workflow automation |
| Gmail | Automated report delivery |

## Project Architecture

1. **Data Generation:** Created synthetic datasets using Python.
2. **Database Management:** Stored structured data in PostgreSQL.
3. **SQL Analytics:** Created analytical views for team ROI, AI costs, department performance, and model performance.
4. **Automation:** Connected PostgreSQL to Activepieces.
5. **Business Metrics:** Used JavaScript to aggregate department-wise analytics.
6. **Report Generation:** Generated a weekly analytics summary.
7. **Email Automation:** Delivered the report through Gmail on a scheduled basis.

## Key Results

The sample analytics run produced the following results:

| Metric | Result |
|---|---:|
| Departments Analysed | 7 |
| Completed Tasks | 9,223 |
| Total AI Cost | $128.57 |
| Total Hours Saved | 4,735.29 |
| Estimated Business Benefit | $159,877.03 |
| Highest ROI Department | Sales |
| Highest ROI | 187,049.10% |

## Key Business Insights

- Sales recorded the highest calculated ROI.
- Customer Support recorded the highest hours saved.
- Engineering generated the highest productivity value.
- AI usage costs and productivity benefits can be compared across departments.
- Automated reporting reduces the need for repetitive manual reporting.

## Automation Workflow

**Schedule Trigger → PostgreSQL → JavaScript Analytics → Report Generation → Gmail**

The workflow is configured to generate and send a weekly analytics report automatically.

## Project Scope

This repository focuses on the data analytics and workflow automation pipeline. A separate interactive dashboard is not included in the current project scope.

## Important Disclaimer

This project uses synthetic data created for educational and portfolio demonstration purposes. The financial benefits, AI costs, and ROI figures are simulated analytical outputs and do not represent actual company financial performance.

## Skills Demonstrated

- Python Programming
- SQL and PostgreSQL
- Data Analysis
- Data Modeling
- Business Analytics
- ROI Analysis
- JavaScript
- Workflow Automation
- Cloud Database Integration
- Automated Reporting

## Future Improvements

- Integration with real AI API usage data.
- More advanced cost and performance monitoring.
- Integration with additional business data sources.

---

**Project Status:** Completed — Initial Portfolio Version

**Author:** Data Analytics Portfolio Project
