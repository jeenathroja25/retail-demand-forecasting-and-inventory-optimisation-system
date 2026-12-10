1. Document Control & Governance

1.1 Document Identification Matrix
Field

Details

Project Name

Retail Demand Forecasting & Inventory Optimisation System

Document Name

Business Requirements Document (BRD)

Document Version

1.0

Document Status

Draft – Portfolio Project

Project Type

Individual Portfolio Project

Business Analyst

Project Owner / Business Analyst

Executive Sponsor

Not Applicable – Individual Portfolio Project

Business Domain

Retail / Inventory Management

Prepared Date

10 December 2026

Primary Audience

Business Analysts, Project Managers, Recruiters and Technical Reviewers


1.2 Document Purpose
This document defines the business requirements, objectives, scope, assumptions, constraints, and expected outcomes of the Retail Demand Forecasting & Inventory Optimisation System.

It establishes a structured business context for analysing retail demand and inventory patterns and identifying opportunities for improved inventory management and business decision-making.


1.3 Change Log
Version

Date

Author

Description

1.0

10-Dec-2026

Project Owner / Business Analyst

Initial BRD creation


1.4 Document Governance
This document is maintained as part of an individual portfolio project.

Requirements and business scenarios are based on analytical observations and assumed retail business needs rather than formally collected stakeholder requirements.

Future modifications will be recorded in the change log to maintain document consistency and traceability.

 


2. Executive Summary

2.1 Overview
The Retail Demand Forecasting & Inventory Optimisation System is an analytical solution designed to help retail businesses understand product demand, monitor inventory levels, evaluate sales performance, and identify potential inventory management inefficiencies.

The project analyses approximately 76,000 historical retail records using Microsoft Excel, MySQL, and Microsoft Power BI.

The proposed solution provides analytical visibility into demand patterns, inventory shortages, excess stock, revenue performance, pricing trends, and promotional activities through interactive dashboards and business insights.


2.2 Business Need
Retail businesses require better visibility into inventory and demand patterns to support effective stock management and operational decision-making.

The absence of consolidated analytical reporting can make it difficult to identify inventory imbalances, understand demand fluctuations, and monitor product performance.

This project addresses these analytical needs through structured data analysis and dashboard-based reporting.


3. Business Background
Retail operations involve managing multiple products across different stores, categories, and geographical regions.

Inventory planning requires an understanding of historical demand, available stock, sales performance, pricing, and seasonal variations.

The proposed solution uses historical retail data to examine these factors and identify opportunities for improving inventory visibility and business intelligence.


4. Business Problem Statement
The project addresses the following business challenges:

Limited visibility into product-level demand patterns.

Difficulty identifying inventory shortages across stores.

Potential accumulation of excess inventory.

Challenges in comparing inventory levels against historical demand.

Limited visibility into sales and revenue performance.

Difficulty evaluating pricing and promotional patterns.

Lack of consolidated interactive reporting for business analysis.

The project proposes a data-driven analytical solution to address these challenges.


5. Business Objectives
The primary objectives are:

Improve visibility into historical product demand.

Identify potential inventory shortages and excess stock.

Analyse demand variations across categories, stores, and regions.

Monitor sales and revenue performance.

Evaluate pricing and discount patterns.

Understand seasonal and promotional demand variations.

Provide interactive dashboards for business performance monitoring.

Generate actionable business recommendations.


6. Project Scope

6.1 In Scope
Historical retail dataset analysis.

Data cleaning and preparation.

Exploratory data analysis using Excel.

SQL-based analytical queries using MySQL.

Inventory shortage and excess analysis.

Product and category demand analysis.

Sales and revenue analysis.

Pricing and promotion analysis.

Power BI dashboard development.

Business insights and recommendations.

Business documentation.


6.2 Out of Scope
Real-time inventory tracking.

Automated demand forecasting model deployment.

Automated purchase order generation.

Direct integration with ERP systems.

Live supplier management.

Actual inventory replenishment execution.

Production deployment.


