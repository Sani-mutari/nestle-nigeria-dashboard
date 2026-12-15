# Nestlé Nigeria financial performance: Power BI dashboard

A six-page Power BI dashboard of Nestlé Nigeria Plc's published accounts, in naira: full years 2021 to 2025, January to September 2026, and every quarter from Q1 2024. Saved as a Power BI Project (PBIP with a PBIR report and a TMDL semantic model).

**Independent project.** Not made, approved or endorsed by Nestlé. Figures were typed in from the filings listed below, so check the filings before relying on a number. This is not investment advice.

![Overview](screenshots/1_overview.jpg)

## Open it

1. Download or clone this repo and open `Nestle_Nigeria_Dashboard.pbip` in a recent version of Power BI Desktop.
2. The model reads `Nestle_Nigeria_Data.xlsx` from a local path. Go to **Transform data > Data source settings > Change Source** and pick your copy of the file.
3. Select **Refresh**. The report is empty until you do, because the data cache is not stored here.

In Power BI Desktop, hold Ctrl when you click a menu button.

## Pages

| Food & drinks | Costs & profit |
|---|---|
| ![Food and drinks](screenshots/2_food_and_drinks.jpg) | ![Costs and profit](screenshots/3_costs_and_profit.jpg) |
| **Quarters** | **Balance sheet** |
| ![Quarters](screenshots/4_quarters.jpg) | ![Balance sheet](screenshots/5_balance_sheet.jpg) |

- **Overview:** revenue, gross profit, operating profit and profit after tax, with the income statement and key facts.
- **Food & drinks:** revenue and margin for each product group, and sales outside Nigeria by country.
- **Costs & profit:** the steps from revenue to profit, margins, and what cost of sales and marketing are made of.
- **Quarters:** every quarter from Q1 2024 to Q3 2026.
- **Balance sheet:** equity, borrowings, cash, and cash from operations against equipment bought.
- **Sources:** the filings used, with links, and notes on reading the numbers.

## Model

14 tables and 329 measures. The measures are in the `Dax_House` table.

## Data notes

- **2026 is nine months, not a year.** It is unaudited and compared only with the same months of 2025.
- **Some quarters are worked out.** Q4 is the audited year less the first three quarters. Q2 and Q3 2026 are the running totals less the earlier ones.
- **No quarterly segment profit.** The Q1 2025 filing appears to list food and beverage profit the wrong way round, so it is left out.
- **Segment profit in 2022 and 2023** adds up to ₦0.6bn and ₦1.1bn less than operating profit, as the accounts show it. 2022 uses the restated figures.
- **Equity in 2024** includes a ₦150.0bn upward revaluation of property and equipment.
- **Cost breakdown** starts in 2024.

## Sources

| Filing | Status | Used for |
|---|---|---|
| [Nine months to September 2026](https://doclib.ngxgroup.com/Financial_NewsDocs/48241_NESTLE_NIGERIA_PLC.-_QUARTER_3_-_FINANCIAL_STATEMENT_FOR_2026_FINANCIAL_STATEMENTS_OCTOBER_2026.pdf) | Unaudited | Jan–Sep 2026 and 2025, Q3 2026, September 2026 balance sheet |
| [Half year to June 2026](https://doclib.ngxgroup.com/Financial_NewsDocs/47673_NESTLE_NIGERIA_PLC.-_QUARTER_2_-_FINANCIAL_STATEMENT_FOR_2026_FINANCIAL_STATEMENTS_JULY_2026.pdf) | Unaudited | Q2 and Q3 2026 |
| [Quarter to March 2026](https://doclib.ngxgroup.com/Financial_NewsDocs/46888_NESTLE_NIGERIA_PLC.-_QUARTER_1_-_FINANCIAL_STATEMENT_FOR_2026_FINANCIAL_STATEMENTS_APRIL_2026.pdf) | Unaudited | Q1 and Q2 2026 |
| [Year to December 2025](https://doclib.ngxgroup.com/Financial_NewsDocs/Nestle_Nigeria_Plc_Audited_Financial_Statement_for_the_Year_ended_31_Dec_2025.pdf) | Audited | Full years 2025 and 2024, and Q4 of each |
| [Nine months to September 2025](https://doclib.ngxgroup.com/Financial_NewsDocs/45260_NESTLE_NIGERIA_PLC.-_QUARTER_3_-_FINANCIAL_STATEMENT_FOR_2025_FINANCIAL_STATEMENTS_OCTOBER_2025.pdf) | Unaudited | Q3 2025 and Q3 2024 |
| [Half year to June 2025](https://doclib.ngxgroup.com/Financial_NewsDocs/44688_NESTLE_NIGERIA_PLC.-_QUARTER_2_-_FINANCIAL_STATEMENT_FOR_2025_FINANCIAL_STATEMENTS_JULY_2025.pdf) | Unaudited | Q2 2025 and Q2 2024 |
| [Quarter to March 2025](https://doclib.ngxgroup.com/Financial_NewsDocs/43983_NESTLE_NIGERIA_PLC.-_QUARTER_1_-_FINANCIAL_STATEMENT_FOR_2025_FINANCIAL_STATEMENTS_APRIL_2025.pdf) | Unaudited | Q1 2025 and Q1 2024 |
| [Annual report 2023](https://greenwichregistrars.com/wp-content/uploads/2024/05/Nestle-Nigeria-PLC-2023-Annual-Report.pdf) | Audited | Full year 2023, and 2022 as restated |
| [Year to December 2022](https://doclib.ngxgroup.com/Financial_NewsDocs/37694_NESTLE_NIGERIA_PLC.-_QUARTER_5_-_FINANCIAL_STATEMENT_FOR_2022_FINANCIAL_STATEMENTS_MARCH_2023.pdf) | Audited | Full year 2021, and 2022 countries |
