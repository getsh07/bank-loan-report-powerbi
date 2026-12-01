# Advanced Bank Loan Data Analysis (Power BI)

An interactive, multi-page **Power BI Bank Loan Report** built on a star schema data model to monitor lending volume, funded and received amounts, interest rates, debt-to-income (DTI) ratios, loan performance (`Good Loan` vs. `Bad Loan`), regional and demographic trends, and loan-level records.

---

## Pages & Key Features

* **Introduction:** Landing view outlining the problem statement, objective, and a feature guide for each dashboard page, paired with full page navigation.
* **Summary:** Executive KPI cards (`Total Loan Applications`, `Total Funded Amount`, `Total Amount Received`, `Average Interest Rate`, and `Average DTI`), Good Loan vs. Bad Loan performance donuts and cards, a `LOAN STATUS` breakdown table (`Charged Off`, `Current`, `Fully Paid`), and cross-filtering slicers (`State`, `Grade`, `Good vs Bad Loan`).
* **Overview:** Six-visual analytical grid driven by a **`Select Measure`** field parameter slicer (`Total Loan Applications` and related metrics) alongside global filters (`State`, `Grade`, `Good vs Bad Loan`):
  * **Total Loan Applications by Month** (Area chart)
  * **Total Loan Applications by State** (Filled map)
  * **Total Loan Applications by Term** (Donut chart comparing `36 months` and `60 months`)
  * **Total Loan Applications by Employee Length** (Horizontal bar chart)
  * **Total Loan Applications by Purpose** (Horizontal bar chart)
  * **Total Loan Applications by Home Ownership** (Treemap)
* **Details:** Granular row-level loan table (`ID`, `purpose`, `Home Ownership`, `Grade`, `sub_grade`, `issue_date`, `int_rate`, `Installment`, `Total Payment`, and `Total Funded Amount`) with dynamic filtering from the top KPIs and left-hand slicers.

---

## Dashboard Previews

### 1. Introduction
![Introduction Page](introduction.png)

### 2. Summary
![Summary Page](summary.png)

### 3. Overview
![Overview Page](overview.png)

### 4. Details
![Details Page](details.png)

---

## Data Model & UI Design

* **Data Model:** Star schema with `financial_loan` as the fact table connected to `'Date Table'` via `issue_date`.
* **Navigation & Theme:** Dark visual theme with `#1F4E78` active navigation button highlighting and page-navigation buttons across all four views (`Introduction`, `Summary`, `Overview`, `Details`).
* **Key Metrics:** 38.6K Total Loan Applications, $435.8M Total Funded Amount, and $473.1M Total Amount Received (with UK locale date parsing).

---

## How to Use

1. Clone or download this repository and open the `.pbix` report file in **Power BI Desktop**.
2. Use the left-hand navigation buttons (`Introduction`, `Summary`, `Overview`, `Details`) to switch between pages (`Ctrl + Click` in Power BI Desktop editing mode).
3. Filter by **State**, **Grade**, or **Good vs Bad Loan**, and switch measures on the **Overview** page using **Select Measure**.
