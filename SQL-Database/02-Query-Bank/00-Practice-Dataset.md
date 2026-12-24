---
tags:
  - type/practice-dataset
  - db/postgresql
---

# Practice Dataset (Runnable PostgreSQL Schema & Seed Data)

Run this script once in a local PostgreSQL database (`createdb sql_prep && psql sql_prep -f dataset.sql`) to execute and verify every query in `02-Query-Bank/`.

```sql
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;

-- 1. Core HR & Org Tables
CREATE TABLE departments (
    id        BIGINT PRIMARY KEY,
    dept_name TEXT NOT NULL UNIQUE
);

CREATE TABLE employees (
    id         BIGINT PRIMARY KEY,
    name       TEXT NOT NULL,
    dept_id    BIGINT REFERENCES departments(id),
    manager_id BIGINT REFERENCES employees(id),
    salary     NUMERIC(10, 2) NOT NULL,
    commission NUMERIC(10, 2)
);

-- 2. Customers, Products & Orders
CREATE TABLE customers (
    id         BIGINT PRIMARY KEY,
    name       TEXT NOT NULL,
    email      TEXT NOT NULL,
    city       TEXT NOT NULL,
    signup_date DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE products (
    id          BIGINT PRIMARY KEY,
    category_id BIGINT NOT NULL,
    name        TEXT NOT NULL,
    price       NUMERIC(10, 2) NOT NULL,
    discount    NUMERIC(10, 2)
);

CREATE TABLE orders (
    id           BIGINT PRIMARY KEY,
    customer_id  BIGINT NOT NULL REFERENCES customers(id),
    order_date   TIMESTAMPTZ NOT NULL,
    status       TEXT NOT NULL,
    total_amount NUMERIC(10, 2) NOT NULL
);

CREATE TABLE order_items (
    order_id   BIGINT NOT NULL REFERENCES orders(id),
    product_id BIGINT NOT NULL REFERENCES products(id),
    product    TEXT NOT NULL,
    quantity   INT NOT NULL,
    PRIMARY KEY (order_id, product_id)
);

CREATE TABLE payments (
    id           BIGINT PRIMARY KEY,
    order_id     BIGINT NOT NULL REFERENCES orders(id),
    payment_date TIMESTAMPTZ NOT NULL,
    amount       NUMERIC(10, 2) NOT NULL
);

-- 3. Analytics, Logs, Events & Ledger Tables
CREATE TABLE daily_sales (
    sale_date DATE PRIMARY KEY,
    revenue   NUMERIC(12, 2) NOT NULL
);

CREATE TABLE sales (
    id      BIGINT PRIMARY KEY,
    rep_id  INT NOT NULL,
    region  TEXT NOT NULL,
    month   TEXT NOT NULL,
    amount  NUMERIC(10, 2) NOT NULL
);

CREATE TABLE bank_transactions (
    id         BIGINT PRIMARY KEY,
    account_id BIGINT NOT NULL,
    txn_time   TIMESTAMPTZ NOT NULL,
    amount     NUMERIC(12, 2) NOT NULL
);

CREATE TABLE user_logins (
    user_id    BIGINT NOT NULL,
    login_date DATE NOT NULL
);

CREATE TABLE events (
    id         BIGINT PRIMARY KEY,
    user_id    BIGINT NOT NULL,
    event_type TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE user_settings (
    user_id     BIGINT NOT NULL,
    setting_key TEXT NOT NULL,
    setting_val TEXT NOT NULL,
    PRIMARY KEY (user_id, setting_key)
);

-- Sample Seed Data
INSERT INTO departments VALUES (1, 'Engineering'), (2, 'Sales'), (3, 'HR');

INSERT INTO employees VALUES
(1, 'Alice',   1, NULL, 150000, NULL),
(2, 'Bob',     1, 1,    120000, NULL),
(3, 'Charlie', 1, 2,    125000, NULL), -- earns more than manager Bob
(4, 'Diana',   1, 1,    110000, NULL),
(5, 'Evan',    2, 1,     95000, 50.00),
(6, 'Fiona',   2, 5,     95000, NULL),
(7, 'George',  2, 5,     80000, 200.00);

INSERT INTO customers VALUES
(1, 'Aarav', 'aarav@example.com', 'Bhubaneswar', '2025-01-01'),
(2, 'Priya', 'priya@example.com', 'Bhubaneswar', '2025-01-02'),
(3, 'Rohan', 'rohan@example.com', 'Bengaluru',   '2025-01-05'),
(4, 'Neha',  'aarav@example.com', 'Bengaluru',   '2025-01-10'); -- duplicate email

INSERT INTO products VALUES
(101, 1, 'Laptop',   1200.00, 100.00),
(102, 1, 'Monitor',   400.00, NULL),
(103, 1, 'Keyboard',  150.00, 20.00),
(104, 2, 'Desk',      600.00, 50.00),
(105, 2, 'Chair',     350.00, NULL);

INSERT INTO orders VALUES
(1, 1, '2025-02-10 10:00:00+00', 'COMPLETED', 800.00),
(2, 1, '2025-05-15 14:30:00+00', 'COMPLETED', 500.00),
(3, 2, '2025-03-01 09:00:00+00', 'PENDING',   300.00),
(4, 3, '2025-06-20 18:00:00+00', 'SHIPPED',  1500.00);
-- Customer 4 has no orders (anti-join test)
```
