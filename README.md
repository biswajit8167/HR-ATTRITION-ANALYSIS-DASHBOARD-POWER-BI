# HR-ATTRITION-ANALYSIS-DASHBOARD-POWER-BI
📊 HR Attrition Analysis Dashboard
A comprehensive Power BI dashboard analyzing employee attrition patterns using advanced data modeling and DAX calculations.
🎯 Project Overview
This project presents an in-depth analysis of HR attrition data across 1,480 employee records with 38 key attributes. The interactive dashboard provides actionable insights into employee turnover patterns, helping organizations make data-driven decisions for talent retention.
📈 Key Metrics & KPIs

Total Employees: 1,470 active records
Attrition Count: 238 employees
Attrition Rate: 16.19%
Active Employees: 1,242
Average Age: 37 years

🔍 Analysis Dimensions

Age Group Analysis: Attrition patterns across different age brackets
Department Breakdown: R&D, Sales, and HR attrition comparison
Job Role Impact: Role-specific turnover analysis
Business Travel Influence: Travel frequency vs. attrition correlation
Gender Demographics: Male vs. Female attrition patterns
Overtime Analysis: Work-life balance impact on retention

🛠️ Technical Implementation
Data Model

Star schema design with fact and dimension tables
Relationships established between HR_Analytics, employees, department, and measure tables
Optimized for performance with proper indexing

DAX Calculations
daxACTIVE EMPLOYEE = CALCULATE(COUNT(HR_Analytics[EmpID]),'HR_Analytics'[Attrition]="No")
ATTRITION RATE(%) = DIVIDE([EMPLOYEES LEFT],[TOTAL EMPLOYEES],0)
AVERAGE AGE = AVERAGE(employees[Age])
EMPLOYEES LEFT = CALCULATE(COUNT(HR_Analytics[EmpID]),'HR_Analytics'[Attrition]="Yes")
TOTAL EMPLOYEES = DISTINCTCOUNT(employees[EmpID])
📊 Visualizations

Interactive bar charts for departmental analysis
Donut charts for gender and overtime distribution
Combined column charts showing employees left vs. attrition rates
Dynamic filtering by Age, Job Role, and Employee ID

🎨 Features

Responsive dashboard design with dark theme
Interactive slicers for dynamic filtering
Drill-down capabilities across multiple dimensions
Mobile-optimized layout

💡 Key Insights

Highest attrition in Sales Representatives and Laboratory Technicians
Age group 26-35 shows highest turnover
Overtime significantly impacts employee retention
R&D department has lowest attrition rate

🚀 Technologies Used

Microsoft Power BI Desktop
DAX (Data Analysis Expressions)
Power Query for data transformation
Excel/CSV data sources
