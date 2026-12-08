# SQL Window Functions, Ranking & CTE Interview Questions (88 Problems)

Practice live at [cracknontech.com/interview-questions/sql-top-50](https://www.cracknontech.com/interview-questions/sql-top-50).

---

### 1. IN vs EXISTS in SQL Subquery Filtering
**Difficulty:** Medium | **Topic:** Filtering & Sorting
> **Run & Practice Interactively:** [IN vs EXISTS in SQL Subquery Filtering on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-in-vs-exists-filtering)

Compare query performance and NULL handling behavior between IN and EXISTS.

**Problem:**
You have `customers` and `orders`. Write a query to find all customers who have placed at least one order with `status = 'shipped'`. Explain whether `EXISTS` or `IN` is more robust against NULL values.

**Table `customers`:**

| customer_id | name |
| --- | --- |
| 1 | Aarav |
| 2 | Bhavna |
| 3 | Chirag |

**Table `orders`:**

| order_id | customer_id | status |
| --- | --- | --- |
| 101 | 1 | shipped |
| 102 | 2 | pending |
| 103 | 3 | shipped |

**Expected Output:**

| customer_id | name |
| --- | --- |
| 1 | Aarav |
| 3 | Chirag |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE EXISTS (
  SELECT 1 
  FROM orders o 
  WHERE o.customer_id = c.customer_id 
    AND o.status = 'shipped'
);
```

**Explanation:** `EXISTS` performs a semi-join and stops scanning as soon as the first matching order is found. Unlike `NOT IN`, `EXISTS` is not vulnerable to NULL comparison traps.

**Alternative Approach:**
```sql
SELECT customer_id, name
FROM customers
WHERE customer_id IN (
  SELECT customer_id 
  FROM orders 
  WHERE status = 'shipped'
);
```

</details>

---
### 2. Find the Second Highest Salary in SQL (Handling Ties & NULLs)
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Find the Second Highest Salary in SQL (Handling Ties & NULLs) on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-second-highest-salary)

Retrieve the second highest distinct salary from an employee table, returning NULL if no second highest salary exists.

**Problem:**
Given an `employee` table with `id` and `salary`, write a SQL query to find the second highest distinct salary. If there is no second highest salary (e.g. only 1 employee or all salaries are equal), the query should return `NULL`.

**Sample Input (`employee`):**

| id | salary |
| --- | --- |
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |

**Expected Output:**

| SecondHighestSalary |
| --- |
| 200 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM employee
WHERE salary < (
  SELECT MAX(salary) 
  FROM employee
);
```

**Explanation:** The subquery `(SELECT MAX(salary) FROM employee)` finds the top salary. The outer query finds the maximum salary strictly less than the top salary. If no smaller salary exists, `MAX()` naturally returns `NULL`.

**Alternative Approach:**
```sql
SELECT (
  SELECT DISTINCT salary 
  FROM employee
  ORDER BY salary DESC
  LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

</details>

---
### 3. Dynamic Nth Highest Salary Function in SQL
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **Google**
> **Run & Practice Interactively:** [Dynamic Nth Highest Salary Function in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-nth-highest-salary)

Write a parameterized SQL function or query to return the Nth highest salary from an employee table.

**Problem:**
Write a SQL query to get the Nth highest distinct salary from the `employee` table. If there are fewer than N distinct salaries, return `NULL`.

**Sample Input (`employee (N=2)`):**

| id | salary |
| --- | --- |
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |

**Expected Output:**

| getNthHighestSalary(2) |
| --- |
| 200 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_salaries AS (
  SELECT
    salary,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employee
)
SELECT DISTINCT salary AS "getNthHighestSalary(2)"
FROM ranked_salaries
WHERE rnk = 2;
```

**Explanation:** `DENSE_RANK()` assigns identical ranks to tied salaries without skipping rank numbers. Filtering `rnk = N` (here N=2, matching the worked example) isolates the exact Nth distinct salary tier. In a real database this logic would be wrapped in a parameterized function/stored procedure so N is dynamic; here it's inlined as a plain query so it can run directly against the sample data.

</details>

---
### 4. Find Employees Earning Above Department Average in SQL
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Find Employees Earning Above Department Average in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-above-average-department-salaries)

Use correlated subqueries or window functions to filter employees earning above their specific department average.

**Problem:**
Given `employees` (emp_id, emp_name, department_id, salary), find all employees whose salary is strictly greater than the average salary of their respective department.

**Sample Input (`employees`):**

| emp_id | emp_name | department_id | salary |
| --- | --- | --- | --- |
| 1 | Sachin | 10 | 85000 |
| 2 | Rahul | 10 | 65000 |
| 3 | Shreya | 20 | 95000 |
| 4 | Ananya | 20 | 92000 |

**Expected Output:**

| emp_id | emp_name | department_id | salary |
| --- | --- | --- | --- |
| 1 | Sachin | 10 | 85000 |
| 3 | Shreya | 20 | 95000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH dept_averages AS (
  SELECT 
    department_id,
    AVG(salary) AS avg_salary
  FROM employees
  GROUP BY department_id
)
SELECT 
  e.emp_id,
  e.emp_name,
  e.department_id,
  e.salary
FROM employees e
JOIN dept_averages da ON e.department_id = da.department_id
WHERE e.salary > da.avg_salary
ORDER BY e.department_id, e.salary DESC;
```

**Explanation:** A CTE precomputes the average salary for each department once. Joining back to employees allows direct filtering `salary > avg_salary`.

**Alternative Approach:**
```sql
SELECT emp_id, emp_name, department_id, salary
FROM (
  SELECT 
    emp_id, emp_name, department_id, salary,
    AVG(salary) OVER(PARTITION BY department_id) AS dept_avg
  FROM employees
) t
WHERE salary > dept_avg;
```

</details>

---
### 5. Find Numbers Appearing at Least Three Times Consecutively in SQL
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Find Numbers Appearing at Least Three Times Consecutively in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-consecutive-numbers-streak)

Identify values that appear at least three consecutive times in sequential log IDs.

**Problem:**
Given a `logs` table with `id` (autoincrementing) and `num`, write a SQL query to find all numbers that appear at least three times consecutively.

**Sample Input (`logs`):**

| id | num |
| --- | --- |
| 1 | 1 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 1 |
| 6 | 2 |
| 7 | 2 |

**Expected Output:**

| ConsecutiveNums |
| --- |
| 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH lagged_logs AS (
  SELECT 
    num,
    LEAD(num, 1) OVER (ORDER BY id) AS next_num,
    LEAD(num, 2) OVER (ORDER BY id) AS next_next_num
  FROM logs
)
SELECT DISTINCT num AS ConsecutiveNums
FROM lagged_logs
WHERE num = next_num 
  AND num = next_next_num;
```

**Explanation:** We use `LEAD(num, 1)` and `LEAD(num, 2)` ordered by `id` to inspect the subsequent two rows in the same record. When `num = next_num AND num = next_next_num`, it appeared 3 consecutive times.

</details>

---
### 6. Gaps and Islands: Detect 3+ Day Active Login Streaks in SQL
**Difficulty:** Hard | **Topic:** Subqueries & CTEs | Company Pattern: **Google**
> **Run & Practice Interactively:** [Gaps and Islands: Detect 3+ Day Active Login Streaks in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-consecutive-login-streaks)

Master the classic Gaps and Islands problem to group consecutive calendar date streaks.

**Problem:**
Given `user_logins` (user_id, login_date), write a SQL query to find all users who logged in for at least 3 consecutive calendar days.

**Sample Input (`user_logins`):**

| user_id | login_date |
| --- | --- |
| 1 | 2026-03-01 |
| 1 | 2026-03-02 |
| 1 | 2026-03-03 |
| 1 | 2026-03-05 |
| 2 | 2026-03-01 |
| 2 | 2026-03-03 |

**Expected Output:**

| user_id | streak_start | streak_length |
| --- | --- | --- |
| 1 | 2026-03-01 | 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_dates AS (
  SELECT DISTINCT
    user_id,
    login_date,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
  FROM user_logins
),
streak_groups AS (
  SELECT
    user_id,
    login_date,
    date(login_date, '-' || rn || ' days') AS grp
  FROM ranked_dates
)
SELECT
  user_id,
  MIN(login_date) AS streak_start,
  COUNT(*) AS streak_length
FROM streak_groups
GROUP BY user_id, grp
HAVING COUNT(*) >= 3
ORDER BY user_id;
```

**Explanation:** The difference `date(login_date, '-N days')` (N = row number) is constant for consecutive days. This creates a fixed group identifier `grp` for each unbroken sequence (island).

</details>

---
### 7. Managers with at Least 5 Direct Reports in SQL
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Managers with at Least 5 Direct Reports in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-managers-with-five-direct-reports)

Identify managers who supervise five or more direct reporting employees.

**Problem:**
Given an `employee` table (id, name, department, managerId), find the managers who have at least 5 direct reports.

**Sample Input (`employee`):**

| id | name | managerId |
| --- | --- | --- |
| 101 | John | NULL |
| 102 | Dan | 101 |
| 103 | James | 101 |
| 104 | Amy | 101 |
| 105 | Anne | 101 |
| 106 | Ron | 101 |

**Expected Output:**

| name |
| --- |
| John |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT m.name
FROM employee m
JOIN (
  SELECT managerId
  FROM employee
  WHERE managerId IS NOT NULL
  GROUP BY managerId
  HAVING COUNT(id) >= 5
) r ON m.id = r.managerId;
```

**Explanation:** The inner query groups by `managerId` and filters `HAVING COUNT(id) >= 5`. The outer query joins with `employee` on `id = managerId` to retrieve the manager's name.

</details>

---
### 8. Calculate User Confirmation Rate in SQL
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **Google**
> **Run & Practice Interactively:** [Calculate User Confirmation Rate in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-confirmation-rate)

Calculate the confirmation rate of signup actions per user, handling users with zero confirmation requests.

**Problem:**
Given `signups` (user_id) and `confirmations` (user_id, action where action is 'confirmed' or 'timeout'), find the confirmation rate of each user rounded to 2 decimal places. Users who did not request any confirmation messages should have a confirmation rate of 0.00.

**Table `signups`:**

| user_id |
| --- |
| 2 |
| 3 |
| 7 |

**Table `confirmations`:**

| user_id | action |
| --- | --- |
| 3 | timeout |
| 3 | confirmed |
| 7 | confirmed |

**Expected Output:**

| user_id | confirmation_rate |
| --- | --- |
| 2 | 0 |
| 3 | 0.5 |
| 7 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  s.user_id,
  ROUND(
    COALESCE(AVG(CASE WHEN c.action = 'confirmed' THEN 1.0 ELSE 0.0 END), 0),
    2
  ) AS confirmation_rate
FROM signups s
LEFT JOIN confirmations c ON s.user_id = c.user_id
GROUP BY s.user_id
ORDER BY s.user_id ASC;
```

**Explanation:** A LEFT JOIN preserves users with zero confirmation records. Using `AVG(CASE WHEN c.action = 'confirmed' THEN 1.0 ELSE 0.0 END)` computes the ratio directly, and `COALESCE(..., 0)` handles users with zero records.

</details>

---
### 9. Find Product Price as of a Target Date in SQL
**Difficulty:** Medium | **Topic:** Subqueries & CTEs | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Find Product Price as of a Target Date in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-product-price-at-given-date)

Resolve the latest historical price of every product on or before '2026-08-16', defaulting to 10 for products with no prior updates.

**Problem:**
Given a `products` table (product_id, new_price, change_date), find the price of all distinct products on '2026-08-16'. Assume all products had an initial base price of 10 before any price change.

**Sample Input (`products`):**

| product_id | new_price | change_date |
| --- | --- | --- |
| 1 | 20 | 2026-08-14 |
| 2 | 50 | 2026-08-14 |
| 1 | 30 | 2026-08-15 |
| 1 | 35 | 2026-08-18 |
| 3 | 30 | 2026-08-17 |

**Expected Output:**

| product_id | price |
| --- | --- |
| 1 | 30 |
| 2 | 50 |
| 3 | 10 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH latest_prices AS (
  SELECT 
    product_id,
    new_price,
    ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC) AS rn
  FROM products
  WHERE change_date <= '2026-08-16'
),
all_products AS (
  SELECT DISTINCT product_id FROM products
)
SELECT 
  ap.product_id,
  COALESCE(lp.new_price, 10) AS price
FROM all_products ap
LEFT JOIN latest_prices lp 
  ON ap.product_id = lp.product_id 
 AND lp.rn = 1
ORDER BY ap.product_id ASC;
```

**Explanation:** Filter rows to `change_date <= '2026-08-16'`, rank with `ROW_NUMBER() OVER(PARTITION BY product_id ORDER BY change_date DESC)`, and LEFT JOIN to all distinct products with fallback `COALESCE(..., 10)`.

</details>

---
### 10. Traverse Organizational Hierarchy with Recursive CTEs in SQL
**Difficulty:** Hard | **Topic:** Subqueries & CTEs | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Traverse Organizational Hierarchy with Recursive CTEs in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-recursive-reporting-chain)

Recursively traverse an employee management tree to compute organizational hierarchy levels and reporting paths.

**Problem:**
Given `employees` (emp_id, name, manager_id), write a recursive CTE to output each employee, their management depth level (CEO = 1, their direct reports = 2, etc.), and their full breadcrumb reporting path.

**Sample Input (`employees`):**

| emp_id | name | manager_id |
| --- | --- | --- |
| 1 | Rajesh | NULL |
| 2 | Kaushal | 1 |
| 3 | Ankit | 2 |

**Expected Output:**

| emp_id | name | level | path |
| --- | --- | --- | --- |
| 1 | Rajesh | 1 | Rajesh |
| 2 | Kaushal | 2 | Rajesh -> Kaushal |
| 3 | Ankit | 3 | Rajesh -> Kaushal -> Ankit |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH RECURSIVE OrgTree AS (
  -- Anchor member: Top executive (no manager)
  SELECT 
    emp_id, 
    name, 
    1 AS level, 
    CAST(name AS TEXT) AS path
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  -- Recursive member: Subordinates reporting to employees in OrgTree
  SELECT 
    e.emp_id, 
    e.name, 
    ot.level + 1 AS level, 
    ot.path || ' -> ' || e.name AS path
  FROM employees e
  JOIN OrgTree ot ON e.manager_id = ot.emp_id
)
SELECT emp_id, name, level, path
FROM OrgTree
ORDER BY level, emp_id;
```

**Explanation:** The anchor query finds the root node (`manager_id IS NULL`). The recursive member joins the anchor with the employee table along `e.manager_id = ot.emp_id`, incrementing `level` by 1 at each iteration until all descendants are traversed.

</details>

---
### 11. UNION vs UNION ALL Performance and Set Semantics in SQL
**Difficulty:** Easy | **Topic:** Subqueries & CTEs
> **Run & Practice Interactively:** [UNION vs UNION ALL Performance and Set Semantics in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-union-vs-union-all-performance)

Compare the deduplication cost of UNION against the performance benefits of UNION ALL.

**Problem:**
Combine candidate applications from `domestic_applications` and `international_applications`. Explain when `UNION ALL` is preferred over `UNION`.

**Table `domestic_applications`:**

| candidate_id | email |
| --- | --- |
| 1 | amit@gmail.com |

**Table `international_applications`:**

| candidate_id | email |
| --- | --- |
| 2 | john@gmail.com |

**Expected Output:**

| candidate_id | email | source |
| --- | --- | --- |
| 1 | amit@gmail.com | Domestic |
| 2 | john@gmail.com | International |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT candidate_id, email, 'Domestic' AS source
FROM domestic_applications
UNION ALL
SELECT candidate_id, email, 'International' AS source
FROM international_applications;
```

