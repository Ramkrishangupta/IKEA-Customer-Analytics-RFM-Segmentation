# IKEA Customer Analytics & RFM Segmentation

An end-to-end customer analytics project focused on understanding customer purchasing behaviour, identifying valuable customer segments, and assessing churn risk using SQL, Python, and Power BI.

## Project Overview

This project analyzes IKEA Gifting's historical retail transaction data to understand customer value, purchasing patterns, retention behaviour, and churn risk.

The project uses SQL for data extraction and cleaning, Python for RFM calculations and customer segmentation, and Power BI for interactive business dashboards.

## Business Objectives

- Identify the most valuable customers based on purchasing behaviour.
- Segment customers using Recency, Frequency, and Monetary (RFM) analysis.
- Identify inactive customers using a 90-day inactivity threshold.
- Understand customer value and retention trends.
- Provide actionable recommendations for customer retention and marketing strategies.

## Tools & Technologies

- **SQL:** Data extraction, data cleaning, data quality checks, and customer-level analysis.
- **Python:** Data preprocessing, RFM calculations, scoring, and customer segmentation.
- **Power BI:** Data modeling, interactive dashboards, KPIs, and business insights.

## Project Workflow

1. Data extraction and cleaning using SQL.
2. Customer-level RFM analysis using Python.
3. Customer segmentation and churn-risk flagging.
4. Interactive dashboard development using Power BI.
5. Business insights and customer retention recommendations.

## Dashboard Preview

### 1. Business Overview

![Business Overview Dashboard](Images/Business%20Overview%20dashboard.png)

### 2. RFM Segmentation Analysis

![RFM Analysis Dashboard](Images/RFM%20Analysis%20dashboard.png)

## Repository Structure

- `Dataset/` – Original and processed datasets.
- `SQL/` – SQL scripts for data preparation and analysis.
- `Python/` – Python notebook for RFM segmentation.
- `PowerBI/` – Power BI dashboard file.
- `Documentation/` – Business Requirements Document and Power BI theme.
- `Images/` – Dashboard screenshots and visual assets.

## Business Scope

This project uses a fixed 90-day inactivity threshold to flag churn risk. It does not include predictive machine learning-based churn modeling.
