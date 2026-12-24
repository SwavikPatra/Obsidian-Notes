---
tags:
  - topic/query-bank
  - pattern/dates-pivots
  - db/postgresql
---

# Query Pattern 06: Date Ranges, Strings & Pivots

Sargable timestamp filters, time elapsed calculations, string parsing, and cross-tab pivots.

---

## Tier 1: Must Write Live `#tier/1`

### 1. Index-Friendly (Sargable) Date Range Filters `#tier/1`
Given `orders(id, created_at)`, fetch orders from the last 7 days and orders from the previous calendar month without breaking an index on `created_at`.

> [!answer]- Solution & Explanation
> Keep `created_at` bare on the left side of the comparison; never wrap it in `DATE_TRUNC()` or `EXTRACT()`.
> ```sql
> -- Last 7 days
> SELECT id, created_at
> FROM orders
> WHERE created_at >= CURRENT_DATE - INTERVAL '7 days';
>
> -- Previous calendar month (half-open range)
> SELECT id, created_at
> FROM orders
> WHERE created_at >= DATE_TRUNC('month', CURRENT_DATE) - INTERVAL '1 month'
>   AND created_at <  DATE_TRUNC('month', CURRENT_DATE);
> ```

---

### 2. Pivoting Rows into Columns with Conditional Aggregation `#tier/1`
Given `sales(rep_id, month, amount)`, pivot monthly sales into one row per rep (`jan`, `feb`, `mar`).

> [!answer]- Solution & Explanation
> ```sql
> SELECT rep_id,
>        COALESCE(SUM(amount) FILTER (WHERE month = 'Jan'), 0) AS jan,
>        COALESCE(SUM(amount) FILTER (WHERE month = 'Feb'), 0) AS feb,
>        COALESCE(SUM(amount) FILTER (WHERE month = 'Mar'), 0) AS mar
> FROM sales
> GROUP BY rep_id;
> -- Portable ANSI/MySQL: COALESCE(SUM(CASE WHEN month = 'Jan' THEN amount END), 0) AS jan
> ```

---

## Tier 2: Should Know `#tier/2`

### 3. Splitting & Capitalizing Full Names `#tier/2`
Given `employees(id, name)` with values like `'john smith'`, return capitalized `first_name` and `last_name` columns.

> [!answer]- Solution & Explanation
> ```sql
> -- PostgreSQL
> SELECT id,
>        INITCAP(SPLIT_PART(name, ' ', 1)) AS first_name,
>        INITCAP(SPLIT_PART(name, ' ', 2)) AS last_name
> FROM employees;
>
> -- MySQL
> SELECT id,
>        CONCAT(UPPER(LEFT(SUBSTRING_INDEX(name, ' ', 1), 1)), LOWER(SUBSTRING(SUBSTRING_INDEX(name, ' ', 1), 2))) AS first_name,
>        CONCAT(UPPER(LEFT(SUBSTRING_INDEX(name, ' ', -1), 1)), LOWER(SUBSTRING(SUBSTRING_INDEX(name, ' ', -1), 2))) AS last_name
> FROM employees;
> ```

---

### 4. Time Elapsed Since Each User's First Page View `#tier/2`
Given `page_views(user_id, view_time)`, compute the interval elapsed since each user's very first view for every row.

> [!answer]- Solution & Explanation
> ```sql
> SELECT user_id, view_time,
>        view_time - MIN(view_time) OVER (PARTITION BY user_id) AS since_first_view
> FROM page_views;
> -- MySQL: TIMESTAMPDIFF(SECOND, MIN(view_time) OVER (PARTITION BY user_id), view_time)
> ```

---

## Tier 3: Bonus / Parked `#tier/3`

> [!faq]- Collapsed Tier 3 Problems (Ordered String Aggregation)
> ### 5. Building Ordered Flight Itineraries (`STRING_AGG`) `#tier/3`
> Given `flight_legs(flight_id, departure_city, arrival_city, leg_number)`, build `'NYC -> ORD -> DEN -> LAX'` per flight.
> ```sql
> -- PostgreSQL
> SELECT flight_id,
>        (ARRAY_AGG(departure_city ORDER BY leg_number))[1]
>        || ' -> ' || STRING_AGG(arrival_city, ' -> ' ORDER BY leg_number) AS itinerary
> FROM flight_legs
> GROUP BY flight_id;
>
> -- MySQL
> SELECT flight_id,
>        CONCAT(SUBSTRING_INDEX(GROUP_CONCAT(departure_city ORDER BY leg_number), ',', 1), ' -> ',
>               GROUP_CONCAT(arrival_city ORDER BY leg_number SEPARATOR ' -> ')) AS itinerary
> FROM flight_legs
> GROUP BY flight_id;
> ```
