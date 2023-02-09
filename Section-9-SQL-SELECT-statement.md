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

Or conditions are set on the same column pulls multiple variables from the same function.
Example
SELECT *
FROM employees
WHERE first_name = 'Denis' Or first_name = 'Elvis';

## Operator Precedence
Logical operator precedence - an SQL rule stating that in execution of the query, the operator AND is applied first, while the operator OR is applied second. regardless of the order in which you use these operators, SQL will always start by reading the conditions around the AND operator.
Example
SELECT *
FROM employees
WHERE first_name = 'Denis' AND gender = 'M' Or gender = 'F';
This pulls all people named Denis and has gender M as well as pulls all female people regardless of name.
To circumvent this we add parenthesis to the operation.
Example
SELECT *
FROM employees
WHERE first_name = 'Denis' AND (gender = 'M' Or gender = 'F');

## IN - Not IN
Example
SELECT *
FROM employees
WHERE first_name IN ('Cathie', 'Mark', 'Nathan');

IN operator allows SQL to return the names written in parentheses, if they exist in our table.

Not IN finds the conditions where the variables in the parentheses do not apply. 

## Like - Not Like
Pattern matching use the Like operator. Use % to indicate the pattern
Example
SELECT *
FROM employees
WHERE first_name Like ('Mar%');
% is a substitute for a sequence of characters.
_ is used to substitute for a single character
Example
SELECT *
FROM employees
WHERE first_name Like ('Mar_');
This pulls only 4 symbol characters.
Not Like does the opposite.
MYSQL is case insensitive. '%MAR' = '%Mar' = '%mar'

## Wildcard Characters

% a substitute for a sequence of characters
like ('mar%')    mark, martin,margaret
_ match a single character
like ('mar_')    mark, marv, marl
* will deliver a list of all columns in a table it can be used to count all rows of a table
Select * from employees

## Between... AND...
Example
SELECT *
FROM employees
WHERE hire_date BETWEEN '1990-01-01' AND '2000-01-01';

Both values will be included in retrieving the records.

