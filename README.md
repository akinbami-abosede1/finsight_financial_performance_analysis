# FinSight Financial Performance Analysis

## Project Overview

This project analyses the financial performance of FinSight Distribution & Consumer Products Ltd., a Nigerian FMCG distribution company, using Power BI.

The analysis focuses on understanding why significant revenue growth between 2024 and 2025 did not translate into improved profitability. It examines revenue trends, expenses, profit margins, branch performance, and departmental expenditure to identify the major factors affecting the company's financial performance.

## Business Problem

Despite recording significant revenue growth between 2024 and 2025, the company experienced declining profit margins and continued profitability challenges. The analysis investigates the relationship between revenue growth and rising expenses to identify the major cost drivers affecting profitability.

## Project Objectives

1. Examine the company's monthly revenue, cost of sales, gross profit, operating expenses, operating profit and profit before tax.
2. Compare the company's financial performance between 2024 and 2025 in terms of revenue, expenses and profitability.
3. Identify the major expense categories contributing to increased operating costs and declining profit margins.
4. Evaluate the revenue, operating expenses and profitability of the company's branches.
5. Analyse departmental and cost centre expenses to identify areas with high expenditure and opportunities for cost control.
6. Recommend the actions management can take to control costs, improve operational efficiency and increase profitability.
 

## Tools and Technologies

- **Power BI:** Dashboard development and data visualisation.
- **DAX:** Financial calculations, performance measures and time-based analysis.
- **Power Query:** Data cleaning and preparation.
- **Data Modelling:** Star schema and relational data modelling.

## Data Preparation and Modelling

The financial dataset was cleaned and prepared to improve data consistency and reliability. The data model was structured using a star schema, with a central fact table connected to dimension tables for accounts, branches, departments, cost centres and dates.

<img width="773" height="575" alt="FinSight_Data_Modelling" src="https://github.com/user-attachments/assets/a3acc344-67bc-4133-8f2b-19b5f3ccf086" />

DAX measures were created to calculate financial indicators, profit margins, and month-on-month and year-over-year performance.

## Dashboards Developed

The project contains six interactive dashboards:

### 3.1 Executive Financial Overview
 
The Executive Financial Overview presents a summary of FinSight's financial performance between 2024 and 2025. The company recorded 4,500 transactions and generated total revenue of ₦3.56 billion. Cost of sales amounted to ₦3.08 billion, resulting in a gross profit of approximately ₦490 million. However, total expenses reached ₦2.57 billion, resulting in a loss before tax of approximately ₦2.07 billion.
 
<img width="1037" height="582" alt="Executive_Summary" src="https://github.com/user-attachments/assets/2e1d9ac9-43a8-4137-bbcd-f8734f960df4" />

*Figure 1: Executive Financial Overview Dashboard*
 
The revenue contribution analysis shows that Wholesale Product Sales accounted for the largest share of revenue (63.03%), followed by Institutional and Corporate Sales (22.24%) and Retail Store Sales (11.71%). This indicates a strong dependence on wholesale sales.
 
Although revenue increased over the reporting period, the company's overall financial position shows that the growth did not translate into profitability. This highlights the need for closer monitoring of operating costs and other expenses.
 
### 3.2 Monthly Profit and Loss Analysis
 
The Monthly Profit and Loss Analysis examines the company's revenue, cost of sales and profitability trends across the reporting months.
 
<img width="1040" height="586" alt="Monthly_profit_and_loss_statement" src="https://github.com/user-attachments/assets/87139471-1917-42c3-b116-5a102347281b" />

*Figure 2: Monthly Profit and Loss Analysis Dashboard*
 
The dashboard shows that revenue generally remained above cost of sales, indicating positive gross profit from sales activities. However, operating profit and profit before tax remained negative across most of the reporting months. The margin analysis further shows that operating profit margin and profit before tax margin were largely negative, despite positive gross profit margins.
 
This suggests that operating expenses and other expenses significantly reduced the profit generated after cost of sales. The monthly Profit and Loss Statement provides further details of these changes across the reporting period.
 
### 3.3 Year-over-Year Financial Performance
 
This dashboard compares the company's financial performance in 2024 and 2025, focusing on revenue growth, expense changes and profitability.
 
<img width="1044" height="573" alt="Year_on_year_performance" src="https://github.com/user-attachments/assets/12869fa3-b5c8-494c-843b-1e6502b08b6c" />
 