**Explanation:** `UNION ALL` appends datasets without performing a deduplication sort. `UNION` performs an expensive distinct sort across all columns.

</details>

---
### 12. ROW_NUMBER vs RANK vs DENSE_RANK in SQL Explained
**Difficulty:** Medium | **Topic:** Window Functions | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [ROW_NUMBER vs RANK vs DENSE_RANK in SQL Explained on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-rank-vs-dense-rank-salaries)

Understand how ROW_NUMBER, RANK, and DENSE_RANK handle duplicate values with visual comparisons.

**Problem:**
Given an `employee` table with duplicate salary values, write a query to compute `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` ordered by `salary DESC`. Contrast the resulting rankings.

**Sample Input (`employee`):**

| emp_name | salary |
| --- | --- |
| Alice | 10000 |
| Bob | 9000 |
| Charlie | 9000 |
| Dave | 8000 |

**Expected Output:**

| emp_name | salary | row_num | rank_val | dense_rank_val |
| --- | --- | --- | --- | --- |
| Alice | 10000 | 1 | 1 | 1 |
| Bob | 9000 | 2 | 2 | 2 |
| Charlie | 9000 | 3 | 2 | 2 |
| Dave | 8000 | 4 | 4 | 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  emp_name,
  salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
  RANK() OVER (ORDER BY salary DESC) AS rank_val,
  DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank_val
FROM employee
ORDER BY salary DESC;
```

**Explanation:** ROW_NUMBER assigns strictly unique integers (1,2,3,4). RANK assigns identical rank to ties but skips subsequent numbers (1,2,2,4). DENSE_RANK assigns identical ranks to ties without skipping numbers (1,2,2,3).

</details>

---
### 13. Department Top Three Salaries in SQL
**Difficulty:** Hard | **Topic:** Window Functions | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Department Top Three Salaries in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-department-top-three-salaries)

Find high earners who earn in the top three unique salaries for each department.

**Problem:**
Given `employee` (id, name, salary, departmentId) and `department` (id, name), write a query to find employees who earn a salary in the top 3 unique salaries of their department.

**Table `employee`:**

| name | salary | departmentId |
| --- | --- | --- |
| Joe | 85000 | 1 |
| Henry | 80000 | 1 |
| Sam | 60000 | 1 |
| Max | 90000 | 1 |
| Janet | 69000 | 2 |
| Randy | 85000 | 2 |

**Table `department`:**

| id | name |
| --- | --- |
| 1 | IT |
| 2 | Sales |

**Expected Output:**

| Department | Employee | Salary |
| --- | --- | --- |
| IT | Max | 90000 |
| IT | Joe | 85000 |
| IT | Henry | 80000 |
| Sales | Randy | 85000 |
| Sales | Janet | 69000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_salaries AS (
  SELECT 
    d.name AS Department,
    e.name AS Employee,
    e.salary AS Salary,
    DENSE_RANK() OVER (
      PARTITION BY e.departmentId 
      ORDER BY e.salary DESC
    ) AS rnk
  FROM employee e
  JOIN department d ON e.departmentId = d.id
)
SELECT Department, Employee, Salary
FROM ranked_salaries
WHERE rnk <= 3
ORDER BY Department, Salary DESC;
```

**Explanation:** Using `DENSE_RANK() OVER (PARTITION BY departmentId ORDER BY salary DESC)` ensures ties count as the same ranking tier. Filtering `rnk <= 3` captures all employees in the top 3 salary tiers.

</details>

---
### 14. Top N Records Per Group Using PARTITION BY in SQL
**Difficulty:** Medium | **Topic:** Window Functions | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Top N Records Per Group Using PARTITION BY in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-top-3-products-per-category)

Select the top 3 best-selling products within each product category.

**Problem:**
Given `products` (product_id, category, sales_volume), write a SQL query to select the top 3 products with the highest sales volume in each category.

**Sample Input (`products`):**

| product_id | category | sales_volume |
| --- | --- | --- |
| 1 | Laptops | 500 |
| 2 | Laptops | 450 |
| 3 | Laptops | 400 |
| 4 | Laptops | 300 |
| 5 | Phones | 900 |

**Expected Output:**

| category | product_id | sales_volume | category_rank |
| --- | --- | --- | --- |
| Laptops | 1 | 500 | 1 |
| Laptops | 2 | 450 | 2 |
| Laptops | 3 | 400 | 3 |
| Phones | 5 | 900 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_products AS (
  SELECT 
    category,
    product_id,
    sales_volume,
    ROW_NUMBER() OVER (
      PARTITION BY category 
      ORDER BY sales_volume DESC
    ) AS category_rank
  FROM products
)
SELECT category, product_id, sales_volume, category_rank
FROM ranked_products
WHERE category_rank <= 3
ORDER BY category, category_rank;
```

**Explanation:** Using `ROW_NUMBER() OVER (PARTITION BY category ORDER BY sales_volume DESC)` numbers products from 1 to N inside each category. Filtering `category_rank <= 3` extracts the top 3.

</details>

---
### 15. Calculate Rolling 7-Day Moving Sums in SQL
**Difficulty:** Hard | **Topic:** Window Functions | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Calculate Rolling 7-Day Moving Sums in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-rolling-7-day-revenue)

Compute rolling 7-day average daily spend using window frames and date bounds.

**Problem:**
Given a `customer_orders` table (customer_id, visited_on, amount), calculate the 7-day rolling sum and 7-day moving average of amount for each day starting from the 7th day onward, rounded to 2 decimal places.

**Sample Input (`customer_orders`):**

| visited_on | amount |
| --- | --- |
| 2026-01-01 | 100 |
| 2026-01-02 | 110 |
| 2026-01-03 | 120 |
| 2026-01-04 | 130 |
| 2026-01-05 | 110 |
| 2026-01-06 | 140 |
| 2026-01-07 | 150 |
| 2026-01-08 | 80 |

**Expected Output:**

| visited_on | amount | average_amount |
| --- | --- | --- |
| 2026-01-07 | 860 | 122.86 |
| 2026-01-08 | 840 | 120 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH daily_totals AS (
  SELECT 
    visited_on, 
    SUM(amount) AS daily_amount
  FROM customer_orders
  GROUP BY visited_on
),
rolling_calcs AS (
  SELECT 
    visited_on,
    SUM(daily_amount) OVER (
      ORDER BY visited_on 
      ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS amount,
    ROUND(
      AVG(daily_amount) OVER (
        ORDER BY visited_on 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
      ), 
      2
    ) AS average_amount,
    ROW_NUMBER() OVER (ORDER BY visited_on) AS rn
  FROM daily_totals
)
SELECT visited_on, amount, average_amount
FROM rolling_calcs
WHERE rn >= 7
ORDER BY visited_on ASC;
```

**Explanation:** Aggregate daily totals first. Then use `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` to compute the 7-day sum and average. Filter `rn >= 7` so incomplete leading windows under 7 days are excluded.

</details>

---
### 16. Calculate Month-over-Month Growth with LAG() in SQL
**Difficulty:** Medium | **Topic:** Window Functions | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Calculate Month-over-Month Growth with LAG() in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-month-over-month-sales-delta)

Use the LAG() analytical window function to compare current month revenue against previous month.

**Problem:**
Given monthly revenue records, compute the month-over-month revenue percentage change: `((current - previous) / previous) * 100`, rounded to 2 decimal places.

**Sample Input (`monthly_revenue`):**

| revenue_month | revenue |
| --- | --- |
| 2026-01 | 100000 |
| 2026-02 | 125000 |
| 2026-03 | 118750 |

**Expected Output:**

| revenue_month | revenue | prev_revenue | mom_growth_pct |
| --- | --- | --- | --- |
| 2026-01 | 100000 | NULL | NULL |
| 2026-02 | 125000 | 100000 | 25 |
| 2026-03 | 118750 | 125000 | -5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH revenue_lag AS (
  SELECT 
    revenue_month,
    revenue,
    LAG(revenue, 1) OVER (ORDER BY revenue_month ASC) AS prev_revenue
  FROM monthly_revenue
)
SELECT 
  revenue_month,
  revenue,
  prev_revenue,
  ROUND(
    100.0 * (revenue - prev_revenue) / prev_revenue, 
    2
  ) AS mom_growth_pct
FROM revenue_lag
ORDER BY revenue_month ASC;
```

**Explanation:** `LAG(revenue, 1) OVER (ORDER BY revenue_month ASC)` retrieves the previous row's revenue. The outer query computes the growth percentage.

</details>

---
### 17. Compute Cumulative Running Totals with SUM() OVER in SQL
**Difficulty:** Easy | **Topic:** Window Functions | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Compute Cumulative Running Totals with SUM() OVER in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-cumulative-running-total-revenue)

Calculate progressive cumulative running totals across transactions ordered by date.

**Problem:**
Given `daily_sales` (sale_date, daily_amount), write a SQL query to calculate the cumulative running total of revenue up to each day.

**Sample Input (`daily_sales`):**

| sale_date | daily_amount |
| --- | --- |
| 2026-01-01 | 1000 |
| 2026-01-02 | 1500 |
| 2026-01-03 | 2000 |

**Expected Output:**

| sale_date | daily_amount | running_total |
| --- | --- | --- |
| 2026-01-01 | 1000 | 1000 |
| 2026-01-02 | 1500 | 2500 |
| 2026-01-03 | 2000 | 4500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  sale_date,
  daily_amount,
  SUM(daily_amount) OVER (
    ORDER BY sale_date ASC 
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS running_total
FROM daily_sales
ORDER BY sale_date ASC;
```

**Explanation:** The window clause `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` accumulates sums from the first record up to the current row.

</details>

---
### 18. Cohort Segmentation Using NTILE() Quartiles in SQL
**Difficulty:** Medium | **Topic:** Window Functions | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Cohort Segmentation Using NTILE() Quartiles in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-customer-percentile-spend)

Segment customers into 4 equal quartiles based on total annual spending.

**Problem:**
Given `customer_spend` (customer_id, annual_spend), divide customers into 4 equal quartiles using `NTILE(4)`. Assign 'Top 25% (Q4)' to tier 4.

**Sample Input (`customer_spend`):**

| customer_id | annual_spend |
| --- | --- |
| 1 | 50000 |
| 2 | 35000 |
| 3 | 20000 |
| 4 | 5000 |

**Expected Output:**

| customer_id | annual_spend | spend_quartile |
| --- | --- | --- |
| 4 | 5000 | 1 |
| 3 | 20000 | 2 |
| 2 | 35000 | 3 |
| 1 | 50000 | 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  customer_id,
  annual_spend,
  NTILE(4) OVER (ORDER BY annual_spend ASC) AS spend_quartile
FROM customer_spend
ORDER BY annual_spend DESC;
```

**Explanation:** `NTILE(4)` divides ordered records into 4 roughly equal buckets, assigning bucket numbers 1 through 4.

</details>

---
### 19. Swap Consecutive Seat IDs in SQL
**Difficulty:** Medium | **Topic:** Window Functions | Company Pattern: **Google**
> **Run & Practice Interactively:** [Swap Consecutive Seat IDs in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-exchange-seats-swap-ids)

Exchange the seat IDs of every two consecutive students. If total count is odd, the last seat remains unchanged.

**Problem:**
Write a SQL query to swap the `id` of every two consecutive students in a `seat` table. If the number of students is odd, the id of the last student is not swapped.

**Sample Input (`seat`):**

| id | student |
| --- | --- |
| 1 | Abbot |
| 2 | Doris |
| 3 | Emerson |
| 4 | Green |
| 5 | Jeames |

**Expected Output:**

| id | student |
| --- | --- |
| 1 | Doris |
| 2 | Abbot |
| 3 | Green |
| 4 | Emerson |
| 5 | Jeames |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  CASE 
    WHEN id % 2 = 1 AND id = (SELECT MAX(id) FROM seat) THEN id
    WHEN id % 2 = 1 THEN id + 1
    ELSE id - 1
  END AS id,
  student
FROM seat
ORDER BY id ASC;
```

**Explanation:** Odd IDs become `id + 1`, even IDs become `id - 1`. If an odd ID is the last ID (`id = MAX(id)`), it remains untouched.

</details>

---
### 20. Dual Metric Aggregation with UNION ALL in SQL
**Difficulty:** Medium | **Topic:** Window Functions | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Dual Metric Aggregation with UNION ALL in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-movie-rating-complex-join)

Find the user who rated the most movies and the movie with the highest average rating in February 2026.

**Problem:**
Given `movies`, `users`, and `movie_rating`, write a query to find: 1) the user who has rated the greatest number of movies (tie-break by user name alphabetical); 2) the movie with the highest average rating in February 2026 (tie-break by title).

**Table `movie_rating`:**

| movie_id | user_id | rating | created_at |
| --- | --- | --- | --- |
| 1 | 1 | 3 | 2026-02-12 |
| 2 | 1 | 4 | 2026-02-15 |
| 1 | 2 | 5 | 2026-02-14 |

**Table `users`:**

| user_id | name |
| --- | --- |
| 1 | User One |
| 2 | User Two |

**Table `movies`:**

| movie_id | title |
| --- | --- |
| 1 | Movie One |
| 2 | Movie Two |

**Expected Output:**

