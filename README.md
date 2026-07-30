📊 Insurance Analytics Dashboard | Power BI
1.  Project Overview

This project is an interactive Insurance Analytics Dashboard developed in Power BI to analyze insurance policy performance, 
claim trends, customer demographics, and premium collections. The dashboard provides business users with actionable insights into policy distribution, 
claim status, premium revenue, and customer behavior, enabling data-driven decision-making.

2. Business Problem

Insurance companies generate large volumes of policy and claim data, making it difficult to monitor business performance efficiently. This dashboard provides a centralized view of key insurance metrics, helping stakeholders track premiums, claims, policy activity, and customer distribution.

3. Project Objectives

-Analyze insurance premium and claim performance.

-Monitor active and inactive policies.

-Track claim settlement status.

-Compare policy performance across different policy types.

-Analyze customer demographics by age and gender.

-Build an interactive dashboard for quick business insights.

4. . Import data to MSSQL database

  - Prepare csv file 
  - Create database in MSSQL server
  - import csv file into SQL server (by import flat file)
  - Get data from SQL server 

5.  Dataset
The dataset contains insurance policy records with fields including:


-Policy Number

-Claim Number

-Customer ID

-Age

-Gender

-Policy Type

-Premium Amount

-Coverage Amount

-Claim Amount

-Policy Start Date

-Policy End Date

-Claim Date

-Active/Inactive Status

-Claim Status

*Add Two condition columns based on Age and Active/Inactive Status
-Age Group 

-Active\Inactive 

6.  Dashboard Features


-Executive KPI Dashboard

-Total Premium Amount

-Total Coverage Amount

-Total Claim Amount

-Number of Claims by Status

-Premium Amount by Policy Type

-Claim Amount by Age Group

-Active vs Inactive Policies

-Policy Type-wise Claim Analysis

-Interactive slicers for:

-Policy Number

-Claim Number

-Customer ID

-Drill-through Report (by Policy Type Field)  

These KPIs summarize premium, coverage, claims, policy activity, and claim distribution across policy types.

6. Data Overview

Provides detailed policy-level information including:

-Customer demographics

-Policy details

-Premium and coverage values

-Claim information

-Policy duration

-Policy status

The overview page displays transaction-level insurance records with policy, customer, premium, claim, coverage, and status fields.

7.  Tools & Technologies
-Power BI Desktop

-Power Query

-Data Modeling

-Data Cleaning

-Interactive Visualizations

8.  Key Business Insights

*Identified total premium amount (5.98M)  

*coverage amount (600.55M)

*claim amount(16.91M) through KPI cards.

*Compared claim status (Pending, Settled, Rejected) for operational monitoring, max number of claim status is rejected(4.4K). 

*Analyzed premium contribution by policy type and Highest contribution is travel policy type (2.5M) 

*Evaluated claim amounts across customer age groups, max adult(8.8M). 

*Monitored policy activity using Active vs Inactive policy analysis,  Max policies are active(5.82k). 

*Enabled interactive filtering for faster business exploration.

*By Drill through Filter the page 2 filtered based on policy type field. 

9.  Future Enhancements
+ Claim Approval Rate Analysis

+ Monthly Premium Trends

+ Renewal Analysis

+ Customer Retention Dashboard

+ Fraud Detection Indicators

+ Row-Level Security (RLS)

