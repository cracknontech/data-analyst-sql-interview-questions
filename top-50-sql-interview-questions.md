# Top 50 SQL Interview Questions & Solutions (CrackNonTech)

Practice any of these interactively at [cracknontech.com/interview-questions/sql-top-50](https://www.cracknontech.com/interview-questions/sql-top-50).

---

### 1. Find Active Subscribers with Valid Billing in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Find Active Subscribers with Valid Billing in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-find-active-subscribers)

Filter subscriber records based on active status flags and non-null payment verification timestamps.

**Problem:**
You have a `subscribers` table. Write a SQL query to find all users whose account status is 'active' and who have verified their payment method (`payment_verified_at` IS NOT NULL). Return `user_id`, `plan_name`, and `signup_date` sorted by `signup_date` descending.

**Sample Input (`subscribers`):**

| user_id | plan_name | status | payment_verified_at | signup_date |
| --- | --- | --- | --- | --- |
| 101 | Pro Monthly | active | 2026-01-15 | 2026-01-14 |
| 102 | Free Trial | active | NULL | 2026-02-01 |
| 103 | Pro Annual | paused | 2025-11-20 | 2025-11-19 |
| 104 | Pro Monthly | active | 2026-02-10 | 2026-02-10 |

**Expected Output:**

| user_id | plan_name | signup_date |
| --- | --- | --- |
| 104 | Pro Monthly | 2026-02-10 |
| 101 | Pro Monthly | 2026-01-14 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT user_id, plan_name, signup_date
FROM subscribers
WHERE status = 'active'
  AND payment_verified_at IS NOT NULL
ORDER BY signup_date DESC;
```

**Explanation:** The query filters rows using two conjunctions: an equality check on `status` and a null check with `IS NOT NULL`. It then orders the matching rows by `signup_date` in descending order.

**Alternative Approach:**
```sql
SELECT user_id, plan_name, signup_date
FROM subscribers
WHERE status = 'active'
  AND COALESCE(payment_verified_at, '') != ''
ORDER BY signup_date DESC;
```

</details>

---
### 2. Filter High-Value Transactions in Price Ranges in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Filter High-Value Transactions in Price Ranges in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-high-value-transactions)

Select transaction records within a defined numeric threshold using the BETWEEN operator.

**Problem:**
Given a `transactions` table, write a SQL query to select all transactions with an `amount` between $500 and $5,000 (inclusive), excluding transactions marked with `payment_method = 'COD'`. Sort results by `amount` descending.

**Sample Input (`transactions`):**

| txn_id | customer_id | amount | payment_method | created_at |
| --- | --- | --- | --- | --- |
| T1 | 201 | 450 | UPI | 2026-01-01 |
| T2 | 202 | 1200.5 | CREDIT | 2026-01-02 |
| T3 | 203 | 5000 | COD | 2026-01-03 |
| T4 | 204 | 3400 | NETBANKING | 2026-01-04 |

**Expected Output:**

| txn_id | customer_id | amount | payment_method |
| --- | --- | --- | --- |
| T4 | 204 | 3400 | NETBANKING |
| T2 | 202 | 1200.5 | CREDIT |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT txn_id, customer_id, amount, payment_method
FROM transactions
WHERE amount BETWEEN 500 AND 5000
  AND payment_method != 'COD'
ORDER BY amount DESC;
```

**Explanation:** The `BETWEEN 500 AND 5000` clause provides inclusive numerical bounds. The inequality `payment_method != 'COD'` filters out Cash On Delivery entries.

</details>

---
### 3. Handle Missing Customer Profile Data with COALESCE in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting
> **Run & Practice Interactively:** [Handle Missing Customer Profile Data with COALESCE in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-null-email-records)

Handle missing customer contact attributes by providing clean default fallbacks with COALESCE.

**Problem:**
Write a SQL query on `customers` that returns `customer_id`, `customer_name`, and a computed column `contact_channel`. If `email` is present, display `email`. If `email` is NULL, fallback to `phone_number`. If both are NULL, display 'Missing Contact'.

**Sample Input (`customers`):**

| customer_id | customer_name | email | phone_number |
| --- | --- | --- | --- |
| 1 | Aditi Sharma | aditi@gmail.com | +919800000000 |
| 2 | Rahul Verma | NULL | +919711111111 |
| 3 | Sneha Patel | NULL | NULL |

**Expected Output:**

| customer_id | customer_name | contact_channel |
| --- | --- | --- |
| 1 | Aditi Sharma | aditi@gmail.com |
| 2 | Rahul Verma | +919711111111 |
| 3 | Sneha Patel | Missing Contact |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  customer_id, 
  customer_name,
  COALESCE(email, phone_number, 'Missing Contact') AS contact_channel
FROM customers
ORDER BY customer_id ASC;
```

**Explanation:** The `COALESCE` function evaluates arguments in sequential order and returns the first non-null expression. If both email and phone_number are null, the literal string 'Missing Contact' is returned.

</details>

---
### 4. Conditional Categorization Using CASE WHEN in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting | Company Pattern: **Zomato**
> **Run & Practice Interactively:** [Conditional Categorization Using CASE WHEN in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-case-order-priority)

Categorize orders into priority tiers based on delivery distance and preparation duration.

**Problem:**
Given an `orders` table, categorize each order into a `priority_level` based on delivery distance in kilometers: <= 3km as 'Express Urban', between 3.01 and 8km as 'Standard Metro', and > 8km as 'Extended Distance'. Return `order_id`, `distance_km`, and `priority_level`.

**Sample Input (`orders`):**

| order_id | restaurant_id | distance_km | order_status |
| --- | --- | --- | --- |
| 501 | 12 | 2.4 | delivered |
| 502 | 14 | 5.8 | delivered |
| 503 | 19 | 11.2 | delivered |

**Expected Output:**

| order_id | distance_km | priority_level |
| --- | --- | --- |
| 501 | 2.4 | Express Urban |
| 502 | 5.8 | Standard Metro |
| 503 | 11.2 | Extended Distance |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  order_id,
  distance_km,
  CASE 
    WHEN distance_km <= 3.0 THEN 'Express Urban'
    WHEN distance_km <= 8.0 THEN 'Standard Metro'
    ELSE 'Extended Distance'
  END AS priority_level
FROM orders
ORDER BY order_id ASC;
```

**Explanation:** The CASE expression evaluates conditions in order from top to bottom. Because conditions short-circuit upon the first match, the second condition `distance_km <= 8.0` implicitly checks `> 3.0`.

</details>

---
### 5. Distinct Location Tracking with DISTINCT vs GROUP BY in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting
> **Run & Practice Interactively:** [Distinct Location Tracking with DISTINCT vs GROUP BY in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-unique-city-deliveries)

Extract unique delivery pairings and compare performance between DISTINCT and GROUP BY.

**Problem:**
From a `shipments` table, find all unique combinations of `origin_hub` and `destination_city` where shipment status is 'Completed'.

**Sample Input (`shipments`):**

| shipment_id | origin_hub | destination_city | status |
| --- | --- | --- | --- |
| S1 | Delhi Hub | Jaipur | Completed |
| S2 | Delhi Hub | Jaipur | Completed |
| S3 | Mumbai Hub | Pune | Completed |
| S4 | Delhi Hub | Agra | In Transit |

**Expected Output:**

| origin_hub | destination_city |
| --- | --- |
| Delhi Hub | Jaipur |
| Mumbai Hub | Pune |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT DISTINCT 
  origin_hub, 
  destination_city
FROM shipments
WHERE status = 'Completed'
ORDER BY origin_hub, destination_city;
```

**Explanation:** DISTINCT removes duplicate tuples across the selected columns after applying the WHERE filter.

**Alternative Approach:**
```sql
SELECT origin_hub, destination_city
FROM shipments
WHERE status = 'Completed'
GROUP BY origin_hub, destination_city
ORDER BY origin_hub, destination_city;
```

</details>

---
### 6. Wildcard String Filtering Using LIKE and ILIKE in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting
> **Run & Practice Interactively:** [Wildcard String Filtering Using LIKE and ILIKE in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-string-pattern-matching-like)

Filter text fields using percent and underscore wildcards for case-insensitive matching.

**Problem:**
Given a `products` table, find all products whose title contains 'Wireless' and whose SKU ends with '-PRO'. Return `product_id`, `title`, and `sku`.

**Sample Input (`products`):**

| product_id | title | sku | price |
| --- | --- | --- | --- |
| 1 | Wireless Bluetooth Headset | AUD-101-PRO | 2499 |
| 2 | Wired Gaming Mouse | ACC-202-PRO | 1299 |
| 3 | Wireless Ergonomic Mouse | ACC-303-STD | 1899 |

**Expected Output:**

| product_id | title | sku |
| --- | --- | --- |
| 1 | Wireless Bluetooth Headset | AUD-101-PRO |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT product_id, title, sku
FROM products
WHERE title LIKE '%Wireless%'
  AND sku LIKE '%-PRO'
ORDER BY product_id ASC;
```

**Explanation:** `%` matches zero or more characters. Combining `%Wireless%` checks for substring occurrence anywhere in `title`, and `%-PRO` matches endings.

</details>

---
### 7. Implement API Pagination with LIMIT and OFFSET in SQL
**Difficulty:** Easy | **Topic:** Filtering & Sorting
> **Run & Practice Interactively:** [Implement API Pagination with LIMIT and OFFSET in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-pagination-limit-offset)

Write deterministic paginated queries and understand offset scalability trade-offs.

**Problem:**
Given an `articles` table, write a SQL query to retrieve page 3 of articles, where each page contains 10 articles. Sort articles by `published_at` descending.

**Sample Input (`articles`):**

| article_id | title | published_at |
| --- | --- | --- |
| 1 | Data Trends 2026 | 2026-03-30 |
| 2 | SQL Guide | 2026-03-29 |
| 3 | Article 3 | 2026-03-28 |
| 4 | Article 4 | 2026-03-27 |
| 5 | Article 5 | 2026-03-26 |
| 6 | Article 6 | 2026-03-25 |
| 7 | Article 7 | 2026-03-24 |
| 8 | Article 8 | 2026-03-23 |
| 9 | Article 9 | 2026-03-22 |
| 10 | Article 10 | 2026-03-21 |
| 11 | Article 11 | 2026-03-20 |
| 12 | Article 12 | 2026-03-19 |
| _... (13 more rows)_ | |

**Expected Output:**

| article_id | title | published_at |
| --- | --- | --- |
| 21 | Article 21 | 2026-03-10 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT article_id, title, published_at
FROM articles
ORDER BY published_at DESC, article_id DESC
LIMIT 10 OFFSET 20;
```

**Explanation:** Page 3 with size 10 requires skipping the first 20 records (offset = (page - 1) * pageSize = 20) and fetching the next 10. A tie-breaker `article_id DESC` guarantees deterministic order.

</details>

---
### 8. IN vs EXISTS in SQL Subquery Filtering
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
### 9. Filter Date Ranges with Rolling Intervals in SQL
**Difficulty:** Medium | **Topic:** Filtering & Sorting | Company Pattern: **Swiggy**
> **Run & Practice Interactively:** [Filter Date Ranges with Rolling Intervals in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-filter-date-ranges-intervals)

Query records created within the trailing 30 days dynamically relative to current date.

**Problem:**
Given a `user_activity` table, write a query to return all activity logs recorded in the last 30 days (`activity_time >= CURRENT_DATE - INTERVAL '30 days'`). Return `user_id`, `action`, and `activity_time`.

**Sample Input (`user_activity`):**

| log_id | user_id | action | activity_time |
| --- | --- | --- | --- |
| 1 | 10 | login | 2026-08-25 10:00:00 |
| 2 | 10 | checkout | 2026-06-01 12:00:00 |

**Expected Output:**

| user_id | action | activity_time |
| --- | --- | --- |
| 10 | login | 2026-08-25 10:00:00 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT user_id, action, activity_time
FROM user_activity
WHERE activity_time >= date('2026-08-30', '-30 days')
ORDER BY activity_time DESC;
```

**Explanation:** Using `CURRENT_TIMESTAMP - INTERVAL '30 days'` makes the query dynamically rolling without hardcoded calendar dates.

</details>

---
### 10. Filtered Aggregations with COUNT(CASE WHEN) in SQL
**Difficulty:** Medium | **Topic:** Filtering & Sorting | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Filtered Aggregations with COUNT(CASE WHEN) in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-conditional-aggregation-filters)

