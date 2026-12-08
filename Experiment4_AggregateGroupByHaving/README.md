# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
![alt text](image.png)

```sql
SELECT DoctorID, COUNT(*) AS TotalRecords
FROM MedicalRecords
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**
![alt text](image-1.png)

**Question 2**
![alt text](image-2.png)

```sql
SELECT DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**
![alt text](image-3.png)

**Question 3**
![alt text](image-4.png)

```sql
SELECT InsuranceCompany, COUNT(*) AS TotalExpiredPatients
FROM Insurance
WHERE ValidityPeriod < DATE('now')
GROUP BY InsuranceCompany
ORDER BY InsuranceCompany;
```

**Output:**
![alt text](image-5.png)
**Question 4**
![alt text](image-6.png)

```sql
SELECT AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city = 'Chennai';
```

**Output:**
![alt text](image-7.png)

**Question 5**
![alt text](image-8.png)

```sql
SELECT name AS fruit_name, inventory AS lowest_quantity
FROM fruits
WHERE inventory = (SELECT MIN(inventory) FROM fruits);
```

**Output:**
![alt text](image-9.png)

**Question 6**
![alt text](image-10.png)

```sql
SELECT AVG(LENGTH(email)) AS avg_email_length_below_30
FROM customer
WHERE city = 'Mumbai';
```

**Output:**
![alt text](image-11.png)

**Question 7**
![alt text](image-12.png)

```sql
SELECT SUM(income) AS total_income
FROM employee
WHERE age >= 40;
```

**Output:**
![alt text](image-13.png)

**Question 8**
![alt text](image-14.png)

```sql
SELECT category_id, AVG(Price)
FROM products
GROUP BY category_id
HAVING AVG(Price) BETWEEN 10 AND 15;
```

**Output:**
![alt text](image-15.png)

**Question 9**
![alt text](image-16.png)

```sql
SELECT category_id, SUM(price) AS Total_Cost
FROM products
GROUP BY category_id
HAVING SUM(price) > 50;
```

**Output:**
![alt text](image-17.png)

**Question 10**
![alt text](image-18.png)

```sql
SELECT jdate, MAX(workhour)
FROM employee1
GROUP BY jdate
HAVING MAX(workhour) > 12;
```

**Output:**
![alt text](image-19.png)


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
