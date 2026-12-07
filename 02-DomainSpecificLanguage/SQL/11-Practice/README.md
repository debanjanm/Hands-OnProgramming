# 11 Practice: SQL problems with auto-checking

[SQL learning path](../README.md)

Hands-on exercises for the SQL track. Each problem is a `.sql` file with a task in its header; you write the
query, `pytest` runs it against a deterministic dataset and compares your rows with the reference answer.
The **store** dataset currently has 30 problems.

## Start here

1. From the repository's `02-DomainSpecificLanguage/SQL/` directory, open [problem 01](problems/store/01-active-products-by-price.sql). Read its task and write your query below the comments.
2. Run `python -m pytest 11-Practice -k "store and 01" -q`. An empty starter fails with its task and hint; that is expected.
3. Check your result and explain the filter and ordering. If stuck, use the hint before opening the [reference query](solutions/store/01-active-products-by-price.sql). Add `--solutions` to the command to check the reference, not your query.

## How to use

Run everything from the `SQL` folder, using a Python environment with pytest installed:

```bash
python -m pytest 11-Practice                    # check YOUR answers in problems/   (unsolved ones fail with the task + hint)
python -m pytest 11-Practice -k "store and 07"  # one problem
python -m pytest 11-Practice -k store           # one dataset
python -m pytest 11-Practice --solutions        # check the reference answers in solutions/ (should all pass)
```

1. Open `problems/store/NN-slug.sql`, read the `-- Task:` header.
2. Write your query below the header (a single `SELECT`, `WITH ... SELECT` is fine; the last statement that returns rows is checked).
3. Run `python -m pytest 11-Practice -k "store and NN"`. Stuck? Read the Hint, then peek at `solutions/store/NN-slug.sql`.

What is compared: the **rows** of your result against the solution's. The column count must match; column names are
**not** compared (but follow the aliases in the task anyway); floats are rounded to 6 places. If `Ordered: yes` the row
order must match too, otherwise any order is fine. Every problem has two tests: your answer, and an integrity check of
the problem itself (solution returns rows, is deterministic, starter header matches).

## File layout

```
datasets/<name>.sql              pure SQL: CREATE TABLE + deterministic seed data (rebuilt in a fresh in-memory SQLite per query)
solutions/<name>/NN-slug.sql     header + reference query (the header here is the source of truth)
problems/<name>/NN-slug.sql      same header, empty query area: your answer goes here
conftest.py, test_practice.py, pytest.ini   the harness
```

### Problem file format

Leading comment lines `-- Key: value` (continuation lines start with `--` and spaces), then the query:

```sql
-- Title: Active products, priciest first
-- Level: easy                      (easy | medium | hard)
-- Task: What to return, which columns in which order, aliases, sort order, ties, rounding.
--   continuation line
-- Hint: see 01-Basics/02-Filtering-And-Operators
-- Ordered: yes                     (yes = the task states an ORDER BY and row order is checked)

SELECT ...;
```

## Explore the dataset

From the SQL directory, start the SQLite command-line shell, then load the dataset inside it:

```text
sqlite3 -header -column :memory:
.read 11-Practice/datasets/store.sql
SELECT * FROM orders LIMIT 5;
.quit
```

This uses a temporary in-memory database. The `sqlite3` command-line program must be installed separately from Python's `sqlite3` module.

## The `store` dataset

An online shop, orders from 2023-02 to 2024-06 (dates are ISO text `YYYY-MM-DD`): 40 customers, 60 products, 200 orders,
441 order items, 164 payments, 120 reviews, 15 returns, 15 categories, 6 coupons. Generated with recursive CTEs and
lookup lists, no randomness: loading it twice gives identical data.

Intentional traps: customers 35-38 duplicate the e-mails of customers 1-4 (different case / padded spaces); NULL city,
product cost and review rating; padded/mixed-case text (`'Meyer '`, `'paris'`, `'MADRID'`, `'  Not as described'`);
cancelled and pending orders; 8 orders without items; 6 products never sold; 4 customers who never ordered; a coupon
used outside its validity window; unit_price sometimes differs from products.price; a category with no products;
a 3-level category tree and referral chains for recursive queries.

| Table | Columns |
|---|---|
| customers | customer_id PK, first_name, last_name, email, city (NULL), country (NULL), signup_date, referred_by -> customers |
| categories | category_id PK, name, parent_id -> categories (NULL = top level) |
| products | product_id PK, name, category_id -> categories, price, cost (NULL), active (0/1), created_date |
| orders | order_id PK, customer_id -> customers, order_date, status (pending/shipped/delivered/cancelled), coupon_id -> coupons (NULL) |
| order_items | item_id PK, order_id -> orders, product_id -> products, quantity, unit_price (price charged) |
| payments | payment_id PK, order_id -> orders, method (card/paypal/upi/bank_transfer), amount (after coupon), paid_date, status (paid/refunded) |
| reviews | review_id PK, product_id -> products, customer_id -> customers, rating 1-5 (NULL), review_date, title (NULL) |
| returns | return_id PK, item_id -> order_items, return_date, reason |
| coupons | coupon_id PK, code UNIQUE, discount_pct, valid_from, valid_to |

