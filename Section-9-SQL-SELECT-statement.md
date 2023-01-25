# SELECT - FROM
The SELECT statement allows you extract a fraction of the entire data set. Used to retrieve data from database objects, like tables. Used to "query data from a database".
The basic SELECT statement =
SELECT column_1, column_2,... column_n
FROM table_name;
example
SELECT first_name, last_name FROM employees;
SELECT * FROM employees;

* - a wildcard character, means "all" and "everything"
therefore
SELECT * FROM employees;
will select all columns from the employees table.

## WHERE Clause
The WHERE clause allows us to set a condition upon which we will specify what part of the data we want to retrieve from the database.
SELECT first_name, last_name
FROM employees
WHERE condition;
Example
SELECT *
FROM employees
WHERE first_name = 'Denis';

Remember the quotation marks. 

## AND

= equal operator in SQL, there are many other linking keywords and symbols, called operators, that you can use with the WHERE clause
- AND, OR, IN, NOT IN, LIKE, NOT LIKE, BETWEEN... AND..., EXISTS, NOT EXISTS, IS NULL, IS NOT NULL, comparison operators, etc.
AND allows you to logically combine two statements in the condition code block.
allows us to narrow the output we would like to extract from our data.
Example
SELECT *
FROM employees
WHERE first_name = 'Denis' AND gender = 'M';

## OR




