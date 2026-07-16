# 43. Frequently Asked SQL Queries & Database Testing — Interview Guide



*Syntax below targets MySQL/PostgreSQL-style SQL (`LIMIT`/`OFFSET`); SQL Server equivalents (`OFFSET ... FETCH NEXT`, `TOP`) are noted where the syntax genuinely diverges.*

---

# Part 1 — SQL Query Practice Problems

## Sample Schema & Data (used throughout Basic + Medium)

```sql
CREATE TABLE departments (
    department_id   INT PRIMARY KEY,
    department_name VARCHAR(50)
);

CREATE TABLE employees (
    emp_id         INT PRIMARY KEY,
    name           VARCHAR(50),
    department_id  INT,
    salary         INT,
    manager_id     INT,       -- self-referencing FK to employees.emp_id; NULL = no manager (top-level)
    hire_date      DATE,
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (manager_id) REFERENCES employees(emp_id)
);

CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    emp_id      INT,          -- salesperson who closed the order
    amount      INT,
    order_date  DATE,
    FOREIGN KEY (emp_id) REFERENCES employees(emp_id)
);

INSERT INTO departments VALUES
    (10, 'Engineering'), (20, 'Sales'), (30, 'Marketing'), (40, 'HR');

INSERT INTO employees VALUES
    (1, 'Asha',  10, 90000, NULL, '2020-01-15'),
    (2, 'Rahul', 10, 75000, 1,    '2021-03-10'),
    (3, 'Mei',   20, 85000, NULL, '2019-07-01'),
    (4, 'Sam',   20, 70000, 3,    '2022-05-20'),
    (5, 'Priya', 10, 75000, 1,    '2021-08-01'),
    (6, 'John',  30, 60000, NULL, '2023-01-10');

INSERT INTO orders VALUES
    (101, 2, 500, '2023-01-05'),
    (102, 2, 300, '2023-01-10'),
    (103, 4, 700, '2023-02-01'),
    (104, 5, 200, '2023-02-15'),
    (105, 4, 400, '2023-03-01'),
    (106, 2, 600, '2023-04-10'),
    (107, 4, 300, '2023-05-01');
```
**Note:** `department_id = 40` (HR) intentionally has **no employees** — used in a later JOIN problem.

---

## BASIC

### B1. Select all employees earning more than 70,000

```sql
SELECT * FROM employees WHERE salary > 70000;
```
**Expected Output:**
| emp_id | name | department_id | salary | manager_id | hire_date |
|---|---|---|---|---|---|
| 1 | Asha | 10 | 90000 | NULL | 2020-01-15 |
| 2 | Rahul | 10 | 75000 | 1 | 2021-03-10 |
| 3 | Mei | 20 | 85000 | NULL | 2019-07-01 |
| 5 | Priya | 10 | 75000 | 1 | 2021-08-01 |
*(Sam at exactly 70000 is excluded — the condition is strictly `>`.)*

---

### B2. List employees sorted by salary, highest first

