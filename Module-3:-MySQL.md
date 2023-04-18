## SQL

SQL (Structured Query Language) is a programming language used to manage and manipulate relational databases. SQL allows users to retrieve and modify data stored in tables, create new tables, define relationships between them, and apply various data operations such as sorting, filtering, and grouping.


## MYSQL Data Types

MySQL data types are used to define the type of data that can be stored in a database table column. Here are some commonly used MySQL data types:

* `INT` - This data type is used to store integer values. The size of the integer can be defined by specifying the number of digits.

* `VARCHAR` - This data type is used to store strings of variable length. The maximum length of the string can be specified.

* `CHAR` - This data type is used to store strings of fixed length. The length of the string can be specified.

* `DATE` - This data type is used to store date values in the format YYYY-MM-DD.

* `TIME` - This data type is used to store time values in the format HH:MM:SS.

* `DATETIME` - This data type is used to store date and time values in the format YYYY-MM-DD HH:MM:SS.

* `FLOAT` - This data type is used to store floating-point values.

* `DOUBLE` - This data type is used to store double-precision floating-point values.

* `BOOLEAN` - This data type is used to store boolean values (true/false).

* `TEXT` - This data type is used to store large amounts of text data. The maximum size of the text can be specified.

## SQL Commands
SQL commands can be broadly categorized into four types:

* **DDL (Data Definition Language)** - used to create, modify, and delete database objects such as tables, views, indexes, and sequences. Examples include `CREATE`, `ALTER`, and `DROP`.
* **DML (Data Manipulation Language)** - used to insert, update, and delete data in tables. Examples include `INSERT`, `UPDATE`, and `DELETE`.
* **DQL (Data Query Language)** - used to retrieve data from tables. Examples include `SELECT`, `FROM`, and `WHERE`.
* **DCL (Data Control Language)** - used to control access to data stored in the database. Examples include `GRANT` and `REVOKE`.

## DDL Commands

### **1. CREATE**
The `CREATE` command is used to create a new database object, such as a table, index, view, or stored procedure. It specifies the name of the object, its structure, and any constraints that should be applied to it.

Syntax: CREATE object_type object_name (column1 datatype, column2 datatype, ...)

Example:

```sql
CREATE TABLE employees (
id INT PRIMARY KEY,
first_name VARCHAR(50),
last_name VARCHAR(50),
hire_date DATE,
salary FLOAT
);
```


### **2. ALTER**
The `ALTER` command is used to modify the structure of an existing database object, such as a table, index, or view. It can be used to add, modify, or remove columns, constraints, or other properties of the object.

Syntax: ALTER object_type object_name ADD column_name datatype, ALTER column_name datatype, DROP column_name, ...

Example:
```sql
ALTER TABLE employees
  ADD email VARCHAR(100); 
```



### **3. DROP**
The `DROP` command is used to remove a database object, such as a table, index, view, or stored procedure. It permanently deletes the object and any associated data, so it should be used with caution.

Syntax: DROP object_type object_name

Example:
```sql
DROP TABLE employees;
```


### **4. TRUNCATE**
The `TRUNCATE` command is used to remove all rows from a table while keeping its structure intact. It is faster than deleting all rows with the `DELETE` command since it does not log individual row deletions.

Syntax: TRUNCATE TABLE table_name

Example:
```sql
TRUNCATE TABLE employees;
```


### **5. RENAME**
The `RENAME` command is used to rename a database object, such as a table, column, or view. It changes the name of the object without altering its structure or data.

Syntax: RENAME object_type object_name TO new_name

Example:
```sql
RENAME TABLE employees TO staff;
```


### **6. COMMENT**
The `COMMENT` command is used to add a comment or description to a database object, such as a table, column, or view. It can be used for documentation or reference purposes.

Syntax: COMMENT ON object_type object_name IS 'comment_text'

Example:
```sql
COMMENT ON COLUMN employees.salary IS 'Monthly salary in USD'; 
```



### **7. CONSTRAINT**
The `CONSTRAINT` command is used to add constraints to a table, such as a `primary key`, `foreign key`, or `unique` constraint. Constraints enforce rules or relationships between columns or tables.