| results |
| --- |
| User One |
| Movie One |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT results FROM (
  SELECT u.name AS results
  FROM movie_rating mr
  JOIN users u ON mr.user_id = u.user_id
  GROUP BY u.user_id, u.name
  ORDER BY COUNT(mr.movie_id) DESC, u.name ASC
  LIMIT 1
)
UNION ALL
SELECT results FROM (
  SELECT m.title AS results
  FROM movie_rating mr
  JOIN movies m ON mr.movie_id = m.movie_id
  WHERE mr.created_at >= '2026-02-01'
    AND mr.created_at < '2026-03-01'
  GROUP BY m.movie_id, m.title
  ORDER BY AVG(mr.rating) DESC, m.title ASC
  LIMIT 1
);
```

**Explanation:** Each independently-ordered top-1 query is wrapped as its own derived-table subquery (`SELECT results FROM (...)`), then combined with `UNION ALL`. Each subquery's own ORDER BY/LIMIT is resolved before the union, so there is no ambiguity about which ORDER BY applies to which part.

</details>

---
### 21. Track First and Most Recent Customer Touchpoints with FIRST_VALUE in SQL
**Difficulty:** Hard | **Topic:** Window Functions | Company Pattern: **Google**
> **Run & Practice Interactively:** [Track First and Most Recent Customer Touchpoints with FIRST_VALUE in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-first-value-last-value-tracking)

Identify a customer's original acquisition marketing channel alongside their most recent converting channel.

**Problem:**
Given `touchpoints` (customer_id, channel, touched_at), write a SQL query using window functions to display each customer's `customer_id`, original first marketing channel `first_channel`, and most recent marketing channel `last_channel`.

**Sample Input (`touchpoints`):**

| customer_id | channel | touched_at |
| --- | --- | --- |
| 101 | Organic Google | 2026-01-01 10:00:00 |
| 101 | Instagram Ad | 2026-01-15 14:00:00 |
| 101 | Direct Email | 2026-02-01 09:00:00 |

**Expected Output:**

| customer_id | first_channel | last_channel |
| --- | --- | --- |
| 101 | Organic Google | Direct Email |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT DISTINCT
  customer_id,
  FIRST_VALUE(channel) OVER (
    PARTITION BY customer_id 
    ORDER BY touched_at ASC
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  ) AS first_channel,
  LAST_VALUE(channel) OVER (
    PARTITION BY customer_id 
    ORDER BY touched_at ASC
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  ) AS last_channel
FROM touchpoints
ORDER BY customer_id ASC;
```

**Explanation:** `FIRST_VALUE()` captures the initial channel. For `LAST_VALUE()`, specifying `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` is mandatory because the default window frame stops at the current row.

</details>

---
### 22. User's Third Transaction
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `user_transactions`, write a query to obtain the third transaction of every user (`user_id`, `spend`, `transaction_date`). Order by `user_id` ascending.

**Sample Input (`user_transactions`):**

| user_id | spend | transaction_date |
| --- | --- | --- |
| 111 | 100.5 | 2026-01-08 12:00:00 |
| 111 | 55 | 2026-01-10 12:00:00 |
| 121 | 36 | 2026-01-18 12:00:00 |
| 145 | 24.99 | 2026-01-26 12:00:00 |
| 111 | 89.6 | 2026-02-05 12:00:00 |
| 145 | 45.3 | 2026-02-12 12:00:00 |
| 145 | 72.1 | 2026-02-18 12:00:00 |

**Expected Output:**

| user_id | spend | transaction_date |
| --- | --- | --- |
| 111 | 89.6 | 2026-02-05 12:00:00 |
| 145 | 72.1 | 2026-02-18 12:00:00 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_tx AS (
  SELECT
    user_id,
    spend,
    transaction_date,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY transaction_date ASC) AS rn
  FROM user_transactions
)
SELECT user_id, spend, transaction_date
FROM ranked_tx
WHERE rn = 3
ORDER BY user_id ASC;
```

**Explanation:** Assign chronological transaction numbers per user with ROW_NUMBER() and filter WHERE rn = 3.

</details>

---
### 23. Highest-Grossing Items
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `product_spend`, find the top 2 highest-grossing products within each `category` in 2026. Return `category`, `product`, and `total_spend` (rounded to 2 decimals), ordered by `category` ascending and `total_spend` descending.

**Sample Input (`product_spend`):**

| category | product | user_id | spend | transaction_date |
| --- | --- | --- | --- | --- |
| appliance | refrigerator | 165 | 246 | 2026-02-26 |
| appliance | refrigerator | 123 | 299.99 | 2026-03-02 |
| appliance | washing machine | 123 | 219.8 | 2026-03-02 |
| appliance | microwave | 145 | 95 | 2026-04-01 |
| electronics | vacuum | 178 | 152 | 2026-04-05 |
| electronics | wireless headset | 156 | 249.9 | 2026-07-08 |
| electronics | vacuum | 145 | 189 | 2026-07-15 |
| electronics | laptop sleeve | 190 | 45 | 2026-07-20 |

**Expected Output:**

| category | product | total_spend |
| --- | --- | --- |
| appliance | refrigerator | 545.99 |
| appliance | washing machine | 219.8 |
| electronics | vacuum | 341 |
| electronics | wireless headset | 249.9 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_products AS (
  SELECT
    category,
    product,
    ROUND(SUM(spend), 2) AS total_spend,
    DENSE_RANK() OVER (PARTITION BY category ORDER BY SUM(spend) DESC) AS rnk
  FROM product_spend
  WHERE strftime('%Y', transaction_date) = '2026'
  GROUP BY category, product
)
SELECT category, product, total_spend
FROM ranked_products
WHERE rnk <= 2
ORDER BY category ASC, total_spend DESC;
```

**Explanation:** Aggregate spend by (category, product) in 2026, rank within each category using DENSE_RANK(), and keep rank <= 2.

</details>

---
### 24. Top Three Salaries
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `dept_employees` and `departments`, find high earners defined as employees earning one of the top 3 unique salaries in their department. Return `department_name`, `name`, and `salary`, ordered by `department_name` ascending, `salary` descending, `name` ascending.

**Table `dept_employees`:**

| employee_id | name | salary | department_id |
| --- | --- | --- | --- |
| 1 | Emma Thompson | 3800 | 1 |
| 2 | Daniel Rodriguez | 2230 | 1 |
| 3 | Olivia Smith | 7000 | 1 |
| 4 | Noah Patel | 6800 | 2 |
| 5 | Sophia Martinez | 4500 | 1 |
| 6 | William Brown | 7000 | 1 |
| 7 | Ava Davis | 5500 | 2 |

**Table `departments`:**

| department_id | department_name |
| --- | --- |
| 1 | Data Analytics |
| 2 | Data Science |

**Expected Output:**

| department_name | name | salary |
| --- | --- | --- |
| Data Analytics | Olivia Smith | 7000 |
| Data Analytics | William Brown | 7000 |
| Data Analytics | Sophia Martinez | 4500 |
| Data Analytics | Emma Thompson | 3800 |
| Data Science | Noah Patel | 6800 |
| Data Science | Ava Davis | 5500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_salaries AS (
  SELECT
    d.department_name,
    e.name,
    e.salary,
    DENSE_RANK() OVER (PARTITION BY e.department_id ORDER BY e.salary DESC) AS sal_rank
  FROM dept_employees e
  JOIN departments d ON e.department_id = d.department_id
)
SELECT department_name, name, salary
FROM ranked_salaries
WHERE sal_rank <= 3
ORDER BY department_name ASC, salary DESC, name ASC;
```

**Explanation:** DENSE_RANK() assigns identical ranks to tied salaries without skipping numbers, letting us filter sal_rank <= 3 per department.

</details>

---
### 25. Swapped Food Delivery
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Due to a Zomato dispatch glitch, every pair of consecutive orders (`(1,2)`, `(3,4)`, ...) had their `item` swapped. If the total number of orders is odd, the final order was NOT swapped. Write a query on `delivery_orders` to output the corrected `corrected_order_id` and `item`, sorted by `corrected_order_id`.

**Sample Input (`delivery_orders`):**

| order_id | item |
| --- | --- |
| 1 | Chow Mein |
| 2 | Pizza |
| 3 | Pad Thai |
| 4 | Butter Chicken |
| 5 | Biryani |

**Expected Output:**

| corrected_order_id | item |
| --- | --- |
| 1 | Pizza |
| 2 | Chow Mein |
| 3 | Butter Chicken |
| 4 | Pad Thai |
| 5 | Biryani |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  CASE
    WHEN order_id % 2 = 1 AND order_id = (SELECT MAX(order_id) FROM delivery_orders) THEN order_id
    WHEN order_id % 2 = 1 THEN order_id + 1
    ELSE order_id - 1
  END AS corrected_order_id,
  item
FROM delivery_orders
ORDER BY corrected_order_id ASC;
```

**Explanation:** Odd IDs shift +1 (unless it is the final max ID), and even IDs shift -1, then sort by the corrected ID.

</details>

---
### 26. FAANG Stock Min-Max (Part 1)
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `stock_prices` containing monthly `open` prices for FAANG stocks, find for each `ticker` its `highest_mth` (`YYYY-MM`), `highest_open`, `lowest_mth` (`YYYY-MM`), and `lowest_open`. Order by `ticker` ascending.

**Sample Input (`stock_prices`):**

| date | ticker | open | high | low | close |
| --- | --- | --- | --- | --- | --- |
| 2026-01-31 | AAPL | 145.2 | 148 | 140.1 | 144.3 |
| 2026-05-31 | AAPL | 176.76 | 178.9 | 170 | 177.2 |
| 2026-02-28 | AAPL | 131.1 | 136 | 129 | 134.5 |
| 2026-01-31 | MSFT | 248 | 255 | 244 | 250.2 |
| 2026-06-30 | MSFT | 335.4 | 340 | 330 | 338.1 |
| 2026-03-31 | MSFT | 272.5 | 280 | 268 | 278.4 |

**Expected Output:**

| ticker | highest_mth | highest_open | lowest_mth | lowest_open |
| --- | --- | --- | --- | --- |
| AAPL | 2026-05 | 176.76 | 2026-02 | 131.1 |
| MSFT | 2026-06 | 335.4 | 2026-01 | 248 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked AS (
  SELECT
    ticker,
    strftime('%Y-%m', date) AS mth,
    open,
    ROW_NUMBER() OVER (PARTITION BY ticker ORDER BY open DESC) AS hi_rn,
    ROW_NUMBER() OVER (PARTITION BY ticker ORDER BY open ASC) AS lo_rn
  FROM stock_prices
)
SELECT
  ticker,
  MAX(CASE WHEN hi_rn = 1 THEN mth END) AS highest_mth,
  MAX(CASE WHEN hi_rn = 1 THEN open END) AS highest_open,
  MAX(CASE WHEN lo_rn = 1 THEN mth END) AS lowest_mth,
  MAX(CASE WHEN lo_rn = 1 THEN open END) AS lowest_open
FROM ranked
GROUP BY ticker
ORDER BY ticker ASC;
```

**Explanation:** Rank each ticker's rows by open DESC and open ASC, then pivot the top-1 high and low months into one row per ticker.

</details>

---
### 27. Best-Selling Product
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `products_catalog` and `product_sales`, find the best-selling product in each `category_id` based on highest `total_sales` (`sales_quantity * unit_price`). Break ties by highest `rating`. Output `category_id`, `product_name`, and `total_sales` ordered by `category_id`.

**Table `products_catalog`:**

| product_id | product_name | category_id |
| --- | --- | --- |
| 101 | Noise Cancelling Earbuds | 1 |
| 102 | Mechanical Keyboard | 1 |
| 201 | Espresso Maker | 2 |
| 202 | Air Fryer Pro | 2 |

**Table `product_sales`:**

| product_id | sales_quantity | unit_price | rating |
| --- | --- | --- | --- |
| 101 | 50 | 20 | 4.5 |
| 102 | 25 | 40 | 4.9 |
| 201 | 30 | 50 | 4.2 |
| 202 | 10 | 80 | 4.8 |

**Expected Output:**

| category_id | product_name | total_sales |
| --- | --- | --- |
| 1 | Mechanical Keyboard | 1000 |
| 2 | Espresso Maker | 1500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked AS (
  SELECT
    p.category_id,
    p.product_name,
    ROUND(s.sales_quantity * s.unit_price, 2) AS total_sales,
    ROW_NUMBER() OVER (
      PARTITION BY p.category_id
      ORDER BY (s.sales_quantity * s.unit_price) DESC, s.rating DESC
    ) AS rn
  FROM products_catalog p
  JOIN product_sales s ON p.product_id = s.product_id
)
SELECT category_id, product_name, total_sales
FROM ranked
WHERE rn = 1
ORDER BY category_id ASC;
```

**Explanation:** Join catalog and sales, rank within category_id by revenue DESC then rating DESC, and return rank 1.

</details>

---
### 28. User Shopping Sprees
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `spree_transactions`, a 'shopping spree' occurs when a user makes transactions on at least 3 consecutive calendar days. Write a query to return the `user_id`s of all users who went on a shopping spree, ordered ascending.

**Sample Input (`spree_transactions`):**

| user_id | amount | transaction_date |
| --- | --- | --- |
| 1 | 9.99 | 2026-08-01 |
| 1 | 55 | 2026-08-02 |
| 1 | 149.5 | 2026-08-03 |
| 2 | 20 | 2026-08-01 |
| 2 | 35 | 2026-08-03 |
| 3 | 18 | 2026-08-10 |
| 3 | 22 | 2026-08-11 |
| 3 | 45 | 2026-08-12 |

**Expected Output:**

| user_id |
| --- |
| 1 |
| 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH daily AS (
  SELECT DISTINCT user_id, DATE(transaction_date) AS tx_day
  FROM spree_transactions
),
streaks AS (
  SELECT
    user_id,
    tx_day,
    DATE(tx_day, '-' || ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY tx_day) || ' days') AS grp
  FROM daily
)
SELECT DISTINCT user_id
FROM streaks
GROUP BY user_id, grp
HAVING COUNT(*) >= 3
ORDER BY user_id ASC;
```

**Explanation:** Deduplicate to distinct user days, subtract ROW_NUMBER() days from each date so consecutive days share the same anchor grp, and check HAVING COUNT(*) >= 3.

</details>

---
### 29. Histogram of Users and Purchases
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `user_transactions_hist`, find for each user their most recent `transaction_date` along with `user_id` and `purchase_count` (number of products bought on that latest date). Order by `transaction_date` ascending, `user_id` ascending.

**Sample Input (`user_transactions_hist`):**

| product_id | user_id | spend | transaction_date |
| --- | --- | --- | --- |
| 3673 | 123 | 68.9 | 2026-07-08 |
| 9623 | 123 | 274.1 | 2026-07-08 |
| 1467 | 115 | 19.9 | 2026-07-08 |
| 2513 | 159 | 25 | 2026-07-08 |
| 1452 | 159 | 74.5 | 2026-07-10 |
| 1480 | 159 | 41.2 | 2026-07-10 |

**Expected Output:**

| transaction_date | user_id | purchase_count |
| --- | --- | --- |
| 2026-07-08 | 115 | 1 |
| 2026-07-08 | 123 | 2 |
| 2026-07-10 | 159 | 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH latest AS (
  SELECT
    transaction_date,
    user_id,
    product_id,
    RANK() OVER (PARTITION BY user_id ORDER BY transaction_date DESC) AS rnk
  FROM user_transactions_hist
)
SELECT transaction_date, user_id, COUNT(product_id) AS purchase_count
FROM latest
WHERE rnk = 1
GROUP BY transaction_date, user_id
ORDER BY transaction_date ASC, user_id ASC;
```

**Explanation:** Use RANK() partitioned by user_id ordered by transaction_date DESC so all items on the latest date get rank 1, then count them.

</details>

---
### 30. Card Launch Success
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `card_launches`, find each credit card's `card_name` and the `issued_amount` during its launch month (the earliest `issue_year`, `issue_month` for that card). Order by `issued_amount` descending.

**Sample Input (`card_launches`):**

