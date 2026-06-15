# RetailEasy — E-Commerce Order Analytics & Process Improvement
### Business Analyst Portfolio Project

---

## 📌 Project Overview

**RetailEasy** is a fictional mid-size Indian e-commerce company selling electronics, clothing, and home goods. This project simulates a real-world Business Analyst engagement where RetailEasy is facing high order cancellations, delivery delays, and declining customer satisfaction.

Using the publicly available **Olist Brazilian E-Commerce dataset** (99,441 real orders across 9 relational tables) from Kaggle, this project follows the complete BA lifecycle — from data exploration and root-cause analysis, through requirements documentation, process redesign, dashboarding, backlog management, and a final business case with ROI.

---

## 🎯 Business Problems Identified

| # | Problem | Evidence |
|---|---------|----------|
| 1 | High order cancellations & stock unavailability | 625 cancelled + 609 unavailable = **1,234 orders (1.24%)** |
| 2 | Delivery delays | Average delay of **8.87 days**; Sao Paulo (942) & Rio de Janeiro (780) most affected |
| 3 | Declining customer satisfaction | Delayed orders score **2.57/5** vs **4.21/5** for on-time orders (39% drop) |

---

## 🛠️ Tools & Skills Used

- **MySQL** — Database design, data import (`LOAD DATA LOCAL INFILE`), 7 SQL queries (joins, subqueries, CASE WHEN, DATEDIFF, aggregations)
- **Power BI** — Data modeling across 8 tables, DAX measures, interactive dashboard (KPI cards + 4 visuals)
- **draw.io** — AS-IS and TO-BE process flow diagrams
- **Jira (Scrum)** — Product backlog, user stories, Sprint 1 board
- **Google Workspace** — BRD (Google Docs), Stakeholder Register / Gap Analysis / KPIs / User Stories (Google Sheets), Presentation (Google Slides)

---

## 📂 Repository Structure

```
RetailEasy-BA-Project/
│
├── 01_Data_Exploration/
│   └── Data_Exploration_Notes.docx        # Dataset overview, initial observations
│
├── 02_SQL_Analysis/
│   └── RetailEasy_SQL_Queries.sql         # 7 business-question SQL queries
│
├── 03_BRD/
│   └── RetailEasy_Business_Requirements_Document.docx
│
├── 04_Diagrams/
│   ├── RetailEasy_AS-IS_Process.png
│   └── RetailEasy_TO-BE_Process.png
│
├── 05_Dashboard/
│   ├── RetailEasy_Dashboard.pbix
│   └── RetailEasy_Dashboard_Screenshot.png
│
├── 06_Agile_Artifacts/
│   ├── User_Stories.xlsx
│   └── Jira_Sprint_Board_Screenshot.png
│
├── 07_Spreadsheets/
│   ├── Stakeholder_Register.xlsx          # incl. Gap Analysis & KPI Definitions tabs
│
├── 08_Presentation/
│   └── RetailEasy_Project_Presentation.pptx
│
└── README.md
```

---

## 🔍 SQL Analysis — Key Queries

| # | Business Question | Key Finding |
|---|-------------------|-------------|
| 1 | What % of orders are cancelled/unavailable? | 1,234 orders (1.24%) |
| 2 | Which product categories have highest cancellations? | Sports & Leisure (51), Computer Accessories (44), Home Utilities (42) |
| 3 | What is the average delivery delay? | 8.87 days |
| 4 | Which cities have the most delayed deliveries? | Sao Paulo (942), Rio de Janeiro (780) |
| 5 | How do review scores correlate with delays? | 4.21/5 (on-time) vs 2.57/5 (delayed) |
| 6 | What are the most used payment methods? | Credit Card — 73.92% |
| 7 | What are the peak order months? | November — 7,544 orders |

> Full queries with comments available in `02_SQL_Analysis/RetailEasy_SQL_Queries.sql`

---

## 📄 Business Requirements Document (BRD)

A complete 12-section BRD was authored, covering:

1. Executive Summary
2. Problem Statement
3. Business Objectives
4. Scope (In/Out)
5. Stakeholder Register
6. AS-IS Process (with pain points)
7. Gap Analysis (5 gaps)
8. TO-BE Process (system-driven fixes)
9. Functional Requirements (FR01–FR10)
10. Non-Functional Requirements (NFR01–NFR07)
11. KPIs & Success Metrics
12. Business Case & ROI

---

## 🔄 Process Improvement (AS-IS → TO-BE)

| Pain Point (AS-IS) | Solution (TO-BE) |
|---------------------|-------------------|
| No pre-order stock check | Real-time stock validation before order placement |
| Payment processed after order confirmation | Payment validated before order confirmation |
| No seller shipping deadline alerts | Automated alerts + escalation to Ops Manager |
| No delivery visibility for customer | Real-time tracking + delay notifications with compensation vouchers |

---

## 📊 Power BI Dashboard

<img width="652" height="371" alt="image" src="https://github.com/user-attachments/assets/1b14ed90-5d13-4d0a-8459-a183cb1cf114" />

**KPI Cards:** Total Orders (99,441) | Cancellation Rate (0.63%) | Avg. Delivery Delay (8.87 days) | Avg. Review Score (4.09)
**Visuals:**
- Cancelled Orders by Product Category
- Order Volume by Month (peak in November)
- Delivery Delays by City
- Review Score Distribution

---

## 📋 Agile Delivery — User Stories & Jira

10 user stories written across 5 roles (Customer, Warehouse Associate, Delivery Partner, Operations Manager, Customer Support Agent) with acceptance criteria, added to a **Jira Scrum board** (`RetailEasy OMS`) and organized into **Sprint 1**.

---

## 💰 Business Case & ROI

| Metric | Value |
|--------|-------|
| Estimated annual revenue loss (current state) | ₹3,12,12,000 |
| OMS investment (Year 1) | ₹65,00,000 |
| Estimated annual savings post-implementation | ₹1,72,00,000 |
| **Net benefit (Year 1)** | **₹1,07,00,000** |
| **ROI (Year 1)** | **165%** |

---

## 📈 KPIs Defined

| KPI | Baseline | Target |
|-----|----------|--------|
| Order Cancellation Rate | 1.24% | Below 0.5% |
| Average Delivery Delay | 8.87 days | Below 2 days |
| Customer Satisfaction Score | 4.09 / 5 | Above 4.5 / 5 |
| Delayed Order Satisfaction Score | 2.57 / 5 | Above 3.5 / 5 |

---

## 📚 Dataset Source

[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — Kaggle (used as a real-data proxy for the fictional RetailEasy client)

---

## 👤 Author

**R Jayaram**
Business Analyst | SQL · Power BI · BRD · Agile/Jira
📧 babluteja5526@gmail.com
