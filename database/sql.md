# SQL & Database Interview Questions & Answers

---

### Q1: A SQL query is running slowly. How would you identify the issue?

- **Category**: Database Performance Tuning
- **Difficulty**: Intermediate

#### Key Answer / Explanation

1. **Use `EXPLAIN` / `EXPLAIN ANALYZE`**:
   - Run `EXPLAIN ANALYZE SELECT ...` to inspect the Query Execution Plan.
   - Look for **Sequential Scans (Full Table Scans)** on large tables, high execution cost estimates, disk-based temporary sorts, and high actual row processing time versus estimated rows.
2. **Check Database Slow Query Logs**:
   - Enable `slow_query_log` in MySQL / `log_min_duration_statement` in PostgreSQL to catch queries exceeding acceptable threshold latency (e.g. > 500ms).
3. **Inspect Table Statistics & Locks**:
   - Check if table statistics are stale (`ANALYZE table_name;`).
   - Check active locks / blocked transactions (`pg_stat_activity` in Postgres or `SHOW PROCESSLIST` in MySQL).
4. **Monitor System Hardware Metrics**:
   - Check CPU utilization, I/O wait, memory swapping, and connection pool exhaustion.

---

### Q2: What would you check to optimize the query?

- **Category**: SQL Query Optimization
- **Difficulty**: Intermediate

#### Key Answer / Explanation

1. **Index Optimization**:
   - Verify indexes exist on columns used in `WHERE`, `JOIN`, `ORDER BY`, and `GROUP BY` clauses.
   - Avoid creating low-cardinality indexes (e.g. boolean fields).
   - Ensure composite indexes match query column order (Leftmost Prefix Rule).
2. **Avoid Inhibiting Index Usage**:
   - Avoid functions on indexed columns (e.g. `WHERE YEAR(created_at) = 2024` prevents index lookup; use `WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'`).
   - Avoid leading wildcards in `LIKE` queries (`WHERE name LIKE '%john'` forces full table scan; `WHERE name LIKE 'john%'` uses index).
3. **Selectivity & Projections**:
   - Replace `SELECT *` with only required column names to reduce payload size and allow Covering Index scans.
4. **Optimize Joins & Subqueries**:
   - Replace correlated subqueries with `JOIN` constructs.
   - Use `EXISTS` instead of `IN` when evaluating large subquery result sets.

---

### Q3: Find all employees along with their department.

- **Category**: SQL Queries / Inner Join
- **Difficulty**: Basic

#### Key Answer / Explanation

To fetch employees who have an assigned department, use an `INNER JOIN`:

```sql
SELECT 
    e.employee_id,
    e.first_name,
    e.last_name,
    d.department_name
FROM employees e
INNER JOIN departments d 
    ON e.department_id = d.department_id;
```

---

### Q4: How would you include employees who don't have a department?

- **Category**: SQL Queries / Outer Join
- **Difficulty**: Basic

#### Key Answer / Explanation

To fetch **all** employees regardless of whether they have a department assigned (returning `NULL` for `department_name` if unassigned), use a `LEFT JOIN`:

```sql
SELECT 
    e.employee_id,
    e.first_name,
    e.last_name,
    COALESCE(d.department_name, 'No Department') AS department_name
FROM employees e
LEFT JOIN departments d 
    ON e.department_id = d.department_id;
```

---

### Q5: Find customers who have the same email address more than once.

- **Category**: SQL Aggregation / Group By & Having
- **Difficulty**: Basic

#### Key Answer / Explanation

Use `GROUP BY` with a `HAVING` clause to filter aggregated counts greater than 1:

```sql
SELECT 
    email, 
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

> **Bonus (Retrieve full customer rows for duplicates)**:
> ```sql
> SELECT *
> FROM customers
> WHERE email IN (
>     SELECT email 
>     FROM customers 
>     GROUP BY email 
>     HAVING COUNT(*) > 1
> );
> ```
