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