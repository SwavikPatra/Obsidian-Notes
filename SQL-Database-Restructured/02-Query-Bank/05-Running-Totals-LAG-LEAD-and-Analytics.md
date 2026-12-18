---
tags:
  - topic/query-bank
  - pattern/analytics
  - db/postgresql
---

# Query Pattern 05: Running Totals, `LAG`/`LEAD` & Analytics

Running balances, period-over-period growth, moving averages, and cohort retention.

---

## Tier 1: Must Write Live `#tier/1`

### 1. Running Account Balance (`SUM() OVER` with Explicit `ROWS`) `#tier/1`
Given `bank_transactions(id, account_id, txn_time, amount)`, compute the cumulative running balance per account ordered by transaction time.

> [!answer]- Solution & Explanation
> Specify `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` and include `id` in `ORDER BY` so two transactions at the exact same timestamp do not receive identical combined totals (as default `RANGE` would do).
> ```sql
> SELECT id, account_id, txn_time, amount,
>        SUM(amount) OVER (
>            PARTITION BY account_id
>            ORDER BY txn_time ASC, id ASC
>            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
>        ) AS running_balance
> FROM bank_transactions;
> ```

---

### 2. Daily Revenue Difference & Percentage Growth (`LAG`) `#tier/1`
Given `daily_sales(sale_date, revenue)`, calculate the day-over-day dollar change and percentage growth.

> [!answer]- Solution & Explanation
> ```sql
> SELECT sale_date, revenue,
>        revenue - LAG(revenue) OVER (ORDER BY sale_date) AS diff,
>        ROUND(
>            100.0 * (revenue - LAG(revenue) OVER (ORDER BY sale_date))
>            / NULLIF(LAG(revenue) OVER (ORDER BY sale_date), 0),
>            2
>        ) AS pct_growth
> FROM daily_sales;
> ```

---

### 3. Days Between Consecutive Customer Orders (`LEAD`) `#tier/1`
Given `customer_orders(customer_id, order_date, amount)`, compute the number of days until each customer's next order.

> [!answer]- Solution & Explanation
> ```sql
> -- PostgreSQL (DATE - DATE returns integer days)
> SELECT customer_id, order_date,
>        LEAD(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) - order_date AS days_to_next
> FROM customer_orders;
>
> -- MySQL
> -- DATEDIFF(LEAD(order_date) OVER (PARTITION BY customer_id ORDER BY order_date), order_date)
> ```

---

### 4. Accounts Whose Running Balance Ever Dropped Below Zero `#tier/1`
Given `transactions(id, account_id, amount)`, find all accounts whose running balance ever went negative.

> [!answer]- Solution & Explanation
> ```sql
> WITH running AS (
>     SELECT account_id,
>            SUM(amount) OVER (
>                PARTITION BY account_id
>                ORDER BY id ASC
>                ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
>            ) AS balance
>     FROM transactions
> )
> SELECT DISTINCT account_id
> FROM running
> WHERE balance < 0;
> ```

---

## Tier 2: Should Know `#tier/2`

### 5. Monthly Revenue & Month-over-Month Growth (`DATE_TRUNC` + `LAG`) `#tier/2`
Given `orders(order_date, amount)`, compute monthly revenue and MoM growth percentage over the last 12 months.

> [!answer]- Solution & Explanation
> Pull 13 months so the first of the 12 target months has a prior month for `LAG()`.
> ```sql
> WITH monthly AS (
>     SELECT DATE_TRUNC('month', order_date) AS month,
>            SUM(amount) AS revenue
>     FROM orders
>     WHERE order_date >= DATE_TRUNC('month', CURRENT_DATE) - INTERVAL '12 months'
>     GROUP BY 1
> )
> SELECT month, revenue,
>        ROUND(
>            100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
>            / NULLIF(LAG(revenue) OVER (ORDER BY month), 0),
>            2
>        ) AS mom_growth_pct
> FROM monthly
> ORDER BY month;
> -- MySQL: replace DATE_TRUNC('month', order_date) with DATE_FORMAT(order_date, '%Y-%m-01')
> ```

