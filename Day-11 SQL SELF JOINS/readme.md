# 🔗 SQL Self Join | Employee–Manager Hierarchy Analysis

## 🎯 Overview

A **Self Join** allows a table to be joined with itself using different aliases.

This technique helps analysts compare records, identify hierarchical relationships, and retrieve related information stored within a single table.

**Objective:** Understand Self Join syntax, table aliases, employee-manager relationships, and practical business applications.

---

## 1️⃣ What is a Self Join?

A Self Join connects related rows within the same table.

It uses different aliases to reference the table multiple times.

### Basic Syntax

```sql
SELECT
    a.column_name,
    b.column_name
FROM table_name a
JOIN table_name b
ON a.related_id = b.primary_id;
```

**Important:** Self Join is not a separate SQL keyword. It is implemented using standard JOIN operations.

---

## 2️⃣ Why Use Self Joins?

Self Joins are useful for:

- Analyzing relationships within one dataset.
- Understanding hierarchical structures.
- Comparing rows inside the same table.
- Connecting parent and child records.
- Identifying employee-manager relationships.

---

## 3️⃣ Sample Dataset: Employees

| emp_id | emp_name | manager_id |
|---|---|---|
| 1 | Amit | 3 |
| 2 | Neha | 3 |
| 3 | Ravi | NULL |
| 4 | Kiran | 3 |
| 5 | Pooja | 4 |
| 6 | Suresh | 4 |
| 7 | Meena | 5 |

### Column Explanation

- `emp_id` → Unique employee identifier.
- `emp_name` → Employee name.
- `manager_id` → References another employee's ID.
- `NULL` → No manager is recorded.

---

## 4️⃣ Creating the Employees Table

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    manager_id INT,
    FOREIGN KEY (manager_id)
        REFERENCES employees(emp_id)
);
```

### Insert Sample Records

```sql
INSERT INTO employees
(emp_id, emp_name, manager_id)
VALUES
(3, 'Ravi', NULL),
(1, 'Amit', 3),
(2, 'Neha', 3),
(4, 'Kiran', 3),
(5, 'Pooja', 4),
(6, 'Suresh', 4),
(7, 'Meena', 5);
```

The manager records are inserted before employees who reference them.

---

## 5️⃣ Practical Example: Employee–Manager Self Join

### Business Question

**Who manages each employee?**

```sql
SELECT
    e1.emp_id,
    e1.emp_name AS employee,
    e2.emp_name AS manager
FROM employees e1
LEFT JOIN employees e2
ON e1.manager_id = e2.emp_id
ORDER BY e1.emp_id;
```

### Output

| emp_id | Employee | Manager |
|---|---|---|
| 1 | Amit | Ravi |
| 2 | Neha | Ravi |
| 3 | Ravi | NULL |
| 4 | Kiran | Ravi |
| 5 | Pooja | Kiran |
| 6 | Suresh | Kiran |
| 7 | Meena | Pooja |

### Explanation

1. `e1` represents employee records.
2. `e2` represents manager records.
3. Both aliases reference the same Employees table.
4. The ON condition connects employees with managers.
5. LEFT JOIN retains employees without matching manager records.

**Join Condition:**

`e1.manager_id = e2.emp_id`

---

## 6️⃣ Understanding Organizational Hierarchies

### Reporting Structure

```text
Ravi
├── Amit
├── Neha
└── Kiran
    ├── Pooja
    │   └── Meena
    └── Suresh
```

### Hierarchy Explanation

- Ravi is the top-level employee.
- Amit, Neha, and Kiran report to Ravi.
- Pooja and Suresh report to Kiran.
- Meena reports to Pooja.

**Business Application:** Understand organizational reporting relationships and management structures.

---

## 7️⃣ INNER JOIN vs LEFT JOIN

### INNER JOIN

Returns employees with matching manager records.

```sql
SELECT
    e1.emp_name AS employee,
    e2.emp_name AS manager
FROM employees e1
INNER JOIN employees e2
ON e1.manager_id = e2.emp_id;
```

**Result:** Ravi is excluded because his manager_id is NULL.

### LEFT JOIN

Returns all employees, including those without managers.

```sql
SELECT
    e1.emp_name AS employee,
    e2.emp_name AS manager
FROM employees e1
LEFT JOIN employees e2
ON e1.manager_id = e2.emp_id;
```

**Result:** Ravi is included with a NULL manager.

| INNER JOIN | LEFT JOIN |
|---|---|
| Matching records only | All left-table records |
| Excludes unmatched employees | Includes unmatched employees |
| Useful for existing relationships | Useful for complete reporting |

---

## 8️⃣ Additional Self Join Queries

### Find Employees Reporting to Ravi

```sql
SELECT
    e1.emp_name AS employee,
    e2.emp_name AS manager
FROM employees e1
INNER JOIN employees e2
ON e1.manager_id = e2.emp_id
WHERE e2.emp_name = 'Ravi';
```

**Result:** Amit, Neha, Kiran.

### Find Employees Without Managers

```sql
SELECT
    emp_id,
    emp_name
FROM employees
WHERE manager_id IS NULL;
```

**Result:** Ravi.

### Count Direct Reports by Manager

```sql
SELECT
    m.emp_name AS manager,
    COUNT(e.emp_id) AS direct_reports
FROM employees m
LEFT JOIN employees e
ON e.manager_id = m.emp_id
GROUP BY m.emp_id, m.emp_name
HAVING COUNT(e.emp_id) > 0;
```

### Output

| Manager | Direct Reports |
|---|---:|
| Ravi | 3 |
| Kiran | 2 |
| Pooja | 1 |

**Note:** This counts only direct reports, not employees at every level below a manager.

---

## 9️⃣ Real-World Applications

### 👥 HR Analytics

Identify employee-manager relationships.

### 🏢 Organizational Analysis

Understand reporting structures and hierarchical relationships.

### 📦 Category Mapping

Connect products or categories to parent categories.

### 📊 Business Reporting

Create reports using related records within the same table.

---

## 🔟 Important Interview Questions

**Q1. What is a Self Join?**

A technique that joins a table with itself using different aliases.

**Q2. Why are aliases required?**

They distinguish multiple references to the same table.

**Q3. Is Self Join a separate SQL command?**

No. It uses standard JOIN operations.

**Q4. INNER JOIN vs LEFT JOIN in Self Joins?**

INNER JOIN returns matching relationships, while LEFT JOIN preserves all left-table records.

**Q5. Can Self Joins analyze hierarchies?**

Yes. They can analyze direct parent-child and employee-manager relationships.

**Q6. Can Self Joins retrieve multiple hierarchy levels?**

Yes, through additional joins. Recursive queries are useful for variable-depth hierarchies.

---

## 🎯 Key Takeaways

✅ Self Joins connect related rows within one table.

✅ Aliases represent separate logical references.

✅ INNER JOIN returns matching relationships.

✅ LEFT JOIN includes unmatched employees.

✅ Self Joins support hierarchical analysis.

✅ They help identify reporting relationships.

✅ They are useful for business reporting and analytics.

---

## 💡 Final Thoughts

**Self Joins help analysts uncover hidden relationships within a single table.**

They are valuable for organizational hierarchies, employee-manager analysis, category mapping, and relational business intelligence.

### 🏷️ Topics

`SQL` `Self Join` `INNER JOIN` `LEFT JOIN` `Table Aliases` `Hierarchical Data` `Employee Manager` `MySQL` `Data Analytics` `Business Analytics`