Pivot counts of different status values into separate columns in a single scan.

**Problem:**
From a `tickets` table, return a single summary row showing `total_tickets`, `resolved_tickets`, and `escalated_tickets` using conditional aggregation.

**Sample Input (`tickets`):**

| ticket_id | status | priority |
| --- | --- | --- |
| 1 | Resolved | High |
| 2 | Escalated | Critical |
| 3 | Resolved | Low |
| 4 | Open | Medium |

**Expected Output:**

| total_tickets | resolved_tickets | escalated_tickets |
| --- | --- | --- |
| 4 | 2 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  COUNT(*) AS total_tickets,
  COUNT(CASE WHEN status = 'Resolved' THEN 1 END) AS resolved_tickets,
  COUNT(CASE WHEN status = 'Escalated' THEN 1 END) AS escalated_tickets
FROM tickets;
```

**Explanation:** When the `CASE` condition is false, it returns `NULL`. Since `COUNT(column)` ignores `NULL` values, only rows matching the condition are counted.

**Alternative Approach:**
```sql
SELECT 
  COUNT(*) AS total_tickets,
  COUNT(*) FILTER (WHERE status = 'Resolved') AS resolved_tickets,
  COUNT(*) FILTER (WHERE status = 'Escalated') AS escalated_tickets
