Section 1 of this class covers what SQL can do. Why MySQL is a good tool to learn SQL and how some major corporations incorporate this tool and how Databases function and the difference of relational and nonrelational databases.

Section 2 covers that basics of SQL. explains that SQL is a declarative nonprocedural language. Meaning we are not focusing on how the function is done but rather on the what needs to be accomplished. It also separates the main components of SQL's syntax. Data Definition Language (DDL), Data Manipulation Language (DML), Data Control Language (DCL) and Transaction Control Language (TCL).

DDL allows user to define or modify data structures and objects, such a tables. The create statement is used for creating entire databases and database objects as tables. CREATE TABLE object_name (column_name data_type); CREATE TABLE sales (purchase_number INT); 
Alter allows us to add remove or rename a column. ALTER TABLE sales ADD COLUMN date_of_purchase DATE; 
Drop allows us to delete an object. DROP TABLE customers; will delete the entire table. Rename would rename the table. To remove just the data inside the table we can use TRUNCATE but the column names and  table will continue to exist.

Keywords such as ADD CREATE ALTER etc. 
