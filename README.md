🍁 Canada Work Permit Holders Dashboard (2018–2024)
SQL for Data Science (LB1224) | Group Assignment 03 – Task 02

Faculty of Management, Social Science and Humanities
General Sir John Kotelawala Defence University

📘 Project Overview

The Canada Work Permit Holders Dashboard provides an analytical exploration of labour market trends and immigration dynamics in Canada from 2018 to 2024.
Using Microsoft SQL Server for data management and Power BI for visualization, this project transforms the IRCC monthly immigration dataset into meaningful insights on how international mobility programs support Canada’s economy.

It focuses on four high-demand industries:

💻 Information Technology

🏥 Healthcare

🌾 Agriculture

🏨 Hospitality & Tourism

Through data modeling, DAX calculations, and visualization, the dashboard highlights the impact of foreign workers under the Temporary Foreign Worker Program (TFWP) and International Mobility Program (IMP) on Canada’s evolving labor market.

🎯 Project Objectives

To analyze the foreign labor demand across Canadian provinces

To identify top occupations and industry dependencies on international talent

To visualize immigration trends and how they respond to global events (e.g., COVID-19)

To interpret year-over-year variations in labor demand by sector

To develop an interactive Power BI dashboard for policy and workforce insight

⚙️ Methodology
1. Data Source

Dataset: Open Canada IRCC Monthly Updates

Years covered: 2018–2024

Source format: CSV

2. Data Preparation

Columns rearranged and irrelevant fields removed in Excel

Created SQL database NEW SALES 1

Imported dataset via Import Flat File Wizard

Cleaned and transformed data:

Adjusted column names and data types

Replaced missing or null values (-- replaced with median = 3; nulls replaced with 0)

Filtered for key industries and provinces

3. Data Modeling

Segmented occupations by industry

Added year and province filters

Built relational model to link industry, region, and occupation data

4. Tools Used
Tool	Purpose
Microsoft SQL Server	Data storage, cleaning, and transformation
Microsoft Power BI	Visualization and dashboard development
Excel	Preprocessing and structuring data
📊 Dashboard Components
🧮 Card Visualizations

Each card summarizes total foreign workers by industry:

Information Technology:
Shows how Canada’s tech ecosystem depends on global talent, especially in Ontario and British Columbia.
Key roles: Software Engineers, Data Analysts, Network Technicians

Healthcare:
Reveals foreign professionals filling gaps in nursing, medical technology, and diagnostics.
Key roles: Nurses, Physicians, Lab Technologists

Agriculture:
Highlights the seasonal nature of foreign labor and the importance of agricultural service contractors and farm supervisors.

Hospitality & Tourism:
Displays employment recovery and labor shortages post-pandemic, showing dependence on international workers for customer-facing roles.

🧭 Slicers

Interactive filters for easy analysis:

Province: 13 Canadian regions

Year: 2018–2024

Industry-specific job filters: Drill down by occupation codes

📈 Top 10 Occupations by Labour Demand

Bar chart visualization showing high-demand roles such as:

Information Systems Analysts (2171)

Software Engineers (2173)

Specialist Physicians (3111)

Cooks and Food Service Supervisors (6311, 6322)

Reflects Canada’s reliance on both skilled and service-oriented labor from foreign workers.

📉 Immigration Trends Over Time (2018–2024)

Line chart tracking immigration flow patterns:

Steady growth (2018–2019)

Sharp decline in 2020 (COVID-19 impact)

Strong recovery (2021–2022)

Gradual decline post-2023 due to inflation, housing costs, and global competition

📊 Labour Demand Variation by Quartiles (2018–2024)

A year-by-year breakdown of quarterly hiring trends:

2019 – Growth in Q1 and Q2 due to early-year economic activity

2020 – Major decline across all quartiles during pandemic lockdowns

2022 – Peak demand across all industries due to post-pandemic recovery

2024 – Early decline due to automation, cost-cutting, and slower recovery

💡 Insights & Findings

Foreign workers are vital in sustaining Canada’s healthcare, technology, and service industries.

IT and healthcare remain the most dynamic and essential sectors driving Canada’s economy.

Pandemic disruptions caused major fluctuations in immigration, followed by strong recovery.

Agriculture and hospitality show high seasonal dependency on migrant workers.

Economic pressures (inflation, housing affordability) influence migration patterns.

📌 Conclusion

This project demonstrates how data analytics and visualization can reveal the complex relationships between immigration, labor demand, and economic resilience.
Through SQL-based modeling and interactive Power BI dashboards, we transformed raw government data into a comprehensive picture of Canada’s evolving workforce.

Key takeaways:

SQL enables structured and efficient data preparation

Power BI translates analytical findings into impactful visual stories

Data storytelling helps shape policy insights for sustainable workforce planning
