# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
![alt text](image.png)

```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi'
AND AGE < 30
ORDER BY ID;
```

**Output:**
![alt text](image-1.png)

**Question 2**
![alt text](image-2.png)

```sql
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**
![alt text](image-3.png)

**Question 3**
![alt text](image-4.png)

```sql
SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c
ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(c.customer_id) > 1;
```

**Output:**
![alt text](image-5.png)

**Question 4**
![alt text](image-6.png)

```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY > 1500
ORDER BY ID;
```

**Output:**
![alt text](image-7.png)


**Question 5**
![alt text](image-8.png)

```sql
SELECT *
FROM Grades g
WHERE grade = (
    SELECT MAX(grade)
    FROM Grades
    WHERE subject = g.subject
);
```

**Output:**
![alt text](image-9.png)

**Question 6**
![alt text](image-10.png)

```sql
SELECT *
FROM CUSTOMERS
WHERE AGE < 30
ORDER BY ID;
```

**Output:**
![alt text](image-11.png)

**Question 7**
![alt text](image-12.png)

```sql
SELECT *
FROM Medications
WHERE dosage = (SELECT MIN(dosage) FROM Medications);
```

**Output:**
![alt text](image-13.png)

**Question 8**
![alt text](image-14.png)

```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY > 4500
ORDER BY ID;
```

**Output:**
![alt text](image-15.png)

**Question 9**
![alt text](image-16.png)

```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM ORDERS
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM ORDERS
    WHERE ord_date = '2012-10-10'
);
```

**Output:**
![alt text](image-17.png)

**Question 10**
![alt text](image-18.png)

```sql
SELECT *
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM orders
    WHERE customer_id = 3007
);
```

**Output:**
![alt text](image-19.png)

## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