Syntax: ADD CONSTRAINT constraint_name constraint_type (column1, column2, ...)

Example:
```sql
ALTER TABLE employees
  ADD CONSTRAINT pk_employee_id PRIMARY KEY (id); 
```




## DML commands

### **1. SELECT**
The `SELECT` command is used to retrieve data from one or more tables or views in a database. It specifies the columns to be retrieved and any conditions that should be applied to filter or sort the data.

Syntax: SELECT column1, column2, ... FROM table_name WHERE condition ORDER BY column ASC/DESC

Example:
```sql
SELECT first_name,
       last_name,
       hire_date
FROM   employees
WHERE  salary > 50000
ORDER  BY hire_date DESC; 
```


### **2. INSERT**

The `INSERT` command is used to add new rows to a table in a database. It specifies the values to be inserted for each column, either explicitly or by referencing another table or subquery.

Syntax: INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...)

```sql
INSERT INTO employees
            (id,
             first_name,
             last_name,
             hire_date,
             salary)
VALUES      (1001,
             'John',
             'Doe',
             '2022-01-01',
             60000); 
```



### 3. **UPDATE**
Definition: The `UPDATE` command is used to modify existing rows in a table in a database. It specifies the columns to be updated and the new values to be assigned, as well as any conditions that should be applied to filter the rows to be updated.

Syntax: UPDATE table_name SET column1 = value1, column2 = value2, ... WHERE condition

Example:
```sql
UPDATE employees
SET    salary = salary * 1.05
WHERE  hire_date < '2020-01-01'; 
```



### **4. DELETE**
The `DELETE` command is used to remove one or more rows from a table in a database. It specifies the conditions that should be applied to filter the rows to be deleted.

Syntax: DELETE FROM table_name WHERE condition

Example:
```sql
DELETE FROM employees
WHERE  last_name = 'Smith';
```



### **5.MERGE** (also known as UPSERT)

The `MERGE` command is used to perform both an `INSERT `and an `UPDATE` operation in a single statement, depending on whether a row with a matching key already exists in the table. If it does, the row is updated with the specified values; otherwise, a new row is inserted with the specified values.

Syntax: MERGE INTO table_name USING source_table ON condition WHEN MATCHED THEN UPDATE SET column1 = value1, column2 = value2, ... WHEN NOT MATCHED THEN INSERT (column1, column2, ...) VALUES (value1, value2, ...)

Example:
```sql
MERGE INTO employees
using new_employees
ON employees.id = new_employees.id
WHEN matched THEN
  UPDATE SET employees.salary = new_employees.salary
WHEN NOT matched THEN
  INSERT (id,
          first_name,
          last_name,
          hire_date,
          salary)
  VALUES (new_employees.id,
          new_employees.first_name,
          new_employees.last_name,
          new_employees.hire_date,
          new_employees.salary); 
```

## DCL Commands :

### **1. GRANT:**

This command is used to grant users and roles privileges to access and manipulate database objects. Privileges can be granted at the database, table, or column level.

Syntax:
GRANT privilege_name ON object_name TO user_name;

Example:
```sql
GRANT SELECT, INSERT, UPDATE ON employees TO john_doe; 
```


### **2. REVOKE:** 
This command is used to revoke previously granted privileges from users and roles.


Syntax:
 REVOKE privilege_name ON object_name FROM user_name;


### **3. DENY:**
This command is used to deny users and roles permissions to access and manipulate database objects. Unlike REVOKE, DENY overrides any other permissions or privileges granted to the user or role.

Syntax:
DENY privilege_name ON object_name TO user_name;

Example:
```sql
DENY DELETE ON employees TO bob_smith;
```

### 4. **CREATE ROLE:**
This command is used to create a new role in the database.

Syntax:
CREATE ROLE role_name;

Example:
```sql
CREATE ROLE sales_team;
```


### **5. DROP ROLE:**

This command is used to delete a role from the database.

Syntax:

DROP ROLE role_name;

Example:
```sql
DROP ROLE sales_team;
```




## **4. DQL Commands**

### **1. SELECT:**

This command is used to retrieve data from one or more database tables and to return the results as a result set.

Syntax:
SELECT column1, column2, ... FROM table_name WHERE condition;