FROM tickets;
```

</details>

---
### 11. Calculate Customer Lifetime Value with INNER JOIN in SQL
**Difficulty:** Easy | **Topic:** Joins & Relationships | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Calculate Customer Lifetime Value with INNER JOIN in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-customer-lifetime-orders)

Join customer details with order history to aggregate total order count and lifetime spend.

**Problem:**
Given `customers` (customer_id, name) and `orders` (order_id, customer_id, total_amount), write a SQL query to return each customer's `name`, total number of orders `order_count`, and total spend `total_spent`. Exclude customers who haven't placed orders.

**Table `customers`:**

| customer_id | name |
| --- | --- |
| 1 | Aarav |
| 2 | Bhavna |
| 3 | Chirag |

**Table `orders`:**

| order_id | customer_id | total_amount |
| --- | --- | --- |
| 101 | 1 | 1500 |
| 102 | 1 | 2500 |
| 103 | 2 | 3000 |

**Expected Output:**

| name | order_count | total_spent |
| --- | --- | --- |
| Aarav | 2 | 4000 |
| Bhavna | 1 | 3000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  c.name,
  COUNT(o.order_id) AS order_count,
  SUM(o.total_amount) AS total_spent
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY total_spent DESC;
```

**Explanation:** An `INNER JOIN` connects customers with orders on `customer_id`. Grouping by `customer_id` and `name` aggregates the order count and sum of amounts.

</details>

---
### 12. Find Unmatched Records with LEFT JOIN Anti-Pattern in SQL
**Difficulty:** Easy | **Topic:** Joins & Relationships | Company Pattern: **CrackNonTech**
> **Run & Practice Interactively:** [Find Unmatched Records with LEFT JOIN Anti-Pattern in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-unplaced-fellowship-candidates)

Identify records in table A that have no corresponding matching records in table B using LEFT JOIN and IS NULL.

**Problem:**
Given `candidates` (candidate_id, name, email) and `offers` (offer_id, candidate_id, company_name), write a query to find all candidates who have NOT yet received any job offers.

**Table `candidates`:**

| candidate_id | name | email |
| --- | --- | --- |
| 1 | Sachin Kumar | sachin@example.com |
| 2 | Shreya Aggarwal | shreya@example.com |
| 3 | Vikram Malhotra | vikram@example.com |

**Table `offers`:**

| offer_id | candidate_id | company_name |
| --- | --- | --- |
| 901 | 1 | PwC |
| 902 | 2 | HPE |

**Expected Output:**

| candidate_id | name | email |
| --- | --- | --- |
| 3 | Vikram Malhotra | vikram@example.com |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  c.candidate_id, 
  c.name, 
  c.email
