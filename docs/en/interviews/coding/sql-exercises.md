# SQL exercises

**In plain words:** SQL asks questions of tables. `WHERE` filters rows, `GROUP BY` makes groups, `HAVING` filters groups, `JOIN` puts tables side by side.

**Real life:** a spreadsheet of employees and another of departments, matched by department number.

Theory: [Persistence & SQL](../persistence-sql-postgres.md) · [SQL query tuning](../../notes/sql.md).

Tables used below: `dept(id, name)`, `emp(id, name, email, dept_id, salary)`.

## Joins

#### Q78. 🟢 List every department with its number of employees, including empty ones. {#sql-left-join-count}
**Answer:** `LEFT JOIN` keeps every department. `count(e.id)` ignores the missing side, so empty departments give 0.

```sql
SELECT d.name, count(e.id) AS employees
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.id
GROUP BY d.id, d.name;
```

**Common mistake:** `count(*)`, which gives 1 for an empty department.

## Groups

#### Q79. 🟢 Which departments have an average salary above 50 000? {#sql-group-by-having}
**Answer:** A condition on a group goes in `HAVING`, not `WHERE`.

```sql
SELECT dept_id, avg(salary) AS average
FROM emp
GROUP BY dept_id
HAVING avg(salary) > 50000;
```

## Ranking

#### Q80. 🟡 Find the second highest salary, and the top 3 per department. {#sql-window-functions-ranking}
**Answer:** A **window function** ranks rows without merging them. `DENSE_RANK` gives equal salaries the same rank with no gap.

```sql
SELECT max(salary) FROM emp WHERE salary < (SELECT max(salary) FROM emp);

SELECT * FROM (
  SELECT name, dept_id, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS r
  FROM emp
) ranked
WHERE r <= 3;
```

**Common mistake:** using the window result in `WHERE` of the same query; wrap it in a subquery.

## Duplicates

#### Q81. 🟡 Find duplicate emails and delete the extra rows. {#sql-find-delete-duplicates}
**Answer:** Group to find them. To delete, keep the smallest id of each email. Then add a `UNIQUE` constraint so it cannot happen again.

```sql
SELECT email, count(*) FROM emp GROUP BY email HAVING count(*) > 1;

DELETE FROM emp a
USING emp b
WHERE a.email = b.email AND a.id > b.id;   -- PostgreSQL
```

## 🏋️ Exercises

**Exercise 1.** Departments with no employee.

<details markdown="1">
<summary>Show solution</summary>

```sql
SELECT d.name FROM dept d
WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id);
```

</details>

**Exercise 2.** Employees paid more than their department's average.

<details markdown="1">
<summary>Show solution</summary>

```sql
SELECT name FROM (
  SELECT name, salary, avg(salary) OVER (PARTITION BY dept_id) AS average
  FROM emp
) t
WHERE salary > average;
```

</details>

**Exercise 3.** Running total of salaries ordered by id.

<details markdown="1">
<summary>Show solution</summary>

```sql
SELECT id, salary, sum(salary) OVER (ORDER BY id) AS running_total
FROM emp;
```

</details>
