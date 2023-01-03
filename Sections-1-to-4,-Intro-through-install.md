# Section 1 Intro to databases, SQL and MYSQL
Covers what SQL can do. Why MySQL is a good tool to learn SQL and how some major corporations incorporate this tool and how Databases function and the difference of relational and nonrelational databases.

# Section 2 SQL Theory
Covers that basics of SQL. explains that SQL is a declarative nonprocedural language. Meaning we are not focusing on how the function is done but rather on the what needs to be accomplished. It also separates the main components of SQL's syntax. Data Definition Language (DDL), Data Manipulation Language (DML), Data Control Language (DCL) and Transaction Control Language (TCL).

DDL Data definition language allows user to define or modify data structures and objects, such a tables. The create statement is used for creating entire databases and database objects as tables. CREATE TABLE object_name (column_name data_type); CREATE TABLE sales (purchase_number INT); 
Alter allows us to add remove or rename a column. ALTER TABLE sales ADD COLUMN date_of_purchase DATE; 
Drop allows us to delete an object. DROP TABLE customers; will delete the entire table. Rename would rename the table. To remove just the data inside the table we can use TRUNCATE but the column names and  table will continue to exist.

Keywords such as ADD CREATE ALTER etc. can not be variable names

DML data manipulation language statements allow us to manipulate the data in tables of a database. SELECT statement is used to retrieve data from database objects, like tables SELECT * FROM sales; * will pull the entire content of the sales table. Why pull just a piece of a table? If a table has 2 million rows of data it can improve processing and time to pull extracting only a portion of the table that satisfies a criteria. We can use INSERT INTO VALUES such as INSERT INTO sales (purchase_number, date_of_purchase) VALUES (1, '2017-10-11'); UPDATE statement allows us to renew existing data of your tables UPDATE sales SET date_of_Purchase = '2017-12-12' WHERE purchase_number = 1; DELETE is similar to truncate but designates what data precisely to be removed. DELETE FROM sales WHERE purchase_number = 1;

DCL Data control language only has 2 statements GRANT and REVOKE allow us to manage the rights users have in a database.

TCL Transaction Control Language not every change we make to a database is saved automatically. COMMIT relates to INTERT, DELETE, UPDATE. COMMIT will save changes made and will let other users have access to the modified version of the database. changes cannot be undone. ROLLBACK allows us to take a step back. last changes made will not count. reverts to last non committed state

# Section 3 Basic Database Terminology
Relational database main goal organize huge amounts of data that can be quickly retrieved. Needs to be compact, well structured as well as efficient.
data occupies memory space. Use relational algebra to quickly pull data. 
Database  Terminology database designer organized tables and the relationship between tables. plot entire database system  like an entity relationship diagram. ER diagram. Relational Schema an existing idea of how the database should be organized. Database Schema lines to tables show how tables are related. Database design + creation + manipulation = database management. database administration is maintenance of a database. 

Relational schemas are tabular tables. Primary keys. A table with unique values for each row in that column. each table can have only 1 primary key. can be a set of columns. also called unique identifiers. They cannot contain null values. in a schema primary keys are always underlined.

Foreign Key, Customer ID is the primary key for the customer table. Customer ID is also a row in our sales table for convenience. It is a foreign key in the Sales table to the primary key to the customer table. foreign key will be marked (FK) in the schema and an arrow pointing from the foreign to the primary key of the related table.

Unique key and Null Values. Unique keys are used whenever you would like to specify that you dont want to see duplicate data in a given field. unique keys can contain null values. a value can have more than 1 unique key. can be applied to multiple columns like primary keys.

Relationships, tell us how much of the data from a foreign key field can be seen in the primary key column of the table the data is related to and vice versa. Watch for cardinality constraints on relationship diagrams

# Section 4 Installing MySQL
I am running on a windows machine. I follow https://dev.mysql.com/downloads/windows/installer/8.0.html I used a custom download to only download MySQL workbench and MySql Server.

MySQL workbench is the gui tool for MySQL. We have to setup a connection from Workbench to Server using our server host and password. 
MySQL interface query table is where we type and run code. first icon folder is open file. second one is a floppy disk allows us to save query. Lighting bolt allows us to run code. results tab opens. little green circle shows code runs successfully. Schemas section on the left is where our tables and data base is. 