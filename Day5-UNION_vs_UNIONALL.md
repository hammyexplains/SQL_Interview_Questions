
# SQL: Difference Between UNION and UNION ALL

## 1. Introduction

In SQL, both `UNION` and `UNION ALL` are used to combine the results of two or more SELECT queries into a single result set.

However, there is one major difference:

- **UNION:** Combines the results and removes duplicate rows.
- **UNION ALL:** Combines the results and retains all rows, including duplicates.

---

## 2. Understanding UNION

The `UNION` operator combines the results of multiple SELECT statements and removes duplicate rows from the final result.

### Example

Consider two tables:

**Table 1: employees_2025**

| employee_id | name |
|---|---|
| 1 | Hameed |
| 2 | Rahul |
| 3 | Priya |

**Table 2: employees_2026**

| employee_id | name |
|---|---|
| 3 | Priya |
| 4 | Tarun |
| 5 | Arjun |

Notice that both tables contain the same record for Priya.

### SQL Query

```sql
SELECT employee_id, name
FROM employees_2025

UNION

SELECT employee_id, name
FROM employees_2026;
```

### Output

| employee_id | name |
|---|---|
| 1 | Hameed |
| 2 | Rahul |
| 3 | Priya |
| 4 | Tarun |
| 5 | Arjun |

### Explanation

1. SQL executes the first SELECT statement.
2. SQL executes the second SELECT statement.
3. Both result sets are combined.
4. Duplicate rows are eliminated from the final result.

Although Priya appears in both tables, she appears only once in the final output because `UNION` removes duplicate rows.

**Important:** UNION removes duplicates based on the entire selected row, not just one particular column.

---

## 3. Understanding UNION ALL

The `UNION ALL` operator combines the results of multiple SELECT statements but does not remove duplicate rows.

### Example

Using the same two tables:

**Table 1: employees_2025**

| employee_id | name |
|---|---|
| 1 | Hameed |
| 2 | Rahul |
| 3 | Priya |

**Table 2: employees_2026**

| employee_id | name |
|---|---|
| 3 | Priya |
| 4 | Tarun |
| 5 | Arjun |

### SQL Query

```sql
SELECT employee_id, name
FROM employees_2025

UNION ALL

SELECT employee_id, name
FROM employees_2026;
```

### Output

| employee_id | name |
|---|---|
| 1 | Hameed |
| 2 | Rahul |
| 3 | Priya |
| 3 | Priya |
| 4 | Tarun |
| 5 | Arjun |

### Explanation

1. SQL executes the first SELECT statement.
2. SQL executes the second SELECT statement.
3. Both result sets are combined.
4. Duplicate rows are retained.

Since Priya appears in both tables, she appears twice in the final output.

---

## 4. Key Differences Between UNION and UNION ALL

| Feature | UNION | UNION ALL |
|---|---|---|
| Combines multiple SELECT statements | Yes | Yes |
| Removes duplicate rows | Yes | No |
| Retains duplicate rows | No | Yes |
| Performance | Generally slower | Generally faster |
| Duplicate elimination | Required | Not performed |
| Sorting/deduplication work | Usually required | Not required |

### Why is UNION ALL generally faster?

`UNION` needs to identify and eliminate duplicate rows from the combined result set.

This requires additional processing, such as sorting or hashing.

`UNION ALL` simply appends the results without performing duplicate elimination.

Therefore, `UNION ALL` is generally more efficient, especially when working with large datasets.

---

## 5. Important Conditions for Using UNION and UNION ALL

When combining multiple SELECT statements, the following conditions must be satisfied:

### Condition 1: Same Number of Columns

Both SELECT statements must return the same number of columns.

**Valid Example:**

```sql
SELECT employee_id, name
FROM employees_2025

UNION ALL

SELECT employee_id, name
FROM employees_2026;
```

**Invalid Example:**

```sql
SELECT employee_id, name
FROM employees_2025

UNION ALL

SELECT employee_id
FROM employees_2026;
```

The first query returns two columns, whereas the second returns only one column.

### Condition 2: Compatible Data Types

The corresponding columns in each SELECT statement must have compatible data types.

Example:

```sql
SELECT employee_id, name
FROM employees_2025

UNION

SELECT employee_id, name
FROM employees_2026;
```

Here:
- The first column in both queries represents employee IDs.
- The second column in both queries represents employee names.

### Condition 3: Column Names

The output column names are generally determined by the first SELECT statement.

Example:

```sql
SELECT employee_id AS id, name
FROM employees_2025

UNION ALL

SELECT employee_id, name
FROM employees_2026;
```

The resulting column names will be `id` and `name`.

---

## 6. Can We Use ORDER BY with UNION and UNION ALL?

Yes!

We can use `ORDER BY` to sort the final combined result.

### Example

```sql
SELECT employee_id, name
FROM employees_2025

UNION ALL

SELECT employee_id, name
FROM employees_2026

ORDER BY employee_id ASC;
```

This sorts the complete combined result based on employee_id.

**Important:** The ORDER BY clause is applied to the final combined result, not separately to each SELECT statement.

---

## 7. Practical Example: Counting the Results

Consider the following:

**Table 1:**

| name |
|---|
| Hameed |
| Rahul |
| Priya |

**Table 2:**

| name |
|---|
| Priya |
| Tarun |
| Arjun |

### Using UNION

```sql
SELECT name FROM employees_2025

UNION

SELECT name FROM employees_2026;
```

Result: 5 rows.

### Using UNION ALL

```sql
SELECT name FROM employees_2025

UNION ALL

SELECT name FROM employees_2026;
```

Result: 6 rows.

Why?

Because Priya appears in both tables.

- UNION removes the duplicate Priya record.
- UNION ALL retains both Priya records.

---

## 8. Important Interview Questions

### Q1. What is the main difference between UNION and UNION ALL?

**Answer:**

UNION combines result sets and removes duplicate rows, whereas UNION ALL combines result sets and retains duplicate rows.

### Q2. Which is faster: UNION or UNION ALL?

**Answer:**

UNION ALL is generally faster because it does not perform duplicate elimination.

### Q3. Does UNION remove duplicates based on one column or all selected columns?

**Answer:**

UNION removes duplicate rows based on all the columns selected in the query.

For example:

| employee_id | name |
|---|---|
| 1 | Hameed |
| 2 | Hameed |

These are not duplicate rows because their employee IDs are different.

### Q4. Can UNION combine tables having different column names?

**Answer:**

Yes. Column names do not have to match, but the SELECT statements must return the same number of columns in corresponding compatible data types.

### Q5. Does UNION ALL preserve the original insertion order?

**Answer:**

No. Without an ORDER BY clause, SQL does not guarantee the order of the final result set.

### Q6. If there are no duplicate records, will UNION and UNION ALL return the same result?

**Answer:**

Yes. Both return the same rows when there are no duplicate rows across the combined result sets. However, UNION still performs duplicate-elimination processing.

---

## 9. Final Takeaway

Remember these simple rules:

- **UNION = Combine + Remove Duplicates**
- **UNION ALL = Combine + Keep Duplicates**

Use UNION when you need unique rows from multiple result sets.

Use UNION ALL when you want to retain every row and avoid unnecessary duplicate-elimination processing.

**Interview Tip:**

If someone asks which one you should prefer for better performance, generally choose UNION ALL when duplicate removal is not required.
