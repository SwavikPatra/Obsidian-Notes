---
tags:
  - topic/database-design
  - topic/normalization
  - db/postgresql
---

# Normalization, Denormalization & ER Modeling

## 1. One-Line Definition
Normalization structures relational tables around functional dependencies so every fact is stored once, eliminating insert, update, and delete anomalies.

## 2. Why It Matters
"Design the schema for X" is a staple 1.5 YOE interview prompt; starting with a clean 3NF model and knowing exactly when to denormalize shows sound engineering judgment.

## 3. How It Works

### Normal Forms (1NF to BCNF)
Memory rule: every non-key attribute must depend on **"the key (1NF), the whole key (2NF), and nothing but the key (3NF)."**

| Normal Form | Rule | Classic Violation & Fix |
| --- | --- | --- |
| **1NF** | Atomic values per cell, no repeating groups, unique rows | `students(id, phones)` storing `'111, 222'` → split into `student_phones(student_id, phone)` |
| **2NF** | 1NF + no partial dependency on part of a **composite key** | `order_items(order_id, product_id, product_name)` → move `product_name` to `products` |
| **3NF** | 2NF + no transitive dependency (`non-key -> non-key`) | `employees(id, dept_id, dept_name)` → move `dept_name` to `departments` |
| **BCNF** | Every determinant $X 	o Y$ is a super key | Rare overlapping candidate keys (`teacher -> course` where `teacher` isn't a key) |

### Relationships & Keys
- **1:1:** Foreign key with a `UNIQUE` constraint (or shared PK), used to isolate wide/sensitive columns (`user_profiles`).
- **1:N:** Foreign key placed on the "many" side (`orders.customer_id`).
- **M:N:** Junction table with composite PK (`enrollments(student_id, course_id, grade)`) + secondary index on `course_id`.
- **Surrogate vs Natural Keys:** Use immutable surrogate keys (`BIGINT GENERATED ALWAYS AS IDENTITY` or `UUIDv7`) as PKs, and enforce natural keys (`email`) via `UNIQUE` constraints so email updates don't cascade across FKs.

### Deliberate Denormalization & OLTP vs OLAP
- **When to Denormalize:** Only for measured read bottlenecks—e.g., `posts.like_count` (must be kept consistent via transactions or background sync) or **historical snapshots** (`order_items.unit_price` at purchase time, which is actually required for accuracy).
- **OLTP vs OLAP:** OLTP workloads (PostgreSQL/MySQL) use normalized 3NF schemas and many selective B-Tree indexes for low-latency writes/lookups; OLAP warehouses (ClickHouse/BigQuery) use denormalized **Star Schemas** (`fact_sales` + `dim_date`, `dim_product`, `dim_customer`) for massive analytical scans.

## 4. Gotchas & Common Mistakes
- **Forgetting Historical Price Columns:** Linking `order_items` to `products.price` without copying `unit_price` into `order_items` silently rewrites past order totals whenever a product's price changes.
- **Premature Denormalization:** Duplicating columns before measuring query plans creates stale-data bugs and complex write paths.

## 5. 30-Second Interview Answer
> "I normalize OLTP schemas to 3NF by default so every non-key attribute depends on the key, the whole key, and nothing but the key—eliminating update, insert, and delete anomalies. I only denormalize for measured read bottlenecks like cached counters, or for immutable historical snapshots like storing `unit_price` on `order_items` at checkout time."

## 6. Related Notes
- [[02-Keys-Constraints-and-Data-Types]]
- [[04-Schema-Design-Scenarios]]