---

### 6. 7-Day Moving Average (`ROWS` vs Calendar `RANGE`) `#tier/2`
Given `stock_prices(ticker, price_date, price)`, compute a 7-day moving average per ticker.

> [!answer]- Solution & Explanation
> ```sql
> -- 7-trading-row moving average
> SELECT ticker, price_date, price,
>        AVG(price) OVER (
>            PARTITION BY ticker
>            ORDER BY price_date
>            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
>        ) AS ma_7_rows
> FROM stock_prices;
>
> -- True 7-calendar-day window (PostgreSQL supports INTERVAL in RANGE)
> SELECT ticker, price_date, price,
>        AVG(price) OVER (
>            PARTITION BY ticker
>            ORDER BY price_date
>            RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
>        ) AS ma_7_calendar
> FROM stock_prices;
> ```

---

### 7. Day-1, Day-7, and Day-30 User Retention `#tier/2`
Given `users(id, signup_date)` and `logins(user_id, login_date)`, compute D1, D7, and D30 retention percentages.

> [!answer]- Solution & Explanation
> Use `LEFT JOIN` so users who never logged back in remain in the denominator (`COUNT(DISTINCT u.id)`).
> ```sql
> SELECT
>     COUNT(DISTINCT u.id) AS cohort_size,
>     ROUND(100.0 * COUNT(DISTINCT u.id) FILTER (WHERE l.login_date = u.signup_date + 1)  / COUNT(DISTINCT u.id), 2) AS d1_pct,
>     ROUND(100.0 * COUNT(DISTINCT u.id) FILTER (WHERE l.login_date = u.signup_date + 7)  / COUNT(DISTINCT u.id), 2) AS d7_pct,
>     ROUND(100.0 * COUNT(DISTINCT u.id) FILTER (WHERE l.login_date = u.signup_date + 30) / COUNT(DISTINCT u.id), 2) AS d30_pct
> FROM users u
> LEFT JOIN logins l ON l.user_id = u.id;
> -- MySQL: use COUNT(DISTINCT CASE WHEN l.login_date = DATE_ADD(u.signup_date, INTERVAL 1 DAY) THEN u.id END)
> ```

---

### 8. Users Active >= 5 Distinct Days in Last Month + Avg Daily Actions `#tier/2`
Given `user_activity(user_id, session_date, actions_count)`, find users active on at least 5 distinct days in the last month and compute their average daily actions.

> [!answer]- Solution & Explanation
> Collapse multiple sessions per day in a CTE first so `AVG(actions)` is a true daily average rather than a per-session average.
> ```sql
> WITH daily AS (
>     SELECT user_id, session_date, SUM(actions_count) AS actions
>     FROM user_activity
>     WHERE session_date >= CURRENT_DATE - INTERVAL '1 month'
>     GROUP BY user_id, session_date
> )
> SELECT user_id,
>        COUNT(*) AS active_days,
>        AVG(actions) AS avg_daily_actions
> FROM daily
> GROUP BY user_id
> HAVING COUNT(*) >= 5;
> ```

---

### 9. Users Spending Above Overall Average in Last 30 Days `#tier/2`
Given `orders(id, user_id, amount, order_date)`, find users whose total spend in the last 30 days exceeds the average spend across active users in that period.

> [!answer]- Solution & Explanation
> ```sql
> WITH user_spend AS (
>     SELECT user_id, SUM(amount) AS spend
>     FROM orders
>     WHERE order_date >= CURRENT_DATE - INTERVAL '30 days'
>     GROUP BY user_id
> ),
> avg_spend AS (
>     SELECT AVG(spend) AS avg_val FROM user_spend
> )
> SELECT u.user_id, u.spend
> FROM user_spend u
> CROSS JOIN avg_spend a
> WHERE u.spend > a.avg_val;
> ```
