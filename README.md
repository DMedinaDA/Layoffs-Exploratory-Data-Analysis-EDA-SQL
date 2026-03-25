# Layoffs-Exploratory-Data-Analysis-EDA-SQL
A comprehensive SQL exploration of the cleaned world_layoffs.layoffs dataset to uncover trends, patterns, and key insights into global workforce reductions from 2020–2023.

This analysis answers questions like:

Which companies laid off the most people?

Which countries and industries were hit hardest?

How did layoffs evolve month-by-month (rolling totals)?

Which companies were the top layoff contributors each year?

📁 Dataset
Input table: layoffs_staging3 (cleaned, deduplicated, standardized)

Database: MySQL 8.0+

Time range: 2020-03-11 to 2023-03-06

📊 Typical Visualization Ideas
Line chart: Rolling cumulative layoffs (month over month)

Bar chart: Top 10 companies (all time)

Heatmap: Layoffs by year × country

Stacked bar: Top 5 companies per year

Pie chart: Share of layoffs by company stage

🛠️ Requirements
MySQL 8.0+ (window functions: SUM() OVER, DENSE_RANK())

Cleaned table: layoffs_staging3 (from the Data Cleaning script)

📝 Workflow Summary
Inspect extremes (100% layoffs, highest single-day counts)

Aggregate by company, country, year, stage

Build monthly series → rolling totals

Rank top contributors per year using CTEs + window functions

Export results for Tableau/Power BI/Python dashboards


🎯 Key Takeaways
The tech sector (late-stage startups & public companies) bore the brunt of 2022–2023 layoffs.

United States leads globally, followed by India, UK, and Canada.

Rolling totals reveal clear inflection points (e.g., post-2021 hiring bubble burst).

Even well-funded companies ($10M+) were not immune to complete shutdowns.