```sql
SELECT name, salary FROM employees ORDER BY salary DESC, emp_id ASC;
```
**Expected Output:**
| name | salary |
|---|---|
| Asha | 90000 |
| Mei | 85000 |
| Rahul | 75000 |
| Priya | 75000 |
| Sam | 70000 |
| John | 60000 |
*(`emp_id ASC` as a secondary sort key makes the output deterministic for the Rahul/Priya salary tie — without it, their relative order isn't guaranteed by the SQL standard.)*

---

### B3. Count employees per department

```sql
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```
**Expected Output:**
| department_id | employee_count |
|---|---|
| 10 | 3 |
| 20 | 2 |
| 30 | 1 |

---

### B4. Find employees hired after 2021-01-01

```sql
SELECT name, hire_date FROM employees WHERE hire_date > '2021-01-01';
```
**Expected Output:**
| name | hire_date |
|---|---|
| Rahul | 2021-03-10 |
| Priya | 2021-08-01 |
| Sam | 2022-05-20 |
| John | 2023-01-10 |

---

### B5. Get the list of distinct department IDs actually in use

```sql
SELECT DISTINCT department_id FROM employees;
```
**Expected Output:** `10`, `20`, `30` *(note: `40`/HR is not returned — it exists in `departments` but no employee has that `department_id`.)*

---

### B6. Find employees whose name starts with "A"

```sql
SELECT name FROM employees WHERE name LIKE 'A%';
```
**Expected Output:** `Asha`

---

### B7. Give Rahul a raise to 80,000

```sql
UPDATE employees SET salary = 80000 WHERE emp_id = 2;
```
**Expected Output (verification query `SELECT salary FROM employees WHERE emp_id = 2;`):** `80000`
*(For the rest of this guide's examples, Rahul's salary is treated as the original `75000` unless a specific problem says otherwise — this UPDATE is shown in isolation as its own example.)*

---

### B8. Remove John's record

```sql
DELETE FROM employees WHERE emp_id = 6;
```
**Expected Output (verification query `SELECT COUNT(*) FROM employees;`):** `5` *(down from 6)*

---

### B9. Find employees with no manager (top-level employees)

```sql
SELECT name FROM employees WHERE manager_id IS NULL;
```
**Expected Output:** `Asha`, `Mei`, `John`
*(Note: `manager_id = NULL` would NOT work — SQL requires `IS NULL`, since `NULL` represents "unknown," and `NULL = NULL` itself evaluates to `NULL`/unknown, not `TRUE`.)*

---

### B10. Show each employee's department name (INNER JOIN)

```sql
SELECT e.name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;
```
**Expected Output:**
| name | department_name |
|---|---|
| Asha | Engineering |
| Rahul | Engineering |
| Mei | Sales |
| Sam | Sales |
| Priya | Engineering |
| John | Marketing |

---

## MEDIUM

### M1. Find the second-highest salary

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
-- SQL Server: SELECT DISTINCT salary FROM employees ORDER BY salary DESC OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY;
```
**Expected Output:** `85000`
`DISTINCT` matters here — without it, if the two highest salaries happened to tie, `LIMIT 1 OFFSET 1` could return a duplicate of the top salary instead of the genuinely different second-highest value.

---

### M2. Find employees earning more than their department's average salary

```sql
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary) FROM employees WHERE department_id = e.department_id
);
```
**Expected Output:**
| name | salary | department_id |
|---|---|---|
| Asha | 90000 | 10 |
| Mei | 85000 | 20 |
*(Dept 10 average = (90000+75000+75000)/3 = 80000 → only Asha exceeds it. Dept 20 average = (85000+70000)/2 = 77500 → only Mei exceeds it.)*

---

### M3. Find the department with the highest average salary

```sql
SELECT d.department_name, AVG(e.salary) AS avg_salary
FROM employees e
JOIN departments d ON e.department_id = d.department_id
GROUP BY d.department_name
ORDER BY avg_salary DESC
LIMIT 1;
```
**Expected Output:** `Engineering, 80000.0000`

---

### M4. Show each employee alongside their manager's name (self-join)

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```
**Expected Output:**
| employee | manager |
|---|---|
| Asha | NULL |
| Rahul | Asha |
| Mei | NULL |
| Sam | Mei |
| Priya | Asha |
| John | NULL |
`LEFT JOIN` (not `INNER JOIN`) is essential here — an `INNER JOIN` would silently drop Asha, Mei, and John entirely, since they have no matching manager row.

---

### M5. Find any duplicate salary values

```sql
SELECT salary, COUNT(*) AS occurrences
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```
**Expected Output:** `75000, 2` *(Rahul and Priya both earn 75000; every other salary is unique.)*
**Interview note:** `HAVING` filters *after* grouping/aggregation, while `WHERE` filters rows *before* grouping — `WHERE COUNT(*) > 1` is invalid SQL, since `COUNT(*)` doesn't exist yet at the point `WHERE` is evaluated.

---

### M6. Find departments with zero employees

```sql
SELECT d.department_name
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
WHERE e.emp_id IS NULL;
```
**Expected Output:** `HR`
The `LEFT JOIN ... WHERE <right-side column> IS NULL` pattern is the standard idiom for "find rows in the left table with no match in the right table" — here, every department is kept (LEFT JOIN), and filtering for a `NULL` employee column isolates only the departments that had no matching employee row at all.