```
categories --< categories (parent_id)           customers --< customers (referred_by)
categories --< products --< order_items >-- orders >-- customers
                  |              |            |  \
                  |              |            |   >-- coupons (optional)
                  |              |            \--< payments
                  |              \--< returns
                  \--< reviews >-- customers
```
(`A --< B` = one A has many B.)

## Problems

| # | Title | Level | Skill |
|---|---|---|---|
| 01 | [Active products, priciest first](problems/store/01-active-products-by-price.sql) | easy | SELECT, WHERE, ORDER BY |
| 02 | [Customers with an unknown city](problems/store/02-customers-without-city.sql) | easy | NULL handling |
| 03 | [Phone-like products in a price range](problems/store/03-phone-products-in-range.sql) | easy | LIKE, BETWEEN |
| 04 | [Orders per status](problems/store/04-orders-per-status.sql) | easy | GROUP BY, COUNT |
| 05 | [Overall sales totals](problems/store/05-overall-sales-totals.sql) | easy | Aggregate functions |
| 06 | [Line items of the first ten orders](problems/store/06-first-orders-line-items.sql) | easy | INNER JOIN |
| 07 | [Pending orders with customer names](problems/store/07-pending-orders-with-names.sql) | easy | JOIN, string concatenation |
| 08 | [Average rating and the NULL trap](problems/store/08-review-rating-null-trap.sql) | easy | NULL in aggregates |
| 09 | [Price tiers with CASE](problems/store/09-price-tiers.sql) | easy | CASE |
| 10 | [Margin percent, unknown cost last](problems/store/10-margin-nulls-last.sql) | easy | NULL ordering, arithmetic |
| 11 | [Categories with at least 5 products](problems/store/11-categories-with-many-products.sql) | medium | GROUP BY + HAVING |
| 12 | [Customers who never ordered](problems/store/12-customers-who-never-ordered.sql) | medium | Anti-join |
| 13 | [Products never sold](problems/store/13-products-never-sold.sql) | medium | Anti-join |
| 14 | [Orders above the average order total](problems/store/14-orders-above-average-total.sql) | medium | CTE + scalar subquery |
| 15 | [Monthly revenue of live orders](problems/store/15-monthly-order-revenue.sql) | medium | Dates, GROUP BY |
| 16 | [Customer spend ranking](problems/store/16-customer-spend-ranking.sql) | medium | RANK window function |
| 17 | [Payments by method, conditional counts](problems/store/17-payments-by-method-conditional.sql) | medium | Conditional aggregation |
| 18 | [Best rated products](problems/store/18-best-rated-products.sql) | medium | JOIN + GROUP BY + HAVING + NULLs |
| 19 | [Days between first and second order](problems/store/19-days-to-second-order.sql) | medium | ROW_NUMBER / LAG, dates |
| 20 | [Coupons used outside their validity window](problems/store/20-orders-with-out-of-window-coupon.sql) | medium | Join on a range, dates as text |
| 21 | [Return rate by category](problems/store/21-return-rate-by-category.sql) | medium | LEFT JOIN, multi-table join |
| 22 | [Lapsed customers](problems/store/22-lapsed-customers.sql) | medium | HAVING with MAX, date arithmetic |
| 23 | [Consecutive-month buying streaks](problems/store/23-consecutive-month-streaks.sql) | hard | Gaps and islands |
| 24 | [Signup cohort, next-month retention](problems/store/24-signup-cohort-retention.sql) | hard | Cohorts and retention |
| 25 | [Referral chain from customer 1](problems/store/25-referral-chain-from-customer-1.sql) | hard | Recursive CTE |
| 26 | [Running paid revenue and share of total](problems/store/26-running-revenue-and-share.sql) | hard | Running total, percent of total |
| 27 | [Top 2 products per category, ties kept](problems/store/27-top-two-products-per-category.sql) | hard | Top-N per group with ties |
| 28 | [Paid revenue pivot: country by payment method](problems/store/28-paid-revenue-by-country-and-method.sql) | hard | Pivot with conditional aggregation |
| 29 | [Duplicate customer accounts](problems/store/29-duplicate-customer-accounts.sql) | hard | Deduplication |
| 30 | [Customer funnel](problems/store/30-customer-funnel.sql) | hard | Funnel analysis |

Each title opens its editable starter. The hint names the relevant chapter; use the [SQL learning path](../README.md) to open its notebook. Each matching reference query is in `solutions/store/`.
