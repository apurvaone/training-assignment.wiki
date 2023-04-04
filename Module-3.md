## SQL

SQL (Structured Query Language) is a programming language used to manage and manipulate relational databases. SQL allows users to retrieve and modify data stored in tables, create new tables, define relationships between them, and apply various data operations such as sorting, filtering, and grouping.

## SQL Commands
SQL commands can be broadly categorized into four types:

* DDL (Data Definition Language) - used to create, modify, and delete database objects such as tables, views, indexes, and sequences. Examples include CREATE, ALTER, and DROP.
* DML (Data Manipulation Language) - used to insert, update, and delete data in tables. Examples include INSERT, UPDATE, and DELETE.
* DQL (Data Query Language) - used to retrieve data from tables. Examples include SELECT, FROM, and WHERE.
* DCL (Data Control Language) - used to control access to data stored in the database. Examples include GRANT and REVOKE.

##DDL Commands

### CREATE
The CREATE command is used to create a new database object, such as a table, index, view, or stored procedure. It specifies the name of the object, its structure, and any constraints that should be applied to it.

Syntax: CREATE object_type object_name (column1 datatype, column2 datatype, ...)

Example:

> CREATE TABLE employees (
>   id INT PRIMARY KEY,
>   first_name VARCHAR(50),
>   last_name VARCHAR(50),
>   hire_date DATE,
>   salary FLOAT
> );










## DML commands

### 1. SELECT
The SELECT command is used to retrieve data from one or more tables or views in a database. It specifies the columns to be retrieved and any conditions that should be applied to filter or sort the data.

Syntax: SELECT column1, column2, ... FROM table_name WHERE condition ORDER BY column ASC/DESC

Example:

> SELECT first_name, last_name, hire_date FROM employees WHERE salary > 50000 ORDER BY hire_date DESC;




### 2. INSERT

The INSERT command is used to add new rows to a table in a database. It specifies the values to be inserted for each column, either explicitly or by referencing another table or subquery.

Syntax: INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...)

Example:
> INSERT INTO employees (id, first_name, last_name, hire_date, salary) VALUES (1001, 'John', 'Doe', '2022-01-01', 60000);



### 3. UPDATE
Definition: The UPDATE command is used to modify existing rows in a table in a database. It specifies the columns to be updated and the new values to be assigned, as well as any conditions that should be applied to filter the rows to be updated.

Syntax: UPDATE table_name SET column1 = value1, column2 = value2, ... WHERE condition

Example:
> UPDATE employees SET salary = salary * 1.05 WHERE hire_date < '2020-01-01';



### 4. DELETE
The DELETE command is used to remove one or more rows from a table in a database. It specifies the conditions that should be applied to filter the rows to be deleted.

Syntax: DELETE FROM table_name WHERE condition

Example:
> DELETE FROM employees WHERE last_name = 'Smith';


### 5.MERGE (also known as UPSERT)

The MERGE command is used to perform both an INSERT and an UPDATE operation in a single statement, depending on whether a row with a matching key already exists in the table. If it does, the row is updated with the specified values; otherwise, a new row is inserted with the specified values.

Syntax: MERGE INTO table_name USING source_table ON condition WHEN MATCHED THEN UPDATE SET column1 = value1, column2 = value2, ... WHEN NOT MATCHED THEN INSERT (column1, column2, ...) VALUES (value1, value2, ...)

Example:
> MERGE INTO employees USING new_employees ON employees.id = new_employees.id WHEN MATCHED THEN UPDATE SET employees.salary = new_employees.salary WHEN NOT MATCHED THEN INSERT (id, first_name, last_name, hire_date, salary) VALUES (new_employees.id, new_employees.first_name, new_employees.last_name, new_employees.hire_date, new_employees.salary);



