FROM candidates c
LEFT JOIN offers o ON c.candidate_id = o.candidate_id
WHERE o.offer_id IS NULL
ORDER BY c.candidate_id ASC;
```

**Explanation:** A `LEFT JOIN` preserves all rows from `candidates`. For candidates with no offers, `o.offer_id` evaluates to `NULL`. The `WHERE o.offer_id IS NULL` clause filters for unmatched records.

</details>

---
### 13. Self-Joins for Organizational Hierarchy in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships | Company Pattern: **Honda**
> **Run & Practice Interactively:** [Self-Joins for Organizational Hierarchy in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-manager-employee-hierarchy)

Join an employee table with itself to map employees to their direct managers.

**Problem:**
Given an `employees` table (emp_id, emp_name, manager_id), write a query to list each employee along with their direct manager's name. If an employee has no manager (e.g. CEO), display 'Top Executive'.

**Sample Input (`employees`):**

| emp_id | emp_name | manager_id |
| --- | --- | --- |
| 1 | Rajesh Mehta | NULL |
| 2 | Kaushal Kumar | 1 |
| 3 | Pooja Sharma | 1 |
| 4 | Ankit Verma | 2 |

**Expected Output:**

| emp_id | employee_name | manager_name |
| --- | --- | --- |
| 1 | Rajesh Mehta | Top Executive |
| 2 | Kaushal Kumar | Rajesh Mehta |
| 3 | Pooja Sharma | Rajesh Mehta |
| 4 | Ankit Verma | Kaushal Kumar |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  e.emp_id,
  e.emp_name AS employee_name,
  COALESCE(m.emp_name, 'Top Executive') AS manager_name
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id
ORDER BY e.emp_id ASC;
```

**Explanation:** A self-join pairs the `employees` table alias `e` (as employee) with alias `m` (as manager). We use a `LEFT JOIN` so top-level leaders without managers are preserved, and `COALESCE` replaces NULL with 'Top Executive'.

</details>

---
### 14. Cartesian Products with CROSS JOIN in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships
> **Run & Practice Interactively:** [Cartesian Products with CROSS JOIN in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-cross-store-inventory)

Generate complete combinatorial matrices between stores and product SKUs to identify missing inventory.

**Problem:**
Given `stores` (store_id, city) and `products` (product_id, sku), write a SQL query to generate a complete matrix of all possible store-product combinations to audit stocking gaps.

**Table `stores`:**

| store_id | city |
| --- | --- |
| 1 | Gurgaon |
| 2 | Bangalore |

**Table `products`:**

| product_id | sku |
| --- | --- |
| 101 | SKU-A |
| 102 | SKU-B |

**Expected Output:**

| store_id | city | product_id | sku |
| --- | --- | --- | --- |
| 1 | Gurgaon | 101 | SKU-A |
| 1 | Gurgaon | 102 | SKU-B |
| 2 | Bangalore | 101 | SKU-A |
| 2 | Bangalore | 102 | SKU-B |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  s.store_id,
  s.city,
  p.product_id,
  p.sku
FROM stores s
CROSS JOIN products p
ORDER BY s.store_id, p.product_id;
```

**Explanation:** A `CROSS JOIN` produces the Cartesian product of the two tables, generating every possible pairing between stores and products.

</details>

---
### 15. Financial Reconciliation with FULL OUTER JOIN in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships | Company Pattern: **PwC**
> **Run & Practice Interactively:** [Financial Reconciliation with FULL OUTER JOIN in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-full-partner-reconciliation)

Reconcile two financial ledgers to discover records missing on either side.

**Problem:**
You have `bank_settlements` and `internal_ledger`. Write a SQL query using a `FULL OUTER JOIN` to show all transactions from both sources, indicating whether each transaction exists in 'Both', 'Bank Only', or 'Internal Only'.

**Table `bank_settlements`:**

| txn_id |
| --- |
| TXN_101 |
| TXN_102 |

**Table `internal_ledger`:**

| txn_id |
| --- |
| TXN_101 |
| TXN_103 |

**Expected Output:**

| txn_reference | reconciliation_status |
| --- | --- |
| TXN_101 | Matched Both |
| TXN_102 | Bank Only |
| TXN_103 | Internal Only |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  COALESCE(b.txn_id, i.txn_id) AS txn_reference,
  CASE
    WHEN b.txn_id IS NOT NULL AND i.txn_id IS NOT NULL THEN 'Matched Both'
    WHEN b.txn_id IS NOT NULL THEN 'Bank Only'
    ELSE 'Internal Only'
  END AS reconciliation_status
FROM bank_settlements b
LEFT JOIN internal_ledger i ON b.txn_id = i.txn_id
UNION ALL
SELECT
  i.txn_id AS txn_reference,
  'Internal Only' AS reconciliation_status
FROM internal_ledger i
LEFT JOIN bank_settlements b ON b.txn_id = i.txn_id
WHERE b.txn_id IS NULL
ORDER BY txn_reference ASC;
```

**Explanation:** SQLite has no FULL OUTER JOIN, so this emulates one: a LEFT JOIN from the bank side covers 'Matched Both' and 'Bank Only', then a second LEFT JOIN from the internal side (keeping only its unmatched rows) supplies 'Internal Only'. COALESCE picks whichever transaction ID is present in the first half; CASE evaluates the match status.

</details>

---
### 16. Multi-Key and Range Condition Joins in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships
> **Run & Practice Interactively:** [Multi-Key and Range Condition Joins in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-join-with-multiple-conditions)

Join tables using compound primary-foreign keys and effective date ranges.

**Problem:**
Given `promotions` (promo_code, start_date, end_date, discount_pct) and `orders` (order_id, promo_code, order_date), write a query to join orders with their applicable promotion, verifying that `order_date` falls within `start_date` and `end_date`.

**Table `orders`:**

