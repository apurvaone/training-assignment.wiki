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


**Creating database:**
```sql
CREATE DATABASE example_database;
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


**DROP DATABASE:**
This command is used to delete an existing database.

Example:
```sql
DROP DATABASE example_database;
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


Example:
```sql
ALTER TABLE employees MODIFY COLUMN email VARCHAR(30) COMMENT 'official';

```

Viewing Comment:
```sql
SELECT COLUMN_NAME, COLUMN_COMMENT FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'employees' AND TABLE_SCHEMA = 'db2';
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


## Views:
A view in SQL is a virtual table based on the result set of an SQL query. It is used to simplify complex queries and provide a more concise and readable representation of data from multiple tables. Views do not store data themselves, but rather provide a way to retrieve data from the underlying tables.

Creating a view in SQL involves defining a SELECT statement and giving it a name, and then executing the `CREATE VIEW` statement. Here is an example of creating a view:
```sql
CREATE VIEW customer_orders AS
SELECT customers.name, orders.order_date, orders.order_total
FROM customers
INNER JOIN orders ON customers.customer_id = orders.customer_id;
```
This view, called "customer_orders," retrieves the name of the customer, the date of their orders, and the total cost of the orders from the "customers" and "orders" tables.

Once a view is created, it can be queried like any other table:

```sql
SELECT * FROM customer_orders
WHERE order_date > '2022-01-01';
```
This query will return all the customer orders that were placed after January 1st, 2022.

## Temporary Tables:
Temporary tables in SQL are tables that exist only for the duration of a user session or a transaction. They are useful for storing intermediate results that can be used in subsequent queries, or for isolating data that needs to be processed independently from other data.

Temporary tables can be created in two ways:

Using the `CREATE TEMPORARY TABLE` statement:
```sql
CREATE TEMPORARY TABLE temp_orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_total DECIMAL(10,2)
);

INSERT INTO temp_orders (order_id, customer_id, order_total)
SELECT order_id, customer_id, order_total
FROM orders
WHERE order_date > '2022-01-01';

SELECT * FROM temp_orders;
```
In this example, a temporary table called "temp_orders" is created with three columns, and then data is inserted into it using a SELECT statement that retrieves orders placed after January 1st, 2022.

Using the `SELECT INTO` statement:
```sql
SELECT order_id, customer_id, order_total
INTO #temp_orders
FROM orders
WHERE order_date > '2022-01-01';

SELECT * FROM #temp_orders;
```
This example creates a temporary table called "#temp_orders" using the SELECT INTO statement, which retrieves the same data as in the previous example.

Temporary tables are automatically dropped when the user session or transaction ends, or when the table is explicitly dropped using the DROP TABLE statement.

## Control flow statements

## IF statement: 
These statements can be used to conditionally execute one or more SQL statements based on a specified condition. For example:
```sql
SELECT id, first_name, last_name,
       IF(first_name LIKE 'V%', 'Visible', 'Hidden') AS email_visibility
FROM your_table;
```

### CASE statements:
These statements allow you to evaluate a condition and return a specific value based on the result. You can use this statement to perform different operations based on the result of a SELECT statement. For example:
```sql
SELECT column1, column2, CASE
   WHEN condition1 THEN value1
   WHEN condition2 THEN value2
   ELSE value3
END
FROM table_name;
```

### WHILE loops:
While loops can be used to repeatedly execute a block of SQL statements as long as a specified condition is true. For example:
```sql
WHILE condition DO
    SQL statements;
END WHILE;
```

### FOR loops:
For loops can be used to iterate through a set of values and execute a block of SQL statements for each value. For example:
```sql
FOR variable IN value1..value2 LOOP
    SQL statements;
