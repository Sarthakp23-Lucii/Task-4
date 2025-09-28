## SQL Sales Analysis Task

#Objective
Analyze the global sales dataset using MySQL. Demonstrate data loading, joins, subqueries, aggregates, views, and query optimization with indexes.

#What I Did
1. **Created sales table** with all necessary columns and proper UTF-8 encoding.
2. **Imported CSV data** using `LOAD DATA INFILE`, converting `DD/MM/YYYY` dates with `STR_TO_DATE`.
3. **Created customers table** with `Customer_ID` and generated emails for JOINs.
4. **Optimized queries** using indexes on `Customer_ID`, `Region`, `Order_Date`, and categories.
5. **Performed queries**:
   - SELECT with LIMIT
   - INNER, LEFT, RIGHT JOINs
   - Aggregate functions (SUM, AVG)
   - Subqueries
   - Created a view `TopRegions`
6. **Verified results** with sample outputs (screenshots included).

#Notes
- All string columns use `utf8mb4_unicode_ci` to avoid collation issues.
- Dates were converted from `DD/MM/YYYY` format in CSV.
- Queries are limited to 20 rows for preview.