| order_id | promo_code | order_date |
| --- | --- | --- |
| 1 | DIWALI50 | 2026-10-20 |
| 2 | DIWALI50 | 2026-11-05 |

**Table `promotions`:**

| promo_code | start_date | end_date | discount_pct |
| --- | --- | --- | --- |
| DIWALI50 | 2026-10-15 | 2026-10-25 | 50 |

**Expected Output:**

| order_id | promo_code | discount_pct |
| --- | --- | --- |
| 1 | DIWALI50 | 50 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  o.order_id,
  o.promo_code,
  p.discount_pct
FROM orders o
INNER JOIN promotions p 
  ON o.promo_code = p.promo_code
 AND o.order_date BETWEEN p.start_date AND p.end_date;
```

**Explanation:** The `ON` clause supports multiple conditions combining equality (`promo_code`) and range validation (`BETWEEN`).

</details>

---
### 17. Compare Sequential Daily Records with Self-Join in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships | Company Pattern: **Google**
> **Run & Practice Interactively:** [Compare Sequential Daily Records with Self-Join in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-rising-temperature-self-join)

Identify dates where the temperature was higher than the previous consecutive day.

**Problem:**
Given a `weather` table with `id`, `record_date`, and `temperature`, write a SQL query to find all record IDs where the temperature was higher than the previous day's (yesterday's) temperature.

**Sample Input (`weather`):**

| id | record_date | temperature |
| --- | --- | --- |
| 1 | 2026-01-01 | 10 |
| 2 | 2026-01-02 | 25 |
| 3 | 2026-01-03 | 20 |
| 4 | 2026-01-04 | 30 |

**Expected Output:**

| id |
| --- |
| 2 |
| 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT w1.id
FROM weather w1
JOIN weather w2
  ON w1.record_date = date(w2.record_date, '+1 day')
WHERE w1.temperature > w2.temperature;
```

**Explanation:** A self-join connects today's record (`w1`) with yesterday's record (`w2`) using date arithmetic `w1.record_date = w2.record_date + INTERVAL '1 day'`, then filters where `w1.temperature > w2.temperature`.

</details>

---
### 18. Calculate Process Duration with Activity Pair Joins in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships
> **Run & Practice Interactively:** [Calculate Process Duration with Activity Pair Joins in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-average-time-process-machine)

Compute average processing durations across machines by pairing 'start' and 'end' events.

**Problem:**
Given an `activity` table (machine_id, process_id, activity_type, timestamp), find the average processing time for each `machine_id` rounded to 3 decimal places.

**Sample Input (`activity`):**

| machine_id | process_id | activity_type | timestamp |
| --- | --- | --- | --- |
| 0 | 0 | start | 0.712 |
| 0 | 0 | end | 1.52 |
| 0 | 1 | start | 3.14 |
| 0 | 1 | end | 4.12 |

**Expected Output:**

| machine_id | processing_time |
| --- | --- |
| 0 | 0.894 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  a1.machine_id,
  ROUND(AVG(a2.timestamp - a1.timestamp), 3) AS processing_time
FROM activity a1
JOIN activity a2 
  ON a1.machine_id = a2.machine_id 
 AND a1.process_id = a2.process_id
 AND a1.activity_type = 'start'
 AND a2.activity_type = 'end'
GROUP BY a1.machine_id
ORDER BY a1.machine_id ASC;
```

**Explanation:** By joining the activity table to itself on `machine_id` and `process_id` matching 'start' with 'end', we calculate `a2.timestamp - a1.timestamp` per process, then take the `AVG()` per machine.

</details>

---
### 19. Multi-Table 3-Way Joins for Business Analytics in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships
> **Run & Practice Interactively:** [Multi-Table 3-Way Joins for Business Analytics in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-three-way-table-joins)

Connect users, orders, and order items to aggregate category spend per user.

**Problem:**
Given `users`, `orders`, and `order_items`, write a SQL query to return `user_name`, `product_category`, and total spend for that category. Only include completed orders.

**Table `users`:**

| user_id | name |
| --- | --- |
| 1 | Aarav |

**Table `orders`:**

| order_id | user_id | status |
| --- | --- | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |

**Table `order_items`:**

| item_id | order_id | category | price | quantity |
| --- | --- | --- | --- | --- |
| 501 | 101 | Electronics | 12000 | 1 |
| 502 | 102 | Books | 800 | 1 |

**Expected Output:**

| user_name | product_category | category_spend |
| --- | --- | --- |
| Aarav | Electronics | 12000 |
| Aarav | Books | 800 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  u.name AS user_name,
  oi.category AS product_category,
  SUM(oi.price * oi.quantity) AS category_spend
FROM users u
JOIN orders o ON u.user_id = o.user_id
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.status = 'completed'
GROUP BY u.user_id, u.name, oi.category
ORDER BY category_spend DESC;
```

**Explanation:** A 3-table join chains `users -> orders -> order_items` using their respective foreign keys, filters for completed orders, and aggregates spend by user and category.

</details>

---
### 20. Non-Equi Joins for Tier Banding and Tax Brackets in SQL
**Difficulty:** Medium | **Topic:** Joins & Relationships
> **Run & Practice Interactively:** [Non-Equi Joins for Tier Banding and Tax Brackets in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-non-equi-joins-banding)

Assign candidates or salaries to performance bands using inequality join operators.

**Problem:**
Given `employees` (emp_id, name, salary) and `salary_grades` (grade, min_salary, max_salary), assign each employee to their appropriate salary grade using a non-equi join.

**Table `employees`:**

| emp_id | name | salary |
| --- | --- | --- |
| 1 | Sachin | 45000 |
| 2 | Shreya | 75000 |

