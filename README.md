# Power BI Analytics: Global Software Retailer Performance Engine

## Project Overview
This project transforms a raw, flat dataset of ~50,000 rows into an interactive, app-like Power BI dashboard designed to drive strategic business decisions. The objective of this build goes beyond simple visualization; it serves as a commercial analytics tool to identify concrete revenue drivers, map customer loyalty patterns, and pinpoint areas of operational friction for a global software retailer.

## The Business Problem
The core mission of this analysis was to solve three primary business puzzles:
*   **Customer Loyalty:** Who are the high-value, loyal customers, and what drives their retention?
*   **Revenue Optimization:** Where is the core revenue actually originating, and how efficient are different billing cycles?
*   **Quality Control & Friction:** What are the underlying triggers for customer refunds?

## Technical Stack & Data Architecture
*   **Data Modeling:** Re-engineered flat files into a highly efficient **Star Schema**. By segregating data into a central Fact Table (Events) and surrounding Dimension Tables (Product & Customer), the model ensures rapid query performance and clean data relationships.
*   **DAX & Time Intelligence:** Developed dynamic measures to accurately track Month-over-Month (MoM) growth. Rather than displaying static historical numbers, the dashboard calculates and visualizes live growth rates to provide immediate context.
*   **UX/UI Design:** Engineered a clean, intuitive, "app-like" navigation experience to eliminate dashboard clutter. The interface is segmented into three targeted views for different stakeholders.

## Key Strategic Insights
*   **Billing Efficiency:** Annual subscription plans are absolute gold mines, generating **10x more revenue per user** than monthly plans. This insight strongly suggests an opportunity for a marketing strategy pivot to incentivize annual subscriptions at checkout.
*   **Quality Control & Churn:** The "Project Management" product category exhibited the highest refund rate across the portfolio (**2.3%**). This highlights a critical operational friction point, prompting a recommended review of product documentation and user onboarding for those specific tools.

---

## Dashboard Previews & Technical Walkthrough

### 1. The Executive "Boardroom" View
This high-level view tracks the lifetime performance of the business, capturing the total **$28.57M in Revenue**. I designed this to be completely uncluttered, giving leadership instant access to top-line metrics and geographic performance.

![Executive Overview All Time](images/exec-overview-all.jpg)

#### Dynamic Filtering in Action (October 2025 Drill-Down)
To demonstrate the dynamic DAX measures and conditional formatting, here is the same Executive view filtered for **October 2025**. The KPIs automatically update: the Red/Green indicators instantly flag a **27.6% dip in revenue** and a **30% drop in transactions** for that specific month.

![Executive Overview October](images/exec-overview-october.jpg)

### 2. Customer Loyalty & Retention Engine
This page focuses on the "Special Sauce" of the business—the 3+ month active repeat customers. It tracks the acquisition channels that bring in the most loyal users and analyzes discount code efficiency. 

![Customer Loyalty Engine All Time](images/loyalty-engine-all.jpg)

#### Loyalty Engine (October 2025 Drill-Down)
Filtering by a specific month allows analysts to see exactly which discount codes were utilized during a downturn and how acquisition channels performed under pressure.

![Customer Loyalty October](images/loyalty-engine-october.jpg)

### 3. Product Performance & Revenue Strategy
This view shifts the focus to portfolio health. As noted in the strategic insights, it highlights the heavy revenue concentration in annual plans and flags the high refund rate in the Project Management category.

![Product Strategy All Time](images/product-strategy-all.jpg)

#### Product Strategy (October 2025 Drill-Down)
When filtering for October, the visual tree dynamically adjusts to show exactly which product lines contributed to the month's overall revenue decline, allowing for targeted remediation.

![Product Strategy October](images/product-strategy-october.jpg)

---
*Built to translate complex data into clear, actionable business narratives.*