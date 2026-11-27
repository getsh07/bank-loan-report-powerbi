# Advanced Bank Loan Data Analysis (Power BI)

An interactive, multi-page **Power BI Bank Loan Report** built on a star schema data model to monitor lending volume, funded and received amounts, interest rates, debt-to-income (DTI) ratios, loan performance (`Good Loan` vs. `Bad Loan`), regional and demographic trends, and loan-level records.


## Pages & Key Features

* **Introduction:** Landing view outlining the problem statement, objective, and a feature guide for each dashboard page, paired with full page navigation[cite: 12].
* **Summary:** Executive KPI cards (`Total Loan Applications`, `Total Funded Amount`, `Total Amount Received`, `Average Interest Rate`, and `Average DTI`), Good Loan vs. Bad Loan performance donuts and cards, a `LOAN STATUS` breakdown table (`Charged Off`, `Current`, `Fully Paid`), and cross-filtering slicers (`State`, `Grade`, `Good vs Bad Loan`)[cite: 13].
* **Overview:** Six-visual analytical grid driven by a **`Select Measure`** field parameter slicer (`Total Loan Applications` and related metrics) alongside global filters (`State`, `Grade`, `Good vs Bad Loan`)[cite: 14]:
  * **Total Loan Applications by Month** (Area chart)[cite: 14]
  * **Total Loan Applications by State** (Filled map)[cite: 14]
  * **Total Loan Applications by Term** (Donut chart comparing `36 months` and `60 months`)[cite: 14]
  * **Total Loan Applications by Employee Length** (Horizontal bar chart)[cite: 14]
  * **Total Loan Applications by Purpose** (Horizontal bar chart)[cite: 14]
  * **Total Loan Applications by Home Ownership** (Treemap)[cite: 14]
* **Details:** Granular row-level loan table (`ID`, `purpose`, `Home Ownership`, `Grade`, `sub_grade`, `issue_date`, `int_rate`, `Installment`, `Total Payment`, and `Total Funded Amount`) with dynamic filtering from the top KPIs and left-hand slicers[cite: 15].



## Dashboard Previews

### 1. Introduction
![Introduction Page](screenshots/introduction.png)[cite: 12]

### 2. Summary
![Summary Page](screenshots/summary.png)[cite: 13]

### 3. Overview
![Overview Page](screenshots/overview.png)[cite: 14]

### 4. Details
![Details Page](screenshots/details.png)[cite: 15]


## Data Model & UI Design

* **Data Model:** Star schema with `financial_loan` as the fact table connected to `'Date Table'` via `issue_date`[cite: 12, 13, 14, 15].
* **Navigation & Theme:** Dark visual theme with `#1F4E78` active navigation button highlighting and page-navigation buttons across all four views (`Introduction`, `Summary`, `Overview`, `Details`)[cite: 12, 13, 14, 15].

## How to Use

1. Clone or download this repository and open the `.pbix` report file in **Power BI Desktop**.
2. Use the left-hand navigation buttons (`Introduction`, `Summary`, `Overview`, `Details`) to switch between pages (`Ctrl + Click` in Power BI Desktop editing mode)[cite: 12, 13, 14, 15].
3. Filter by **State**, **Grade**, or **Good vs Bad Loan**, and switch measures on the **Overview** page using **Select Measure**[cite: 13, 14, 15].