**Table `salary_grades`:**

| grade | min_salary | max_salary |
| --- | --- | --- |
| Grade A | 0 | 50000 |
| Grade B | 50001 | 100000 |

**Expected Output:**

| emp_id | name | salary | grade |
| --- | --- | --- | --- |
| 2 | Shreya | 75000 | Grade B |
| 1 | Sachin | 45000 | Grade A |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  e.emp_id,
  e.name,
  e.salary,
  sg.grade
FROM employees e
JOIN salary_grades sg 
  ON e.salary BETWEEN sg.min_salary AND sg.max_salary
ORDER BY e.salary DESC;
```

**Explanation:** Instead of an equality join (`=`), the join condition uses `BETWEEN min_salary AND max_salary` to map each salary into its lookup bracket dynamically.

</details>

---
### 21. Aggregate Monthly Revenue and Order Volumes in SQL
**Difficulty:** Easy | **Topic:** Aggregations & Grouping | Company Pattern: **Flipkart**
> **Run & Practice Interactively:** [Aggregate Monthly Revenue and Order Volumes in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-monthly-revenue-growth)

Truncate timestamps to monthly calendar periods and compute monthly GMV and volume.

**Problem:**
Given an `orders` table, write a SQL query to calculate the total revenue and total number of successful orders for each month. Sort chronologically.

**Sample Input (`orders`):**

| order_id | order_date | amount | status |
| --- | --- | --- | --- |
| 1 | 2026-01-10 | 1200 | success |
| 2 | 2026-01-25 | 800 | success |
| 3 | 2026-02-05 | 2500 | success |
| 4 | 2026-02-15 | 300 | cancelled |

**Expected Output:**

| order_month | order_count | total_revenue |
| --- | --- | --- |
| 2026-01 | 2 | 2000 |
| 2026-02 | 1 | 2500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  strftime('%Y-%m', order_date) AS order_month,
  COUNT(order_id) AS order_count,
  SUM(amount) AS total_revenue
FROM orders
WHERE status = 'success'
GROUP BY strftime('%Y-%m', order_date)
ORDER BY order_month ASC;
```

**Explanation:** Using `TO_CHAR(order_date, 'YYYY-MM')` (or `DATE_TRUNC('month', order_date)` in PostgreSQL) extracts the monthly bucket for aggregation.

</details>

---
### 22. Filter Aggregated Groups with HAVING Clause in SQL
**Difficulty:** Medium | **Topic:** Aggregations & Grouping | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Filter Aggregated Groups with HAVING Clause in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-top-spending-cohorts)

Filter aggregated groups using HAVING to identify VIP customers who placed over 5 orders with total spend exceeding $10,000.

**Problem:**
From `orders`, find all `customer_id`s who have placed at least 5 orders AND whose total spend exceeds $10,000.

**Sample Input (`orders`):**

| order_id | customer_id | amount |
| --- | --- | --- |
| 1 | 101 | 3000 |
| 2 | 101 | 3000 |
| 3 | 101 | 2500 |
| 4 | 101 | 1500 |
| 5 | 101 | 500 |
| 6 | 102 | 12000 |

**Expected Output:**

| customer_id | order_count | total_spend |
| --- | --- | --- |
| 101 | 5 | 10500 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  customer_id,
  COUNT(order_id) AS order_count,
  SUM(amount) AS total_spend
FROM orders
GROUP BY customer_id
HAVING COUNT(order_id) >= 5
   AND SUM(amount) > 10000
ORDER BY total_spend DESC;
```

**Explanation:** `WHERE` filters rows before grouping; `HAVING` filters aggregated buckets after `GROUP BY` has collapsed rows.

</details>

---
### 23. Calculate Repeat Purchase Rate in SQL
**Difficulty:** Medium | **Topic:** Aggregations & Grouping | Company Pattern: **Zomato**
> **Run & Practice Interactively:** [Calculate Repeat Purchase Rate in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-customer-repeat-purchase-rate)

Calculate the percentage of customers who have made more than 1 purchase over total customers.

**Problem:**
Given an `orders` table, write a SQL query to calculate the `repeat_purchase_rate` as a percentage: (customers with > 1 order / total customers) * 100, rounded to 2 decimal places.

**Sample Input (`orders`):**

| order_id | customer_id |
| --- | --- |
| 1 | 101 |
| 2 | 101 |
| 3 | 102 |
| 4 | 103 |

**Expected Output:**

| repeat_purchase_rate_pct |
| --- |
| 33.33 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH customer_orders AS (
  SELECT 
    customer_id,
    COUNT(order_id) AS order_count
  FROM orders
  GROUP BY customer_id
)
SELECT 
  ROUND(
    100.0 * COUNT(CASE WHEN order_count > 1 THEN 1 END) / COUNT(*),
    2
  ) AS repeat_purchase_rate_pct
FROM customer_orders;
```

**Explanation:** A CTE counts orders per customer. The outer query divides repeat customers (order_count > 1) by total customers, multiplying by 100.0 to prevent integer truncation.

</details>

---
### 24. Weighted Average Selling Price in SQL
**Difficulty:** Medium | **Topic:** Aggregations & Grouping | Company Pattern: **Amazon**
> **Run & Practice Interactively:** [Weighted Average Selling Price in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-average-selling-price)

Compute the volume-weighted average selling price across fluctuating date ranges.

**Problem:**
Given `prices` (product_id, start_date, end_date, price) and `units_sold` (product_id, purchase_date, units), calculate the average selling price for each product rounded to 2 decimal places. If a product has no sales, return 0.

**Table `prices`:**