END LOOP;
```
## SQL conditional operaotors

* **AND:** The AND operator is used to combine two or more conditions in a WHERE clause. For example, the following SQL statement selects all customers who live in New York and have a last name of Smith:
```sql
SELECT * FROM customers
WHERE city = 'New York' AND last_name = 'Smith';
```
* **OR:** The OR operator is used to specify that at least one of two or more conditions must be true. For example, the following SQL statement selects all customers who live in New York or have a last name of Smith:
```sql
SELECT * FROM customers
WHERE city = 'New York' OR last_name = 'Smith';
```

* **LIKE:** The LIKE operator is used to search for patterns in a column. It can be used with the '%' wildcard character to match any number of characters or the '_' wildcard character to match a single character. For example, the following SQL statement selects all customers whose last name starts with the letter S:
```sql
SELECT * FROM customers
WHERE last_name LIKE 'S%';
```

* **IN:** The IN operator is used to specify multiple values for a single column. For example, the following SQL statement selects all customers who live in either New York or California:
```sql
SELECT * FROM customers
WHERE city IN ('New York', 'California');
```

* **NOT:** 
The NOT operator is used to negate a condition. For example, the following SQL statement selects all customers who do not live in New York:
```sql
SELECT * FROM customers
WHERE NOT city = 'New York';
```
## Normalization

Normalization is a process of organizing data in a relational database to reduce data redundancy and increase data integrity. The process involves dividing a table into smaller tables and defining relationships between them. Normalization helps to ensure that data is stored in a logical and efficient manner, and that data is not duplicated unnecessarily.

Normalization in DBMS is typically categorized into several levels or normal forms.

* **First Normal Form (1NF):** A table is in 1NF if it has a primary key and all columns are atomic (indivisible). In other words, each column in a table should contain only one value. For example, a table that contains multiple phone numbers in a single column is not in 1NF.

* **Second Normal Form (2NF):** A table is in 2NF if it is in 1NF and all non-key columns are fully dependent on the primary key. This means that each non-key column in a table must be directly related to the primary key, and not to any other non-key column.

* **Third Normal Form (3NF):** A table is in 3NF if it is in 2NF and there are no transitive dependencies. A transitive dependency occurs when a non-key column is dependent on another non-key column, which is in turn dependent on the primary key. In such cases, the non-key column should be moved to a separate table.

* **Boyce-Codd Normal Form (BCNF):** A table is in BCNF if it is in 3NF and every determinant is a candidate key. A determinant is any attribute that uniquely determines another attribute.

* **Fourth Normal Form (4NF):** A table is in 4NF if it is in BCNF and has no multi-valued dependencies. A multi-valued dependency occurs when a table has multiple independent relationships between the same two sets of attributes.

Illustration:

![normalizationedited](https://user-images.githubusercontent.com/57245377/232757541-05c8ad68-34e8-4c99-be6b-5167dea85928.jpg)

## Locks


There are several types of locks that can be used in SQL:

### Shared Locks (S-locks): 
These locks allow multiple transactions to read a resource simultaneously, but only one transaction can write to it at a time. Shared locks are often used when a transaction needs to read data without modifying it.

### Exclusive Locks (X-locks):
These locks prevent any other transactions from accessing a resource, even for reading. Exclusive locks are used when a transaction needs to modify data, to ensure that no other transactions can access or modify the same data at the same time.

### Update Locks (U-locks):
These locks are a combination of shared and exclusive locks. They allow multiple transactions to read a resource simultaneously, but only one transaction can modify it at a time.

### Intent Locks: 
These locks are used to indicate the type of lock that a transaction intends to use on a resource. Intent locks are used to prevent deadlocks by allowing transactions to acquire all the required locks before accessing a resource.

### Schema Locks: 
These locks prevent any other transactions from modifying the schema of a database object, such as a table or view.

In addition to these lock types, SQL also supports lock modes that specify the duration and scope of a lock. For example, a shared lock can be held for the duration of a transaction or for a specific statement and can apply to a single row or an entire table.

It's important to use locks judiciously, as excessive locking can cause cont


## Keys in DBMS

In a DBMS (Database Management System), a key is a unique identifier for a particular record or tuple in a table. Keys are essential to maintain data integrity and consistency in a database.

There are several types of keys in a DBMS:

* **Primary Key**: A primary key is a unique identifier for a record or tuple in a table. It cannot be null and must be unique for every record in the table. Primary keys are used to establish relationships between tables in a database. For example, consider a table called "students" that has a primary key of "student_id." This key is used to uniquely identify each student in the table.

* **Foreign Key**: A foreign key is a key in one table that refers to the primary key of another table. It is used to establish relationships between tables in a database. For example, consider a table called "enrollments" that has a foreign key of "student_id" which refers to the primary key of the "students" table. This key is used to link the enrollment records to the corresponding student records.

* **Candidate Key**: A candidate key is a set of one or more columns that can be used to uniquely identify a record or tuple in a table. It is a potential candidate for a primary key. For example, in a table of employees, the candidate keys could be "employee_id," "email," and "ssn."

* **Alternate Key:** An alternate key is a candidate key that is not chosen as the primary key. For example, in a table of employees, the alternate keys could be "email" and "ssn" if "employee_id" is chosen as the primary key.

* **Composite Key:** A composite key is a key that consists of two or more columns that together uniquely identify a record or tuple in a table. For example, in a table of orders, a composite key could be "order_id" and "order_date."

* **Super Key:** A super key is a set of one or more columns that can be used to uniquely identify a record or tuple in a table. It is not necessarily the minimum set of columns required to uniquely identify a record. For example, in a table of employees, a super key could be "employee_id" and "email" together.

In summary, keys play a vital role in a DBMS as they ensure data integrity and consistency. They are used to establish relationships between tables in a database and to uniquely identify records or tuples.





















































