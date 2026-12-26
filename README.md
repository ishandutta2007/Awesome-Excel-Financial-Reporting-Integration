# Awesome-Excel-Financial-Reporting-Integration

## Top Excel Financial Reporting Integration Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Live Excel-to-ERP/Accounting Add-Ins, FP&A Consolidation & Budgeting, Semantic Metric Layers, Self-Hosted Relational Spreadsheets, Financial Data Extraction & Open-Source BI Reporting*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Excel Financial Reporting Integration**. These add-ins, semantic layers, and financial data engines connect Microsoft Excel and spreadsheets directly to live General Ledgers, ERPs, and accounting platforms (Xero, QuickBooks, NetSuite, Sage, Dynamics 365, SAP, ERPNext, Odoo)—enabling real-time `=GLBALANCE()` / `=ACCOUNTBALANCE()` custom Excel formulas, one-click multi-entity P&L/Balance Sheet/Cash Flow refresh, drill-down transaction auditing, and automated FP&A variance reporting.



**Examples** include Xero Jet Reports Integration (insightsoftware), Velixo, Spreadsheet Server (insightsoftware), Solution 7 (Zone & Co), Microsoft Power BI (Analyze in Excel), Fathom, Spotlight Reporting, Syft Analytics, Datarails, and Cube Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, Excel Python/custom-formula bridges & spreadsheet engines (xlwings, PyXLL-style scripting, Univer, Grist, LibreOffice Calc), universal semantic metric layers (Cube, MetricFlow/dbt), accounting/ERP financial engines with REST/SQL APIs (ERPNext, Odoo Community, Akaunting, Bigcapital, Actual Budget), and open-source BI/FP&A reporting suites (Metabase, Apache Superset, Evidence, Airbyte) — ideal for FP&A leaders, financial controllers, chartered accountants, and BI/analytics engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global **FP&A software** market is valued at roughly **$4.3B–$4.8B** (growing at ~10%–10.5% CAGR), while the broader **financial reporting, close management, and accounting software** market exceeds **$15B–$16B** (~9%–11% CAGR). The sector is **moderately fragmented**: the SMB and mid-market segments are highly fragmented with many specialized Excel-native and cloud-native challengers, whereas the large enterprise tier is more concentrated around legacy ERP/EPM suites and major unified platforms.



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power BI](https://microsoft.com)** | Enterprise BI suite offering live PivotTable and `CUBEVALUE` Excel connectivity over governed Power BI semantic models, DAX measures, and ERP dataflows. | **$14/user/month** (Power BI Pro); $24/user/month (PPU) | **Free forever** for personal use ("My Workspace"): **1 GB max dataset**, **8 scheduled refreshes/day**, no direct report sharing (unless on Fabric F64+ capacity). | **~$3T+ Market Cap** (~$245B+ annual revenue) |
| **[Syft Analytics (by Xero)](https://syftanalytics.com)** | Interactive financial reporting, multi-currency consolidation, and Excel live-sync platform transforming Xero, QuickBooks, and Sage ledger data into audit-ready packs. | **$23–$25/month** (Standard/Essential); $47/mo (Plus); $95/mo (Advanced) | **14-day free trial** (full reporting & consolidation) + **limited free basic tier** for high-level financial health scorecards. | **~$9B–$13.5B Market Cap** (Xero FY26 revenue ~$1.6B USD) |
| **[Jet Reports (by insightsoftware)](https://insightsoftware.com)** | Real-time Excel financial and operational reporting add-in connecting Microsoft Dynamics, Xero, and ERPs directly to Excel cells with drag-and-drop GL formulas and drill-down auditing. | **Quote-based** (typically **thousands of $/year** for base ERP connector + Designer/Viewer seats) | **No self-serve free trial or free tier** (requires live ERP backend); evaluated via **custom live demo / guided PoC**. | **~$4B Valuation** (est. $450M–$600M+ annual revenue) |
| **[Spreadsheet Server (by insightsoftware)](https://insightsoftware.com)** | Enterprise Excel financial reporting integration connecting 140+ ERPs (SAP, Oracle, JD Edwards, NetSuite, Sage) directly into live Excel formulas with transaction-level drill-down. | **Quote-based** (typically **thousands of $/year** for base ERP connector + Designer/Viewer seats) | **No self-serve free trial or free tier** (requires complex ERP database setup); evaluated via **custom live demo / guided PoC**. | **~$4B Valuation** (est. $450M–$600M+ annual revenue) |
| **[Datarails](https://datarails.com)** | Excel-native FP&A platform allowing finance teams to keep existing Excel models while automating ERP/CRM data consolidation, version control, and executive dashboards. | **~$24,000/year** starting (ranges $24K–$150K+/year by power-user seats & integrations, plus implementation fee) | **No self-serve free trial or free tier**; evaluated via **custom demo / scoped PoC**. | **~$550M Valuation** ($175M total funding) |
| **[Cube Cloud](https://cube.dev)** | Universal semantic layer and FP&A data hub featuring a native Excel add-in (`Cube for Excel`) that syncs governed warehouse metrics bi-directionally with spreadsheets. | **$40/developer/month** + ~$0.10/CCU (**$99/month minimum**); Premium $80/dev/mo ($10K/yr min) | **Free forever tier ($0/mo)** for non-production/testing: capped at **up to 2 single-instance dev deployments**, restricted daily queries/workbooks, and capped monthly AI tokens. | **$100M–$250M Est. Valuation** ($48M–$49M total funding) |
| **[Solution 7 (by Zone & Co)](https://zoneandco.com)** | High-speed Excel financial reporting and planning connector engineered for Oracle NetSuite featuring live saved-search formulas, multi-subsidiary consolidation, and budget writeback. | **~$10,000–$13,000/year** (~5 users; median mid-market ACV ~$22,800/yr for ~10 users, plus NetSuite SuiteAnalytics Connect) | **No self-serve free trial or free tier**; evaluated via **custom live demo, interactive product tour, or sales-led PoC**. | **$22M–$35M Est. Revenue** ($76M growth equity raised) |
| **[Fathom](https://fathomhq.com)** | Financial analysis, management reporting, cash-flow forecasting, and multi-entity consolidation platform integrating natively with Xero, QuickBooks, MYOB, and Excel. | **$59/month** (Pro Starter, 1 company, unlimited users); $67/mo (Portfolio, 100 companies) | **14-day free trial** (no credit card required; full access to reporting, 3-way forecasting & consolidations). | **Private Scale-up** (100,000+ businesses served) |
| **[Spotlight Reporting](https://spotlightreporting.com)** | Cloud financial reporting, multi-entity consolidation, and three-way forecasting suite built for CFOs and accounting practices using Xero, QuickBooks, Sage, and Excel imports. | **~$75/month** (Starter, 1 organization); ~$329–$349/mo (Advisor Starter, up to 10 orgs) | **14-day free trial** (no credit card required; full access to Reporting, Forecasting & Dashboards). | **Private Scale-up** (100,000+ businesses globally) |
| **[Velixo](https://velixo.com)** | Excel-based reporting, budgeting, and financial planning add-in built for Acumatica, Sage Intacct, MYOB, and Cegid with 70+ live GL Excel functions and bi-directional budget writeback. | **Quote-based annual subscription** (scaled by Cloud ERP and user count) | **No standard self-serve free trial or free tier** (limited previews for specific extensions like Velixo NX/AI); evaluated via **1:1 guided demo**. | **Private (Series A)** (backed by Elephant VC; undisclosed ARR) |



## Open-Source GitHub Projects



- **[xlwings (`xlwings/xlwings`)](https://github.com)**  

  Flagship open-source Python library turning Python scripts into custom Excel UDFs (`=GL_BALANCE()`), automating live ERP/SQL/API data refreshes inside Excel workbooks on Windows and macOS, and replacing fragile VBA macros.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs for spreadsheet and BI reporting.



- **[Grist (`gristlabs/grist-core`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrid combining Excel-compatible formulas and full Python support, granular ACLs, and dynamic financial consolidation dashboards.



- **[Univer (`dream-num/univer`)](https://github.com)**  

  High-performance open-source enterprise spreadsheet, document, and slide engine written in TypeScript featuring 400+ Excel-compatible financial formulas, pivot tables, and embeddable collaborative grids.



- **[ERPNext (`frappe/erpnext` - Financial Statements & General Ledger API)](https://github.com)**  

  Comprehensive open-source ERP offering real-time Trial Balance, P&L, Balance Sheet, Cash Flow, multi-company consolidation, cost-center budgeting, and clean REST/SQL APIs for live Excel extraction.



- **[Odoo Community Edition (`odoo/odoo` - Double-Entry Accounting & Spreadsheet)](https://github.com)**  

  Modular open-source business suite uniting double-entry accounting, multi-currency journals, analytic cost accounting, and native spreadsheet cell formulas linked directly to live ledger balances.



- **[Akaunting (`akaunting/akaunting`) & Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  

  Modern, self-hosted open-source double-entry accounting platforms built with Laravel/Vue and TypeScript/React providing REST APIs and CSV/Excel exports for P&L, Balance Sheet, and cash-flow reporting.



- **[Actual Budget (`actualbudget/actual`) & Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  

  Local-first, privacy-focused open-source financial budgeting and ledger engines featuring SQLite/API access, multi-account reconciliation, and custom cash-flow reporting.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount`)](https://github.com)**  

  Auditable, Git-friendly open-source Plain Text Accounting engines generating instant multi-period Income Statements, Balance Sheets, and CSV/JSON exports directly into Excel or Python pipelines.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Premier open-source ELT connector platform offering pre-built extractors for Xero, QuickBooks, NetSuite, Stripe, Sage, Salesforce, and PostgreSQL to sync accounting ledgers into analytical databases.



- **[dlt (`dlt-hub/dlt`)](https://github.com)**  

  Lightweight open-source Python ELT library with verified Xero, Stripe, QuickBooks, and SQL sources that loads normalized accounting tables into DuckDB, PostgreSQL, or Parquet for instant Excel/Python reporting.



- **[dbt Core (`dbt-labs/dbt-core`) & MetricFlow (`dbt-labs/metricflow`)](https://github.com)**  

  Industry-standard open-source SQL transformation and semantic metric frameworks codifying GAAP/IFRS chart-of-accounts rollups, intercompany eliminations, and financial KPIs in Git.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Modern open-source Business Intelligence-as-Code framework building interactive, audit-ready financial statements and management packs using Markdown and SQL over DuckDB/PostgreSQL/Snowflake.



- **[Metabase (`metabase/metabase`) & Apache Superset (`apache/superset`)](https://github.com)**  

  Enterprise open-source BI platforms enabling finance teams to query live accounting databases, schedule automated `.xlsx`/PDF financial pack emails, and drill down into journal entries.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database capable of querying millions of accounting journal rows, Parquet files, and `.xlsx` spreadsheets directly via SQL or Excel ODBC.



- **[OpenPyXL (`openpyxl`) & XlsxWriter (`jmcnamara/XlsxWriter`)](https://github.com)**  

  Essential open-source Python libraries for programmatically generating formatted multi-tab executive Excel workbooks complete with dynamic formulas, conditional formatting, and charts.



- **[SheetJS Community (`SheetJS/sheetjs`) & ExcelJS (`exceljs/exceljs`)](https://github.com)**  

  Ubiquitous open-source JavaScript/TypeScript spreadsheet parsers and generators powering automated Node.js ERP-to-Excel reporting pipelines and web spreadsheet exports.



- **[NocoDB (`nocodb/nocodb`) & Baserow (`bram2w/baserow`)](https://github.com)**