---

### M7. Find employees hired within the last 2 years of a given reference date

```sql
SELECT name, hire_date
FROM employees
WHERE hire_date > '2023-06-01' - INTERVAL '2 years';
-- SQL Server: WHERE hire_date > DATEADD(year, -2, '2023-06-01');
```
**Expected Output:** `Priya (2021-08-01)`, `Sam (2022-05-20)`, `John (2023-01-10)`
*(Cutoff is 2021-06-01; Rahul's 2021-03-10 falls just before it and is excluded.)*

---

### M8. UNION vs UNION ALL — combine two employee lists

```sql
-- UNION removes duplicate rows across the two result sets
SELECT name FROM employees WHERE department_id = 10
UNION
SELECT name FROM employees WHERE salary > 80000;
```
**Expected Output (UNION):** `Asha`, `Rahul`, `Priya`, `Mei` *(4 rows — Asha appears in both source queries but only once in the result)*
```sql
-- UNION ALL keeps every row, including duplicates
SELECT name FROM employees WHERE department_id = 10
UNION ALL
SELECT name FROM employees WHERE salary > 80000;
```
**Expected Output (UNION ALL):** `Asha`, `Rahul`, `Priya`, `Asha`, `Mei` *(5 rows — Asha appears twice)*

---

### M9. Total sales amount closed per employee

```sql
SELECT e.name, SUM(o.amount) AS total_sales
FROM employees e
JOIN orders o ON e.emp_id = o.emp_id
GROUP BY e.name;
```
**Expected Output:**
| name | total_sales |
|---|---|
| Rahul | 1400 |
| Sam | 1400 |
| Priya | 200 |
*(Employees with zero orders — Asha, Mei, John — don't appear at all with an `INNER JOIN`; see Hard H5 for finding them explicitly.)*

---

### M10. Categorize employees into salary bands

```sql
SELECT name, salary,
    CASE
        WHEN salary >= 85000 THEN 'High'
        WHEN salary >= 70000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_band
FROM employees;
```
**Expected Output:**
| name | salary | salary_band |
|---|---|---|
| Asha | 90000 | High |
| Rahul | 75000 | Medium |
| Mei | 85000 | High |
| Sam | 70000 | Medium |
| Priya | 75000 | Medium |
| John | 60000 | Low |

---

## HARD

### H1. Find the Nth highest salary (N = 3) using a window function

```sql
WITH ranked AS (
    SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT name, salary FROM ranked WHERE rnk = 3;
```
**Expected Output:**
| name | salary |
|---|---|
| Rahul | 75000 |
| Priya | 75000 |
*(Dense-ranking the salaries: Asha=1, Mei=2, Rahul=3, Priya=3, Sam=4, John=5 — `DENSE_RANK` gives tied values the *same* rank with no gap afterward, which is exactly why both Rahul and Priya show up for rank 3. Using `ROW_NUMBER()` instead would arbitrarily pick only one of the tied pair — the choice between the two functions here is a common, deliberate interview follow-up question.)*

---

### H2. Find the second-highest salary *within each department*

```sql
WITH ranked AS (
    SELECT name, department_id, salary,
           DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT name, department_id, salary FROM ranked WHERE rnk = 2;
```
**Expected Output:**
| name | department_id | salary |
|---|---|---|
| Rahul | 10 | 75000 |
| Priya | 10 | 75000 |
| Sam | 20 | 70000 |
*(`PARTITION BY department_id` resets the ranking independently per department — Dept 30/Marketing has only one employee, John, so no row ever reaches rank 2 there, and it correctly doesn't appear in the output at all.)*

---

### H3. Compute a running total of sales, ordered by date

```sql
SELECT order_id, order_date, amount,
       SUM(amount) OVER (ORDER BY order_date, order_id) AS running_total
FROM orders
ORDER BY order_date, order_id;
```
**Expected Output:**
| order_id | order_date | amount | running_total |
|---|---|---|---|
| 101 | 2023-01-05 | 500 | 500 |
| 102 | 2023-01-10 | 300 | 800 |
| 103 | 2023-02-01 | 700 | 1500 |
| 104 | 2023-02-15 | 200 | 1700 |
| 105 | 2023-03-01 | 400 | 2100 |
| 106 | 2023-04-10 | 600 | 2700 |
| 107 | 2023-05-01 | 300 | 3000 |
`SUM(...) OVER (ORDER BY ...)` with no explicit frame defaults to "every row from the start up to and including the current row" — this is what produces a genuine running total instead of the grand total repeated on every row (which is what you'd get from `SUM(...) OVER ()` with no `ORDER BY` at all).

---

### H4. Find employees who earn more than their manager

**Setup for this problem specifically:** suppose Priya's salary was updated (per Basic B7's `UPDATE` pattern) to **95,000** — everywhere else in this guide her salary is treated as the original 75,000, but this one problem needs a case where the condition is actually true to demonstrate the query meaningfully.
```sql
SELECT e.name AS employee, e.salary AS employee_salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```
**Expected Output (with Priya's salary hypothetically at 95000):**
| employee | employee_salary | manager | manager_salary |
|---|---|---|---|
| Priya | 95000 | Asha | 90000 |
*(With the original dataset — everyone earning less than or equal to their manager — this query correctly returns zero rows, which is worth explicitly verifying too: an empty result set here is the *correct* answer, not a bug, given the base data.)*

---

### H5. Find employees who have never closed any orders

```sql
SELECT e.name
FROM employees e
LEFT JOIN orders o ON e.emp_id = o.emp_id
WHERE o.order_id IS NULL;
```
**Expected Output:** `Asha`, `Mei`, `John`
Same `LEFT JOIN ... IS NULL` idiom as M6, applied to a different relationship — confirms these three employees exist in `employees` but have zero matching rows in `orders`.

---

### H6. Build the full management hierarchy using a recursive CTE

```sql
WITH RECURSIVE org_chart AS (
    -- Anchor: top-level employees (no manager)
    SELECT emp_id, name, manager_id, 0 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: find each next level of direct reports
    SELECT e.emp_id, e.name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.emp_id
)
SELECT level, name FROM org_chart ORDER BY level, name;
```
**Expected Output:**
| level | name |
|---|---|
| 0 | Asha |
| 0 | John |
| 0 | Mei |
| 1 | Priya |
| 1 | Rahul |
| 1 | Sam |
The **anchor** query seeds the recursion with the base case (top-level employees, level 0); the **recursive** query then repeatedly joins the *previous* iteration's result back against `employees` to find the next level down, until a pass produces no new rows and the recursion naturally terminates. This is the standard pattern for any parent-child/hierarchical data — org charts, category trees, folder structures.

---

### H7. Pivot sales totals into one column per quarter

```sql
SELECT
    e.name,
    SUM(CASE WHEN o.order_date BETWEEN '2023-01-01' AND '2023-03-31' THEN o.amount ELSE 0 END) AS q1_sales,
    SUM(CASE WHEN o.order_date BETWEEN '2023-04-01' AND '2023-06-30' THEN o.amount ELSE 0 END) AS q2_sales
FROM employees e
JOIN orders o ON e.emp_id = o.emp_id
GROUP BY e.name;
```
**Expected Output:**
| name | q1_sales | q2_sales |
|---|---|---|
| Rahul | 800 | 600 |
| Sam | 1100 | 300 |
| Priya | 200 | 0 |
The `SUM(CASE WHEN ... THEN amount ELSE 0 END)` pattern ("conditional aggregation") is the portable, standard-SQL way to pivot rows into columns without relying on a database-specific `PIVOT` operator (which exists in SQL Server/Oracle but not in standard/PostgreSQL syntax) — worth knowing both the concept and this vendor-neutral technique for an interview.

---

### H8. Delete duplicate rows, keeping only one copy of each

**Setup for this problem:** a separate small table with genuine duplicate rows (the `employees` table's primary key prevents true duplicates, so this needs its own example):
```sql
CREATE TABLE subscribers (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO subscribers VALUES
    (1, 'a@x.com'), (2, 'b@x.com'), (3, 'a@x.com'), (4, 'c@x.com'), (5, 'a@x.com');
```
```sql
WITH ranked AS (
    SELECT id, email, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM subscribers
)
DELETE FROM subscribers
WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
```
**Input:** 5 rows, with `a@x.com` appearing 3 times (`id` 1, 3, 5).
**Expected Output (verification query `SELECT * FROM subscribers ORDER BY id;` after the delete):**
| id | email |
|---|---|
| 1 | a@x.com |
| 2 | b@x.com |
| 4 | c@x.com |
`ROW_NUMBER() OVER (PARTITION BY email ORDER BY id)` assigns `1` to the first (lowest-`id`) occurrence of each email and `2, 3, ...` to every subsequent duplicate — deleting everything where `rn > 1` keeps exactly one row per unique email (the earliest one, per the `ORDER BY id` inside the window) and removes the rest.

---

# Part 2 — Database Testing: Concepts & Interview Q&A

*A focused companion to the dedicated Database Testing guide (file 20), which covers transactions/isolation levels, replication, sharding, and migration testing in much greater depth — cross-referenced below where relevant. This section pairs core DB testing concepts directly with the schema/queries from Part 1 so the examples are concrete rather than abstract.*

### 1. What is Database Testing, and what does it validate that UI/API testing alone might miss?

**Answer:** Database testing verifies the data layer directly — schema correctness, constraint enforcement, data integrity, and that data an application *claims* to have saved/updated is actually persisted correctly — by querying the database itself rather than trusting the application's UI/API response alone. This catches a real, common bug class: an API returning `200 OK` with a "success" message while the underlying `UPDATE`/`INSERT` silently failed or wrote incorrect data (a bug that's invisible if you only ever check the API response, per API Testing guide file 18's general theme of not trusting the response alone).
```sql
-- After the app reports "salary updated successfully" via its UI/API, verify directly:
SELECT salary FROM employees WHERE emp_id = 2;
```
**Expected Output:** `80000` — confirming the write genuinely reached the database with the correct value, not just that the application *said* it did.

---

### 2. What are the four types of SQL statements (DDL, DML, DCL, TCL), and which does a tester touch most often?

**Answer:**
- **DDL (Data Definition Language)** — `CREATE`, `ALTER`, `DROP` — defines schema structure.
- **DML (Data Manipulation Language)** — `SELECT`, `INSERT`, `UPDATE`, `DELETE` — the statements a tester writes constantly, both to set up test data (Q3) and to verify results (Q1).
- **DCL (Data Control Language)** — `GRANT`, `REVOKE` — manages permissions; relevant when testing role-based DB access controls specifically.
- **TCL (Transaction Control Language)** — `COMMIT`, `ROLLBACK`, `SAVEPOINT` — manages transaction boundaries (Database Testing guide file 20 Q9's ACID testing goes deep on this).

---

### 3. How do you set up and tear down test data for a DB-level test, using this guide's schema as an example?

**Answer:** Insert exactly the data a specific test needs, run the assertion, then clean it up — never relying on pre-existing shared rows that another test might also depend on or mutate (the isolated-test-data principle from Test Data Management guide file 30 Q5).
```sql
-- Setup
INSERT INTO employees VALUES (99, 'TempTestUser', 10, 50000, NULL, '2024-01-01');

-- Test assertion
SELECT COUNT(*) FROM employees WHERE department_id = 10; -- expect 4 (3 original + this new one)

-- Teardown — always runs, even if the assertion above failed, in a real test framework's finally/teardown hook
DELETE FROM employees WHERE emp_id = 99;
```
Using a clearly-out-of-range, obviously-test-only `emp_id` (like `99` here) and/or a naming convention (`TempTestUser`) also makes accidental leftover test data easy to spot and clean up manually if an automated teardown ever fails to run.

---

### 4. How would you verify referential integrity is actually enforced (not just assumed from the schema)?

**Answer:** Don't just read the schema and assume a foreign key constraint works — attempt to violate it directly and confirm the database actually rejects the attempt:
```sql
-- Attempt to insert an employee referencing a department that doesn't exist
INSERT INTO employees VALUES (100, 'Ghost', 999, 50000, NULL, '2024-01-01');
```
**Expected Output:** an error (e.g. `ERROR: insert or update on table "employees" violates foreign key constraint`) — **not** a silent success. If this insert succeeds instead of erroring, the foreign key constraint isn't actually enforced (or wasn't correctly applied to this environment/table), a real and testable gap distinct from just visually confirming a `FOREIGN KEY` clause exists in the `CREATE TABLE` statement.

---

### 5. How would you test that a `DELETE` correctly cascades (or correctly does NOT cascade) to related child rows?

**Answer:** Depends entirely on the intended `ON DELETE` behavior for that specific relationship — test the *actual configured* behavior, since both are valid designs for different situations:
```sql
-- If departments -> employees is ON DELETE RESTRICT (or no action specified, the default in most DBs):
DELETE FROM departments WHERE department_id = 10; -- should FAIL, since employees still reference it
```
**Expected Output:** a foreign key violation error, since department 10 (Engineering) still has employees assigned to it.
```sql
-- If instead configured ON DELETE CASCADE:
DELETE FROM departments WHERE department_id = 40; -- HR has no employees, so this succeeds either way
```
**Expected Output:** success — verify with `SELECT COUNT(*) FROM departments WHERE department_id = 40;` returning `0`. For a genuinely cascading relationship, the test should specifically verify the **child rows were also removed**, not just that the parent delete succeeded.

---

### 6. How do you performance-test a specific query, and what would you look for beyond raw execution time?

**Answer:** Run `EXPLAIN` (or `EXPLAIN ANALYZE` in PostgreSQL) against the query and inspect the execution plan, not just the wall-clock time:
```sql
EXPLAIN ANALYZE
SELECT * FROM employees WHERE department_id = 10;
```
**What to look for:** whether the plan uses an **index scan** (fast) or a **sequential/full table scan** (slow at scale) — a full table scan on `department_id` here specifically indicates no index exists on that column, which is invisible on this guide's tiny 6-row table (both approaches are instant) but becomes a severe, very real performance problem at production scale (millions of rows) — exactly the "invisible at tiny scale" point made in Database Testing guide file 20 Q18 and Web Testing guide file 19 Q21 (N+1 queries) elsewhere in this collection. The fix, if needed: `CREATE INDEX idx_employees_department ON employees(department_id);`, then re-run `EXPLAIN` to confirm the plan actually switched to using it.

---

### 7. What is SQL Injection, and how do you verify an application's queries are actually protected against it (as a DB-focused test, not just a security-team test)?

**Answer:** Full technique in the Security Testing guide (file 42 Q3/Q17) — the DB-testing-specific angle: after submitting an injection probe through the application's input field, check the **database's own query log** (if accessible in a test environment) to confirm the application is sending a **parameterized query** (`SELECT * FROM employees WHERE name = $1` with `name` bound separately) rather than a raw, string-concatenated query containing the attacker's literal injected SQL — this is a more definitive verification than only observing the application's *behavior*, since it confirms the actual mechanism (parameterization) rather than inferring protection indirectly from the app not visibly breaking.

---

### 8. How would you test a database migration that adds a `NOT NULL` column to a table that already has existing rows?

**Answer:** Full depth in Database Testing guide file 20 Q13 — concretely, against this guide's `employees` table:
```sql
-- Naive migration — FAILS on a table with existing rows, since existing rows have no value for the new column
ALTER TABLE employees ADD COLUMN email VARCHAR(100) NOT NULL;
```
**Expected Output:** an error, since the 6 existing employee rows have no value to populate into a column that simultaneously demands `NOT NULL`.
```sql
-- Safe migration: add nullable first, backfill, THEN add the constraint
ALTER TABLE employees ADD COLUMN email VARCHAR(100);
UPDATE employees SET email = LOWER(name) || '@example.com' WHERE email IS NULL;
ALTER TABLE employees ALTER COLUMN email SET NOT NULL;
```
**Expected Output:** succeeds at every step — testing this exact three-step sequence (rather than just the single naive `ALTER TABLE ... NOT NULL` statement) is what verifies a zero-downtime-safe migration path actually works on a table with pre-existing data, not just on an empty test table where the naive version would misleadingly appear to work fine.

---

### 9. What is the difference between smoke testing and full regression testing at the database level?

**Answer:** **DB smoke test** — a minimal, fast check that the database is reachable and basic operations work at all (`SELECT 1;`, confirm expected core tables exist, confirm a trivial `INSERT`/`SELECT`/`DELETE` round-trips correctly) — run first, before investing time in anything deeper (mirrors the general smoke-testing concept from Testing Fundamentals guide file 35 Q15, applied specifically to the DB layer). **DB regression suite** — the full set of constraint, integrity, stored-procedure, and query-correctness tests (Part 1's problems, plus this section's Q4/Q5/Q8) run on a schedule or before release, verifying nothing in a schema change or migration broke previously-correct behavior.

---

### 10. How would you test a stored procedure using this guide's schema, e.g. one that gives every employee in a department a raise?

**Answer:**
```sql
CREATE PROCEDURE give_department_raise(dept_id INT, raise_amount INT)
LANGUAGE SQL
AS $$
    UPDATE employees SET salary = salary + raise_amount WHERE department_id = dept_id;
$$;
```
**Test — valid input:**
```sql
CALL give_department_raise(30, 5000); -- John's department
SELECT salary FROM employees WHERE emp_id = 6;
```
**Expected Output:** `65000` (John's original 60000 + 5000).
**Test — boundary/edge cases worth covering** (per the general boundary-testing principle in Testing Fundamentals guide file 35 Q9): a `dept_id` that doesn't exist (should affect 0 rows, not error); a negative `raise_amount` (does the procedure allow an accidental pay *cut* through this same code path — is that actually intended business behavior, or should it be validated/rejected?); and calling it twice in a row to confirm the raise is correctly **additive** each time, not idempotently capped or accidentally overwriting rather than incrementing.

---

### 11. How would you test data type and precision handling for the `salary` (INT) column — what if the requirement were actually money with cents?

**Answer:** Ties directly to Domain Specific Testing guide file 31 Q6's rounding/precision discussion. If `salary` needed to support cents (e.g. `75000.50`), the schema should use `DECIMAL(10,2)`, never `FLOAT`/`REAL` — test by inserting a value with exactly two decimal places and confirming it's stored and retrieved **exactly**, not silently rounded/altered by floating-point representation error:
```sql
-- With salary DECIMAL(10,2):
INSERT INTO employees VALUES (98, 'PrecisionTest', 10, 75000.55, NULL, '2024-01-01');
SELECT salary FROM employees WHERE emp_id = 98;
```
**Expected Output:** exactly `75000.55` — a `FLOAT` column, by contrast, could store and return a subtly different value like `75000.549999999998` for the same input, an invisible-until-audited bug for any financial data.

---

### 12. How do you test that concurrent updates to the same row don't silently lose data (a "lost update")?

**Answer:** Full technique and race-condition reproduction in Database Testing guide file 20 Q15 — concretely here: two "give a raise" operations firing concurrently against Rahul's salary (`75000`), each independently reading the current value, adding `1000`, and writing it back, **without** proper locking:
```sql
-- Transaction A and Transaction B both start by reading the SAME initial value:
-- A: SELECT salary FROM employees WHERE emp_id = 2;  -- reads 75000
-- B: SELECT salary FROM employees WHERE emp_id = 2;  -- also reads 75000 (before A commits)
-- A: UPDATE employees SET salary = 76000 WHERE emp_id = 2;  -- writes 75000+1000
-- B: UPDATE employees SET salary = 76000 WHERE emp_id = 2;  -- ALSO writes 75000+1000 (using its own stale read)
```
**Expected (buggy) Output:** `76000` — only a **single** `1000` raise applied, even though two raises were supposedly given; one update was silently lost. **Correct fix, and what to test instead:** an atomic, single-statement update (`UPDATE employees SET salary = salary + 1000 WHERE emp_id = 2;`, computing the new value from the current value *within the same statement* rather than in two separate read-then-write steps) — re-running the same concurrent scenario against this atomic version and confirming the result is correctly `77000` (both raises applied) is the actual verification that the race condition is fixed, not just a code review of the query syntax.