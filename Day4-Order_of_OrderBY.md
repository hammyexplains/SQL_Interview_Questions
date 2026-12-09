
# SQL: ORDER BY – What Happens When Multiple Rows Have the Same Value?

## 1. Introduction

The `ORDER BY` clause in SQL is used to sort records based on one or more columns.

We can sort records in two ways:

- `ASC` – Ascending order (default).
- `DESC` – Descending order.

### Example

Consider the following `employees` table:

| employee_id | name | salary |
|---|---|---|
| 101 | Hameed | 50000 |
| 102 | Rahul | 60000 |
| 103 | Priya | 50000 |
| 104 | Tarun | 70000 |
| 105 | Arjun | 50000 |

Let's execute the following query:

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

### Possible Output

| employee_id | name | salary |
|---|---|---|
| 101 | Hameed | 50000 |
| 103 | Priya | 50000 |
| 105 | Arjun | 50000 |
| 102 | Rahul | 60000 |
| 104 | Tarun | 70000 |

Notice that three employees have the same salary of 50000.

---

## 2. What Happens When Multiple Records Have the Same Value?

Consider the following query:

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

Here, we are sorting the employees based on their salary in ascending order.

But what happens when multiple employees have the same salary?

For example:

| employee_id | name | salary |
|---|---|---|
| 101 | Hameed | 50000 |
| 103 | Priya | 50000 |
| 105 | Arjun | 50000 |

**Which employee will appear first?**

Will Hameed appear first because his record was inserted first?

Will Priya appear first?

Or will Arjun appear first?

### Answer

SQL does NOT guarantee which record will appear first when multiple records have the same value in the column used for sorting.

The database is free to return those tied records in any order.

For example, these are all valid relative orders:

**Possible Output 1:**

| name | salary |
|---|---|
| Hameed | 50000 |
| Priya | 50000 |
| Arjun | 50000 |

**Possible Output 2:**

| name | salary |
|---|---|
| Arjun | 50000 |
| Hameed | 50000 |
| Priya | 50000 |

**Possible Output 3:**

| name | salary |
|---|---|
| Priya | 50000 |
| Arjun | 50000 |
| Hameed | 50000 |

All three outputs satisfy the `ORDER BY salary ASC` condition.

Why?

Because all three employees have exactly the same salary.

SQL guarantees that the salaries will be sorted in ascending order, but it does not guarantee the order of records within the same salary value.

---

## 3. Does SQL Follow Insertion Order?

No!

This is an important concept to understand.

Many beginners assume that if records were inserted in a particular order, SQL would return them in that same order whenever the sorting column contains duplicate values.

However, SQL does not guarantee insertion order.

The database might return records based on factors such as:

- The execution plan selected by the query optimizer.
- The physical organization of data.
- Index usage.
- Parallel query execution.
- Database-specific implementation details.

These are possible factors influencing the observed order, not guarantees of how tied records will be sorted.

**Important:** Even if you repeatedly execute the same query and get the same order, that does not mean SQL guarantees that order.

The result could change after an index is created, data is modified, statistics are updated, or the execution plan changes.

---

## 4. How Can We Guarantee a Consistent Order?

If we want records with the same salary to appear in a predictable order, we should specify an additional column in the `ORDER BY` clause.

This is called **sorting by multiple columns**.

### Example

```sql
SELECT *
FROM employees
ORDER BY salary ASC, employee_id ASC;
```

### Output

| employee_id | name | salary |
|---|---|---|
| 101 | Hameed | 50000 |
| 103 | Priya | 50000 |
| 105 | Arjun | 50000 |
| 102 | Rahul | 60000 |
| 104 | Tarun | 70000 |

### Explanation

The database performs sorting in the following order:

**Step 1: Primary Sorting**

```sql
ORDER BY salary ASC
```

First, records are sorted based on salary in ascending order.

**Step 2: Secondary Sorting**

```sql
employee_id ASC
```

If multiple employees have the same salary, the database sorts those employees based on their employee ID in ascending order.

Therefore, among employees earning 50000:

- Hameed (101) comes first.
- Priya (103) comes second.
- Arjun (105) comes third.

Now we have a predictable ordering.

---

## 5. What If We Use DESC?

We can also combine ascending and descending sorting.

### Example

```sql
SELECT *
FROM employees
ORDER BY salary DESC, employee_id ASC;
```

### Output

| employee_id | name | salary |
|---|---|---|
| 104 | Tarun | 70000 |
| 102 | Rahul | 60000 |
| 101 | Hameed | 50000 |
| 103 | Priya | 50000 |
| 105 | Arjun | 50000 |

### Explanation

- First, salaries are sorted in descending order.
- If two employees have the same salary, their employee IDs are sorted in ascending order.

Remember that each sorting column can have its own sorting direction.

---

## 6. What Is a Stable Sort?

A stable sorting algorithm preserves the relative order of records that have equal sorting values.

For example, suppose the original order is:

| name | salary |
|---|---|
| Hameed | 50000 |
| Priya | 50000 |
| Arjun | 50000 |

A stable sorting algorithm would preserve this relative order among the three employees.

However, standard SQL does not guarantee stable sorting for tied values.

You should not depend on the database preserving the original order of tied records.

If you need a guaranteed order, explicitly specify additional sorting columns.

---

## 7. Important Interview Questions

### Q1. If two records have the same value in the ORDER BY column, which record appears first?

**Answer:**

SQL does not guarantee the relative order of records having the same sorting value. Their order is unspecified unless additional sorting columns are provided.

### Q2. Does ORDER BY follow insertion order when duplicate values exist?

**Answer:**

No. SQL does not guarantee insertion order. The database may return tied records in different orders depending on its execution plan and other implementation details.

### Q3. How can we guarantee a consistent order when duplicate values exist?

**Answer:**

Use multiple columns in the `ORDER BY` clause.

Example:

```sql
SELECT *
FROM employees
ORDER BY salary ASC, employee_id ASC;
```

### Q4. Will executing the same ORDER BY query always produce the same order?

**Answer:**

Not necessarily. If multiple records have identical sorting values, their relative order is not guaranteed. Even if the order appears consistent across executions, it is not guaranteed by SQL.

---

## 8. Final Takeaway

Remember these important points:

1. `ORDER BY` sorts records based on the specified column or columns.
2. When multiple records have the same sorting value, SQL does not guarantee their relative order.
3. SQL does not guarantee insertion order.
4. The tied records are not necessarily returned randomly; their order is simply unspecified.
5. To achieve a predictable ordering, use additional columns in the `ORDER BY` clause.
6. For a fully deterministic order, the combination of sorting columns should uniquely identify each row.

**Golden Rule:**

`ORDER BY salary ASC` guarantees salary ordering, NOT the ordering of employees having the same salary.

`ORDER BY salary ASC, employee_id ASC` provides a predictable order when employee_id uniquely identifies each employee.
