# Section 10 - 13 SQL INSERT, UPDATE, DELETE, and Aggregate functions
## SQL INSERT statement
INSERT INTO table_name (column_1, column_2,..., column_n)
Values (value_1, value_2,..., value_n)

INSERT INTO table_2 (column_1, column_2,..., column_n)
SELECT column_1, column_2,..., column_n
FROM table_1
Where condition

Moves data from table_1 to table_2

## SQL UPDATE Statement
UPDATE table_name
SET column_1 = value_1, column_2 = value_2 ...
WHERE conditions;

While used to update  the values of existing records in a table,

IF YOU DO NO PROVIDE a WHERE condition, all rows of the table will be updated.

SELECT *
FROM departments_dup
ORDER BY dept_no;

COMMIT;

UPDATE departments_dup
SET
dept_no = 'd011',
dept_name = 'Quality Control';

Departments_dup all data becomes d011 and Quality Control.

ROLLBACK;
when executed will take us to the last COMMIT; Could potentially lose hours of work. CAN NOT REVERT AFTER ROLLBACK.

## SQL DELETE Statement
Removes records from a database
DELETE FROM table_name
WHERE conditions;
Foreign Key Constraint
ON DELETE CASCADE
if a specific value from the parent table's primary key has been deleted, all the records from the child table referring to this value will be removed as well.
ROLLBACK; 'Can rollback to previous commit and restore to child tables.'

AN UNSAFE DELETE CONDITION
IF NO WHERE clause deletes entire data set.

## Aggregate Functions
COUNT()
aggregate functions they gather data from many rows of a table, then aggregate it into a single value.
Input                           Output
the information contained ->    the single value they provide
in multiple rows
Most common functions COUNT() SUM() MIN() MAX() AVG()
why do these functions exist?
they are a response to the information requirements of a company's different organizational levels
Top management executives are typically interested in summarized figures and rarely in detailed data.
COUNT() is applicable to numeric and non numeric data.
COUNT(DISTINCT value) counts distinct values only
Aggregate functions typically* ignore null values throughout the field to which they are applied 
*only if you have indicated a specific column name within the parentheses
Alternatively:
COUNT(*)
returns the number of all rows of the table, null values included
the parentheses and the argument must be attached the the name of the aggregate function
-you shouldn't leave white space before opening the parentheses
SUM() MIN() MAX() and AVG() work only with numeric data. 
SUM() adds numeric data together
MAX() returns the maximum value of a column
MIN() returns the minimum value of a column
What is the highest salary we offer?
select MAX(salary)
FROM salaries;
AVG()
extracts the average value of all non null values in a field
aggragate functions can be applied to any group of data values within a certain column frequently used together with a group by clause
ROUND()
numeric or math function you can use usually applied to the single values that aggregate functions return
ROUND(value, decimal_places)
ROUND(AVG(salary),2)

## IF NULL() and COALESCE()
IF NULL() and COALESCE() are among the advanced SQL functions in the
toolkit of SQL professionals. They are used when null values are
dispersed in your data table and you would like to substitute the
null values with another value.

IFNULL(expression1, expression2)
returns the first of the two indicated values if the data value found in the table is not null, and returns the second value if there is a null value.

SELECT dept_no,
IFNULL(dept_name, 'Department name not provided') as dept_name
 FROM departments_dup;

COALESCE(expression_1, expression_2,...., expression _N)
allows you to insert N arguments in the parentheses
Think of Coalesce() as IFNULL() with more than two parameters
COALESCE() will always return a single value of the onese we have within parentheses, and this value will be the first non-null value of this list, reading the values left to right.

IFNULL() and COALESCE() do not make any changes to the data set. They merely create an output where certain data values appear in place of NULL values.

COALESCE() can help you visualize a prototype of the table's final version.

SELECT dept_no,
dept_name,
COALESCE('department manager name') as fake_col
FROM departments_dup;