Example:
```sql
SELECT first_name,
       last_name,
       salary
FROM   employees
WHERE  department = 'Sales'; 
```


### **2. JOIN:**
This command is used to combine data from two or more tables based on a common column or set of columns.

Syntax:

SELECT column1, column2, ... FROM table1 JOIN table2 ON table1.column = table2.column WHERE condition;

Example:

```sql
SELECT customers.customer_id,
       orders.order_id,
       orders.order_date
FROM   customers
       JOIN orders
         ON customers.customer_id = orders.customer_id
WHERE  customers.city = 'New York'; 
```


### **3. GROUP BY:**
This command is used to group rows based on one or more columns, and to perform aggregate functions such as SUM, AVG, MIN, and MAX on the grouped data.

Syntax:

SELECT column1, aggregate_function(column2) FROM table_name WHERE condition GROUP BY column1;

Example:
```sql
SELECT department,
       Avg(salary)
FROM   employees
GROUP  BY department; 
```



### **4. HAVING:**
This command is used to filter the results of a GROUP BY query based on a condition.
Syntax:

SELECT column1, aggregate_function(column2) FROM table_name WHERE condition GROUP BY column1 HAVING condition2;

Example:

```sql
SELECT department,
       Avg(salary)
FROM   employees
GROUP  BY department
HAVING Avg(salary) > 50000; 
```


## **Joins**

In database management systems, a join operation is used to combine data from two or more tables into a single result set based on a common column. There are several types of joins, each of which produces a different type of result. Here are the most common join types with examples:

### **1. Inner Join:** 
An inner join returns only the matching rows from both tables. It only returns rows that have a matching value in both tables. For example, consider two tables: Customers and Orders. To get a list of all customers who have placed orders, you can perform an inner join on the CustomerID 

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
INNER JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```


### **2. Left Join:**
A left join returns all the rows from the left table (the one specified before the JOIN keyword) and the matching rows from the right table. If there is no match in the right table, the result will contain NULL values for the right table columns. For example, consider the same Customers and Orders tables. To get a list of all customers and their orders (even if they have not placed any orders), you can perform a left join


```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```


### **3. Right Join:**

A right join is similar to a left join, but it returns all the rows from the right table and the matching rows from the left table. If there is no match in the left table, the result will contain NULL values for the left table columns. For example, to get a list of all orders and their corresponding customers (even if the customer has been deleted from the Customers table), you can perform a right join:
```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
RIGHT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```


### **4. Full Outer Join:**

A full outer join returns all the rows from both tables, including those that do not have a matching value in the other table. If there is no match in one of the tables, the result will contain NULL values for the columns of the non-matching table. For example, to get a list of all customers and all orders (including those that have not been placed by any customer), you can perform a full outer join:

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL OUTER JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;

```



## **MYSQL Aggregate Functions**

MySQL aggregate functions are used to perform calculations on a set of values and return a single value as a result. Here are some commonly used aggregate functions in MySQL


* **COUNT()** - This function returns the number of rows that match the specified condition.

* **SUM()** - This function returns the sum of all values in a column.

* **AVG()** - This function returns the average of all values in a column.

* **MAX()** - This function returns the maximum value in a column.

* **MIN()** - This function returns the minimum value in a column.

* **GROUP_CONCAT()** - This function concatenates values from a column into a single string. The values can be separated by a specified delimiter.

* **STD()** - This function returns the standard deviation of all values in a column.

* **VARIANCE()** - This function returns the variance of all values in a column.


These functions can be used in conjunction with the GROUP BY clause to group the results by one or more columns. For example, you can use the` COUNT() `function to count the number of rows in a table grouped by a certain column, or use the `AVG()` function to calculate the average value of a column grouped by another column.

Aggregate functions can also be used with the DISTINCT keyword to calculate the result based on unique values in a column. For example, you can use the `COUNT(DISTINCT)` function to count the number of unique values in a column.

It's important to note that aggregate functions can't be used in the `WHERE` clause, since the` WHERE` clause is used to filter rows before the aggregate function is applied. Instead, you should use the `HAVING `clause to filter the results after the aggregate function has been applied.




















































