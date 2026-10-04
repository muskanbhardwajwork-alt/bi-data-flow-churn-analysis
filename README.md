
# Business Intelligence Data Flow Project - Customer Churn Analysis

## Overview
Designed and built an end to end ETL data pipeline in Tableau Prep to solve a customer churn 
problem for a subscription-based digital streaming platform. The organisation had subscription 
and viewing behaviour data siloed in separate systems, preventing any analysis of how engagement 
patterns relate to churn.

## Business Problem
Subscription data alone can't explain churn, and behavioural data alone can't indicate retention 
outcomes. The two needed to be integrated to enable proactive, data-driven retention strategies 
instead of reactive reporting.

## Approach
- **Data sources:** two Kaggle datasets — subscription lifecycle data (customer ID, start/cancellation 
dates, cost, region, device type) and viewing behaviour data (watch time, frequency, content type, genre)
- **Data preparation:** standardised field names, grouped inconsistent categorical values (e.g. region 
naming), removed redundant fields
- **Integration:** joined both datasets on Customer ID - the critical step linking engagement behaviour 
to subscription outcomes
- **Calculated fields engineered (5):** Subscription Duration, Customer Status (Retained/Churned), 
Engagement Level (High/Medium/Low), Average Watch Time per Session, Content Category
- **Output:** unified Hyper file ready for BI dashboarding

## Data Quality Issues Identified
Data fragmentation, inconsistent formatting/naming conventions, categorical inconsistencies (regional 
values), missing cancellation dates affecting churn classification, and lack of analytical structure in 
the raw data.

## Recommendations Proposed
Automated ETL pipelines, standardised data schemas, centralised data warehouse integration, and 
real-time/near-real-time processing to reduce latency in churn risk identification.

## Resulting Retention Strategy (5 pillars)
1. **Early churn detection** - using Engagement Level, Subscription Duration, Watch Time patterns
2. **Behaviour-based segmentation** — High/Medium/Low engagement groups with tailored interventions
3. **Content optimisation** — identifying which content types drive retention
4. **Regional and pricing strategy** — targeting high-churn regions and price-sensitive segments
5. **Continuous monitoring** — live BI dashboards tracking churn rate, engagement, and regional performance

## Tools
Tableau Prep, Tableau Desktop

## Files
- `Assessment 1- MBI.pdf` — full project report