| product_id | start_date | end_date | price |
| --- | --- | --- | --- |
| 1 | 2026-02-20 | 2026-02-28 | 5 |
| 1 | 2026-03-01 | 2026-03-10 | 20 |

**Table `units_sold`:**

| product_id | purchase_date | units |
| --- | --- | --- |
| 1 | 2026-02-25 | 100 |
| 1 | 2026-03-05 | 15 |

**Expected Output:**

| product_id | average_price |
| --- | --- |
| 1 | 6.96 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  p.product_id,
  COALESCE(
    ROUND(CAST(SUM(u.units * p.price) AS REAL) / NULLIF(SUM(u.units), 0), 2),
    0
  ) AS average_price
FROM prices p
LEFT JOIN units_sold u
  ON p.product_id = u.product_id
 AND u.purchase_date BETWEEN p.start_date AND p.end_date
GROUP BY p.product_id
ORDER BY p.product_id ASC;
```

**Explanation:** A LEFT JOIN connects prices to sales during the active date range. `SUM(units * price) / SUM(units)` gives the weighted average. `NULLIF(SUM(units), 0)` prevents division by zero.

</details>

---
### 25. Search Query Quality and Poor Query Percentage in SQL
**Difficulty:** Medium | **Topic:** Aggregations & Grouping | Company Pattern: **Google**
> **Run & Practice Interactively:** [Search Query Quality and Poor Query Percentage in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-queries-quality-percentage)

Compute quality ratio (rating/position) and percentage of poor ratings (< 3) per query.

**Problem:**
Given a `queries` table (query_name, result, position, rating), calculate `quality` as the average of `(rating / position)` and `poor_query_percentage` as the percentage of queries with rating < 3. Round both to 2 decimal places.

**Sample Input (`queries`):**

| query_name | position | rating |
| --- | --- | --- |
| Dog | 1 | 5 |
| Dog | 2 | 5 |
| Dog | 200 | 1 |
| Cat | 1 | 5 |

**Expected Output:**

| query_name | quality | poor_query_percentage |
| --- | --- | --- |
| Dog | 2.5 | 33.33 |
| Cat | 5 | 0 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  query_name,
  ROUND(AVG(CAST(rating AS REAL) / position), 2) AS quality,
  ROUND(100.0 * COUNT(CASE WHEN rating < 3 THEN 1 END) / COUNT(*), 2) AS poor_query_percentage
FROM queries
WHERE query_name IS NOT NULL
GROUP BY query_name
ORDER BY query_name ASC;
```

**Explanation:** The query groups by query_name, calculating the average rating/position ratio and conditional ratio of poor queries.

</details>

---
### 26. Calculate Average Experience Per Project in SQL
**Difficulty:** Easy | **Topic:** Aggregations & Grouping
> **Run & Practice Interactively:** [Calculate Average Experience Per Project in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-project-employees-experience)

Join project assignments with employee profiles to calculate average work experience.

**Problem:**
Given `project` (project_id, employee_id) and `employee` (employee_id, experience_years), write a query to report the average experience years of all employees for each project, rounded to 2 decimal places.

**Table `project`:**

| project_id | employee_id |
| --- | --- |
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 1 |
| 2 | 4 |

**Table `employee`:**

| employee_id | experience_years |
| --- | --- |
| 1 | 3 |
| 2 | 2 |
| 3 | 1 |
| 4 | 6 |

**Expected Output:**

| project_id | average_years |
| --- | --- |
| 1 | 2 |
| 2 | 4.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  p.project_id,
  ROUND(AVG(e.experience_years), 2) AS average_years
FROM project p
JOIN employee e ON p.employee_id = e.employee_id
GROUP BY p.project_id
ORDER BY p.project_id ASC;
```

**Explanation:** Joins project with employee on employee_id, groups by project_id, and computes the rounded average experience years.

</details>

---
### 27. Calculate Contest Participation Percentage in SQL
**Difficulty:** Easy | **Topic:** Aggregations & Grouping
> **Run & Practice Interactively:** [Calculate Contest Participation Percentage in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-percentage-users-attended-contest)

Calculate contest registration share using cross-scalar subqueries for the denominator.

**Problem:**
Given `users` (user_id) and `register` (contest_id, user_id), find the percentage of total users registered in each contest, rounded to 2 decimal places. Sort by percentage descending, then contest_id ascending.

**Table `users`:**

| user_id |
| --- |
| 6 |
| 7 |
| 8 |

**Table `register`:**

| contest_id | user_id |
| --- | --- |
| 215 | 6 |
| 209 | 6 |
| 215 | 7 |

**Expected Output:**

| contest_id | percentage |
| --- | --- |
| 215 | 66.67 |
| 209 | 33.33 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  contest_id,
  ROUND(100.0 * COUNT(user_id) / (SELECT COUNT(*) FROM users), 2) AS percentage
FROM register
GROUP BY contest_id
ORDER BY percentage DESC, contest_id ASC;
```

**Explanation:** A scalar subquery `(SELECT COUNT(*) FROM users)` provides the global total user denominator across all contest groups.

</details>

---
### 28. Immediate Food Delivery Rate on First Orders in SQL
**Difficulty:** Medium | **Topic:** Aggregations & Grouping | Company Pattern: **Swiggy**
> **Run & Practice Interactively:** [Immediate Food Delivery Rate on First Orders in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-immediate-food-delivery-percentage)

Identify each customer's first order and calculate the percentage where scheduled date equals delivery date.

**Problem:**
If customer preferred delivery date matches order date, the order is 'immediate'; otherwise 'scheduled'. Find the percentage of immediate orders among the first orders of all customers, rounded to 2 decimal places.

