# Data Jobs Power BI Dashboard

An interactive Power BI report on 478,895 data job postings from 2024. It looks at which roles are in demand, what they pay, how often a degree is mentioned, and where the jobs are. I did this for the Business Analytics and Intelligence module of my MSc at ATU Galway.

## What I found

- Data Engineer had the most postings (128,994), followed by Data Analyst (112,866) and Data Scientist (97,664).
- The most common role is not the best paid. Senior Data Scientist had the highest median salary (155,500), compared with about 126,000 for Data Engineer and 90,000 for Data Analyst.
- About 32% of postings did not mention a degree. For Cloud Engineer and Software Engineer it was nearly half.
- February was the busiest month (55,336 postings) and November the quietest (13,719).
- About 82% of postings were full-time and 13% were work from home.
- The United States had the most postings, followed by India and the United Kingdom.

## Report pages

| Page | What it shows |
|---|---|
| Overview | Total postings, median salaries, demand and pay by role |
| Roles & Trends | Postings by month, and degree mentions by role |
| Characteristics & Geography | Work from home, schedule type, and a map by country |
| Detail View | Job list, and a table of postings and salary by quarter |
| Insights & Limitations | Written findings and what to be careful about |

Every page except the last has filters for job title and country.

## Data preparation

The salary columns loaded as text, so I changed them to decimal numbers. I left blank salaries blank and did not replace them with zero, because a missing salary is not a salary of zero.

## Limits

- Only about 4% of postings include a yearly salary.
- The currency of each salary is not confirmed, so comparing pay between countries is risky.
- These are job postings, not hires, and one job can be posted more than once.

## Open the report

Download `data_jobs_dashboard.pbix` and open it in Power BI Desktop, which is free on Windows. GitHub cannot show Power BI files in the browser. The dataset was supplied by the module.
