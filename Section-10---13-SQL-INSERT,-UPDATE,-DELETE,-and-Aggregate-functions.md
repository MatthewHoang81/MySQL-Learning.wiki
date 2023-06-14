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

