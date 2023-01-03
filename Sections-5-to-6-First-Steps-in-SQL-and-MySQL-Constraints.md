# Section 5 First Steps in SQL
Creating a Database, Create a database or schema named Sales use CREATE DATABASE [IF NOT EXISTS] Database_name; Create database creates the database. "IF NOT EXISTS" Checks to see if a database is already named the same. if it does exist it will not run. Brackets are optional code but recommend using to avoid mistakes. When a database or  schema is created or edited we need to refresh the schema box to see our change take place. CREATE SCHEMA is the same.

# Types of Data in SQL
## String data types
String the text format in SQL also called alphanumberic datatypes. string data types character = CHAR = fixed storage. CHAR(5) 'James' Length(symbols) = 5 size(bytes) = 5     'Bob' Length = 3 size = 5 thus fixed storage.

Variable character = VARCHAR = Variable storage. VARCHAR(5) 'James' Length(symbols) = 5 size(bytes) = 5     'Bob' Length = 3 size = 3 thus Variable storage.

Maximum size Char = 255 bytes VARCHAR = 65,535 bytes. CHAR is 50% faster than VARCHAR but VARCHAR is more responsive to the data value inserted. Contrast in speed is a huge difference in large data sets.

ENUM ("enumerate") = ENUM = ENUM('M','F') MySQL will show an error if you attempt to insert any value different from "M" or "F". 

## Intergers
Intergers are whole numbers with no decimal point. 

![image](https://user-images.githubusercontent.com/78709330/210448556-c9354909-6ff6-4014-ac57-4d56d87881aa.png)



