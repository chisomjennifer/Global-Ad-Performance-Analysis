# Global-Ad-Performance-Analysis
![](AD_IMAGE.PNG)

## INTRODUCTION:
A end-to-end data analytics project analysing multi-platform advertising performance across Google Ads, TikTok Ads, and Meta Ads, built to surface actionable insights for campaign optimisation and budget reallocation.

## PROJECT OVERVIEW:
Advertisers running campaigns across multiple platforms, Google Ads, TikTok Ads, and Meta Ads, often struggle to get a unified, actionable view of their performance. Data is siloed, underperforming campaigns are slow to surface, and budget allocation decisions are rarely backed by clear cross-channel evidence.
This project consolidates 1,800 records of ad performance data spanning the full year of 2024 across 7 countries, 5 industries, and 4 campaign types into a single Power BI dashboard that answers the questions that matter most to advertisers and BI teams.

## PROBLEM STATEMENT:
This analysis is built around 5 core problem statements:
1. How can we consolidate multi-platform data into a single reporting layer?
2. How can we surface low CTR and high CPA campaigns faster?
3. Which platform and segment yields the highest ROAS?
4. How does performance vary by industry and country?

   ## DATASET SOURCE:
   Dataset
Source:Kaggle: Global Ads Performance Dataset (Google, Meta, TikTok)
Records: 1,800 rows
Period: January 2024 – December 2024

## KEY METRICS:
Metric              Value
Total Revenue       $54.18M
Total Profit        $43.07M
Total Conversions   326,812
Total Impressions   185.25M
Total Clicks         7.13M
Avg ROAS             6.45
Avg CPA             $46.61
 Avg CTR              3.85%
 Profit Margin        79.50%

 ## ANALYSIS BREAKDOWN:
 Platform Performance
Platform  RevenueAd  SpendAvg  ROASAvg  CPAAvg  CTR
Google Ads $22.03M   $6.35M    4.11     $64.06   3.85%
TikTok Ads $20.22M   $2.65M    9.54     $29.20   4.71%
Meta Ads   $11.93M   $2.11M    6.92     $39.10   4.59%

Key insight: TikTok Ads delivers the highest ROAS at 9.54 while spending the least Google Ads spends 2.4x more than TikTok but generates a ROAS of only 4.11.

 ## DASHBOARD:
The Power BI dashboard is structured across 3 pages:
![](Ads_overview.PNG) Global Ad Performance Overview

Total Revenue, Profit, Conversions, Avg Profit Per Conversion KPI cards
Total Revenue by Industry (bar chart)
Monthly Revenue & Profit trend
MoM Revenue table by industry

![](Ad_performance2.PNG) Global Ad Performance Analysis

Total Impressions, Clicks, Profit Margin %, Conversion Rate KPI cards
Total Revenue by Campaign Type (bar chart)
Sum of Conversions by Industry (bar chart)
Total Revenue by Country (bar chart)

![](Ad_performance03.PNG) Platform & Campaign Analysis

CPA, ROAS, CPC, Total Revenue KPI cards
ROAS by Platform (bar chart)
Conversion Rate by Platform (bar chart)
CTR by Campaign Type (bar chart)
Revenue by Platform (donut chart)
Top 10 / Bottom 10 Campaigns by ROAS (horizontal bar chart)

## TOOLS USED

Power BI: Dashboard development, DAX measures, data modelling
DAX: Calculated columns, time intelligence, KPI measures
GitHub: Project documentation

## CONCLUSION
This analysis reveals a clear and costly efficiency gap across platforms. TikTok Ads delivers the highest ROAS (9.54), lowest CPA ($29.20), and highest conversion rate (4.71%) while consuming the least budget, Google Ads absorbs 57% of total ad spend and returns a ROAS of just 4.11.

## RECOMMENDATION
Reallocate 15–20% of Google Ads budget to TikTok Display and Search, and pause Google Display EdTech (ROAS 3.10, CPA $78.94) immediately
