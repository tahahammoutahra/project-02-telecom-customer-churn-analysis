# Project 02 — Telecom Customer Churn Analysis

![Excel](https://img.shields.io/badge/Excel-Advanced-green)
![Power Query](https://img.shields.io/badge/Power_Query-Used-blue)
![Business Intelligence](https://img.shields.io/badge/Business_Intelligence-Analysis-orange)
![Dashboard](https://img.shields.io/badge/Dashboard-Interactive-success)

## Project Overview

Customer churn is one of the most important challenges faced by subscription-based businesses. Acquiring a new customer is often significantly more expensive than retaining an existing one, making customer retention a critical driver of long-term profitability.

In this project, I analyzed customer data from **Databel**, a fictitious telecommunications company experiencing significant customer attrition. The objective was to identify the main drivers of churn, understand which customer segments were most likely to leave, and provide actionable recommendations that management could use to improve retention.

The analysis was performed using **Excel, Power Query, PivotTables, and Dashboarding techniques**.

---

## Skills Demonstrated

- Data Cleaning & Preparation
- Power Query Transformations
- Customer Segmentation
- KPI Development
- Churn Analysis
- Pivot Tables
- Dashboard Design
- Business Intelligence
- Business Recommendations
- Data Storytelling

---

## Dataset Overview

The dataset contains information for **6,687 telecom customers** including:

- Customer demographics
- Account length
- Contract type
- Data plans
- Monthly usage
- Customer service interactions
- Churn status
- Churn categories
- Churn reasons

### Key KPIs

| KPI | Value |
|------|------:|
| Total Customers | 6,687 |
| Churned Customers | 1,796 |
| Overall Churn Rate | 26.86% |

---

## Final Dashboard

![Dashboard Overview](images/dashboard-overview.png)

---

# Business Problem

Databel is experiencing customer attrition and wants to understand:

- Why customers are leaving
- Which customers are most likely to churn
- Which customer behaviors predict churn
- How churn can be reduced

The goal of this project was to transform raw customer-level data into actionable business insights that support retention strategies and management decision-making.

---

# Data Preparation

The original dataset was transformed and prepared for analysis using Excel and Power Query.

### Churn Flag

A numerical churn indicator was created:

| Status | Value |
|----------|------|
| Active | 0 |
| Churned | 1 |

This simplified calculations and aggregation.

### Customer Segmentation

Customers were grouped into meaningful categories:

- Age Groups
- Account Length Groups
- Data Consumption Groups

This enabled behavioral analysis at a business level rather than at an individual customer level.

### Aggregation

Pivot Tables were used to analyze:

- Churn Rate
- Customer Counts
- Churn Categories
- Churn Reasons
- Contract Types
- Customer Service Calls
- Data Plan Usage
- Geographic Distribution

---

# Business Insights

## Insight 1 - Customer Service Calls Are a Powerful Churn Predictor

One of the strongest patterns discovered in the analysis is the relationship between customer service interactions and churn.

Customers making only one service call have relatively low churn rates. However, churn increases dramatically as the number of customer service interactions rises.

Customers making four service calls approach a churn rate of 90%, while customers making five service calls reach nearly 100% churn.

This suggests that repeated customer support interactions are not successfully resolving customer issues and may be a strong indicator of severe dissatisfaction.

### Business Implication

Customer service activity can function as an early-warning system for customer attrition.

Customers reaching three or more service calls should immediately be classified as high-risk customers.

![Customer Service Calls](images/customer-service-calls.png)

---

## Insight 2 — Contract Commitment Significantly Reduces Churn

Month-to-Month customers exhibit dramatically higher churn rates than customers on One-Year or Two-Year contracts.

Across nearly every account-length group, long-term contracts show substantially better customer retention.

### Business Implication

The company appears highly successful at retaining customers once they commit to longer-term agreements.

The challenge is not retaining committed customers.

The challenge is converting flexible Month-to-Month customers into long-term relationships.

![Contract Type Analysis](images/contract-type-churn.png)

---

## Insight 3 — Competitors Are Winning Customers

The largest churn category is competitor-related churn.

The leading churn reasons include:

- Competitor offered better devices
- Competitor offered better deals
- Competitor offered higher download speeds
- Competitor offered more data

Together, these reasons account for a significant share of customer departures.

### Business Implication

The primary challenge is not simply customer dissatisfaction.

Databel is losing customers because competitors are perceived as offering greater value.

Management should review:

- Pricing strategy
- Promotional offers
- Data packages
- Device offerings
- Network competitiveness

![Churn Reasons](images/churn-reasons.png)

---

## Insight 4 — Unlimited Plans May Not Be Appropriate for Light Users

Customers consuming less than 5 GB of data while subscribed to Unlimited Plans show significantly higher churn rates than comparable customers on Limited Plans.

This suggests a mismatch between customer needs and the products being sold.

### Business Implication

Customers may feel they are paying for services they do not actually need.

Improving plan recommendations could increase customer satisfaction and reduce churn.

---

## Insight 5 — Older Customer Segments Show Higher Churn Rates

The analysis reveals meaningful differences in churn behavior across age groups.

Older customer segments display noticeably higher churn rates than several younger groups.

### Business Implication

Customer retention strategies may benefit from personalization based on customer demographics and preferences.

Different age groups may require different communication styles, service offerings, and support experiences.

---

## Insight 6 — Geographic Analysis Requires Context

Several states display high churn rates.

However, churn percentages alone can be misleading when customer populations are small.

A state with a very small customer base can appear to have an alarming churn rate while contributing relatively few actual customer losses.

### Business Implication

Geographic decisions should always consider:

- Churn Rate
- Customer Volume

Percentages without customer counts can lead to incorrect business conclusions.

---

# Strategic Recommendations

## 1. Launch a Churn Intervention Program

Customers reaching three customer service calls should automatically enter a retention workflow.

Potential actions:

- Priority support routing
- Manager escalation
- Customer satisfaction surveys
- Personalized retention offers

---

## 2. Increase Long-Term Contract Adoption

Month-to-Month customers represent the highest-risk segment.

Potential actions:

- Annual contract discounts
- Loyalty rewards
- Contract upgrade incentives
- Bundled service offerings

---

## 3. Improve Competitive Positioning

Since competitor-related churn is the largest churn category, Databel should review:

- Device offerings
- Pricing strategy
- Data packages
- Download speeds
- Promotional campaigns

The goal should be to reduce the perceived value gap between Databel and its competitors.

---

## 4. Improve Product-to-Customer Fit

Unlimited plans may not be appropriate for every customer.

Potential actions:

- Personalized plan recommendations
- Usage-based plan optimization
- Automated plan reviews
- Targeted downgrade recommendations

Providing customers with plans that better match their actual usage may improve retention.

---

## 5. Build a Predictive Retention Model

Rather than reacting after churn occurs, Databel should proactively monitor:

- Customer service interactions
- Contract type
- Usage behavior
- Plan utilization

These indicators can be used to identify at-risk customers before they leave.

---

# Key Takeaways

This project demonstrates how Business Intelligence techniques can be used to move beyond descriptive reporting and uncover actionable business insights.

The analysis revealed that customer churn at Databel is primarily driven by:

1. High customer service interaction frequency
2. Month-to-Month contract structures
3. Competitive pressure
4. Poor alignment between customer needs and subscribed plans

By addressing these factors, Databel could significantly improve customer retention and long-term profitability.

---

# Final Outcome

This project transformed raw customer data into a comprehensive churn analysis dashboard capable of identifying key churn drivers, customer risk factors, and retention opportunities.

The final deliverable provides management with a clear understanding of:

- Why customers leave
- Which customers are most at risk
- Which actions are most likely to reduce churn

The project demonstrates a complete Business Intelligence workflow, from raw data preparation to executive-level recommendations.