# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
![alt text](image.png)

```sql
UPDATE purchases
SET per_unit_price = 25,
    total_price = 25 * quantity
WHERE purchase_date = '2022-08-15'
  AND product_id = 12;
```

**Output:**
![alt text](image-1.png)


**Question 2**
![alt text](image-2.png)

```sql
UPDATE suppliers
SET supplier_name = 'A1 Suppliers'
WHERE supplier_id = 8;
```

**Output:**
![alt text](image-3.png)

**Question 3**
![alt text](image-4.png)

```sql
UPDATE EMPLOYEES
SET EMAIL = 'not available',
    COMMISSION_PCT = 0.55
WHERE DEPARTMENT_ID = 110;
```

**Output:**
![alt text](image-5.png)

**Question 4**
![alt text](image-6.png)

```sql
UPDATE Customer
SET grade = 5
WHERE city = 'Chennai';
```

**Output:**
![alt text](image-7.png)

**Question 5**
![alt text](image-8.png)

```sql
UPDATE products
SET category = 'Household'
WHERE product_name LIKE '%Detergent%';
```

**Output:**
![alt text](image-9.png)

**Question 6**
![alt text](image-10.png)

```sql
DELETE FROM customer
WHERE GRADE <> 3;
```

**Output:**
![alt text](image-11.png)

**Question 7**
![alt text](image-12.png)

```sql
DELETE FROM customer
WHERE CUST_NAME LIKE '%Holmes%';
```

**Output:**
![alt text](image-13.png)

**Question 8**
![alt text](image-14.png)

```sql
DELETE FROM customer
WHERE GRADE = 2
  AND CUST_NAME LIKE 'M%'
  AND PAYMENT_AMT < 3000;
```

**Output:**
![alt text](image-15.png)

**Question 9**
![alt text](image-19.png)

```sql
SELECT *
FROM EmployeeInfo
LIMIT 5 OFFSET 4;
```

**Output:**
![alt text](image-20.png)

**Question 10**
![alt text](image-17.png)

```sql
DELETE FROM Doctors
WHERE last_name IS NULL;
```

**Output:**
![alt text](image-18.png)
## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