*Figure 3: Year-over-Year Financial Performance Dashboard*
 
The analysis shows that revenue increased by 152.63% between 2024 and 2025, while total expenses increased by 175.89%. This means expenses grew faster than revenue during the period.
 
The margin comparison also indicates a decline in profitability, with operating profit margin and profit before tax margin becoming more negative. Overall, the year-over-year results indicate that although the company achieved significant revenue growth, its cost structure weakened its profitability. Management should therefore pay attention to expense growth and the factors responsible for the decline in profit margins.
 
### 3.4 Expense Drivers Analysis
 
The Expense Drivers Analysis identifies the major expense groups and individual accounts contributing to the company's operating costs.

 <img width="1040" height="585" alt="Expense_driver" src="https://github.com/user-attachments/assets/fe307042-47e1-4cfe-a738-e860742be8aa" />
*Figure 4: Expense Drivers Analysis Dashboard*
 
The company recorded total expenses of approximately ₦2.57 billion, of which operating expenses account for approximately ₦2.47 billion, while other expenses account for ₦96.39 million. Occupancy Costs and Personnel Costs were the largest expense groups, followed by Selling and Distribution Costs. At individual account level, Gross Staff Salaries and Wages, Diesel and Fuel Expenses, and Secondary Outbound Freight were among the highest expenditure accounts.
 
The year-over-year comparison also shows that Selling and Distribution Costs and Occupancy Costs grew faster than revenue. These findings identify personnel, occupancy, fuel and distribution-related expenses as important areas for management review and cost control.
 
### 3.5 Branch Performance Analysis
 
The Branch Performance Analysis evaluates revenue, operating expenses and profitability across the company's branches and regions.
 
<img width="1042" height="578" alt="Branch_Performance_dashboard" src="https://github.com/user-attachments/assets/49c5ac1a-c3d9-4bfd-9bd5-608e4a6ec10b" />

*Figure 5: Branch Performance Analysis Dashboard*
 
Lagos Mainland (Ikeja) recorded the highest revenue among the displayed branches, while Benin Sapele Road recorded the lowest. Lagos Mainland also recorded the highest operating expenses, showing that some high-revenue branches also incur substantial operating costs.
 
The analysis further indicates that operating profit was negative across the displayed regions. This suggests that revenue generated by the branches was not sufficient to cover their allocated operating costs.
 
### 3.6 Department and Cost Centre Analysis
 
This dashboard examines how operating expenses are distributed across departments and cost centres, including changes in departmental expenditure between 2024 and 2025.
 
<img width="1041" height="584" alt="Department_and_cost_center_dashboard" src="https://github.com/user-attachments/assets/23bebf84-23dd-42d2-8dc5-f0185943c026" />


*Figure 6: Department and Cost Centre Analysis Dashboard*
 
Facilities and Administration recorded the highest departmental operating expenses, followed by Logistics and Fleet and Sales and Commercial. At cost centre level, Human Capital and Training and Power and Energy Maintenance were among the largest contributors to operating expenses.
 
The year comparison also highlights increases in departmental expenditure between 2024 and 2025. The matrix provides further details of how these expenses are distributed across branches.
 
Overall, the findings show that operating expenses are concentrated in a few departments and cost centres. These areas should receive closer budget monitoring and expenditure review to identify opportunities for better cost control.

## Key Findings

- Revenue increased by 152.63% between 2024 and 2025.
- Total expenses increased by 175.89%, exceeding revenue growth.
- The company recorded a loss before tax of approximately ₦2.07 billion.
- Occupancy Costs and Personnel Costs were among the largest operating expense categories.
- Wholesale Product Sales contributed 63.03% of total revenue, indicating a high dependence on this revenue stream.
- Operating profit remained negative across the analysed branches and regions.

## Strategic Recommendations

- Strengthen operating expense management through regular budget monitoring and expenditure reviews.
- Improve branch-level profitability by investigating major cost drivers and addressing operating losses.
- Diversify revenue sources by strengthening institutional, corporate and retail sales channels.

## Project Files

The repository contains the Power BI project file, project documentation and relevant dashboard screenshots.

## Conclusion

The analysis revealed that the company's profitability challenges were largely associated with expenses growing faster than revenue. The dashboards provide management with a clearer understanding of financial performance and highlight areas requiring improved cost control, operational efficiency and strategic attention.