| issue_month | issue_year | card_name | issued_amount |
| --- | --- | --- | --- |
| 1 | 2026 | Chase Sapphire Reserve | 170000 |
| 2 | 2026 | Chase Sapphire Reserve | 175000 |
| 3 | 2026 | Chase Freedom Flex | 65000 |
| 4 | 2026 | Chase Freedom Flex | 70000 |

**Expected Output:**

| card_name | issued_amount |
| --- | --- |
| Chase Sapphire Reserve | 170000 |
| Chase Freedom Flex | 65000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked_cards AS (
  SELECT
    card_name,
    issued_amount,
    ROW_NUMBER() OVER (PARTITION BY card_name ORDER BY issue_year ASC, issue_month ASC) AS rn
  FROM card_launches
)
SELECT card_name, issued_amount
FROM ranked_cards
WHERE rn = 1
ORDER BY issued_amount DESC;
```

**Explanation:** Order rows per card_name chronologically by (issue_year ASC, issue_month ASC) and pick rn = 1.

</details>

---
### 31. Highest Cost Orders
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `customers_ord` and `orders_cost`, find the customer(s) with the highest total daily order cost between `'2026-02-01'` and `'2026-05-01'` inclusive. Output `first_name`, `order_date`, and `max_cost`.

**Table `customers_ord`:**

| id | first_name | last_name | city |
| --- | --- | --- | --- |
| 3 | Farida | Ali | San Jose |
| 5 | Henry | Chen | Austin |
| 7 | Jill | Miller | Seattle |

**Table `orders_cost`:**

| id | cust_id | order_date | total_order_cost |
| --- | --- | --- | --- |
| 1 | 3 | 2026-03-04 | 100 |
| 2 | 3 | 2026-03-04 | 120 |
| 3 | 7 | 2026-04-19 | 180 |
| 4 | 5 | 2026-02-15 | 90 |

**Expected Output:**

| first_name | order_date | max_cost |
| --- | --- | --- |
| Farida | 2026-03-04 | 220 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH daily_totals AS (
  SELECT
    c.first_name,
    o.order_date,
    SUM(o.total_order_cost) AS max_cost,
    DENSE_RANK() OVER (ORDER BY SUM(o.total_order_cost) DESC) AS rnk
  FROM customers_ord c
  JOIN orders_cost o ON c.id = o.cust_id
  WHERE o.order_date BETWEEN '2026-02-01' AND '2026-05-01'
  GROUP BY c.id, c.first_name, o.order_date
)
SELECT first_name, order_date, max_cost
FROM daily_totals
WHERE rnk = 1;
```

**Explanation:** Aggregate total_order_cost per customer and date in the date range, then select the top-ranked daily total(s) via DENSE_RANK().

</details>

---
### 32. New Products
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `car_launches` (`year`, `company_name`, `product_name`), compute the net difference (`net_products`) in the number of products launched by each company in 2026 compared to 2025 (`2026 count - 2025 count`). Order by `company_name` ascending.

**Sample Input (`car_launches`):**

| year | company_name | product_name |
| --- | --- | --- |
| 2025 | Honda | Civic |
| 2025 | Honda | Accord |
| 2026 | Honda | CR-V |
| 2026 | Honda | Pilot |
| 2026 | Honda | Prologue |
| 2025 | Toyota | Camry |
| 2025 | Toyota | Corolla |
| 2026 | Toyota | RAV4 |

**Expected Output:**

| company_name | net_products |
| --- | --- |
| Honda | 1 |
| Toyota | -1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  company_name,
  SUM(CASE WHEN year = 2026 THEN 1 ELSE 0 END) -
  SUM(CASE WHEN year = 2025 THEN 1 ELSE 0 END) AS net_products
FROM car_launches
WHERE year IN (2025, 2026)
GROUP BY company_name
ORDER BY company_name ASC;
```

**Explanation:** Count 2026 launches minus 2025 launches per company_name using conditional SUM().

</details>

---
### 33. Salaries Differences
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `db_employee` and `db_dept`, calculate the absolute difference (`salary_difference`) between the highest salary in `'marketing'` and the highest salary in `'engineering'`.

**Table `db_employee`:**

| id | first_name | last_name | salary | department_id |
| --- | --- | --- | --- | --- |
| 10301 | Keith | Morgan | 27056 | 2 |
| 10302 | Tyler | Booth | 32199 | 4 |
| 10303 | Clifford | Nguyen | 32165 | 2 |
| 10304 | Mary | Jones | 48187 | 4 |
| 10305 | Melissa | Brown | 44200 | 1 |

**Table `db_dept`:**

| id | department |
| --- | --- |
| 1 | engineering |
| 2 | human resources |
| 4 | marketing |

**Expected Output:**

| salary_difference |
| --- |
| 3987 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ABS(
    MAX(CASE WHEN d.department = 'marketing' THEN e.salary END) -
    MAX(CASE WHEN d.department = 'engineering' THEN e.salary END)
  ) AS salary_difference
FROM db_employee e
JOIN db_dept d ON e.department_id = d.id;
```

**Explanation:** Join employees to departments and compute ABS(MAX(marketing) - MAX(engineering)).

</details>

---
### 34. Finding Updated Records
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
An ETL glitch left old and updated salary snapshots in `ms_employee_salary` (salaries only increase over time). Find each employee's current salary (`id`, `first_name`, `last_name`, `department_id`, `current_salary`), ordered by `id` ascending.

**Sample Input (`ms_employee_salary`):**

| id | first_name | last_name | salary | department_id |
| --- | --- | --- | --- | --- |
| 1 | Todd | Wilson | 110000 | 1006 |
| 1 | Todd | Wilson | 106119 | 1006 |
| 2 | Justin | Simon | 128922 | 1005 |
| 2 | Justin | Simon | 130000 | 1005 |
| 3 | Kelly | Rosario | 42689 | 1002 |

**Expected Output:**

| id | first_name | last_name | department_id | current_salary |
| --- | --- | --- | --- | --- |
| 1 | Todd | Wilson | 1006 | 110000 |
| 2 | Justin | Simon | 1005 | 130000 |
| 3 | Kelly | Rosario | 1002 | 42689 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked AS (
  SELECT
    id,
    first_name,
    last_name,
    department_id,
    salary AS current_salary,
    ROW_NUMBER() OVER (PARTITION BY id ORDER BY salary DESC) AS rn
  FROM ms_employee_salary
)
SELECT id, first_name, last_name, department_id, current_salary
FROM ranked
WHERE rn = 1
ORDER BY id ASC;
```

**Explanation:** Partition by employee id ordered by salary DESC and pick the top row (rn = 1) per employee.

</details>

---
### 35. Users By Average Session Time
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `facebook_web_log`, calculate each user's average session duration in seconds (`avg_session_time`, rounded to 1 decimal place). A daily session duration is the time from that day's latest `'page_load'` to earliest `'page_exit'` (ignoring days where load >= exit or either event is missing).

**Sample Input (`facebook_web_log`):**

| user_id | timestamp | action |
| --- | --- | --- |
| 0 | 2026-04-25 13:30:15 | page_load |
| 0 | 2026-04-25 13:30:18 | page_load |
| 0 | 2026-04-25 13:30:40 | scroll_down |
| 0 | 2026-04-25 13:31:40 | page_exit |
| 0 | 2026-04-28 14:30:00 | page_load |
| 0 | 2026-04-28 14:30:20 | page_exit |
| 0 | 2026-04-29 09:00:00 | page_load |
| 1 | 2026-04-25 13:40:00 | page_load |
| 1 | 2026-04-25 13:41:00 | page_exit |

**Expected Output:**

| user_id | avg_session_time |
| --- | --- |
| 0 | 51 |
| 1 | 60 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH daily_bounds AS (
  SELECT
    user_id,
    DATE(timestamp) AS log_day,
    MAX(CASE WHEN action = 'page_load' THEN timestamp END) AS load_ts,
    MIN(CASE WHEN action = 'page_exit' THEN timestamp END) AS exit_ts
  FROM facebook_web_log
  WHERE action IN ('page_load', 'page_exit')
  GROUP BY user_id, DATE(timestamp)
)
SELECT
  user_id,
  ROUND(AVG((julianday(exit_ts) - julianday(load_ts)) * 86400.0), 1) AS avg_session_time
FROM daily_bounds
WHERE load_ts IS NOT NULL AND exit_ts IS NOT NULL AND exit_ts > load_ts
GROUP BY user_id
ORDER BY user_id ASC;
```

**Explanation:** Compute each user's daily latest page_load and earliest page_exit, convert julianday difference to seconds (* 86400), and average valid days.

</details>

---
### 36. Acceptance Rate By Date
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `fb_friend_requests` (`user_id_sender`, `user_id_receiver`, `date`, `action` = `'sent'` or `'accepted'`), calculate the overall friend acceptance rate (`acceptance_rate`, rounded to 2 decimals) grouped by the original `'sent'` request `date`. Order by `date` ascending.

**Sample Input (`fb_friend_requests`):**

| user_id_sender | user_id_receiver | date | action |
| --- | --- | --- | --- |
| u1 | u2 | 2026-01-04 | sent |
| u1 | u2 | 2026-01-06 | accepted |
| u3 | u4 | 2026-01-04 | sent |
| u5 | u6 | 2026-01-06 | sent |
| u5 | u6 | 2026-01-07 | accepted |

**Expected Output:**

| date | acceptance_rate |
| --- | --- |
| 2026-01-04 | 0.5 |
| 2026-01-06 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH sent AS (
  SELECT user_id_sender, user_id_receiver, date
  FROM fb_friend_requests
  WHERE action = 'sent'
),
accepted AS (
  SELECT user_id_sender, user_id_receiver, date
  FROM fb_friend_requests
  WHERE action = 'accepted'
)
SELECT
  s.date,
  ROUND(1.0 * COUNT(a.user_id_receiver) / COUNT(s.user_id_sender), 2) AS acceptance_rate
FROM sent s
LEFT JOIN accepted a
  ON s.user_id_sender = a.user_id_sender
 AND s.user_id_receiver = a.user_id_receiver
 AND a.date >= s.date
GROUP BY s.date
ORDER BY s.date ASC;
```

**Explanation:** Separate sent and accepted requests, LEFT JOIN them on the (sender, receiver) pair, and group by the sent date.

</details>

---
### 37. Finding User Purchases
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `amazon_transactions`, identify returning active users (`user_id`) who made a second purchase within 7 days of an earlier purchase (including same-day repeat purchases). Sort `user_id` ascending.

**Sample Input (`amazon_transactions`):**

| id | user_id | item | created_at | revenue |
| --- | --- | --- | --- | --- |
| 1 | 109 | milk | 2026-03-03 | 12 |
| 2 | 139 | biscuit | 2026-03-18 | 42 |
| 3 | 120 | milk | 2026-03-18 | 18 |
| 4 | 109 | bread | 2026-03-08 | 25 |
| 5 | 139 | coffee | 2026-03-29 | 60 |
| 6 | 120 | tea | 2026-03-18 | 22 |

**Expected Output:**

| user_id |
| --- |
| 109 |
| 120 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH lagged AS (
  SELECT
    user_id,
    created_at,
    LAG(created_at) OVER (PARTITION BY user_id ORDER BY created_at ASC) AS prev_date
  FROM amazon_transactions
)
SELECT DISTINCT user_id
FROM lagged
WHERE prev_date IS NOT NULL
  AND julianday(created_at) - julianday(prev_date) <= 7
ORDER BY user_id ASC;
```

**Explanation:** Use LAG(created_at) partitioned by user_id to compare each purchase date with the user's immediately preceding purchase.

</details>

---
### 38. Workers With The Highest Salaries
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `worker` and `title`, find the job title(s) (`best_paid_title`) of the worker(s) earning the highest salary. Order by `best_paid_title` ascending.

**Table `worker`:**

| worker_id | first_name | last_name | salary | department |
| --- | --- | --- | --- | --- |
| 1 | Monika | Arora | 100000 | HR |
| 2 | Niharika | Verma | 80000 | Admin |
| 3 | Vishal | Singhal | 300000 | HR |
| 4 | Amitabh | Singh | 300000 | Admin |

**Table `title`:**

| worker_ref_id | worker_title |
| --- | --- |
| 1 | Lead |
| 2 | Executive |
| 3 | Manager |
| 4 | Asst. Manager |

**Expected Output:**

| best_paid_title |
| --- |
| Asst. Manager |
| Manager |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked AS (
  SELECT
    t.worker_title AS best_paid_title,
    RANK() OVER (ORDER BY w.salary DESC) AS rnk
  FROM worker w
  JOIN title t ON w.worker_id = t.worker_ref_id
)
SELECT best_paid_title
FROM ranked
WHERE rnk = 1
ORDER BY best_paid_title ASC;
```

**Explanation:** Join worker and title, apply RANK() OVER (ORDER BY w.salary DESC), and return all titles tied at rnk = 1.

</details>

---
### 39. Bikes Last Used
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `dc_bikeshare_q1_2026`, find the last time each bike was used (`bike_number`, `last_used`). Order the output from most recently used to least recently used.

**Sample Input (`dc_bikeshare_q1_2026`):**

| bike_number | start_time | end_time |
| --- | --- | --- |
| W01276 | 2026-01-01 08:15:00 | 2026-01-01 08:42:00 |
| W01276 | 2026-02-10 17:10:00 | 2026-02-10 17:35:00 |
| W00511 | 2026-01-15 09:00:00 | 2026-01-15 09:20:00 |
| W00988 | 2026-03-01 12:00:00 | 2026-03-01 12:45:00 |

**Expected Output:**

| bike_number | last_used |
| --- | --- |
| W00988 | 2026-03-01 12:45:00 |
| W01276 | 2026-02-10 17:35:00 |
| W00511 | 2026-01-15 09:20:00 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  bike_number,
  MAX(end_time) AS last_used
FROM dc_bikeshare_q1_2026
GROUP BY bike_number
ORDER BY last_used DESC;
```

**Explanation:** Group by bike_number and take MAX(end_time), sorting descending.

</details>

---
### 40. Premium vs Freemium
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `ms_user_dimension`, `ms_acc_dimension`, and `ms_download_facts`, find the `date`, `non_paying` downloads, and `paying` downloads for every date where non-paying user downloads exceeded paying user downloads. Sort by `date` ascending.

**Table `ms_user_dimension`:**

| user_id | acc_id |
| --- | --- |
| 1 | 10 |
| 2 | 20 |

**Table `ms_acc_dimension`:**

| acc_id | paying_customer |
| --- | --- |
| 10 | no |
| 20 | yes |

**Table `ms_download_facts`:**

| date | user_id | downloads |
| --- | --- | --- |
| 2026-08-15 | 1 | 15 |
| 2026-08-15 | 2 | 10 |
| 2026-08-16 | 1 | 5 |
| 2026-08-16 | 2 | 20 |

**Expected Output:**

| date | non_paying | paying |
| --- | --- | --- |
| 2026-08-15 | 15 | 10 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  f.date,
  SUM(CASE WHEN a.paying_customer = 'no' THEN f.downloads ELSE 0 END) AS non_paying,
  SUM(CASE WHEN a.paying_customer = 'yes' THEN f.downloads ELSE 0 END) AS paying