7. Stakeholder Analysis
Since this is an individual portfolio project, the following stakeholders represent hypothetical business roles.

Stakeholder

Responsibility

Interest

Business Owner

Overall business performance

Revenue and profitability

Inventory Manager

Inventory monitoring and stock planning

Shortage and excess stock

Store Manager

Store-level operations

Product availability

Sales Manager

Sales performance monitoring

Revenue and sales trends

Business Analyst

Requirements analysis and documentation

Business needs and insights

Data Analyst

Data preparation and analysis

Data accuracy and reporting

Management Team

Strategic decision-making

Business performance


8. AS-IS Process Analysis

8.1 Current-State Scenario
In the assumed business scenario, retail inventory and sales information may be reviewed through separate operational reports or historical records.

This can create challenges in identifying relationships between product demand, inventory availability, and sales performance.


8.2 Identified Challenges
Limited consolidated reporting.

Difficulty comparing demand and inventory.

Delayed identification of potential stock imbalances.

Limited visibility into product performance.

Manual effort involved in analysing multiple business dimensions.


9. TO-BE Process Analysis

9.1 Proposed Future State
The proposed solution introduces a consolidated analytical reporting environment using Excel, MySQL, and Power BI.

Historical retail information will be analysed and presented through interactive dashboards.


9.2 Expected Improvements
Centralised analytical visibility.

Identification of inventory shortages and excess stock.

Improved understanding of product demand.

Better visibility into sales and revenue trends.

Easier comparison of store and category performance.

Data-driven business recommendations.


10. Business Requirements
The following requirements represent proposed business needs derived from the retail business scenario.


10.1 Demand Analysis Requirements
ID

Business Requirement

Priority

BR-01

The business needs visibility into historical product demand across stores and regions.

High

BR-02

The business needs to compare demand across different product categories.

High

BR-03

The business needs to identify top-performing products based on demand.

High

BR-04

The business needs to analyse seasonal variations in product demand.

Medium

BR-05

The business needs to understand demand patterns across different weather conditions.

Medium


10.2 Inventory Management Requirements
ID

Business Requirement

Priority

BR-06

The business needs to identify products with inventory levels below their recorded demand.

High

BR-07

The business needs to identify products with inventory levels exceeding their recorded demand.

High

BR-08

The business needs to compare inventory levels across stores and products.

High

BR-09

The business needs visibility into inventory shortage and excess patterns across product categories.

High

BR-10

The business needs to identify products with consistently high inventory relative to demand.

Medium


10.3 Sales and Revenue Requirements
ID

Business Requirement

Priority

BR-11

The business needs to monitor total sales revenue.

High

BR-12

The business needs to compare revenue across products and categories.

High

BR-13

The business needs to evaluate store-level and regional sales performance.

Medium

BR-14

The business needs to identify top-performing products based on revenue.

Medium

BR-15

The business needs to analyse historical sales trends.

High


10.4 Pricing and Promotion Requirements
ID

Business Requirement

Priority

BR-16

The business needs to monitor product pricing patterns.

Medium

BR-17

The business needs to analyse discount percentages across products.

Medium

BR-18

The business needs to compare product pricing with competitor pricing.

Medium

BR-19

The business needs to evaluate sales performance during promotional and non-promotional periods.

Medium


10.5 Reporting and Decision Support Requirements
ID

Business Requirement

Priority

BR-20

The business needs consolidated dashboards for monitoring demand, inventory, and sales performance.

High

BR-21

The business needs interactive filtering by product, store, category, and region.

High

BR-22

The business needs visual summaries of important business performance indicators.

High

BR-23

The business needs analytical findings that support inventory planning and business decision-making.

High


11. Business Rules
Rule ID

Business Rule

Description

RULE-01

Inventory Shortage

When Inventory Level is lower than Demand, classify the record as a potential shortage.

RULE-02

Excess Inventory

When Inventory Level is greater than Demand, classify the record as potential excess inventory.

RULE-03

Balanced Inventory

When Inventory Level equals Demand, classify the record as balanced.

