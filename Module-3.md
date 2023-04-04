## SQL

SQL (Structured Query Language) is a programming language used to manage and manipulate relational databases. SQL allows users to retrieve and modify data stored in tables, create new tables, define relationships between them, and apply various data operations such as sorting, filtering, and grouping.

## SQL Commands
SQL commands can be broadly categorized into four types:

* DDL (Data Definition Language) - used to create, modify, and delete database objects such as tables, views, indexes, and sequences. Examples include CREATE, ALTER, and DROP.
* DML (Data Manipulation Language) - used to insert, update, and delete data in tables. Examples include INSERT, UPDATE, and DELETE.
* DQL (Data Query Language) - used to retrieve data from tables. Examples include SELECT, FROM, and WHERE.
* DCL (Data Control Language) - used to control access to data stored in the database. Examples include GRANT and REVOKE.


## DDL commands

### SELECT
The SELECT command is used to retrieve data from one or more tables or views in a database. It specifies the columns to be retrieved and any conditions that should be applied to filter or sort the data.

Syntax: SELECT column1, column2, ... FROM table_name WHERE condition ORDER BY column ASC/DESC

Example:

> SELECT first_name, last_name, hire_date FROM employees WHERE salary > 50000 ORDER BY hire_date DESC;