FROM ms_download_facts f
JOIN ms_user_dimension u ON f.user_id = u.user_id
JOIN ms_acc_dimension a ON u.acc_id = a.acc_id
GROUP BY f.date
HAVING SUM(CASE WHEN a.paying_customer = 'no' THEN f.downloads ELSE 0 END) >
       SUM(CASE WHEN a.paying_customer = 'yes' THEN f.downloads ELSE 0 END)
ORDER BY f.date ASC;
```

**Explanation:** Join the fact table through user_dimension to acc_dimension, sum paying vs non-paying downloads per date, and filter with HAVING.

</details>

---
### 41. Average Salaries
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `employee_dept` (`id`, `first_name`, `department`, `salary`), display each employee's `department`, `first_name`, `salary`, and their department's average salary (`avg_salary`, rounded to 2 decimal places) using a window function. Order by `department`, `salary` descending.

**Sample Input (`employee_dept`):**

| id | first_name | department | salary |
| --- | --- | --- | --- |
| 1 | Allen | Management | 150000 |
| 2 | Joe | Management | 120000 |
| 3 | George | Sales | 100000 |
| 4 | Sam | Sales | 80000 |
| 5 | Priya | Engineering | 140000 |
| 6 | Rohan | Engineering | 110000 |

**Expected Output:**

| department | first_name | salary | avg_salary |
| --- | --- | --- | --- |
| Engineering | Priya | 140000 | 125000 |
| Engineering | Rohan | 110000 | 125000 |
| Management | Allen | 150000 | 135000 |
| Management | Joe | 120000 | 135000 |
| Sales | George | 100000 | 90000 |
| Sales | Sam | 80000 | 90000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  department,
  first_name,
  salary,
  ROUND(AVG(salary) OVER (PARTITION BY department), 2) AS avg_salary
FROM employee_dept
ORDER BY department ASC, salary DESC;
```

**Explanation:** AVG(salary) OVER (PARTITION BY department) computes the department mean without collapsing individual employee rows.

</details>

---
### 42. Customer Details
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `customers_det` and `orders_det`, list every customer's `first_name`, `last_name`, `city`, and `order_details` (including customers with no orders). Sort by `first_name` ascending, then `order_details` ascending.

**Table `customers_det`:**

| id | first_name | last_name | city |
| --- | --- | --- | --- |
| 1 | Jill | Miller | Seattle |
| 2 | Eva | Chen | Austin |
| 3 | Mark | Patel | Boston |

**Table `orders_det`:**

| id | cust_id | order_date | order_details |
| --- | --- | --- | --- |
| 10 | 1 | 2026-03-01 | Coat |
| 11 | 1 | 2026-03-04 | Shoes |
| 12 | 2 | 2026-03-05 | Shirt |

**Expected Output:**

| first_name | last_name | city | order_details |
| --- | --- | --- | --- |
| Eva | Chen | Austin | Shirt |
| Jill | Miller | Seattle | Coat |
| Jill | Miller | Seattle | Shoes |
| Mark | Patel | Boston | NULL |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT c.first_name, c.last_name, c.city, o.order_details
FROM customers_det c
LEFT JOIN orders_det o ON c.id = o.cust_id
ORDER BY c.first_name ASC, o.order_details ASC;
```

**Explanation:** LEFT JOIN preserves customers without orders (yielding NULL for order_details).

</details>

---
### 43. Number Of Bathrooms And Bedrooms
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `airbnb_search_details`, calculate the average number of `bathrooms` (`n_bathrooms_avg`) and `bedrooms` (`n_bedrooms_avg`), rounded to 2 decimals, for each `(city, property_type)` combination. Order by `city`, `property_type`.

**Sample Input (`airbnb_search_details`):**

| id | city | property_type | bathrooms | bedrooms |
| --- | --- | --- | --- | --- |
| 1 | NYC | Apartment | 1 | 2 |
| 2 | NYC | Apartment | 2 | 3 |
| 3 | LA | House | 3 | 4 |
| 4 | LA | House | 2 | 3 |
| 5 | SF | Condo | 1 | 1 |

**Expected Output:**

| city | property_type | n_bathrooms_avg | n_bedrooms_avg |
| --- | --- | --- | --- |
| LA | House | 2.5 | 3.5 |
| NYC | Apartment | 1.5 | 2.5 |
| SF | Condo | 1 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  city,
  property_type,
  ROUND(AVG(bathrooms), 2) AS n_bathrooms_avg,
  ROUND(AVG(bedrooms), 2) AS n_bedrooms_avg
FROM airbnb_search_details
GROUP BY city, property_type
ORDER BY city ASC, property_type ASC;
```

**Explanation:** Group by both city and property_type and apply AVG() to bathrooms and bedrooms.

</details>

---
### 44. Risky Projects
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `linkedin_projects`, `linkedin_emp_projects`, and `linkedin_employees`, identify 'over-budget' risky projects where the prorated annual salary cost (`SUM(salary) * project_days / 365.0`) exceeds `budget`. Return `title`, `budget`, and `prorated_expense` (rounded up to the next integer ceiling), ordered by `title`.

**Table `linkedin_projects`:**

| id | title | budget | start_date | end_date |
| --- | --- | --- | --- | --- |
| 1 | Project1 | 29498 | 2026-01-01 | 2026-07-01 |
| 2 | Project2 | 80000 | 2026-02-01 | 2026-05-01 |

**Table `linkedin_emp_projects`:**

| emp_id | project_id |
| --- | --- |
| 101 | 1 |
| 102 | 1 |
| 103 | 2 |

**Table `linkedin_employees`:**

| id | first_name | last_name | salary |
| --- | --- | --- | --- |
| 101 | Alice | Kim | 50000 |
| 102 | Bob | Lee | 45000 |
| 103 | Carol | Ng | 60000 |

**Expected Output:**

| title | budget | prorated_expense |
| --- | --- | --- |
| Project1 | 29498 | 47110 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  p.title,
  p.budget,
  CAST(CEIL(SUM(e.salary) * (julianday(p.end_date) - julianday(p.start_date)) / 365.0) AS INTEGER) AS prorated_expense
FROM linkedin_projects p
JOIN linkedin_emp_projects ep ON p.id = ep.project_id
JOIN linkedin_employees e ON ep.emp_id = e.id
GROUP BY p.id, p.title, p.budget, p.start_date, p.end_date
HAVING SUM(e.salary) * (julianday(p.end_date) - julianday(p.start_date)) / 365.0 > p.budget
ORDER BY p.title ASC;
```

**Explanation:** Join projects to assigned employees, prorate combined annual salary by project duration in days / 365, and filter projects exceeding budget.

</details>

---
### 45. Activity Rank
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `google_gmail_emails`, rank users by total emails sent (`total_emails`) using `ROW_NUMBER()` (ties broken alphabetically by `from_user` ascending). Return `from_user`, `total_emails`, and `activity_rank`.

**Sample Input (`google_gmail_emails`):**

| id | from_user | to_user | day |
| --- | --- | --- | --- |
| 1 | alice | bob | 1 |
| 2 | alice | carol | 2 |
| 3 | bob | alice | 2 |
| 4 | carol | alice | 3 |
| 5 | carol | bob | 3 |
| 6 | carol | dave | 4 |

**Expected Output:**

| from_user | total_emails | activity_rank |
| --- | --- | --- |
| carol | 3 | 1 |
| alice | 2 | 2 |
| bob | 1 | 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  from_user,
  COUNT(*) AS total_emails,
  ROW_NUMBER() OVER (ORDER BY COUNT(*) DESC, from_user ASC) AS activity_rank
FROM google_gmail_emails
GROUP BY from_user
ORDER BY activity_rank ASC;
```

**Explanation:** Aggregate email counts per sender and assign deterministic rank via ROW_NUMBER() OVER (ORDER BY COUNT(*) DESC, from_user ASC).

</details>

---
### 46. Finding Purchases
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `user_purchases`, return distinct `user_id`s who made two purchases on different dates within 7 days of each other (`1 <= diff_days <= 7`). Sort `user_id` ascending.

**Sample Input (`user_purchases`):**

| id | user_id | purchase_date | amount |
| --- | --- | --- | --- |
| 1 | 10 | 2026-05-01 | 40 |
| 2 | 10 | 2026-05-05 | 55 |
| 3 | 20 | 2026-05-01 | 30 |
| 4 | 20 | 2026-05-15 | 70 |
| 5 | 30 | 2026-05-02 | 25 |
| 6 | 30 | 2026-05-02 | 35 |

**Expected Output:**

| user_id |
| --- |
| 10 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH prev_calc AS (
  SELECT
    user_id,
    purchase_date,
    LAG(purchase_date) OVER (PARTITION BY user_id ORDER BY purchase_date ASC) AS prev_dt
  FROM user_purchases
)
SELECT DISTINCT user_id
FROM prev_calc
WHERE prev_dt IS NOT NULL
  AND julianday(purchase_date) - julianday(prev_dt) BETWEEN 1 AND 7
ORDER BY user_id ASC;
```

**Explanation:** Use LAG(purchase_date) per user and check BETWEEN 1 AND 7 to require strictly different dates within 7 days.

</details>

---
### 47. Meta/Facebook Accounts
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `fb_account_status` (`acc_id`, `date`, `status`), compute the share (`closed_ratio`, rounded to 2 decimal places) of accounts whose status was `'closed'` on `'2026-01-10'`.

**Sample Input (`fb_account_status`):**

| acc_id | date | status |
| --- | --- | --- |
| 1 | 2026-01-10 | open |
| 2 | 2026-01-10 | closed |
| 3 | 2026-01-10 | open |
| 4 | 2026-01-10 | closed |
| 5 | 2026-01-11 | closed |

**Expected Output:**

| closed_ratio |
| --- |
| 0.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(1.0 * SUM(CASE WHEN status = 'closed' THEN 1 ELSE 0 END) / COUNT(*), 2) AS closed_ratio
FROM fb_account_status
WHERE date = '2026-01-10';
```

**Explanation:** Filter to date '2026-01-10' and compute the ratio of closed accounts.

</details>

---
### 48. Number of Streets Per Zip Code
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `sf_restaurant_health_violations` (`business_id`, `business_postal_code`, `street_name`), count the number of unique normalized street names (`n_streets`, case-insensitive) per postal code (`business_postal_code`), excluding rows with `NULL` postal codes. Order by `n_streets` descending, `business_postal_code` ascending.

**Sample Input (`sf_restaurant_health_violations`):**

| business_id | business_postal_code | street_name |
| --- | --- | --- |
| 101 | 94103 | Market St |
| 102 | 94103 | Mission St |
| 103 | 94103 | market st |
| 104 | 94110 | Valencia St |
| 105 | 94110 | Mission St |
| 106 | 94110 | 24th St |

**Expected Output:**

| business_postal_code | n_streets |
| --- | --- |
| 94110 | 3 |
| 94103 | 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  business_postal_code,
  COUNT(DISTINCT LOWER(TRIM(street_name))) AS n_streets
FROM sf_restaurant_health_violations
WHERE business_postal_code IS NOT NULL
GROUP BY business_postal_code
ORDER BY n_streets DESC, business_postal_code ASC;
```

**Explanation:** Normalize street names with LOWER(TRIM(...)) and count distinct streets per postal code.

</details>

---
### 49. Ranking Most Active Guests
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `airbnb_contacts`, rank the most active guests by total `n_messages` exchanged using `DENSE_RANK()` (1 = highest). Output `ranking`, `id_guest`, and `sum_n_messages` ordered by `ranking` ascending, `id_guest` ascending.

**Sample Input (`airbnb_contacts`):**

| id_guest | id_host | n_messages |
| --- | --- | --- |
| g1 | h1 | 8 |
| g1 | h2 | 4 |
| g2 | h1 | 12 |
| g3 | h3 | 5 |
| g4 | h2 | 9 |

**Expected Output:**

| ranking | id_guest | sum_n_messages |
| --- | --- | --- |
| 1 | g1 | 12 |
| 1 | g2 | 12 |
| 2 | g4 | 9 |
| 3 | g3 | 5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  DENSE_RANK() OVER (ORDER BY SUM(n_messages) DESC) AS ranking,
  id_guest,
  SUM(n_messages) AS sum_n_messages
FROM airbnb_contacts
GROUP BY id_guest
ORDER BY ranking ASC, id_guest ASC;
```

**Explanation:** Group by id_guest, sum n_messages, and apply DENSE_RANK() OVER (ORDER BY SUM(n_messages) DESC).

</details>

---
### 50. Number Of Units Per Nationality
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `airbnb_hosts` and `airbnb_units`, find the number of distinct `'Apartment'` units owned by hosts strictly under age 30 for each `nationality`. Order by `apartment_count` descending.

**Table `airbnb_hosts`:**

| host_id | nationality | age |
| --- | --- | --- |
| 1 | USA | 26 |
| 2 | USA | 35 |
| 3 | UK | 28 |
| 4 | India | 25 |

**Table `airbnb_units`:**

| unit_id | host_id | unit_type |
| --- | --- | --- |
| u1 | 1 | Apartment |
| u2 | 1 | Apartment |
| u3 | 2 | Apartment |
| u4 | 3 | House |
| u5 | 4 | Apartment |

**Expected Output:**

| nationality | apartment_count |
| --- | --- |
| USA | 2 |
| India | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  h.nationality,
  COUNT(DISTINCT u.unit_id) AS apartment_count
FROM airbnb_hosts h
JOIN airbnb_units u ON h.host_id = u.host_id
WHERE h.age < 30 AND u.unit_type = 'Apartment'
GROUP BY h.nationality
ORDER BY apartment_count DESC;
```

**Explanation:** Join hosts and units, filter for age < 30 and Apartment unit_type, and count distinct unit_ids per nationality.

</details>

---
### 51. No Order Customers
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `customers_no_ord` and `orders_feb`, find customers (`first_name`, `last_name`) who placed NO orders between `'2026-02-01'` and `'2026-03-01'` inclusive. Order by `first_name` ascending.

**Table `customers_no_ord`:**

| id | first_name | last_name |
| --- | --- | --- |
| 1 | Aarav | Sharma |
| 2 | Maya | Lin |
| 3 | Liam | O'Connor |
| 4 | Zara | Khan |

**Table `orders_feb`:**

| id | cust_id | order_date | total_order_cost |
| --- | --- | --- | --- |
| 101 | 1 | 2026-02-14 | 120 |
| 102 | 3 | 2026-01-20 | 80 |
| 103 | 4 | 2026-02-28 | 210 |

**Expected Output:**

| first_name | last_name |
| --- | --- |
| Liam | O'Connor |
| Maya | Lin |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT c.first_name, c.last_name
FROM customers_no_ord c
WHERE NOT EXISTS (
  SELECT 1
  FROM orders_feb o
  WHERE o.cust_id = c.id
    AND o.order_date BETWEEN '2026-02-01' AND '2026-03-01'
)
ORDER BY c.first_name ASC;
```

