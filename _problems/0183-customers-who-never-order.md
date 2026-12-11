---
number: 183
title: Customers Who Never Order
leetcode: https://leetcode.com/problems/customers-who-never-order/
difficulty: Easy
topics: [Left join]
dialect: MySQL

attempts:
  - verdict: Runtime Error
    query: |
      SELECT c.name AS Customers
      FROM Customers AS c
      FULL OUTER JOIN Orders AS o
      ON c.id = o.customerId
      WHERE c.id IS NULL
    error: |
      You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FULL OUTER JOIN Orders AS o
      ON c.id = o.customerId
      WHERE c.id IS NULL' at line 4
    mistakes:
      - type: full-outer-join-in-mysql
        code: FULL OUTER JOIN Orders AS o
        why: >-
          MySQL has no `FULL OUTER JOIN`, so this is a syntax error. The problem
          doesn't need one either: the answer is about customers only, so keep
          every customer and look for the ones without a match.
        fix: LEFT JOIN Orders AS o
      - type: null-check-on-wrong-side
        code: WHERE c.id IS NULL
        why: >-
          A customer with no orders has `NULL` in the Orders columns, not in
          `c.id`. `c.id IS NULL` would find orders that have no customer, the
          opposite of what's asked.
        fix: WHERE o.customerId IS NULL

  - verdict: Wrong Answer
    query: |
      SELECT c.name AS Customers
      FROM Customers AS c
      CROSS JOIN Orders AS o
      ON c.id = o.customerId
      WHERE o.id IS NULL
    result: Returned no rows. Expected Henry and Max.
    note: >-
      The `NULL` check moved to the Orders side, which is right. What's left is
      the join.
    mistakes:
      - type: inner-join-for-missing-rows
        code: |
          CROSS JOIN Orders AS o
          ON c.id = o.customerId
        why: >-
          In MySQL, `CROSS JOIN` with an `ON` is an inner join, so it only keeps
          customers who have an order. Henry and Max are gone before the `WHERE`
          runs, and in the rows that are left `o.id` is never `NULL`.
        fix: |
          LEFT JOIN Orders AS o
          ON c.id = o.customerId

  - verdict: Wrong Answer
    query: |
      SELECT *
      FROM Customers AS c
      CROSS JOIN Orders AS o
      ON c.id = o.customerId
    result: >-
      Returned two rows, Joe and Sam, each next to their order (columns id,
      name, id, customerId). Expected Henry and Max.
    note: >-
      A check of what the join returns before filtering. It shows what went
      wrong in attempt 2: only the customers who have orders come back.

  - verdict: Wrong Answer
    query: |
      SELECT *
      FROM Customers AS c
      LEFT JOIN Orders AS o
      ON c.id = o.customerId
      WHERE o.customerId IS NULL
    result: >-
      Returned the right rows, Henry and Max, but with all four columns (id,
      name, id, customerId). Expected one column, Customers.
    note: >-
      Attempts 4 to 6 follow an AI assistant's suggestion: `LEFT JOIN` with an
      `IS NULL` check.

  - verdict: Wrong Answer
    query: |
      SELECT *
      FROM Customers AS c
      LEFT JOIN Orders AS o
      ON c.id = o.customerId
    result: >-
      Returned all four customers, with NULL in both order columns for Henry
      and Max. Expected Henry and Max.
    note: >-
      Another check, without the `WHERE`: the left join keeps every customer,
      and the ones who never ordered are the rows with `NULL` order columns.

  - verdict: Accepted
    query: |
      SELECT c.name AS Customers
      FROM Customers AS c
      LEFT JOIN Orders AS o
      ON c.id = o.customerId
      WHERE o.customerId IS NULL
    result: Passed the example case in 137 ms.

  - verdict: Accepted
    screenshot: /assets/images/problems/0183/attempt-7.webp
    query: |
      SELECT c.name as Customers
      FROM Customers AS c
      LEFT JOIN Orders AS o
      ON c.id = o.customerId
      WHERE o.id IS NULL
    result: Passed the example case in 94 ms.
    note: >-
      Accepted again, this time testing `o.id` instead of `o.customerId`.
      Either works, because a customer with no order has `NULL` in every `o`
      column. Test a column that's never `NULL` on a real order, like the
      primary key `o.id` or the join column `o.customerId`.

solution: |
  SELECT c.name AS Customers
  FROM Customers AS c
  LEFT JOIN Orders AS o
    ON c.id = o.customerId
  WHERE o.customerId IS NULL;
solution_note: |
  The left join keeps every customer. A customer with no orders gets `NULL` in
  every `o` column, so `o.customerId IS NULL` keeps exactly those customers.

  A subquery works too:
  `WHERE NOT EXISTS (SELECT 1 FROM Orders AS o WHERE o.customerId = c.id)`.
  Be careful with `WHERE c.id NOT IN (SELECT customerId FROM Orders)`: if any
  `customerId` is `NULL`, it returns no rows at all, so add
  `WHERE customerId IS NOT NULL` inside the subquery.

references:
  - id: sql-joins
    highlight: a-only
    note: >-
      This problem is *Only in A*: every customer, minus the ones with a match
      in Orders. Attempt 1 reached for a full outer join, which MySQL doesn't
      have, and attempt 2's `CROSS JOIN … ON` is an inner join, which can't
      see rows that have no match.

tips:
  - >-
    To see what a join produces, run it with `SELECT *` and no `WHERE` first,
    as attempts 3 and 5 did. The rows you're after show up with `NULL`s, or
    don't show up at all.
---

`Customers(id, name)` and `Orders(id, customerId)`, where `customerId` holds the `id` of the customer who placed the order. Return the name of every customer who has never ordered anything, in a column named `Customers`.

Customers:

| id | name  |
|----|-------|
| 1  | Joe   |
| 2  | Henry |
| 3  | Sam   |
| 4  | Max   |

Orders:

| id | customerId |
|----|------------|
| 1  | 3          |
| 2  | 1          |

Expected output: `Henry` and `Max`. Sam and Joe each placed an order.