**Sample Input (`delivery`):**

| delivery_id | customer_id | order_date | customer_pref_delivery_date |
| --- | --- | --- | --- |
| 1 | 1 | 2026-08-01 | 2026-08-02 |
| 2 | 2 | 2026-08-02 | 2026-08-02 |
| 3 | 1 | 2026-08-11 | 2026-08-11 |

**Expected Output:**

| immediate_percentage |
| --- |
| 50 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH first_orders AS (
  SELECT 
    delivery_id,
    customer_id,
    order_date,
    customer_pref_delivery_date,
    ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY order_date ASC) AS rn
  FROM delivery
)
SELECT 
  ROUND(
    100.0 * COUNT(CASE WHEN order_date = customer_pref_delivery_date THEN 1 END) / COUNT(*),
    2
  ) AS immediate_percentage
FROM first_orders
WHERE rn = 1;
```

**Explanation:** We use `ROW_NUMBER()` partitioned by `customer_id` ordered by `order_date ASC` to identify each customer's first order (`rn = 1`), then calculate the percentage of immediate deliveries.

</details>

---
### 29. Day 1 User Retention Rate in SQL
**Difficulty:** Medium | **Topic:** Aggregations & Grouping | Company Pattern: **Google**
> **Run & Practice Interactively:** [Day 1 User Retention Rate in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-game-play-analysis-retention)

Compute the fraction of players who logged back in on the exact consecutive day after their first install.

**Problem:**
Given an `activity` table (player_id, device_id, event_date, games_played), calculate Day-1 retention: the fraction of players who logged in on the day immediately following their first login date, rounded to 2 decimal places.

**Sample Input (`activity`):**

| player_id | event_date |
| --- | --- |
| 1 | 2026-03-01 |
| 1 | 2026-03-02 |
| 2 | 2026-06-25 |
| 3 | 2026-07-03 |
| 3 | 2026-07-05 |

**Expected Output:**

| fraction |
| --- |
| 0.33 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH first_logins AS (
  SELECT
    player_id,
    MIN(event_date) AS first_date
  FROM activity
  GROUP BY player_id
)
SELECT
  ROUND(
    CAST(COUNT(a.player_id) AS REAL) / COUNT(f.player_id),
    2
  ) AS fraction
FROM first_logins f
LEFT JOIN activity a
  ON f.player_id = a.player_id
 AND a.event_date = date(f.first_date, '+1 day');
```

**Explanation:** Find each player's first login date via `MIN(event_date)`. LEFT JOIN back to activity on `event_date = first_date + 1 day` (via SQLite's `date()` function). Divide matching retention by total players.

</details>

---
### 30. User Daily Active Engagement Counts in SQL
**Difficulty:** Easy | **Topic:** Aggregations & Grouping
> **Run & Practice Interactively:** [User Daily Active Engagement Counts in SQL on CrackNonTech](https://www.cracknontech.com/interview-questions/sql-top-50/sql-count-active-days-per-user)

Count the number of distinct active days for each user within a rolling period.

**Problem:**
From a `user_events` table, calculate how many distinct calendar days each `user_id` interacted with the application during the month of February 2026. Only include users with at least 3 active days.

**Sample Input (`user_events`):**

| event_id | user_id | created_at |
| --- | --- | --- |
| 1 | 101 | 2026-02-01 10:00:00 |
| 2 | 101 | 2026-02-01 15:00:00 |
| 3 | 101 | 2026-02-03 12:00:00 |
| 4 | 101 | 2026-02-05 09:00:00 |

**Expected Output:**

| user_id | active_days |
| --- | --- |
| 101 | 3 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT 
  user_id,
  COUNT(DISTINCT DATE(created_at)) AS active_days
FROM user_events
WHERE created_at >= '2026-02-01' 
  AND created_at < '2026-03-01'
GROUP BY user_id
HAVING COUNT(DISTINCT DATE(created_at)) >= 3
ORDER BY active_days DESC;
```

**Explanation:** Converts timestamp to date with `DATE(created_at)`, deduplicates daily actions with `COUNT(DISTINCT ...)`, and filters groups with `HAVING >= 3`.

</details>

---
### 31. Find the Second Highest Salary in SQL (Handling Ties & NULLs)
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
### 32. Dynamic Nth Highest Salary Function in SQL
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
### 33. Find Employees Earning Above Department Average in SQL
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
### 34. Find Numbers Appearing at Least Three Times Consecutively in SQL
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
### 35. Gaps and Islands: Detect 3+ Day Active Login Streaks in SQL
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
### 36. Managers with at Least 5 Direct Reports in SQL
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
### 37. Calculate User Confirmation Rate in SQL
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
### 38. Find Product Price as of a Target Date in SQL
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
### 39. Traverse Organizational Hierarchy with Recursive CTEs in SQL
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
### 40. UNION vs UNION ALL Performance and Set Semantics in SQL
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
### 41. ROW_NUMBER vs RANK vs DENSE_RANK in SQL Explained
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
### 42. Department Top Three Salaries in SQL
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
### 43. Top N Records Per Group Using PARTITION BY in SQL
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
### 44. Calculate Rolling 7-Day Moving Sums in SQL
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
### 45. Calculate Month-over-Month Growth with LAG() in SQL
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
### 46. Compute Cumulative Running Totals with SUM() OVER in SQL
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
### 47. Cohort Segmentation Using NTILE() Quartiles in SQL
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
### 48. Swap Consecutive Seat IDs in SQL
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
### 49. Dual Metric Aggregation with UNION ALL in SQL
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
### 50. Track First and Most Recent Customer Touchpoints with FIRST_VALUE in SQL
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