**Explanation:** NOT EXISTS checks whether a customer has any order inside the Feb–Mar window; customers with orders only outside the window are properly retained.

</details>

---
### 52. Apple Product Counts
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `playbook_events` and `playbook_users`, count for each `language` the number of distinct Apple-device users (`n_apple_users`, devices in `('macbook pro', 'iphone 5s', 'ipad air')`) and total distinct users (`n_total_users`). Order by `n_total_users` descending.

**Table `playbook_events`:**

| user_id | occurred_at | event_type | device |
| --- | --- | --- | --- |
| 1 | 2026-05-01 | login | macbook pro |
| 2 | 2026-05-01 | login | windows desktop |
| 3 | 2026-05-02 | click | iphone 5s |
| 4 | 2026-05-02 | login | ipad air |

**Table `playbook_users`:**

| user_id | language |
| --- | --- |
| 1 | english |
| 2 | english |
| 3 | spanish |
| 4 | english |

**Expected Output:**

| language | n_apple_users | n_total_users |
| --- | --- | --- |
| english | 2 | 3 |
| spanish | 1 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  u.language,
  COUNT(DISTINCT CASE WHEN LOWER(e.device) IN ('macbook pro', 'iphone 5s', 'ipad air') THEN e.user_id END) AS n_apple_users,
  COUNT(DISTINCT e.user_id) AS n_total_users
FROM playbook_events e
JOIN playbook_users u ON e.user_id = u.user_id
GROUP BY u.language
ORDER BY n_total_users DESC;
```

**Explanation:** Join events to users and use COUNT(DISTINCT CASE WHEN ... END) to count unique Apple users alongside total users per language.

</details>

---
### 53. Spam Posts
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `facebook_posts` and `facebook_post_views`, calculate the percentage (`spam_share`, rounded to 2 decimal places) of viewed posts that contain the keyword `'spam'` in `post_keywords` for each `post_date`. Order by `post_date`.

**Table `facebook_posts`:**

| post_id | poster | post_text | post_keywords | post_date |
| --- | --- | --- | --- | --- |
| 1 | 10 | Win a free phone | [spam,promo] | 2026-01-01 |
| 2 | 11 | Morning SQL tip | [sql,data] | 2026-01-01 |
| 3 | 12 | Unviewed spam post | [spam] | 2026-01-01 |
| 4 | 13 | Click this spam link | [spam,ad] | 2026-01-02 |

**Table `facebook_post_views`:**

| post_id | viewer_id |
| --- | --- |
| 1 | 100 |
| 2 | 101 |
| 4 | 102 |

**Expected Output:**

| post_date | spam_share |
| --- | --- |
| 2026-01-01 | 50 |
| 2026-01-02 | 100 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  p.post_date,
  ROUND(100.0 * SUM(CASE WHEN LOWER(p.post_keywords) LIKE '%spam%' THEN 1 ELSE 0 END) / COUNT(*), 2) AS spam_share
FROM facebook_posts p
JOIN (SELECT DISTINCT post_id FROM facebook_post_views) v ON p.post_id = v.post_id
GROUP BY p.post_date
ORDER BY p.post_date ASC;
```

**Explanation:** Deduplicate viewed post_ids, INNER JOIN to facebook_posts so only viewed posts are counted, and calculate the % containing 'spam'.

</details>

---
### 54. Find the percentage of shipable orders
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `orders_ship` and `customers_ship`, calculate the percentage (`percent_shipable`, rounded to 2 decimal places) of orders whose customer has a known `address` (`address IS NOT NULL AND TRIM(address) <> ''`).

**Table `orders_ship`:**

| id | cust_id | order_date |
| --- | --- | --- |
| 1 | 1 | 2026-04-01 |
| 2 | 2 | 2026-04-02 |
| 3 | 3 | 2026-04-03 |
| 4 | 1 | 2026-04-04 |

**Table `customers_ship`:**

| id | first_name | address |
| --- | --- | --- |
| 1 | Mia | 42 Market St |
| 2 | Leo | NULL |
| 3 | Zoe | 99 Oak Ave |

**Expected Output:**

| percent_shipable |
| --- |
| 75 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(
    100.0 * SUM(CASE WHEN c.address IS NOT NULL AND TRIM(c.address) <> '' THEN 1 ELSE 0 END) / COUNT(*),
    2
  ) AS percent_shipable
FROM orders_ship o
JOIN customers_ship c ON o.cust_id = c.id;
```

**Explanation:** Join orders to customers and compute the share of orders with a non-empty customer address.

</details>

---
### 55. Matching Similar Hosts and Guests
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `airbnb_hosts_match` and `airbnb_guests`, find all `(host_id, guest_id)` pairs that share both the same `nationality` and `gender`. Order by `host_id` ascending, `guest_id` ascending.

**Table `airbnb_hosts_match`:**

| host_id | nationality | gender | age |
| --- | --- | --- | --- |
| 0 | USA | M | 28 |
| 1 | USA | F | 29 |
| 2 | China | F | 31 |

**Table `airbnb_guests`:**

| guest_id | nationality | gender | age |
| --- | --- | --- | --- |
| 10 | USA | M | 24 |
| 11 | China | F | 27 |
| 12 | India | M | 25 |

**Expected Output:**

| host_id | guest_id |
| --- | --- |
| 0 | 10 |
| 2 | 11 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT DISTINCT h.host_id, g.guest_id
FROM airbnb_hosts_match h
JOIN airbnb_guests g
  ON h.nationality = g.nationality
 AND h.gender = g.gender
ORDER BY h.host_id ASC, g.guest_id ASC;
```

**Explanation:** Inner join hosts and guests on both nationality and gender, using DISTINCT to avoid duplicate pairs.

</details>

---
### 56. Income By Title and Gender
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `sf_employee` and `sf_bonus`, calculate the average total compensation (`salary + total_bonus`, rounded to 2 decimals) per `employee_title` and `sex` (only include employees who received at least one bonus). Order by `employee_title`, `sex`.

**Table `sf_employee`:**

| id | employee_title | sex | salary |
| --- | --- | --- | --- |
| 1 | Manager | F | 200000 |
| 2 | Manager | M | 180000 |
| 3 | Sales | M | 90000 |
| 4 | Sales | M | 95000 |

**Table `sf_bonus`:**

| worker_ref_id | bonus |
| --- | --- |
| 1 | 5000 |
| 1 | 3000 |
| 3 | 4000 |
| 4 | 2000 |

**Expected Output:**

| employee_title | sex | avg_compensation |
| --- | --- | --- |
| Manager | F | 208000 |
| Sales | M | 95500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH bonus_totals AS (
  SELECT worker_ref_id, SUM(bonus) AS total_bonus
  FROM sf_bonus
  GROUP BY worker_ref_id
)
SELECT
  e.employee_title,
  e.sex,
  ROUND(AVG(e.salary + b.total_bonus), 2) AS avg_compensation
FROM sf_employee e
JOIN bonus_totals b ON e.id = b.worker_ref_id
GROUP BY e.employee_title, e.sex
ORDER BY e.employee_title ASC, e.sex ASC;
```

**Explanation:** Aggregate bonuses per worker_ref_id first so employees with multiple bonus rows don't get double-counted in AVG(salary).

</details>

---
### 57. Popularity of Hack
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `facebook_employees` and `facebook_hack_survey`, find the average `popularity` of the Hack programming language (`avg_popularity`, rounded to 2 decimal places) by office `location`. Order by `avg_popularity` descending.

**Table `facebook_employees`:**

| id | location | age | gender |
| --- | --- | --- | --- |
| 0 | India | 32 | M |
| 1 | India | 28 | F |
| 2 | USA | 35 | M |
| 3 | UK | 30 | F |

**Table `facebook_hack_survey`:**

| employee_id | popularity |
| --- | --- |
| 0 | 9 |
| 1 | 7 |
| 2 | 5 |
| 3 | 6 |

**Expected Output:**

| location | avg_popularity |
| --- | --- |
| India | 8 |
| UK | 6 |
| USA | 5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  e.location,
  ROUND(AVG(s.popularity), 2) AS avg_popularity
FROM facebook_employees e
JOIN facebook_hack_survey s ON e.id = s.employee_id
GROUP BY e.location
ORDER BY avg_popularity DESC;
```

**Explanation:** Join employees with survey responses and average popularity grouped by location.

</details>

---
### 58. Top Cool Votes
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `yelp_reviews`, find the `business_name` and `review_text` that received the highest number of `cool` votes.

**Sample Input (`yelp_reviews`):**

| business_name | review_id | review_text | cool |
| --- | --- | --- | --- |
| Ramen Shop | 1 | Amazing broth and handmade noodles! | 14 |
| Taco Bar | 2 | Best street tacos in town. | 22 |
| Coffee Lab | 3 | Smooth cold brew and fast Wi-Fi. | 9 |
| Pizza Oven | 4 | Crispy sourdough crust. | 22 |

**Expected Output:**

| business_name | review_text |
| --- | --- |
| Pizza Oven | Crispy sourdough crust. |
| Taco Bar | Best street tacos in town. |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT business_name, review_text
FROM yelp_reviews
WHERE cool = (SELECT MAX(cool) FROM yelp_reviews)
ORDER BY business_name ASC;
```

**Explanation:** Filter reviews where cool equals MAX(cool), keeping all tied top reviews.

</details>

---
### 59. Reviews of Categories
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `yelp_business_cats` (`business_id`, `name`, `category`, `review_count`), find the total number of reviews (`total_reviews`) for each `category`, ordered from highest to lowest.

**Sample Input (`yelp_business_cats`):**

| business_id | name | category | review_count |
| --- | --- | --- | --- |
| 1 | Bistro One | Restaurants | 120 |
| 2 | Bistro Two | Restaurants | 240 |
| 3 | Zen Spa | Beauty & Spas | 95 |
| 4 | Quick Fix | Auto Repair | 40 |
| 5 | Roast House | Coffee & Tea | 160 |

**Expected Output:**

| category | total_reviews |
| --- | --- |
| Restaurants | 360 |
| Coffee & Tea | 160 |
| Beauty & Spas | 95 |
| Auto Repair | 40 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  category,
  SUM(review_count) AS total_reviews
FROM yelp_business_cats
GROUP BY category
ORDER BY total_reviews DESC;
```

**Explanation:** Group businesses by category and sum their review_count, sorted descending.

</details>

---
### 60. Top Businesses With Most Reviews
**Difficulty:** Medium | **Topic:** Window Functions & Ranking | Company Pattern: **Salesforce**

**Problem:**
Given `yelp_top_businesses`, find the top 5 businesses with the most reviews (`name`, `review_count`). Order by `review_count` descending, then `name` ascending.

**Sample Input (`yelp_top_businesses`):**

| business_id | name | review_count | stars |
| --- | --- | --- | --- |
| b1 | Mon Ami Gabi | 7361 | 4 |
| b2 | Bacchanal Buffet | 7006 | 4 |
| b3 | Wicked Spoon | 5950 | 3.5 |
| b4 | Hash House A Go Go | 4774 | 4 |
| b5 | Gordon Ramsay Burger | 4500 | 4 |
| b6 | Lotus of Siam | 3900 | 4.5 |

**Expected Output:**

| name | review_count |
| --- | --- |
| Mon Ami Gabi | 7361 |
| Bacchanal Buffet | 7006 |
| Wicked Spoon | 5950 |
| Hash House A Go Go | 4774 |
| Gordon Ramsay Burger | 4500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT name, review_count
FROM yelp_top_businesses
ORDER BY review_count DESC, name ASC
LIMIT 5;
```

**Explanation:** Sort businesses by review_count DESC and return the top 5 rows with LIMIT 5.

</details>

---
### 61. Lyft Driver Wages
**Difficulty:** Easy | **Topic:** Window Functions & Ranking | Company Pattern: **Uber**

**Problem:**
Given `lyft_drivers`, find all drivers who earn a `yearly_salary` of `30000` or less OR `70000` or more. Return `index_id` and `yearly_salary` ordered by `index_id` ascending.

**Sample Input (`lyft_drivers`):**

| index_id | start_date | end_date | yearly_salary |
| --- | --- | --- | --- |
| 1 | 2024-01-10 | NULL | 28500 |
| 2 | 2024-03-15 | NULL | 52000 |
| 3 | 2023-07-01 | 2025-11-01 | 74000 |
| 4 | 2025-02-12 | NULL | 30000 |
| 5 | 2025-05-01 | NULL | 69999 |

**Expected Output:**

| index_id | yearly_salary |
| --- | --- |
| 1 | 28500 |
| 3 | 74000 |
| 4 | 30000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT index_id, yearly_salary
FROM lyft_drivers
WHERE yearly_salary <= 30000 OR yearly_salary >= 70000
ORDER BY index_id ASC;
```

**Explanation:** Filter drivers outside the (30000, 70000) range using <= 30000 OR >= 70000.

</details>

---
### 62. Artist Appearance Count
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `spotify_worldwide_daily_song_ranking`, count how many times each `artist` appears on the daily ranking list (`n_occurrences`). Order by `n_occurrences` descending, `artist` ascending.

**Sample Input (`spotify_worldwide_daily_song_ranking`):**

| id | position | trackname | artist | streams |
| --- | --- | --- | --- | --- |
| 1 | 1 | Blinding Lights | The Weeknd | 5200000 |
| 2 | 2 | Starboy | The Weeknd | 4100000 |
| 3 | 3 | Levitating | Dua Lipa | 3900000 |
| 4 | 4 | Save Your Tears | The Weeknd | 3500000 |
| 5 | 5 | As It Was | Harry Styles | 3400000 |

**Expected Output:**

| artist | n_occurrences |
| --- | --- |
| The Weeknd | 3 |
| Dua Lipa | 1 |
| Harry Styles | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  artist,
  COUNT(*) AS n_occurrences
FROM spotify_worldwide_daily_song_ranking
GROUP BY artist
ORDER BY n_occurrences DESC, artist ASC;
```

**Explanation:** Group rows by artist and count appearances, sorting descending by count.

</details>

---
### 63. Top Ranked Songs
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `spotify_top_songs`, find songs that ranked at #1 (`position = 1`) and how many times they appeared at #1 (`times_top1`). Order by `times_top1` descending, `trackname` ascending.

**Sample Input (`spotify_top_songs`):**

| id | position | trackname | artist |
| --- | --- | --- | --- |
| 1 | 1 | HUMBLE. | Kendrick Lamar |
| 2 | 1 | HUMBLE. | Kendrick Lamar |
| 3 | 1 | Shape of You | Ed Sheeran |
| 4 | 2 | Despacito | Luis Fonsi |

**Expected Output:**

| trackname | times_top1 |
| --- | --- |
| HUMBLE. | 2 |
| Shape of You | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  trackname,
  COUNT(*) AS times_top1
FROM spotify_top_songs
WHERE position = 1
GROUP BY trackname
ORDER BY times_top1 DESC, trackname ASC;
```

**Explanation:** Filter to position = 1, group by trackname, and count rows.

</details>

---
### 64. Largest Olympics
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `olympics_athletes_events`, find the Olympic `games` edition with the highest number of distinct participating athletes (`athletes_count`).

