# 📊 Revenue Intelligence Dashboard | NovaTech Solutions

## Project Overview

The Revenue Intelligence Dashboard is a Business Intelligence project developed as part of the **Udacity AI/ML Nanodegree Program**. The project involved designing and developing a unified revenue intelligence solution for NovaTech Solutions, a mid-size B2B SaaS company headquartered in Austin, Texas, generating approximately $50 million in annual revenue. Using **AWS Quick Suite**, the project focused on transforming disconnected business data into interactive dashboards that provide stakeholders with a consolidated view of marketing performance, sales revenue, and customer health. The ultimate goal was to help the revenue team make faster, data-driven decisions while reducing reliance on manual reporting.

## Problem

NovaTech Solutions operates across multiple industries and serves a diverse customer base through its two primary product lines, NovaPulse and NovaEdge.

Despite having access to valuable business information, the company faces a significant data integration challenge.

Its three core systems operate independently:

1. **CRM System:** Stores sales opportunities, customer accounts, sales representatives, deal values, and sales outcomes.
2. **Marketing Analytics Platform:** Tracks marketing campaigns, lead generation, channel performance, campaign spending, and attributed revenue.
3. **Customer Support System:** Records customer support requests, issue priorities, resolution times, product areas, and customer sentiment.

Because these systems are disconnected, the revenue team manually collects and consolidates reports every Monday morning. This process consumes approximately one hour per week while still leaving important business questions unanswered.

For example, stakeholders struggle to determine:

- Which marketing campaigns generate leads that eventually become closed deals?
- Are the company's highest-revenue customers also generating the most support tickets?
- Which marketing channels produce the highest deal win rates?
- Which product areas generate the greatest support workload?
- Which high-value accounts may be at risk because of recurring support issues and negative customer sentiment?

The lack of a unified reporting solution limits visibility across the customer journey and makes cross-functional decision-making more difficult.

## Solution

To address these challenges, I developed a **Revenue Intelligence Dashboard using AWS Quick Suite**, bringing together the marketing, sales, and customer support datasets into a centralised Business Intelligence solution.

The dashboard was organised into three main analytical views:

### Marketing Funnel

This view focuses on understanding how marketing investments translate into sales opportunities and revenue.

### Sales Pipeline

This view provides visibility into sales performance and revenue generation.

### Customer Health

This view focuses on customer experience, support performance, and potential retention risks.


Particular attention was given to identifying high-value accounts experiencing high support ticket volumes and negative customer sentiment.

### Cross-Functional Data Integration

An important component of the solution was connecting the three datasets through their shared `account_id` field.

This relationship allows stakeholders to investigate the customer journey across marketing, sales, and customer support.

For example, the revenue team can examine whether an account that originated from a particular marketing campaign eventually converted into a high-value deal and whether that same customer is experiencing recurring support issues.

### Interactive Analytics

The solution was designed to support interactive business analysis through:

- Cross-page filtering.
- Drill-down functionality.
- Account-level analysis.
- Interactive charts and KPI visualisations.
- Natural-language querying through Quick Chat.

Quick Chat allows stakeholders to ask business questions using everyday language, such as:

- Which campaign source has the highest conversion rate?
- What is the average deal size for accounts with more than three support tickets?
- Which product area has the longest average resolution time?
- What is the win rate for deals sourced from Partner Referral?

## How I Ran the Project

The project was developed using AWS Quick Suite.

The general implementation workflow involved:

1. **Data preparation:** Working with the three business datasets representing marketing, sales, and customer support activities.
2. **Data integration:** Connecting the datasets and establishing the shared account-level relationship using `account_id`.
3. **Dashboard development:** Creating the required visualisations and analytical views in AWS Quick Suite.
4. **KPI analysis:** Presenting relevant business performance indicators across the three dashboard views.
5. **Dashboard export:** Exporting the completed dashboard views as PDF files for documentation and presentation.

### Running the Project

To review the dashboard outputs:

1. Clone or download this repository.
2. Navigate to the `screenshots` or `exports` folder (depending on the repository structure).
3. Open the exported PDF files to view the Marketing Funnel, Sales Pipeline, and Customer Health dashboard designs.

**Note:** The PDF files are static exports of the dashboards. They do not retain the interactive functionality of the original AWS Quick Suite dashboards.

To explore the interactive dashboards, access to the original AWS Quick Suite environment and the relevant datasets is required.

## Conclusion

This project demonstrated how Business Intelligence can help organisations transform fragmented business data into meaningful, actionable insights. By integrating marketing, sales, and customer support information, the Revenue Intelligence Dashboard provides NovaTech Solutions with a more comprehensive understanding of its revenue performance and customer relationships. The solution addresses the challenge of disconnected reporting by bringing together three critical business functions into one analytical environment. It also demonstrates the value of connecting customer acquisition, revenue generation, and customer experience when evaluating overall business performance. Through this project, I gained practical experience in translating business requirements into analytical solutions, designing dashboard visualisations, integrating multiple business datasets, and using AWS Quick Suite to support data-driven decision-making.

**The key takeaway:** Business intelligence is not just about reporting numbers. It is about connecting those numbers to understand what is happening across an organisation and helping stakeholders make better decisions.
