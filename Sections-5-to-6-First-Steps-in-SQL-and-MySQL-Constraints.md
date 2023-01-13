# Section 5 First Steps in SQL
Creating a Database, Create a database or schema named Sales use CREATE DATABASE [IF NOT EXISTS] Database_name; Create database creates the database. "IF NOT EXISTS" Checks to see if a database is already named the same. if it does exist it will not run. Brackets are optional code but recommend using to avoid mistakes. When a database or  schema is created or edited we need to refresh the schema box to see our change take place. CREATE SCHEMA is the same.

# Types of Data in SQL
## String data types
String the text format in SQL also called alphanumberic datatypes. string data types character = CHAR = fixed storage. CHAR(5) 'James' Length(symbols) = 5 size(bytes) = 5     'Bob' Length = 3 size = 5 thus fixed storage.

Variable character = VARCHAR = Variable storage. VARCHAR(5) 'James' Length(symbols) = 5 size(bytes) = 5     'Bob' Length = 3 size = 3 thus Variable storage.

Maximum size Char = 255 bytes VARCHAR = 65,535 bytes. CHAR is 50% faster than VARCHAR but VARCHAR is more responsive to the data value inserted. Contrast in speed is a huge difference in large data sets.

ENUM ("enumerate") = ENUM = ENUM('M','F') MySQL will show an error if you attempt to insert any value different from "M" or "F". 

## Integers
Integers are whole numbers with no decimal point. 

![image](https://user-images.githubusercontent.com/78709330/210448556-c9354909-6ff6-4014-ac57-4d56d87881aa.png)

Why not just use BIGINT all the time? Storage space per data point and computing efficiency. 

## Fixed and Floating type data.
Precision refers to the number of digits in a number. Scale refers to the number of digits to the right of the decimal point.
Fixed point data represent exact values. Should we have DECIMAL(5,3) 10.523 = 10.523. 10.5 = 10.500. 10.5236789 = 10.524!
DECIMAL and NUMERIC are fixed point data types.
Floating point data is used for approximate values only. aims to balance between range and precision. FLOAT(5,3) 10.5236789 = 10.524
The main difference between the fixed and floating point type is in the way the value is represented in the memory of the computer.
FLOAT and DOUBLE are floating data types. The distinction is size and precision. 
![image](https://user-images.githubusercontent.com/78709330/210623464-fb923bf5-550c-4cc3-8363-560f4024eaf9.png)

## Other Useful Data Types
Date - Used to represent a date in the format YYYY-MM-DD Time is not included. 1st of January 1000- 31st of December 9999
DATETIME - YYYY-MM-DD HH:MM:SS[.fraction] time can go 0-23:59:59.999999 Represents the date shown on the calendar and the time shown on the clock
vs
TIMESTAMP
used for a well-defined, exact point in time 1st of Jan 1970 UTC - 19th of Jan 2038, 3:14:07 UTC. Record the moment in time as the number of seconds passed after 1st of Jan 1970 00:00:00 UTC. e.g. 25th of July 2018 = 1,535,155,200. Representing a moment in time as a number allows you to easily obtain the difference between two TIMESTAMP values. TIMESTAMP is also appropriate if you need to handle time zones. 

String, date, and time datatypes need to be written within quotes. Numeric values are written without. 

BLOB - Binary Large OBject refers to a file of binary data. involves saving files in a record.

## Creating a table
CREATE TABLE table_name (
     column_1 data_type constraints
     column_2 data_type constraints
     ...);
compulsory requirement: add at least one column if not error. 

AUTO_INCREMENT
frees you from having to insert all purchase numbers manually through the INSERT command at a latter stage
- assigns 1 to the first record of the table and automatically increments by 1 for every subsequent row.

Whenever you would like to refer to an SQL object in your queries, you must specify the database to which it is applied.
SQL Objects SQL table, views, stored procedures, function.

you can set a default database USE sales;
or use a dot operator. SELECT * FROM sales.customers;

Remember the ; servers a statement terminator. 

# MySQL Constraints
## Primary Key constraints
constraints are specific rules, or limits, that we define in our tables.
for the AUTO_INCREMENT constraint it needs to be a primary key, unique key, or index. Under Schemas in the bottom left hand corner we can look up the Sales table and look at the meta data under info columns indexes

## Unique Key constraint

UNIQUE constraint will only display unique values for each row. If you attempt to insert an already existing, duplicate value in the unique column, SQL will display an error.
Unique keys in MySQL have the same role as indexes, the reverse isn't true!
Index of a table is an organizational unit that helps retrieve data more easily

## Default Constraint

DEFAULT constraints help us assign a particular default value to every row of a column. 
A value different from the default can be stored in a field where the default constraint has been applied, only if specifically indicated.

## NOT NULL Constraint

Primary key can not have null values. All values must be unique.
Unique key can have Null values. All values must be unique.
We cant use alter column instead use modify column.
DO NOT confuse null value with the value of 0 or with a "none" response. Null value as a missing value.