**Sample Input (`olympics_athletes_events`):**

| id | name | sex | age | games | team |
| --- | --- | --- | --- | --- | --- |
| 1 | A. J. | M | 24 | 2016 Summer | USA |
| 1 | A. J. | M | 24 | 2016 Summer | USA |
| 2 | B. K. | F | 22 | 2016 Summer | Canada |
| 3 | C. L. | M | 27 | 2016 Summer | India |
| 4 | D. M. | F | 21 | 2020 Summer | Japan |

**Expected Output:**

| games | athletes_count |
| --- | --- |
| 2016 Summer | 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  games,
  COUNT(DISTINCT id) AS athletes_count
FROM olympics_athletes_events
GROUP BY games
ORDER BY athletes_count DESC
LIMIT 1;
```

**Explanation:** Count DISTINCT athlete id per games edition (since an athlete can compete in multiple events) and take the top edition.

</details>

---
### 65. Order Details
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `customers_ord_det` and `orders_det_all`, find all orders placed by customers whose `first_name` is `'Jill'` or `'Eva'`. Return `first_name`, `order_date`, `order_details`, and `total_order_cost`, ordered by `cust_id` ascending.

**Table `customers_ord_det`:**

| id | first_name | city |
| --- | --- | --- |
| 3 | Jill | Seattle |
| 5 | Mark | Austin |
| 7 | Eva | Boston |

**Table `orders_det_all`:**

| id | cust_id | order_date | order_details | total_order_cost |
| --- | --- | --- | --- | --- |
| 1 | 3 | 2026-03-04 | Coat | 100 |
| 2 | 7 | 2026-04-19 | Shirt | 50 |
| 3 | 5 | 2026-04-20 | Hat | 30 |

**Expected Output:**

| first_name | order_date | order_details | total_order_cost |
| --- | --- | --- | --- |
| Jill | 2026-03-04 | Coat | 100 |
| Eva | 2026-04-19 | Shirt | 50 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT c.first_name, o.order_date, o.order_details, o.total_order_cost
FROM customers_ord_det c
JOIN orders_det_all o ON c.id = o.cust_id
WHERE c.first_name IN ('Jill', 'Eva')
ORDER BY o.cust_id ASC;
```

**Explanation:** Join customers and orders, filter WHERE c.first_name IN ('Jill', 'Eva'), and order by cust_id.

</details>

---
### 66. Highest Target Under Manager
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `salesforce_employees`, find the employee(s) reporting to `manager_id = 13` who achieved the highest `target`. Return `first_name` and `target`.

**Sample Input (`salesforce_employees`):**

| id | first_name | target | manager_id |
| --- | --- | --- | --- |
| 1 | Allen | 200 | 13 |
| 2 | Joe | 400 | 13 |
| 3 | Molly | 400 | 13 |
| 4 | Sam | 500 | 15 |

**Expected Output:**

| first_name | target |
| --- | --- |
| Joe | 400 |
| Molly | 400 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH mgr13 AS (
  SELECT
    first_name,
    target,
    DENSE_RANK() OVER (ORDER BY target DESC) AS rnk
  FROM salesforce_employees
  WHERE manager_id = 13
)
SELECT first_name, target
FROM mgr13
WHERE rnk = 1
ORDER BY first_name ASC;
```

**Explanation:** Filter to manager_id = 13 inside a CTE, rank by target DESC with DENSE_RANK(), and return rnk = 1.

</details>

---
### 67. Highest Salary In Department
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `emp_salary_dept`, find the employee(s) with the highest salary in each `department`. Output `department`, `first_name`, and `salary`, ordered by `department` ascending.

**Sample Input (`emp_salary_dept`):**

| id | first_name | department | salary |
| --- | --- | --- | --- |
| 1 | Max | Sales | 1300 |
| 2 | Kat | Sales | 2200 |
| 3 | Rich | Management | 250000 |
| 4 | Allen | Management | 150000 |
| 5 | Neha | Engineering | 190000 |

**Expected Output:**

| department | first_name | salary |
| --- | --- | --- |
| Engineering | Neha | 190000 |
| Management | Rich | 250000 |
| Sales | Kat | 2200 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked AS (
  SELECT
    department,
    first_name,
    salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
  FROM emp_salary_dept
)
SELECT department, first_name, salary
FROM ranked
WHERE rnk = 1
ORDER BY department ASC, first_name ASC;
```

**Explanation:** Partition by department and rank salaries descending; keep rnk = 1.

</details>

---
### 68. Employee and Manager Salaries
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `emp_mgr`, find all employees who earn strictly more than their direct manager. Output `first_name` and `salary` ordered by `first_name`.

**Sample Input (`emp_mgr`):**

| id | first_name | salary | manager_id |
| --- | --- | --- | --- |
| 1 | Rich | 250000 | NULL |
| 2 | Allen | 150000 | 1 |
| 3 | Max | 280000 | 1 |
| 4 | Lina | 170000 | 2 |

**Expected Output:**

| first_name | salary |
| --- | --- |
| Lina | 170000 |
| Max | 280000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT e.first_name, e.salary
FROM emp_mgr e
JOIN emp_mgr m ON e.manager_id = m.id
WHERE e.salary > m.salary
ORDER BY e.first_name ASC;
```

**Explanation:** Self-join emp_mgr on e.manager_id = m.id and filter e.salary > m.salary.

</details>

---
### 69. Titanic Survivors and Non-Survivors
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given the `titanic` passenger manifest (`passengerid`, `survived`, `pclass`, `name`), count the number of survivors and non-survivors across passenger classes (`first_class`, `second_class`, `third_class`) grouped by `survived` (`0` or `1`). Order by `survived`.

**Sample Input (`titanic`):**

| passengerid | survived | pclass | name |
| --- | --- | --- | --- |
| 1 | 0 | 3 | Braund, Mr. Owen |
| 2 | 1 | 1 | Cumings, Mrs. John |
| 3 | 1 | 3 | Heikkinen, Miss. Laina |
| 4 | 1 | 1 | Futrelle, Mrs. Jacques |
| 5 | 0 | 2 | Fynney, Mr. Joseph |
| 6 | 1 | 2 | Beesley, Mr. Lawrence |

**Expected Output:**

| survived | first_class | second_class | third_class |
| --- | --- | --- | --- |
| 0 | 0 | 1 | 1 |
| 1 | 2 | 1 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  survived,
  SUM(CASE WHEN pclass = 1 THEN 1 ELSE 0 END) AS first_class,
  SUM(CASE WHEN pclass = 2 THEN 1 ELSE 0 END) AS second_class,
  SUM(CASE WHEN pclass = 3 THEN 1 ELSE 0 END) AS third_class
FROM titanic
GROUP BY survived
ORDER BY survived ASC;
```

**Explanation:** Pivot passenger class counts into columns using conditional SUM(CASE WHEN pclass = ...) grouped by survived.

</details>

---
### 70. Workers by Department Since April
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `workers_april`, count the number of workers (`num_workers`) in each `department` who joined on or after `'2026-04-01'`. Order by `num_workers` descending.

**Sample Input (`workers_april`):**

| worker_id | first_name | joining_date | department |
| --- | --- | --- | --- |
| 1 | Monika | 2026-02-20 | HR |
| 2 | Niharika | 2026-06-11 | Admin |
| 3 | Vishal | 2026-04-15 | HR |
| 4 | Amitabh | 2026-04-20 | Admin |
| 5 | Vivek | 2026-06-11 | Admin |

**Expected Output:**

| department | num_workers |
| --- | --- |
| Admin | 3 |
| HR | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  department,
  COUNT(worker_id) AS num_workers
FROM workers_april
WHERE joining_date >= '2026-04-01'
GROUP BY department
ORDER BY num_workers DESC;
```

**Explanation:** Filter joining_date >= '2026-04-01' and count workers grouped by department.

</details>

---
### 71. April Admin Employees
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `workers_admin`, find the total number of workers (`n_admins`) belonging to the `'Admin'` department who joined in April 2026 or later (`joining_date >= '2026-04-01'`).

**Sample Input (`workers_admin`):**

| worker_id | first_name | joining_date | department |
| --- | --- | --- | --- |
| 1 | Monika | 2026-02-20 | Admin |
| 2 | Niharika | 2026-06-11 | Admin |
| 3 | Amitabh | 2026-04-20 | Admin |
| 4 | Vishal | 2026-05-01 | HR |

**Expected Output:**

| n_admins |
| --- |
| 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT COUNT(*) AS n_admins
FROM workers_admin
WHERE department = 'Admin'
  AND joining_date >= '2026-04-01';
```

**Explanation:** Apply both department = 'Admin' and joining_date >= '2026-04-01' filters and count matching rows.

</details>

---
### 72. Count Occurrences Of Words In Drafts
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `google_file_store` containing text drafts (`filename`, `contents`), write a Recursive CTE query to tokenize words (case-insensitive, stripping `.` and `,`) and count how many times each `word` appears across all drafts (`nentry`). Order by `nentry` descending, `word` ascending.

**Sample Input (`google_file_store`):**

| filename | contents |
| --- | --- |
| draft1.txt | The stock exchange predicts a bull market. |
| draft2.txt | The market and the exchange remain strong. |

**Expected Output:**

| word | nentry |
| --- | --- |
| the | 3 |
| exchange | 2 |
| market | 2 |
| a | 1 |
| and | 1 |
| bull | 1 |
| predicts | 1 |
| remain | 1 |
| stock | 1 |
| strong | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH RECURSIVE split_words(word, rest) AS (
  SELECT
    '',
    LOWER(REPLACE(REPLACE(contents, '.', ''), ',', '')) || ' '
  FROM google_file_store
  UNION ALL
  SELECT
    SUBSTR(rest, 1, INSTR(rest, ' ') - 1),
    SUBSTR(rest, INSTR(rest, ' ') + 1)
  FROM split_words
  WHERE INSTR(rest, ' ') > 0
)
SELECT word, COUNT(*) AS nentry
FROM split_words
WHERE word <> ''
GROUP BY word
ORDER BY nentry DESC, word ASC;
```

**Explanation:** Normalize punctuation and append a trailing space, then recursively peel off each space-delimited token using SUBSTR and INSTR.

</details>

---
### 73. Customer Revenue In March
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `orders_march`, calculate the total revenue (`total_revenue`) generated by each `cust_id` during March 2026 (`'2026-03'`). Sort by `total_revenue` descending.

**Sample Input (`orders_march`):**

| id | cust_id | order_date | total_order_cost |
| --- | --- | --- | --- |
| 1 | 3 | 2026-03-04 | 100 |
| 2 | 3 | 2026-03-19 | 150 |
| 3 | 7 | 2026-03-10 | 200 |
| 4 | 7 | 2026-04-01 | 300 |
| 5 | 9 | 2026-03-22 | 80 |

**Expected Output:**

| cust_id | total_revenue |
| --- | --- |
| 3 | 250 |
| 7 | 200 |
| 9 | 80 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  cust_id,
  SUM(total_order_cost) AS total_revenue
FROM orders_march
WHERE strftime('%Y-%m', order_date) = '2026-03'
GROUP BY cust_id
ORDER BY total_revenue DESC;
```

**Explanation:** Filter to March 2026 via strftime('%Y-%m', order_date) = '2026-03' and sum total_order_cost by cust_id.

</details>

---
### 74. Processed Ticket Rate By Type
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `facebook_complaints` (`complaint_id`, `type`, `processed` where `1` = processed and `0` = unprocessed), calculate the processed rate (`processed_rate`, rounded to 2 decimal places) for each complaint `type`. Order by `type` ascending.

**Sample Input (`facebook_complaints`):**

| complaint_id | type | processed |
| --- | --- | --- |
| 1 | 0 | 1 |
| 2 | 0 | 1 |
| 3 | 0 | 0 |
| 4 | 1 | 1 |
| 5 | 1 | 0 |

**Expected Output:**

| type | processed_rate |
| --- | --- |
| 0 | 0.67 |
| 1 | 0.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  type,
  ROUND(1.0 * SUM(processed) / COUNT(*), 2) AS processed_rate
FROM facebook_complaints
GROUP BY type
ORDER BY type ASC;
```

**Explanation:** Because processed is 0/1, SUM(processed) / COUNT(*) directly computes the processed proportion per type.

</details>

---
### 75. Number of violations
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `sf_restaurant_inspections`, count how many health violations (`n_inspections`) occurred at `'Roxanne Cafe'` for each `inspection_year` (where `violation_id IS NOT NULL`). Order by `inspection_year` ascending.

**Sample Input (`sf_restaurant_inspections`):**

| business_name | inspection_date | violation_id |
| --- | --- | --- |
| Roxanne Cafe | 2024-06-10 | v-101 |
| Roxanne Cafe | 2024-09-12 | v-102 |
| Roxanne Cafe | 2025-03-04 | NULL |
| Roxanne Cafe | 2026-01-20 | v-201 |
| Other Diner | 2026-01-22 | v-301 |

**Expected Output:**

| inspection_year | n_inspections |
| --- | --- |
| 2024 | 2 |
| 2026 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  CAST(strftime('%Y', inspection_date) AS INTEGER) AS inspection_year,
  COUNT(violation_id) AS n_inspections
FROM sf_restaurant_inspections
WHERE business_name = 'Roxanne Cafe'
  AND violation_id IS NOT NULL
GROUP BY inspection_year
ORDER BY inspection_year ASC;
```

**Explanation:** Filter to Roxanne Cafe and non-null violation_ids, extract year with strftime('%Y', ...), and count.

</details>

---
### 76. Churro Activity Date
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `los_angeles_restaurant_health_inspections`, find the `activity_date` and `pe_description` of inspections for `'STREET CHURROS'` where `score < 95`. Order by `activity_date`.

**Sample Input (`los_angeles_restaurant_health_inspections`):**

| facility_name | activity_date | pe_description | score |
| --- | --- | --- | --- |
| STREET CHURROS | 2025-12-29 | RESTAURANT (0-30) SEATS MODERATE RISK | 94 |
| STREET CHURROS | 2026-03-14 | RESTAURANT (0-30) SEATS LOW RISK | 97 |
| TACO CART | 2026-01-05 | FOOD CART LOW RISK | 90 |

**Expected Output:**

| activity_date | pe_description |
| --- | --- |
| 2025-12-29 | RESTAURANT (0-30) SEATS MODERATE RISK |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT activity_date, pe_description
FROM los_angeles_restaurant_health_inspections
WHERE facility_name = 'STREET CHURROS'
  AND score < 95
ORDER BY activity_date ASC;
```

**Explanation:** Filter directly on facility_name = 'STREET CHURROS' and score < 95.

</details>

---
### 77. Most Profitable Financial Company
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `forbes_global_2010_2014`, find the single most profitable company in the `'Financials'` sector (`company`, `continent`, `profits`).

**Sample Input (`forbes_global_2010_2014`):**

| company | sector | profits | continent |
| --- | --- | --- | --- |
| ICBC | Financials | 42.7 | Asia |
| JPMorgan Chase | Financials | 17.9 | North America |
| Berkshire Hathaway | Financials | 19.5 | North America |
| Apple | Information Technology | 37 | North America |

**Expected Output:**

| company | continent | profits |
| --- | --- | --- |
| ICBC | Asia | 42.7 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT company, continent, profits
FROM forbes_global_2010_2014
WHERE sector = 'Financials'
ORDER BY profits DESC
LIMIT 1;
```

