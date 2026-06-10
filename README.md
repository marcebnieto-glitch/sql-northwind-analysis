# SQL Analysis — Northwind Database
 
SQL and Python project for business reporting and operational analysis using the classic Northwind database.
 
## Objective
Practice real-world SQL querying and business reporting by extracting insights from a relational database covering orders, customers, employees, and products.
 
## Database
[Northwind Database](https://dbdocs.io/akweiwonder3/Northwind-Database?schema=public&view=relationships&table=order_details) — a classic relational database simulating a food trading company with tables for orders, customers, employees, products, and suppliers.
 
## Setup
PostgreSQL server deployed on Google Colab using `psycopg2`. Queries are executed via a custom Python wrapper that loads results directly into Pandas DataFrames for analysis.
 
## Exercises covered
 
1. **Full order report** — complete orders history query
2. **Customer reports** — filtering, sorting and segmenting customer data
3. **Order analysis (1996)** — filtering by date, calculating average shipping times
4. **Christmas campaign prep** — UNION query combining employees and customers into a single mailing list report
5. **Order delay investigation (Part 1)** — identifying late shipments and patterns
6. **Order delay investigation (Part 2)** — months with highest delay rates, per-order delay analysis
7. **Employee study** — performance metrics per employee
8. **Operational efficiency** — employee–customer–order relationship analysis
9. **KPI summary report** — consolidated metrics table in a single query
10. **Sanity checks** — data integrity validation using subqueries and COUNT comparisons
## Tools & Libraries
- PostgreSQL
- Python, psycopg2, Pandas
- Google Colab
## Key SQL concepts used
- `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`
- `JOIN` (multiple tables)
- Subqueries and nested `SELECT`
- `EXTRACT` for date operations
- `AVG`, `COUNT`, `DISTINCT`
- `UNION` for combining result sets
- Data integrity checks
