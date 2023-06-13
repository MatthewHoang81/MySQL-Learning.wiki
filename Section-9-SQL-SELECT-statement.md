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

## IS NOT NULL, IS NULL
IS NOT NULL used to extract values that are not null
Example
SELECT *
FROM employees
WHERE hire_date IS NOT NULL;

## Other Comparison Operators
=(equal to), >(greater than), >=(greater than or equal to), <(Less than), <=(less than or equal to), <> !=(not equal)

## SELECT DISTINCT
selects all distinct, different data values
Example
SELECT DISTINCT *
FROM employees;
## Introduction to aggregate functions
they are applied on multiple rows of a single column of a table and return an output of a single value.
COUNT()
counts the number of non-null records in a field
SUM()
sums all the non-null values in a column
MIN()
returns the minimum value from the entire list
MAX()
returns the maximum value from the entire list
AVG()
calculates the average of all non-null values belonging to a certain column of a table
Example
SELECT COUNT(column_name)
FROM table_name;
## ORDER BY
Example
SELECT COUNT(column_name)
FROM table_name;
ORDER BY first_name;
ASC abbreviated for ascending
DESC abbreviated for descending
can order by multiple columns does first column, if multiple, then order by second.
## GROUP BY
when working in SQL, results can be grouped according to a specific field or fields
GROUP BY must be placed immediately after the WHERE conditions, if any, and just before the ORDER BY clause
GROUP BY is one of the most powerful and useful tools in SQL
in most cases, when you need an aggregate function, you must add a group by clause in your query, too
Example
SELECT
column_name, COUNT(column_name)
FROM table_name
GROUP BY column_name;
Remember the flow of a statement
SELECT
FROM
WHERE
GROUP BY
ORDER BY
## Using Aliases (AS)
used to rename a selection from your query
Example
SELECT
column_name, COUNT(column_name) AS column_name_count
FROM table_name
GROUP BY column_name;
## Having
HAVING is like WHERE but applied to the GROUP BY block
after HAVING, you can have a condition with an aggregate function, while WHERE cannot use aggregate functions within its conditions
SELECT
column_name, COUNT(column_name) AS column_name_count
FROM table_name
GROUP BY column_name
HAVING COUNT(column_name) > 250
ORDER BY column_name;
## Where Vs Having
Where allows us to set conditions that refer to subsets of individual rows. conditions are applied before reorganizing the output into groups.
Task. "Extract a list of all names that are encountered less than 200 times. let the data refer to people hired after the 1st of January 1999."
SELECT
first_name, count(first_name) as names_count
from employees
where hire_date > '1999-01-01'
group by first_name
having count(first_name) < 200
order by first_name DESC;
## LIMIT
MYSQL workbench has a default limit of 1000. Can turn off in EDIT > Preferences > SQL Editor > SQL Execution > Limit rows and limit rows count
No limits takes a lot of compute time and resources. limits help reduce that time and resources.
SELECT *
FROM salaries
ORder by salary DESC
LIMIT 10;

