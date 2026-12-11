---
number: 181
title: Employees Earning More Than Their Managers
leetcode: https://leetcode.com/problems/employees-earning-more-than-their-managers/
difficulty: Easy
topics: [Self-join]
dialect: MySQL

attempts:
  - verdict: Not run
    screenshot: /assets/images/problems/0181/attempt-1.webp
    query: |
      SELECT Employee
      FROM Employee
      LEFT JOIN Employee
      ON Employee.id = Employee.managerId
      WHERE Employee.salary > Employee.managerId.salary
    error: "Not unique table/alias: 'Employee'"
    note: Never run on LeetCode. The error is what MySQL 8.0 returns for it.
    mistakes:
      - type: output-header-as-column
        code: SELECT Employee
        why: >-
          `Employee` is the table's name and the header of the expected output,
          not a column. The table's columns are `id`, `name`, `salary` and
          `managerId`.
        fix: SELECT e.name AS Employee
      - type: self-join-without-aliases
        code: |
          FROM Employee
          LEFT JOIN Employee
          ON Employee.id = Employee.managerId
        why: >-
          The same table appears twice with no aliases, so MySQL can't tell the
          copies apart, and the `ON` clause can't say whose `managerId` should
          match whose `id`.
        fix: |
          FROM Employee AS e
          LEFT JOIN Employee AS m
          ON e.managerId = m.id
      - type: foreign-key-dot-path
        code: Employee.managerId.salary
        why: >-
          This tries to follow `managerId` to the manager's row, the way
          `employee.manager.salary` follows a reference in code. SQL has no such
          path: MySQL reads `a.b.c` as `database.table.column`, so on its own
          this fails with `Unknown column 'Employee.managerId.salary' in 'where
          clause'`.
        fix: m.salary

  - verdict: Runtime Error
    screenshot: /assets/images/problems/0181/attempt-2.webp
    query: |
      SELECT Employee
      FROM Employee AS e
      LEFT JOIN Employee AS m
      ON e.managerId = m.id
      WHERE e.salary > m.salary
    error: "Unknown column 'Employee' in 'field list'"
    note: >-
      The aliases, the join condition and the salary comparison are all fixed.
      MySQL calls the `SELECT` list the "field list", so the error points
      straight at the one mistake left.
    mistakes:
      - type: output-header-as-column
        code: SELECT Employee
        why: Carried over from attempt 1.
        fix: SELECT e.name AS Employee

  - verdict: Accepted
    screenshot: /assets/images/problems/0181/attempt-3.webp
    query: |
      SELECT e.name AS Employee
      FROM Employee AS e
      LEFT JOIN Employee AS m
      ON e.managerId = m.id
      WHERE e.salary > m.salary
    result: Passed the example case in 71 ms.

solution: |
  SELECT e.name AS Employee
  FROM Employee AS e
  JOIN Employee AS m
    ON e.managerId = m.id
  WHERE e.salary > m.salary;
solution_note: |
  Read `e` as "the employee" and `m` as "their manager". The join puts each
  employee's row next to their manager's row, so the two salaries can be
  compared.

  Attempt 3's `LEFT JOIN` works too. It also keeps employees who have no
  manager, with `NULL` in every `m` column, but `e.salary > NULL` is never
  true, so the `WHERE` drops those rows again. A plain `JOIN` never adds them,
  and says what's meant.

references:
  - id: sql-joins
    highlight: inner
    note: >-
      This problem is an inner join: only employees who have a manager can earn
      more than one. Attempt 3's `LEFT JOIN` starts out as a left join, and its
      `WHERE e.salary > m.salary` cuts it back to the inner join.

tips:
  - >-
    `Unknown column '…' in 'field list'` points at the `SELECT` list. Start
    looking there.
---

`Employee(id, name, salary, managerId)`: `managerId` holds the `id` of the employee's manager, or `NULL` if they have none. Return the name of every employee who earns more than their manager, in a column named `Employee`.

| id | name  | salary | managerId |
|----|-------|--------|-----------|
| 1  | Joe   | 70000  | 3         |
| 2  | Henry | 80000  | 4         |
| 3  | Sam   | 60000  | NULL      |
| 4  | Max   | 90000  | NULL      |

Expected output: `Joe`. He earns 70000 and his manager, Sam, earns 60000. Henry earns less than his manager, Max, and Sam and Max have no manager.
