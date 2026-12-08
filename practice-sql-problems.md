# 97 Data Analyst & Company OA SQL Practice Problems

Timed SQL mock assessments available on [OPaper SQL Mock Simulator](https://opaper.cracknontech.com/sql-mock-test).

---

### 1. Histogram of Tweets
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Assume you are given a table `tweets` containing tweet data from 2026. Write a query to obtain a histogram of tweets posted per user in 2026. Group the users by the number of tweets they posted (`tweet_bucket`) and count how many users fall into each bucket (`users_num`), ordered by `tweet_bucket` ascending.

**Sample Input (`tweets`):**

| tweet_id | user_id | msg | tweet_date |
| --- | --- | --- | --- |
| 214252 | 111 | Am considering taking Tesla private at $420. | 2026-01-30 |
| 739252 | 111 | Despite the constant negative press covfefe | 2026-02-14 |
| 846402 | 111 | Following @NickSinghTech on Twitter changed my life! | 2026-03-04 |
| 241425 | 254 | If the salary is so competitive why won't you tell me? | 2026-03-11 |
| 231574 | 148 | I no longer have a manager. I can't be managed | 2026-04-23 |
| 298101 | 254 | Data science requires strong SQL fundamentals. | 2026-05-02 |

**Expected Output:**

| tweet_bucket | users_num |
| --- | --- |
| 1 | 1 |
| 2 | 1 |
| 3 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH user_tweet_counts AS (
  SELECT user_id, COUNT(*) AS tweet_bucket
  FROM tweets
  WHERE strftime('%Y', tweet_date) = '2026'
  GROUP BY user_id
)
SELECT tweet_bucket, COUNT(user_id) AS users_num
FROM user_tweet_counts
GROUP BY tweet_bucket
ORDER BY tweet_bucket ASC;
```

**Explanation:** First count 2026 tweets per user in a CTE, then group by that count to build the user frequency histogram.

</details>

---
### 2. Data Science Skills
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given a table of `candidates` and their technical `skills`, find the `candidate_id`s who possess all three required Data Science skills: `'Python'`, `'Tableau'`, and `'PostgreSQL'`. Return `candidate_id` sorted in ascending order.

**Sample Input (`candidates`):**

| candidate_id | skill |
| --- | --- |
| 123 | Python |
| 123 | Tableau |
| 123 | PostgreSQL |
| 234 | R |
| 234 | PowerBI |
| 234 | SQL Server |
| 345 | Python |
| 345 | Tableau |
| 456 | Python |
| 456 | Tableau |
| 456 | PostgreSQL |
| 456 | Excel |

**Expected Output:**

| candidate_id |
| --- |
| 123 |
| 456 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT candidate_id
FROM candidates
WHERE skill IN ('Python', 'Tableau', 'PostgreSQL')
GROUP BY candidate_id
HAVING COUNT(DISTINCT skill) = 3
ORDER BY candidate_id ASC;
```

**Explanation:** Filter to the 3 required skills, group by candidate_id, and retain candidates with all 3 distinct skills using HAVING.

</details>

---
### 3. Page With No Likes
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given two tables `pages` and `page_likes`, write a query to return the `page_id` and `page_name` of all pages that have zero likes. Sort the output by `page_id` ascending.

**Table `pages`:**

| page_id | page_name |
| --- | --- |
| 20001 | SQL Solutions |
| 20045 | Brain Exercises |
| 20701 | Tips for Data Analysts |
| 20990 | Python Snippets |

**Table `page_likes`:**

| user_id | page_id | liked_date |
| --- | --- | --- |
| 111 | 20001 | 2026-04-08 |
| 121 | 20045 | 2026-03-12 |
| 156 | 20001 | 2026-07-25 |

**Expected Output:**

| page_id | page_name |
| --- | --- |
| 20701 | Tips for Data Analysts |
| 20990 | Python Snippets |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT p.page_id, p.page_name
FROM pages p
LEFT JOIN page_likes l ON p.page_id = l.page_id
WHERE l.page_id IS NULL
ORDER BY p.page_id ASC;
```

**Explanation:** A LEFT JOIN keeps every page; filtering WHERE l.page_id IS NULL isolates pages with no matching row in page_likes.

</details>

---
### 4. Unfinished Parts
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Tesla investigates bottlenecks in its manufacturing pipeline. Given `parts_assembly`, write a query to return the `part` and `assembly_step` of parts that have started assembly but are not yet finished (`finish_date IS NULL`), ordered by `part` and `assembly_step`.

**Sample Input (`parts_assembly`):**

| part | finish_date | assembly_step |
| --- | --- | --- |
| battery | 2026-01-22 | 1 |
| battery | 2026-02-22 | 2 |
| battery | NULL | 3 |
| bumper | 2026-01-22 | 1 |
| bumper | NULL | 2 |
| engine | 2026-02-01 | 1 |

**Expected Output:**

| part | assembly_step |
| --- | --- |
| battery | 3 |
| bumper | 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT part, assembly_step
FROM parts_assembly
WHERE finish_date IS NULL
ORDER BY part ASC, assembly_step ASC;
```

**Explanation:** Unfinished steps have NULL in finish_date, so IS NULL filters directly for active bottleneck steps.

</details>

---
### 5. Laptop vs. Mobile Viewership
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given the `viewership` table recording user device types (`'laptop'`, `'tablet'`, `'phone'`), calculate total viewership for laptops (`laptop_views`) and combined mobile devices (`mobile_views` = tablet + phone).

**Sample Input (`viewership`):**

| user_id | device_type | view_time |
| --- | --- | --- |
| 123 | tablet | 2026-01-02 00:00:00 |
| 125 | laptop | 2026-01-07 00:00:00 |
| 128 | laptop | 2026-02-09 00:00:00 |
| 129 | phone | 2026-02-09 00:00:00 |
| 145 | tablet | 2026-02-24 00:00:00 |
| 150 | phone | 2026-03-01 00:00:00 |

**Expected Output:**

| laptop_views | mobile_views |
| --- | --- |
| 2 | 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  SUM(CASE WHEN device_type = 'laptop' THEN 1 ELSE 0 END) AS laptop_views,
  SUM(CASE WHEN device_type IN ('tablet', 'phone') THEN 1 ELSE 0 END) AS mobile_views
FROM viewership;
```

**Explanation:** Conditional aggregation using SUM(CASE WHEN ... THEN 1 ELSE 0 END) computes both device buckets in a single table scan.

</details>

---
### 6. Average Post Hiatus (Part 1)
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given a table of `posts`, for each user who posted at least twice in 2026, find the number of days (`days_between`) between their first post and last post of 2026. Order by `user_id` ascending.

**Sample Input (`posts`):**

| user_id | post_id | post_content | post_date |
| --- | --- | --- | --- |
| 151652 | 599415 | Need a hug | 2026-07-10 |
| 661093 | 624356 | Bed. Class 8-12. | 2026-07-29 |
| 423120 | 442549 | Go bears! | 2026-02-01 |
| 151652 | 667890 | Morning coffee | 2026-07-12 |
| 661093 | 712432 | Passed my SQL exam! | 2026-08-30 |

**Expected Output:**

| user_id | days_between |
| --- | --- |
| 151652 | 2 |
| 661093 | 32 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  user_id,
  CAST(julianday(MAX(post_date)) - julianday(MIN(post_date)) AS INTEGER) AS days_between
FROM posts
WHERE strftime('%Y', post_date) = '2026'
GROUP BY user_id
HAVING COUNT(post_id) >= 2
ORDER BY user_id ASC;
```

**Explanation:** Filter to 2026 posts, keep users with COUNT(post_id) >= 2, and subtract MIN(post_date) from MAX(post_date) via julianday().

</details>

---
### 7. Teams Power Users
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Write a query to identify the top 2 Power Users who sent the highest number of messages on Microsoft Teams in August 2026. Display `sender_id` and `message_count`, ordered from highest to lowest.

**Sample Input (`messages`):**

| message_id | sender_id | receiver_id | content | sent_date |
| --- | --- | --- | --- | --- |
| 901 | 3601 | 4500 | You up? | 2026-08-03 |
| 902 | 4500 | 3601 | Only if you're buying | 2026-08-03 |
| 743 | 3601 | 8752 | Let's take this offline | 2026-08-14 |
| 922 | 3601 | 4500 | Get on the call | 2026-08-10 |
| 811 | 8752 | 3601 | Sure thing | 2026-08-15 |
| 812 | 8752 | 4500 | Slides ready | 2026-08-20 |
| 601 | 4500 | 3601 | Older msg | 2026-07-28 |

**Expected Output:**

| sender_id | message_count |
| --- | --- |
| 3601 | 3 |
| 8752 | 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT sender_id, COUNT(message_id) AS message_count
FROM messages
WHERE sent_date >= '2026-08-01' AND sent_date < '2026-09-01'
GROUP BY sender_id
ORDER BY message_count DESC
LIMIT 2;
```

**Explanation:** Restrict rows to August 2026, count messages per sender_id, sort descending, and take the top 2.

</details>

---
### 8. Duplicate Job Listings
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given a table of `job_listings`, some companies accidentally posted the exact same job (`company_id`, `title`, and `description`) more than once. Write a query to count the number of distinct companies (`duplicate_companies`) that have duplicate job listings.

**Sample Input (`job_listings`):**

| job_id | company_id | title | description |
| --- | --- | --- | --- |
| 248 | 827 | Business Analyst | Evaluate workflows and KPIs |
| 149 | 845 | Business Analyst | Work with stakeholders on BRDs |
| 945 | 345 | Data Analyst | Analyze funnel metrics in SQL |
| 164 | 345 | Data Analyst | Analyze funnel metrics in SQL |
| 172 | 244 | Data Engineer | Build ETL pipelines |
| 199 | 244 | Data Engineer | Build ETL pipelines |

**Expected Output:**

| duplicate_companies |
| --- |
| 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH grouped_jobs AS (
  SELECT company_id, title, description, COUNT(job_id) AS job_count
  FROM job_listings
  GROUP BY company_id, title, description
  HAVING COUNT(job_id) > 1
)
SELECT COUNT(DISTINCT company_id) AS duplicate_companies
FROM grouped_jobs;
```

**Explanation:** Group by (company_id, title, description) to detect identical listings (HAVING COUNT > 1), then count distinct companies.

</details>

---
### 9. Cities With Completed Trades
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given `trades` and `users`, write a query to retrieve the top 3 cities that had the highest number of `'Completed'` trade orders. Return `city` and `total_orders`, sorted descending by `total_orders`.

**Table `trades`:**

| order_id | user_id | price | quantity | status | timestamp |
| --- | --- | --- | --- | --- | --- |
| 100101 | 111 | 9.8 | 10 | Cancelled | 2026-08-17 |
| 100102 | 111 | 10 | 10 | Completed | 2026-08-17 |
| 100259 | 148 | 5.1 | 35 | Completed | 2026-08-25 |
| 100264 | 148 | 4.8 | 40 | Completed | 2026-08-26 |
| 100305 | 300 | 10 | 15 | Completed | 2026-09-05 |
| 100400 | 178 | 9.9 | 15 | Completed | 2026-09-09 |

**Table `users`:**

| user_id | city | email |
| --- | --- | --- |
| 111 | San Francisco | a@test.com |
| 148 | Boston | b@test.com |
| 178 | San Francisco | c@test.com |
| 300 | Denver | d@test.com |

**Expected Output:**

| city | total_orders |
| --- | --- |
| San Francisco | 2 |
| Boston | 2 |
| Denver | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT u.city, COUNT(t.order_id) AS total_orders
FROM trades t
JOIN users u ON t.user_id = u.user_id
WHERE t.status = 'Completed'
GROUP BY u.city
ORDER BY total_orders DESC
LIMIT 3;
```

**Explanation:** Join trades with users to resolve each trader's city, filter to Completed status, and return the top 3 cities.

</details>

---
### 10. Average Review Ratings
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given the `reviews` table, compute the average star rating (`avg_stars`, rounded to 2 decimal places) for each product per month (`mth`, numeric month 1–12). Sort by `mth` ascending, then `product_id` ascending.

**Sample Input (`reviews`):**

| review_id | user_id | submit_date | product_id | stars |
| --- | --- | --- | --- | --- |
| 6171 | 123 | 2026-06-08 | 50001 | 4 |
| 7802 | 265 | 2026-06-10 | 69852 | 4 |
| 5293 | 362 | 2026-06-18 | 50001 | 3 |
| 6352 | 192 | 2026-07-26 | 69852 | 3 |
| 4517 | 981 | 2026-07-05 | 69852 | 2 |

**Expected Output:**

| mth | product_id | avg_stars |
| --- | --- | --- |
| 6 | 50001 | 3.5 |
| 6 | 69852 | 4 |
| 7 | 69852 | 2.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  CAST(strftime('%m', submit_date) AS INTEGER) AS mth,
  product_id,
  ROUND(AVG(stars), 2) AS avg_stars
FROM reviews
GROUP BY mth, product_id
ORDER BY mth ASC, product_id ASC;
```

**Explanation:** Extract the integer month with strftime('%m', submit_date), group by (mth, product_id), and compute ROUND(AVG(stars), 2).

</details>

---
### 11. Well Paid Employees
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given the `employees` table (which includes each employee's `manager_id`), find all employees who earn a strictly higher salary than their direct manager. Return `employee_id` and `employee_name`, ordered by `employee_id`.

**Sample Input (`employees`):**

| employee_id | name | salary | department_id | manager_id |
| --- | --- | --- | --- | --- |
| 1 | Emma Thompson | 3800 | 1 | 6 |
| 2 | Daniel Rodriguez | 2230 | 1 | 7 |
| 3 | Olivia Smith | 7000 | 1 | 8 |
| 6 | William Anderson | 4500 | 1 | NULL |
| 7 | Sophia Martinez | 2000 | 1 | 8 |
| 8 | James Wilson | 6500 | 1 | NULL |

**Expected Output:**

| employee_id | employee_name |
| --- | --- |
| 2 | Daniel Rodriguez |
| 3 | Olivia Smith |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT e.employee_id, e.name AS employee_name
FROM employees e
JOIN employees m ON e.manager_id = m.employee_id
WHERE e.salary > m.salary
ORDER BY e.employee_id ASC;
```

**Explanation:** Self-join employees on e.manager_id = m.employee_id so each row pairs an employee with their manager's salary.

</details>

---
### 12. Final Account Balance
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given a table of bank `transactions` with `transaction_type` (`'Deposit'` or `'Withdrawal'`), calculate the final balance for each `account_id`, ordered by `account_id` ascending.

**Sample Input (`transactions`):**

| transaction_id | account_id | amount | transaction_type |
| --- | --- | --- | --- |
| 123 | 101 | 10 | Deposit |
| 124 | 101 | 20 | Deposit |
| 125 | 101 | 5 | Withdrawal |
| 126 | 201 | 20 | Deposit |
| 128 | 201 | 10 | Withdrawal |

**Expected Output:**

| account_id | final_balance |
| --- | --- |
| 101 | 25 |
| 201 | 10 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  account_id,
  ROUND(SUM(CASE WHEN transaction_type = 'Deposit' THEN amount ELSE -amount END), 2) AS final_balance
FROM transactions
GROUP BY account_id
ORDER BY account_id ASC;
```

**Explanation:** Use CASE WHEN to negate Withdrawal amounts and sum by account_id.

</details>

---
### 13. App Click-through Rate (CTR)
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given an `events` table tracking app `'impression'` and `'click'` events in 2026, compute the click-through rate `ctr` (`100.0 * clicks / impressions`, rounded to 2 decimal places) for each `app_id`, ordered by `app_id` ascending.

**Sample Input (`events`):**

| app_id | event_type | timestamp |
| --- | --- | --- |
| 123 | impression | 2026-07-18 11:36:12 |
| 123 | impression | 2026-07-18 11:37:12 |
| 123 | click | 2026-07-18 11:37:42 |
| 234 | impression | 2026-07-18 14:15:12 |
| 234 | impression | 2026-07-18 14:15:40 |
| 234 | impression | 2026-07-18 14:16:00 |
| 234 | impression | 2026-07-18 14:16:10 |
| 234 | click | 2026-07-18 14:16:30 |

**Expected Output:**

| app_id | ctr |
| --- | --- |
| 123 | 50 |
| 234 | 25 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  app_id,
  ROUND(
    100.0 * SUM(CASE WHEN event_type = 'click' THEN 1 ELSE 0 END) /
    NULLIF(SUM(CASE WHEN event_type = 'impression' THEN 1 ELSE 0 END), 0),
    2
  ) AS ctr
FROM events
WHERE strftime('%Y', timestamp) = '2026'
GROUP BY app_id
ORDER BY app_id ASC;
```

**Explanation:** Multiply numerator by 100.0 to force floating-point division in SQLite, then round to 2 decimal places.

</details>

---
### 14. Second Day Confirmation
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given `emails` and `texts`, find the `user_id`s of users who did not confirm their signup on the first day, but confirmed (`signup_action = 'Confirmed'`) on the exact second day (1 day after `signup_date`). Return `user_id` sorted ascending.

**Table `emails`:**

| email_id | user_id | signup_date |
| --- | --- | --- |
| 125 | 7771 | 2026-06-14 |
| 433 | 1052 | 2026-07-09 |
| 500 | 8821 | 2026-07-10 |

**Table `texts`:**

| text_id | email_id | signup_action | action_date |
| --- | --- | --- | --- |
| 6878 | 125 | Confirmed | 2026-06-14 |
| 6997 | 433 | Not Confirmed | 2026-07-09 |
| 7000 | 433 | Confirmed | 2026-07-10 |
| 7012 | 500 | Confirmed | 2026-07-11 |

**Expected Output:**

| user_id |
| --- |
| 1052 |
| 8821 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT DISTINCT e.user_id
FROM emails e
JOIN texts t ON e.email_id = t.email_id
WHERE t.signup_action = 'Confirmed'
  AND DATE(t.action_date) = DATE(e.signup_date, '+1 day')
ORDER BY e.user_id ASC;
```

**Explanation:** Join emails and texts on email_id and compare DATE(t.action_date) = DATE(e.signup_date, '+1 day') with Confirmed status.

</details>

---
### 15. IBM db2 Product Analytics
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given `employees_db2` and `queries`, build a histogram showing how many unique queries (`unique_queries`) each employee ran in Q3 2026 (`'2026-07-01'` to `'2026-09-30'`), including employees with `0` queries. Return `unique_queries` and `employee_count` sorted by `unique_queries` ascending.

**Table `employees_db2`:**

| employee_id | full_name | gender |
| --- | --- | --- |
| 226 | Alex Rivera | M |
| 415 | Priya Nair | F |
| 512 | Samira Khan | F |
| 609 | Rohan Mehta | M |

**Table `queries`:**

| query_id | employee_id | query_starttime | execution_time |
| --- | --- | --- | --- |
| 1 | 226 | 2026-07-01 10:00:00 | 12 |
| 2 | 226 | 2026-07-05 11:00:00 | 15 |
| 3 | 415 | 2026-08-12 09:00:00 | 8 |
| 4 | 226 | 2026-08-15 14:00:00 | 20 |

**Expected Output:**

| unique_queries | employee_count |
| --- | --- |
| 0 | 2 |
| 1 | 1 |
| 3 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH emp_queries AS (
  SELECT
    e.employee_id,
    COUNT(DISTINCT q.query_id) AS unique_queries
  FROM employees_db2 e
  LEFT JOIN queries q
    ON e.employee_id = q.employee_id
   AND q.query_starttime >= '2026-07-01'
   AND q.query_starttime < '2026-10-01'
  GROUP BY e.employee_id
)
SELECT unique_queries, COUNT(employee_id) AS employee_count
FROM emp_queries
GROUP BY unique_queries
ORDER BY unique_queries ASC;
```

**Explanation:** Put the date filter inside the LEFT JOIN's ON clause so employees with zero Q3 queries are preserved with count 0.

</details>

---
### 16. Cards Issued Difference
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given `monthly_cards_issued`, write a query to output each credit card (`card_name`) and the `difference` between its highest and lowest monthly `issued_amount`, ordered from largest difference to smallest.

**Sample Input (`monthly_cards_issued`):**

| card_name | issued_amount | issue_month | issue_year |
| --- | --- | --- | --- |
| Chase Sapphire Reserve | 170000 | 1 | 2026 |
| Chase Sapphire Reserve | 175000 | 2 | 2026 |
| Chase Sapphire Reserve | 180000 | 3 | 2026 |
| Chase Freedom Flex | 65000 | 1 | 2026 |
| Chase Freedom Flex | 70000 | 2 | 2026 |

**Expected Output:**

| card_name | difference |
| --- | --- |
| Chase Sapphire Reserve | 10000 |
| Chase Freedom Flex | 5000 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  card_name,
  MAX(issued_amount) - MIN(issued_amount) AS difference
FROM monthly_cards_issued
GROUP BY card_name
ORDER BY difference DESC;
```

**Explanation:** Group by card_name and subtract MIN(issued_amount) from MAX(issued_amount).

</details>

---
### 17. Compressed Mean
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given `items_per_order` showing how many orders (`order_occurrences`) had `item_count` items, calculate the mean number of items per order (`mean`) rounded to 1 decimal place.

**Sample Input (`items_per_order`):**

| item_count | order_occurrences |
| --- | --- |
| 1 | 500 |
| 2 | 1000 |
| 3 | 800 |
| 4 | 1000 |

**Expected Output:**

| mean |
| --- |
| 2.7 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(1.0 * SUM(item_count * order_occurrences) / SUM(order_occurrences), 1) AS mean
FROM items_per_order;
```

**Explanation:** Compute the weighted average by dividing total items (item_count * order_occurrences) by total orders (SUM(order_occurrences)).

</details>

---
### 18. Pharmacy Analytics (Part 1)
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given `pharmacy_sales`, find the top 3 most profitable drugs (`total_profit = total_sales - cogs`) and return `drug` and `total_profit` (rounded to 2 decimals) sorted descending.

**Sample Input (`pharmacy_sales`):**

| product_id | units_sold | total_sales | cogs | manufacturer | drug |
| --- | --- | --- | --- | --- | --- |
| 9 | 37410 | 293452.54 | 208876.01 | Eli Lilly | Zyprexa |
| 34 | 94698 | 600997.19 | 521182.16 | AstraZeneca | Surmontil |
| 61 | 77023 | 500101.61 | 419174.97 | Biogen | Varicose Relief |
| 136 | 144814 | 1084258 | 1006447.73 | Biogen | Burkhart |

**Expected Output:**

| drug | total_profit |
| --- | --- |
| Zyprexa | 84576.53 |
| Varicose Relief | 80926.64 |
| Surmontil | 79815.03 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  drug,
  ROUND(total_sales - cogs, 2) AS total_profit
FROM pharmacy_sales
ORDER BY total_profit DESC
LIMIT 3;
```

**Explanation:** Subtract cogs from total_sales for each drug, order descending, and limit to the top 3.

</details>

---
### 19. Pharmacy Analytics (Part 2)
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
Given `pharmacy_losses`, identify manufacturers whose drugs incurred financial losses (`cogs > total_sales`). Return `manufacturer`, `drug_count`, and `total_loss` (positive magnitude rounded to 2 decimals), ordered by `total_loss` descending.

**Sample Input (`pharmacy_losses`):**

| product_id | units_sold | total_sales | cogs | manufacturer | drug |
| --- | --- | --- | --- | --- | --- |
| 156 | 89514 | 3130097 | 3427421.73 | Biogen | Acyclovir |
| 25 | 222331 | 2753546 | 2974975.36 | AbbVie | Lamivudine |
| 50 | 90484 | 2521023.73 | 2742445.9 | Eli Lilly | Dermasorb |
| 72 | 112000 | 3100000 | 3350000 | Biogen | Avonex |
| 81 | 40000 | 1500000 | 900000 | Pfizer | Lipitor |

**Expected Output:**

| manufacturer | drug_count | total_loss |
| --- | --- | --- |
| Biogen | 2 | 547324.73 |
| AbbVie | 1 | 221429.36 |
| Eli Lilly | 1 | 221422.17 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  manufacturer,
  COUNT(drug) AS drug_count,
  ROUND(SUM(cogs - total_sales), 2) AS total_loss
FROM pharmacy_losses
WHERE cogs > total_sales
GROUP BY manufacturer
ORDER BY total_loss DESC;
```

**Explanation:** Filter to loss-making rows (cogs > total_sales), then aggregate count and positive loss sum per manufacturer.

</details>

---
### 20. Pharmacy Analytics (Part 3)
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **LinkedIn**

**Problem:**
Given `manufacturer_sales`, calculate total drug sales per `manufacturer` rounded to the nearest million and formatted as `'$X million'`. Sort by total sales descending, then `manufacturer` ascending.

**Sample Input (`manufacturer_sales`):**

| product_id | units_sold | total_sales | cogs | manufacturer | drug |
| --- | --- | --- | --- | --- | --- |
| 94 | 132362 | 2041758.41 | 1373721.7 | Biogen | UP and UP |
| 9 | 37410 | 293452.54 | 208876.01 | Eli Lilly | Zyprexa |
| 50 | 90484 | 2521023.73 | 2742445.9 | Eli Lilly | Dermasorb |
| 61 | 77023 | 2500101.61 | 1419174.97 | Biogen | Varicose Relief |

**Expected Output:**

| manufacturer | sales_mil |
| --- | --- |
| Biogen | $5 million |
| Eli Lilly | $3 million |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  manufacturer,
  '$' || CAST(ROUND(SUM(total_sales) / 1000000.0, 0) AS INTEGER) || ' million' AS sales_mil
FROM manufacturer_sales
GROUP BY manufacturer
ORDER BY SUM(total_sales) DESC, manufacturer ASC;
```

**Explanation:** Divide SUM(total_sales) by 1,000,000, round to integer, concatenate '$... million' with ||, and sort by raw SUM(total_sales) DESC.

</details>

---
### 21. Patient Support Analysis (Part 1)
**Difficulty:** Easy | **Topic:** Group By, Having & String Operations | Company Pattern: **Amazon**

**Problem:**
UnitedHealth tracks support calls in `callers`. Write a query to count how many distinct policy holders (`policy_holder_count`) made 3 or more calls.

**Sample Input (`callers`):**

| policy_holder_id | case_id | call_category | call_date | call_duration_secs |
| --- | --- | --- | --- | --- |
| 50837000 | dc63-4435 | benefits | 2026-03-01 | 205 |
| 50837000 | 41a6-8e09 | claims | 2026-03-02 | 254 |
| 50837000 | fa12-991a | billing | 2026-03-03 | 180 |
| 50912345 | 7086-41d5 | claims | 2026-03-04 | 300 |
| 50912345 | 8891-21aa | claims | 2026-03-05 | 140 |
| 60111222 | 9910-55bc | billing | 2026-03-06 | 90 |
| 60111222 | 9910-55bd | billing | 2026-03-07 | 110 |
| 60111222 | 9910-55be | claims | 2026-03-08 | 220 |

**Expected Output:**

| policy_holder_count |
| --- |
| 2 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH frequent_callers AS (
  SELECT policy_holder_id
  FROM callers
  GROUP BY policy_holder_id
  HAVING COUNT(case_id) >= 3
)
SELECT COUNT(policy_holder_id) AS policy_holder_count
FROM frequent_callers;
```

**Explanation:** Group calls by policy_holder_id with HAVING COUNT(case_id) >= 3, then count the qualifying holders.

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
### 23. Sending vs. Opening Snaps
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `activities` and `age_breakdown`, calculate for each `age_bucket` the percentage of total time spent sending (`send_perc`) vs opening (`open_perc`) snaps, rounded to 2 decimal places (`100.0 * time / total_time`). Only include `'send'` and `'open'` activities and order by `age_bucket`.

**Table `activities`:**

| activity_id | user_id | activity_type | time_spent | activity_date |
| --- | --- | --- | --- | --- |
| 7274 | 123 | open | 4.5 | 2026-06-22 |
| 2425 | 123 | send | 3.5 | 2026-06-22 |
| 1413 | 456 | send | 5.67 | 2026-06-23 |
| 1414 | 789 | chat | 11 | 2026-06-25 |
| 2536 | 456 | open | 3 | 2026-06-25 |

**Table `age_breakdown`:**

| user_id | age_bucket |
| --- | --- |
| 123 | 31-35 |
| 456 | 26-30 |
| 789 | 21-25 |

**Expected Output:**

| age_bucket | send_perc | open_perc |
| --- | --- | --- |
| 26-30 | 65.4 | 34.6 |
| 31-35 | 43.75 | 56.25 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ab.age_bucket,
  ROUND(100.0 * SUM(CASE WHEN a.activity_type = 'send' THEN a.time_spent ELSE 0 END) / SUM(a.time_spent), 2) AS send_perc,
  ROUND(100.0 * SUM(CASE WHEN a.activity_type = 'open' THEN a.time_spent ELSE 0 END) / SUM(a.time_spent), 2) AS open_perc
FROM activities a
JOIN age_breakdown ab ON a.user_id = ab.user_id
WHERE a.activity_type IN ('send', 'open')
GROUP BY ab.age_bucket
ORDER BY ab.age_bucket ASC;
```

**Explanation:** Join activities with age_breakdown, restrict to send/open, and compute each activity's percentage share of the bucket sum.

</details>

---
### 24. Tweets' Rolling Averages
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `daily_tweets` (`user_id`, `tweet_date`, `tweet_count`), calculate the 3-day rolling average of tweets (`rolling_avg_3d`, rounded to 2 decimal places) for each user across their ordered dates (current day + up to 2 preceding rows). Order by `user_id`, `tweet_date`.

**Sample Input (`daily_tweets`):**

| user_id | tweet_date | tweet_count |
| --- | --- | --- |
| 111 | 2026-06-01 | 2 |
| 111 | 2026-06-02 | 1 |
| 111 | 2026-06-03 | 3 |
| 111 | 2026-06-04 | 4 |
| 111 | 2026-06-05 | 5 |
| 222 | 2026-06-01 | 6 |
| 222 | 2026-06-02 | 2 |

**Expected Output:**

| user_id | tweet_date | rolling_avg_3d |
| --- | --- | --- |
| 111 | 2026-06-01 | 2 |
| 111 | 2026-06-02 | 1.5 |
| 111 | 2026-06-03 | 2 |
| 111 | 2026-06-04 | 2.67 |
| 111 | 2026-06-05 | 4 |
| 222 | 2026-06-01 | 6 |
| 222 | 2026-06-02 | 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  user_id,
  tweet_date,
  ROUND(
    AVG(tweet_count) OVER (
      PARTITION BY user_id
      ORDER BY tweet_date ASC
      ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ),
    2
  ) AS rolling_avg_3d
FROM daily_tweets
ORDER BY user_id ASC, tweet_date ASC;
```

**Explanation:** Window frame ROWS BETWEEN 2 PRECEDING AND CURRENT ROW computes the moving average over the current day and 2 prior rows per user.

</details>

---
### 25. Highest-Grossing Items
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
### 26. Top Three Salaries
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
### 27. Signup Activation Rate
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `signup_emails` and `activation_texts`, compute the user activation rate (`confirm_rate` = confirmed users / total signed-up users, rounded to 2 decimal places). Not every signup has a matching text row.

**Table `signup_emails`:**

| email_id | user_id | signup_date |
| --- | --- | --- |
| 125 | 7771 | 2026-06-14 |
| 236 | 6950 | 2026-07-01 |
| 433 | 1052 | 2026-07-09 |
| 511 | 2004 | 2026-07-12 |

**Table `activation_texts`:**

| text_id | email_id | signup_action |
| --- | --- | --- |
| 6878 | 125 | Confirmed |
| 6920 | 236 | Not Confirmed |
| 6994 | 236 | Confirmed |

**Expected Output:**

| confirm_rate |
| --- |
| 0.5 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(
    1.0 * COUNT(DISTINCT CASE WHEN t.signup_action = 'Confirmed' THEN e.email_id END) /
    COUNT(DISTINCT e.email_id),
    2
  ) AS confirm_rate
FROM signup_emails e
LEFT JOIN activation_texts t ON e.email_id = t.email_id;
```

**Explanation:** LEFT JOIN preserves signups with no text records; COUNT(DISTINCT ...) ensures multiple texts for one user don't skew the denominator.

</details>

---
### 28. Spotify Streaming History
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `songs_history` and `songs_weekly`, combine historical song plays with weekly plays recorded on or before `'2026-08-04'`. Output `user_id`, `song_id`, and cumulative `song_plays` ordered by `song_plays` descending, then `user_id` ascending.

**Table `songs_history`:**

| history_id | user_id | song_id | song_plays |
| --- | --- | --- | --- |
| 10011 | 777 | 1238 | 11 |
| 12452 | 695 | 4520 | 1 |

**Table `songs_weekly`:**

| user_id | song_id | listen_time |
| --- | --- | --- |
| 777 | 1238 | 2026-08-01 12:00:00 |
| 777 | 1238 | 2026-08-03 15:00:00 |
| 695 | 4520 | 2026-08-04 08:00:00 |
| 695 | 9852 | 2026-08-04 18:00:00 |
| 777 | 1238 | 2026-08-07 10:00:00 |

**Expected Output:**

| user_id | song_id | song_plays |
| --- | --- | --- |
| 777 | 1238 | 13 |
| 695 | 4520 | 2 |
| 695 | 9852 | 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH combined AS (
  SELECT user_id, song_id, song_plays
  FROM songs_history
  UNION ALL
  SELECT user_id, song_id, COUNT(*) AS song_plays
  FROM songs_weekly
  WHERE DATE(listen_time) <= '2026-08-04'
  GROUP BY user_id, song_id
)
SELECT user_id, song_id, SUM(song_plays) AS song_plays
FROM combined
GROUP BY user_id, song_id
ORDER BY song_plays DESC, user_id ASC;
```

**Explanation:** Aggregate weekly plays up to 2026-08-04, UNION ALL with historical totals, and sum by (user_id, song_id).

</details>

---
### 29. Supercloud Customer
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
A 'Supercloud Customer' has purchased at least one product from every `product_category` in `cloud_products`. Given `customer_contracts` and `cloud_products`, return `customer_id` of all Supercloud customers sorted ascending.

**Table `customer_contracts`:**

| customer_id | product_id | amount |
| --- | --- | --- |
| 1 | 1 | 1000 |
| 1 | 3 | 2000 |
| 1 | 5 | 1500 |
| 2 | 2 | 3000 |
| 2 | 6 | 2000 |

**Table `cloud_products`:**

| product_id | product_category | product_name |
| --- | --- | --- |
| 1 | Analytics | Azure Databricks |
| 2 | Analytics | Azure Stream Analytics |
| 3 | Containers | Azure Kubernetes |
| 5 | Compute | Azure Functions |
| 6 | Compute | Azure VMs |

**Expected Output:**

| customer_id |
| --- |
| 1 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT c.customer_id
FROM customer_contracts c
JOIN cloud_products p ON c.product_id = p.product_id
GROUP BY c.customer_id
HAVING COUNT(DISTINCT p.product_category) = (
  SELECT COUNT(DISTINCT product_category) FROM cloud_products
)
ORDER BY c.customer_id ASC;
```

**Explanation:** Join contracts to products and compare each customer's distinct category count against the total distinct categories in cloud_products.

</details>

---
### 30. Odd and Even Measurements
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `measurements` from a Google sensor, for each calendar date (`measurement_day`), compute the sum of odd-numbered measurements (`odd_sum`) and even-numbered measurements (`even_sum`) based on chronological `measurement_time` order within that day. Order by `measurement_day`.

**Sample Input (`measurements`):**

| measurement_id | measurement_value | measurement_time |
| --- | --- | --- |
| 131233 | 1109.51 | 2026-07-10 09:00:00 |
| 135211 | 1662.74 | 2026-07-10 11:00:00 |
| 523542 | 1246.24 | 2026-07-10 13:15:00 |
| 143562 | 1124.5 | 2026-07-11 15:00:00 |
| 346462 | 1234.14 | 2026-07-11 16:45:00 |

**Expected Output:**

| measurement_day | odd_sum | even_sum |
| --- | --- | --- |
| 2026-07-10 | 2355.75 | 1662.74 |
| 2026-07-11 | 1124.5 | 1234.14 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
WITH numbered AS (
  SELECT
    DATE(measurement_time) AS measurement_day,
    measurement_value,
    ROW_NUMBER() OVER (PARTITION BY DATE(measurement_time) ORDER BY measurement_time ASC) AS rn
  FROM measurements
)
SELECT
  measurement_day,
  ROUND(SUM(CASE WHEN rn % 2 = 1 THEN measurement_value ELSE 0 END), 2) AS odd_sum,
  ROUND(SUM(CASE WHEN rn % 2 = 0 THEN measurement_value ELSE 0 END), 2) AS even_sum
FROM numbered
GROUP BY measurement_day
ORDER BY measurement_day ASC;
```

**Explanation:** Number readings per day via ROW_NUMBER(), then conditionally sum odd (rn % 2 = 1) vs even (rn % 2 = 0) rows.

</details>

---
### 31. Swapped Food Delivery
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
### 32. FAANG Stock Min-Max (Part 1)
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
### 33. Best-Selling Product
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
### 34. User Shopping Sprees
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
### 35. Histogram of Users and Purchases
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
### 36. Compressed Mode
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `items_mode` (`item_count`, `order_occurrences`), find the mode(s) of items per order (`mode`) — i.e. the `item_count` with the highest `order_occurrences`. Order by `mode` ascending.

**Sample Input (`items_mode`):**

| item_count | order_occurrences |
| --- | --- |
| 1 | 500 |
| 2 | 1000 |
| 3 | 800 |
| 4 | 1000 |

**Expected Output:**

| mode |
| --- |
| 2 |
| 4 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT item_count AS mode
FROM items_mode
WHERE order_occurrences = (SELECT MAX(order_occurrences) FROM items_mode)
ORDER BY mode ASC;
```

**Explanation:** Select all item_count rows whose order_occurrences equals the global maximum, preserving multimodal ties.

</details>

---
### 37. Card Launch Success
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
### 38. International Call Percentage
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Twitter / X**

**Problem:**
Given `phone_calls` and `phone_info`, calculate the percentage of calls (`international_calls_pct`, rounded to 1 decimal place) where the caller and receiver are in different countries.

**Table `phone_calls`:**

| caller_id | receiver_id | call_time |
| --- | --- | --- |
| 1 | 2 | 2026-07-04 10:13:49 |
| 1 | 5 | 2026-07-04 19:15:49 |
| 3 | 4 | 2026-07-04 20:15:49 |
| 4 | 5 | 2026-07-05 09:00:00 |

**Table `phone_info`:**

| caller_id | country_id | network | phone_number |
| --- | --- | --- | --- |
| 1 | US | Verizon | +1-212-897-1964 |
| 2 | US | Verizon | +1-703-346-9529 |
| 3 | US | Verizon | +1-650-828-4774 |
| 4 | US | T-Mobile | +1-415-224-0000 |
| 5 | IN | Jio | +91-98111-00001 |

**Expected Output:**

| international_calls_pct |
| --- |
| 50 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(
    100.0 * SUM(CASE WHEN c_info.country_id <> r_info.country_id THEN 1 ELSE 0 END) / COUNT(*),
    1
  ) AS international_calls_pct
FROM phone_calls pc
JOIN phone_info c_info ON pc.caller_id = c_info.caller_id
JOIN phone_info r_info ON pc.receiver_id = r_info.caller_id;
```

**Explanation:** Join phone_info twice (once for caller_id, once for receiver_id) and compute the percentage of mismatched countries.

</details>

---
### 39. Patient Support Analysis (Part 2)
**Difficulty:** Medium | **Topic:** Cohort Retention & Date Analysis | Company Pattern: **Spotify**

**Problem:**
Given `callers_uncat`, compute the percentage of support calls (`uncategorised_call_pct`, rounded to 1 decimal place) whose `call_category` is missing (`NULL`) or `'n/a'`.

**Sample Input (`callers_uncat`):**

| policy_holder_id | case_id | call_category | call_received |
| --- | --- | --- | --- |
| 52481621 | a94c-221a | NULL | 2026-01-17 |
| 51435044 | f0b5-0eb0 | n/a | 2026-01-18 |
| 52082925 | 289b-d7e8 | benefits | 2026-01-18 |
| 54624612 | 62c2-d9a3 | claims | 2026-01-19 |
| 55110022 | 77ab-90ef | billing | 2026-01-20 |

**Expected Output:**

| uncategorised_call_pct |
| --- |
| 40 |

<details>
<summary>View Optimal Solution & Explanation</summary>

```sql
SELECT
  ROUND(
    100.0 * SUM(CASE WHEN call_category IS NULL OR call_category = 'n/a' THEN 1 ELSE 0 END) / COUNT(*),
    1
  ) AS uncategorised_call_pct
FROM callers_uncat;
```

**Explanation:** Check both IS NULL and = 'n/a' inside CASE WHEN, divide by COUNT(*), and round to 1 decimal place.

</details>

---
### 40. Highest Cost Orders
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
### 41. New Products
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
### 42. Salaries Differences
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
### 43. Finding Updated Records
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
### 44. Users By Average Session Time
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
### 45. Acceptance Rate By Date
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
### 46. Finding User Purchases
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
### 47. Workers With The Highest Salaries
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
### 48. Bikes Last Used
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
### 49. Premium vs Freemium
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
### 50. Average Salaries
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
### 51. Customer Details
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
### 52. Number Of Bathrooms And Bedrooms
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
### 53. Risky Projects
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
### 54. Activity Rank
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
### 55. Finding Purchases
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
### 56. Meta/Facebook Accounts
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
### 57. Number of Streets Per Zip Code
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
### 58. Ranking Most Active Guests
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
### 59. Number Of Units Per Nationality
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
### 60. No Order Customers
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
### 61. Apple Product Counts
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
### 62. Spam Posts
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
### 63. Find the percentage of shipable orders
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
### 64. Matching Similar Hosts and Guests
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
### 65. Income By Title and Gender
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
### 66. Popularity of Hack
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
### 67. Top Cool Votes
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
### 68. Reviews of Categories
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
### 69. Top Businesses With Most Reviews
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
### 70. Lyft Driver Wages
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
### 71. Artist Appearance Count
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
### 72. Top Ranked Songs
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
### 73. Largest Olympics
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
### 74. Order Details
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
### 75. Highest Target Under Manager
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
### 76. Highest Salary In Department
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
### 77. Employee and Manager Salaries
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
### 78. Titanic Survivors and Non-Survivors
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
### 79. Workers by Department Since April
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
### 80. April Admin Employees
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
### 81. Count Occurrences Of Words In Drafts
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
### 82. Customer Revenue In March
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
### 83. Processed Ticket Rate By Type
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
### 84. Number of violations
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
### 85. Churro Activity Date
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
### 86. Most Profitable Financial Company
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
### 87. MacBookPro User Event Count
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
### 88. Top 10 Songs 2010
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
### 89. Host Popularity Rental Prices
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
### 90. Find Students At Median Writing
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
### 91. User with Most Approved Flags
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
### 92. Flags per Video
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
### 93. Election Results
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
### 94. Premium Accounts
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
### 95. Number of Shipments Per Month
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
### 96. Unique Users Per Client Per Month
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
### 97. Share of Active Users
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
