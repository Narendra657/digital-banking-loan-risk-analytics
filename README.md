# Digital Banking & Loan Risk Analytics Dashboard

An interactive Power BI project that brings banking operations, customer activity, loan portfolios, branch performance, and digital transactions into one reporting solution. The case study is set in the Banking & Financial Services (BFSI) industry, modelled on HDFC Bank Ltd.

## Objective

Give management one view of bank performance so they can monitor customer behavior, evaluate loan performance, identify high-risk customers, and improve operational efficiency and digital adoption.

## Tools

- **Power BI**: interactive dashboards with KPIs, charts, slicers, and drill-through
- **Excel**: source dataset

## Repository layout

| Folder | Contents |
|---|---|
| `docs/` | Business requirements for each dashboard page |
| `data/` | Digital banking and loan analytics dataset (Excel) |
| `powerbi/` | Power BI dashboard (`.pbix`) |
| `images/` | Dashboard screenshots |

## Dashboards

**Executive Dashboard**: total customers, total loan amount, total deposits, total revenue, and net profit, with monthly revenue trend, branch-wise revenue, loan status distribution, branch performance by region, and revenue by loan type.
![Executive dashboard](images/Executive_Dashboard.png)

**Customer Analytics Dashboard**: total, active, and digital banking customers, with customers by age group, segmentation, new customer growth, customers by city, and a customer details table.
![Customer analytics dashboard](images/customer_Analytics_dashboard.png)

**Loan Analytics Dashboard**: total, approved, and rejected loans, highest outstanding loan amount, loans by type, monthly loan amount, loan approval status, and a loan portfolio table.
![Loan analytics dashboard](images/Loans_Analytics_Dashboard.png)

**Branch Performance Dashboard**: total branches, lowest branch revenue, new customers, and average transactions, with branch locations, revenue by branch, monthly branch performance, and branch target achievement.
![Branch performance dashboard](images/Branch_Performance_Dashboard.png)

**Digital Banking & Transaction Dashboard**: total transactions, digital and UPI transaction counts, mobile banking users, monthly transaction trend, transactions by channel, payment method distribution, and digital banking adoption rate.
![Digital banking transaction dashboard](images/Digital_Banking___Transaction_Analytics_Dashboard.png)

**Risk & NPA Analytics**: planned. It will cover total NPA amount, default rate, high-risk customers, recovery rate, and factors affecting loan default.

## Proposed KPIs

- **Total Loan Amount**: sum of loan amounts
- **Total Deposits**: sum of deposit balances
- **Net Profit**: total revenue minus costs
- **Customer Retention Rate**: share of customers who remain active
- **Default Rate**: defaulted loans ÷ total loans × 100
- **Recovery Rate**: recovered amount ÷ NPA amount × 100
- **Digital Banking Adoption Rate**: digital banking users ÷ total customers

The KPI definitions are proposed and should be confirmed before the report is finalized.

## Status

- [x] Business requirements documented
- [x] Executive dashboard
- [x] Customer analytics dashboard
- [x] Loan analytics dashboard
- [x] Branch performance dashboard
- [x] Digital banking and transaction dashboard

This is a case study. The bank and its data are used for analytics practice.