**Explanation:** Filter to sector = 'Financials', sort by profits DESC, and select the top row.

</details>

---
### 78. MacBookPro User Event Count
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `playbook_mac_events`, count the number of occurrences (`event_count`) of each `event_name` performed by `'macbook pro'` users. Order by `event_count` descending, `event_name` ascending.

**Sample Input (`playbook_mac_events`):**

| user_id | event_name | device |
| --- | --- | --- |
| 1 | home_page | macbook pro |
| 2 | login | macbook pro |
| 3 | home_page | macbook pro |
| 4 | like_message | iphone 5s |
| 5 | view_inbox | macbook pro |

**Expected Output:**

| event_name | event_count |
| --- | --- |
| home_page | 2 |
| login | 1 |
| view_inbox | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  event_name,
  COUNT(*) AS event_count
FROM playbook_mac_events
WHERE LOWER(device) = 'macbook pro'
GROUP BY event_name
ORDER BY event_count DESC, event_name ASC;
```

**Explanation:** Filter device = 'macbook pro', group by event_name, and order by frequency descending.

</details>

---
### 79. Top 10 Songs 2010
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `billboard_top_100_year_end`, list the distinct songs (`year_rank`, `group_name`, `song_name`) that ranked in the top 10 (`year_rank BETWEEN 1 AND 10`) in `year = 2010`. Order by `year_rank` ascending.

**Sample Input (`billboard_top_100_year_end`):**

| year | year_rank | group_name | song_name |
| --- | --- | --- | --- |
| 2010 | 1 | Kesha | TiK ToK |
| 2010 | 2 | Lady Antebellum | Need You Now |
| 2010 | 2 | Lady Antebellum | Need You Now |
| 2010 | 15 | Eminem | Not Afraid |
| 2011 | 1 | Adele | Rolling in the Deep |

**Expected Output:**

| year_rank | group_name | song_name |
| --- | --- | --- |
| 1 | Kesha | TiK ToK |
| 2 | Lady Antebellum | Need You Now |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT DISTINCT year_rank, group_name, song_name
FROM billboard_top_100_year_end
WHERE year = 2010
  AND year_rank BETWEEN 1 AND 10
ORDER BY year_rank ASC;
```

**Explanation:** Filter to year = 2010 and ranks 1..10, using DISTINCT to remove duplicate artist-feature entries.

</details>

---
### 80. Host Popularity Rental Prices
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `airbnb_host_searches`, bucket listings into `host_popularity` (`'New'` for 0 reviews, `'Rising'` for 1–5, `'Trending Up'` for 6–15, `'Popular'` for 16–40, `'Hot'` for >40) and return `host_popularity`, `min_price`, `avg_price` (rounded to 2 decimals), and `max_price`. Order by `min_price` ascending.

**Sample Input (`airbnb_host_searches`):**

| id | price | number_of_reviews |
| --- | --- | --- |
| 1 | 120 | 0 |
| 2 | 180 | 3 |
| 3 | 140 | 10 |
| 4 | 210 | 25 |
| 5 | 250 | 55 |
| 6 | 160 | 4 |

**Expected Output:**

| host_popularity | min_price | avg_price | max_price |
| --- | --- | --- | --- |
| New | 120 | 120 | 120 |
| Trending Up | 140 | 140 | 140 |
| Rising | 160 | 170 | 180 |
| Popular | 210 | 210 | 210 |
| Hot | 250 | 250 | 250 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH tagged AS (
  SELECT
    price,
    CASE
      WHEN number_of_reviews = 0 THEN 'New'
      WHEN number_of_reviews <= 5 THEN 'Rising'
      WHEN number_of_reviews <= 15 THEN 'Trending Up'
      WHEN number_of_reviews <= 40 THEN 'Popular'
      ELSE 'Hot'
    END AS host_popularity
  FROM airbnb_host_searches
)
SELECT
  host_popularity,
  MIN(price) AS min_price,
  ROUND(AVG(price), 2) AS avg_price,
  MAX(price) AS max_price
FROM tagged
GROUP BY host_popularity
ORDER BY min_price ASC;
```

**Explanation:** Classify each listing into its popularity tier with CASE WHEN, then compute MIN, AVG, and MAX price per tier.

</details>

---
### 81. Find Students At Median Writing
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `sat_scores`, find all `student_id`s whose `sat_writing` score equals the median `sat_writing` score across all students. Order by `student_id` ascending.

**Sample Input (`sat_scores`):**

| student_id | sat_writing |
| --- | --- |
| 101 | 520 |
| 102 | 610 |
| 103 | 610 |
| 104 | 680 |
| 105 | 740 |

**Expected Output:**

| student_id |
| --- |
| 102 |
| 103 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ordered AS (
  SELECT
    student_id,
    sat_writing,
    ROW_NUMBER() OVER (ORDER BY sat_writing ASC) AS rn,
    COUNT(*) OVER () AS total_n
  FROM sat_scores
),
median_val AS (
  SELECT AVG(sat_writing) AS med
  FROM ordered
  WHERE rn IN ((total_n + 1) / 2, (total_n + 2) / 2)
)
SELECT student_id
FROM sat_scores
WHERE sat_writing = (SELECT med FROM median_val)
ORDER BY student_id ASC;
```

**Explanation:** Compute the exact median using ROW_NUMBER() and COUNT(*) OVER () — averaging the 1 or 2 middle ranks — then match students with that score.

</details>

---
### 82. User with Most Approved Flags
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `user_flags` and `flag_review`, find the user(s) (`username`) whose flags resulted in the most distinct `'APPROVED'` videos (`reviewed_by_yt = 1 AND reviewed_outcome = 'APPROVED'`). Order by `username` ascending.

**Table `user_flags`:**

| user_firstname | user_lastname | video_id | flag_id |
| --- | --- | --- | --- |
| Mark | May | vid1 | f1 |
| Mark | May | vid2 | f2 |
| Richard | Hasson | vid1 | f3 |
| Pauline | Wilks | vid3 | f4 |

**Table `flag_review`:**

| flag_id | reviewed_by_yt | reviewed_outcome |
| --- | --- | --- |
| f1 | 1 | APPROVED |
| f2 | 1 | APPROVED |
| f3 | 1 | REMOVED |
| f4 | 1 | APPROVED |

**Expected Output:**

| username |
| --- |
| Mark May |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH ranked AS (
  SELECT
    uf.user_firstname || ' ' || uf.user_lastname AS username,
    COUNT(DISTINCT uf.video_id) AS approved_videos,
    DENSE_RANK() OVER (ORDER BY COUNT(DISTINCT uf.video_id) DESC) AS rnk
  FROM user_flags uf
  JOIN flag_review fr ON uf.flag_id = fr.flag_id
  WHERE fr.reviewed_by_yt = 1 AND fr.reviewed_outcome = 'APPROVED'
  GROUP BY uf.user_firstname, uf.user_lastname
)
SELECT username
FROM ranked
WHERE rnk = 1
ORDER BY username ASC;
```

**Explanation:** Join user_flags with flag_review, filter to approved YouTube reviews, count distinct video_ids per user, and keep DENSE_RANK() = 1.

</details>

---
### 83. Flags per Video
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `yt_user_flags`, count how many distinct users (`num_unique_users`, by full name) flagged each `video_id` where `flag_id IS NOT NULL`. Order by `video_id` ascending.

**Sample Input (`yt_user_flags`):**

| user_firstname | user_lastname | video_id | flag_id |
| --- | --- | --- | --- |
| Mark | May | 5qap5aO4i9A | f10 |
| Mark | May | 5qap5aO4i9A | f11 |
| Richard | Hasson | 5qap5aO4i9A | f12 |
| Pauline | Wilks | y6120QOlsfU | NULL |
| Emma | Stone | y6120QOlsfU | f13 |

**Expected Output:**

| video_id | num_unique_users |
| --- | --- |
| 5qap5aO4i9A | 2 |
| y6120QOlsfU | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  video_id,
  COUNT(DISTINCT COALESCE(user_firstname, '') || ' ' || COALESCE(user_lastname, '')) AS num_unique_users
FROM yt_user_flags
WHERE flag_id IS NOT NULL
GROUP BY video_id
ORDER BY video_id ASC;
```

**Explanation:** Filter out unflagged rows (flag_id IS NOT NULL) and count distinct concatenated user names per video_id.

</details>

---
### 84. Election Results
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
In an election tracked in `voting_results`, each voter may vote for one or more candidates, splitting their single `1.0` vote equally among the candidates they picked (ignore blank `candidate IS NULL` rows). Return the winning `candidate` and `total_votes` (rounded to 2 decimals).

**Sample Input (`voting_results`):**

| voter | candidate |
| --- | --- |
| Kathy | Christine |
| Kathy | Ryan |
| Anthony | Christine |
| Evelyn | Ryan |
| Evelyn | Paul |
| David | NULL |

**Expected Output:**

| candidate | total_votes |
| --- | --- |
| Christine | 1.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH voter_weights AS (
  SELECT
    voter,
    candidate,
    1.0 / COUNT(*) OVER (PARTITION BY voter) AS vote_weight
  FROM voting_results
  WHERE candidate IS NOT NULL
)
SELECT
  candidate,
  ROUND(SUM(vote_weight), 2) AS total_votes
FROM voter_weights
GROUP BY candidate
ORDER BY total_votes DESC
LIMIT 1;
```

**Explanation:** Exclude NULL votes, compute each voter's fractional weight 1.0 / COUNT(*) OVER (PARTITION BY voter), and sum weights per candidate.

</details>

---
### 85. Premium Accounts
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `premium_accounts_by_day` (`account_id`, `entry_date`, `final_price`), for each `entry_date`, count how many accounts were actively paying (`final_price > 0`, `premium_paid_accounts`) and how many of those same accounts were STILL actively paying exactly 7 days later (`premium_paid_accounts_after_7d`). Order by `entry_date` ascending.

**Sample Input (`premium_accounts_by_day`):**

| account_id | entry_date | final_price |
| --- | --- | --- |
| A1 | 2026-02-07 | 50 |
| A2 | 2026-02-07 | 80 |
| A3 | 2026-02-07 | 0 |
| A1 | 2026-02-14 | 50 |
| A2 | 2026-02-14 | 0 |
| A1 | 2026-02-21 | 50 |

**Expected Output:**

| entry_date | premium_paid_accounts | premium_paid_accounts_after_7d |
| --- | --- | --- |
| 2026-02-07 | 2 | 1 |
| 2026-02-14 | 1 | 1 |
| 2026-02-21 | 1 | 0 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  a.entry_date,
  COUNT(DISTINCT a.account_id) AS premium_paid_accounts,
  COUNT(DISTINCT b.account_id) AS premium_paid_accounts_after_7d
FROM premium_accounts_by_day a
LEFT JOIN premium_accounts_by_day b
  ON a.account_id = b.account_id
 AND b.entry_date = DATE(a.entry_date, '+7 days')
 AND b.final_price > 0
WHERE a.final_price > 0
GROUP BY a.entry_date
ORDER BY a.entry_date ASC;
```

**Explanation:** Self-join paid rows on day d with paid rows on day d + 7 days using LEFT JOIN, then count both cohorts per entry_date.

</details>

---
### 86. Number of Shipments Per Month
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `amazon_shipment`, count the number of unique shipments (`count_shipments`) per `year_month` (`YYYY-MM`). A shipment is uniquely identified by `(shipment_id, sub_id)`. Order by `year_month` ascending.

**Sample Input (`amazon_shipment`):**

| shipment_id | sub_id | weight | shipment_date |
| --- | --- | --- | --- |
| 101 | 1 | 10 | 2026-08-30 |
| 101 | 2 | 15 | 2026-08-30 |
| 102 | 1 | 20 | 2026-09-01 |
| 101 | 1 | 10 | 2026-08-30 |
| 103 | 1 | 12 | 2026-09-10 |

**Expected Output:**

| year_month | count_shipments |
| --- | --- |
| 2026-08 | 2 |
| 2026-09 | 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  strftime('%Y-%m', shipment_date) AS year_month,
  COUNT(DISTINCT shipment_id || '-' || sub_id) AS count_shipments
FROM amazon_shipment
GROUP BY year_month
ORDER BY year_month ASC;
```

**Explanation:** Format shipment_date as YYYY-MM and count distinct composite keys (shipment_id || '-' || sub_id).

</details>

---
### 87. Unique Users Per Client Per Month
**Difficulty:** Easy | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Google**

**Problem:**
Given `fact_events`, find the number of unique users (`users_num`) per `client_id` and calendar `month` (numeric 1–12). Order by `client_id` ascending, `month` ascending.

**Sample Input (`fact_events`):**

| id | time_id | user_id | client_id | event_type |
| --- | --- | --- | --- | --- |
| 1 | 2026-02-28 | u1 | desktop | video call |
| 2 | 2026-02-28 | u1 | desktop | audio call |
| 3 | 2026-02-28 | u2 | mobile | video call |
| 4 | 2026-03-05 | u3 | desktop | login |
| 5 | 2026-03-08 | u1 | mobile | login |

**Expected Output:**

| client_id | month | users_num |
| --- | --- | --- |
| desktop | 2 | 1 |
| desktop | 3 | 1 |
| mobile | 2 | 1 |
| mobile | 3 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  client_id,
  CAST(strftime('%m', time_id) AS INTEGER) AS month,
  COUNT(DISTINCT user_id) AS users_num
FROM fact_events
GROUP BY client_id, month
ORDER BY client_id ASC, month ASC;
```

**Explanation:** Extract the integer month from time_id and count DISTINCT user_ids per (client_id, month).

</details>

---
### 88. Share of Active Users
**Difficulty:** Medium | **Topic:** Advanced Joins & Recursive CTEs | Company Pattern: **Meta**

**Problem:**
Given `fb_active_users` (`user_id`, `name`, `status`, `country`), calculate the share (`active_users_share`, rounded to 2 decimal places) of users in `'USA'` whose `status` is `'open'`.

**Sample Input (`fb_active_users`):**

| user_id | name | status | country |
| --- | --- | --- | --- |
| 33 | Amanda Leon | open | USA |
| 27 | Jessica Farrell | open | USA |
| 18 | Wanda Ramirez | closed | USA |
| 50 | Samuel Miller | open | USA |
| 41 | Lukas Weber | open | Germany |

**Expected Output:**

| active_users_share |
| --- |
| 0.75 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(
    1.0 * SUM(CASE WHEN status = 'open' THEN 1 ELSE 0 END) / COUNT(*),
    2
  ) AS active_users_share
FROM fb_active_users
WHERE country = 'USA';
```

**Explanation:** Restrict rows to country = 'USA' and divide open users by total US users.

</details>

---
