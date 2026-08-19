# GST Invoice Reconciliation & Anomaly Detection

A data analytics portfolio project by **Sai Lakshmi Durga Taduvai** | Financial Analyst / Data Analyst

> ⚠️ **Sample / Fictional Data** — All client names, GSTINs, and invoice figures in this project are randomly generated for demonstration purposes only. No real client, company, or employer data is used anywhere in this project.

## 📌 Objective

Reconcile client master data with monthly invoice records to catch data-entry errors, duplicate billings, tax mismatches, and statistical outliers automatically — mirroring real GST compliance and invoice reconciliation work handled monthly across 50+ client accounts.

## 🧰 Tools & Skills Used

- Microsoft Excel (Advanced)
- INDEX/MATCH lookups
- Conditional Formatting
- Primary/Foreign Key relational design
- Exploratory Data Analysis (EDA)
- IQR-based statistical outlier detection
- Dashboard Reporting
- Data Validation

## 🗂️ Dataset

15 clients × 67 invoices — fully synthetic data with placeholder names ("Sample Client Alpha", etc.) and dummy GSTINs, structured to mirror a real two-table GST workflow (Client master + Invoice transactions linked by ClientID).

## ⚙️ Method

1. Built two relational tables: **Clients** (primary key: ClientID) and **Invoices** (foreign key: ClientID).
2. Used **INDEX/MATCH** to pull client name, state, and category onto every invoice row.
3. Flagged four categories of issues automatically: broken client references, duplicate invoice IDs, incorrect tax rates, and statistical amount outliers (IQR rule).
4. Applied **conditional formatting** so every flagged row is visually highlighted — no manual scanning needed.
5. Summarized findings with EDA statistics and a chart-based dashboard by client.

## 📊 Key Findings

- **11 of 67 invoices (~16%)** failed at least one automated data-quality check.
- 3 invoices referenced a client ID that didn't exist in the master table (orphaned foreign keys).
- 2 pairs of duplicate invoice numbers were detected.
- 2 invoices had an incorrect tax rate applied (not the standard 18%).
- 2 invoices were statistical outliers by amount, using the IQR rule.

## 💡 Business Impact

This kind of automated reconciliation check reduces manual review time and catches errors before monthly GST filing — directly applicable to invoice reconciliation work across 50+ client accounts, where manually checking every invoice against every client record is impractical.

## 📁 Files in this repository

| File | Description |
|---|---|
| `GST_Invoice_Reconciliation_Project.xlsx` | Full Excel workbook — Clients & Invoices tables, Reconciliation sheet with live formulas, EDA Summary, and Dashboard |
| `GST_Reconciliation_Project_Summary.pdf` | One-page visual summary of the project (objective, method, findings) |

## 🔗 Connect

- [LinkedIn](https://linkedin.com/in/sailakshmidurgataduvai)