RULE-04

Inventory Gap

Inventory Gap = Inventory Level - Demand.

RULE-05

Sales Revenue

Sales Revenue = Units Sold × Price.

RULE-06

Discount Percentage

Discount Percentage is calculated using the discount value relative to the original price, subject to the dataset's discount format.

Note: These are analytical classification rules for this project, not universal retail inventory policies.


12. Non-Functional Expectations
ID

Category

Requirement

NFR-01

Usability

Dashboards should be easy to understand and navigate.

NFR-02

Performance

Dashboard visuals should respond efficiently to user interactions.

NFR-03

Accuracy

Calculations and visualisations should reflect the underlying dataset accurately.

NFR-04

Reliability

Analytical outputs should remain consistent with the prepared dataset.

NFR-05

Maintainability

Documentation and analytical calculations should be organised for future updates.

NFR-06

Readability

Reports should present information using clear labels and appropriate visualisations.


13. Key Performance Indicators (KPIs)
The proposed solution will monitor the following indicators:

KPI

Business Purpose

Total Units Sold

Measure overall sales volume.

Total Sales Revenue

Measure generated sales revenue.

Average Demand

Understand average product demand.

Average Inventory Level

Monitor average stock availability.

Total Shortage Quantity

Quantify potential inventory shortages.

Total Excess Quantity

Quantify potential excess inventory.

Shortage Records

Identify records with inventory below demand.

Excess Inventory Records

Identify records with inventory above demand.

Average Selling Price

Understand average selling price.

Average Discount Percentage

Monitor discount patterns.

These KPIs are analytical measures, not verified improvements or achieved business outcomes.


14. Assumptions and Constraints

14.1 Assumptions
Historical retail data is available for analysis.

Dataset fields accurately represent the recorded business information.

Demand and inventory values can be compared at the available record level.

Historical patterns can provide useful analytical context for business decisions.

Business requirements are based on an assumed retail operating scenario.


14.2 Constraints
The project uses historical data rather than live retail information.

No actual retail business stakeholders participated in requirements gathering.

The solution is developed as an individual portfolio project.

Forecasting model deployment is outside the project scope.

Recommendations are based on the available dataset and its limitations.


15. Risks and Dependencies
Risk ID

Risk

Potential Impact

Mitigation

RISK-01

Incomplete or inaccurate dataset values

Incorrect analytical findings

Perform data validation and cleaning.

RISK-02

Historical data limitations

Limited forecasting reliability

Clearly communicate dataset limitations.

RISK-03

Incorrect calculations

Misleading business insights

Validate calculations using Excel and SQL.

RISK-04

Data modelling issues

Incorrect dashboard results

Review table relationships and measures.

RISK-05

Assumed business requirements

Limited real-world validation

Identify requirements as proposed portfolio assumptions.


15.1 Dependencies
Availability of the historical retail dataset.

Accuracy of data preparation.

Successful analytical processing using Excel and MySQL.

Appropriate Power BI data modelling.

Consistency between calculations and dashboard outputs.


16. Requirements Traceability
The following table connects business requirements to the proposed analytical solution.

Requirement ID

Requirement Area

Proposed Solution Component

BR-01 to BR-05

Demand Analysis

Demand Analysis Dashboard

BR-06 to BR-10

Inventory Management

Inventory Optimisation Dashboard

BR-11 to BR-15

Sales and Revenue

Sales & Revenue Dashboard

BR-16 to BR-19

Pricing and Promotion

Pricing & Promotion Dashboard

BR-20 to BR-23

Reporting and Decision Support

Executive Overview and Insights Dashboard


17. Approval and Sign-off
This document is prepared as part of an individual Business Analyst portfolio project.

Formal business approval and stakeholder sign-off are not applicable because the project is not commissioned by an actual organisation.

Role

Name

Status

Role

Name

Status

Project Owner / Business Analyst

Project Owner

Prepared

Executive Sponsor

Not Applicable

Not Required

Business Stakeholder

Hypothetical

Not Obtained

