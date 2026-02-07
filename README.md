# DDLCommands

# 02 DDL-Commands
# Experiment 2: DDL Commands

## AIM:
To study and implement DDL commands and different types of constraints. 

# THEORY:

### 1.CREATE:
    This is used to create a new relation (table)

# Syntax:
    CREATE TABLE (field_1 data_type(size),field_2 data_type(size), .. . );

### 2.ALTER:
    This is used to add some extra fields into existing relation. 

# Syntax:
    ALTER TABLE relation_name ADD (new field_1 data_type(size) );
   
    (a)ALTER TABLE ...ADD...:
    ALTER TABLE std ADD (Address CHAR(10));

    (b )ALTER TABLE...MODIFY...:
    ALTER TABLE relation_name MODIFY (field_1 newdata_type(Size)

    ( c) ALTER TABLE..DROP.... 
    ALTER TABLE relation_name DROP COLUMN (field_name);

    (d)ALTER TABLE..RENAME...:
     ALTER TABLE relation_name RENAME COLUMN (OLD field_name) to (NEWfield_name);

### 3.DROP TABLE:
    This is used to delete the structure of a relation. It permanently deletes the records in the table. 

# Syntax:
    DROP TABLE relation_name;

### 4.RENAME:
    It is used to modify the name of the existing database object. 

# Syntax:
  # RENAME TABLE old_relation_name TO new_relation_name;

### CONSTRAINTS:
    Constraints are used to specify rules for the data in a table. If there is any violation betweentheconstraint and the data action, the action is aborted by the constraint. It can be specified when thetableiscreated (using CREATE TABLE statement) or after the table is created (using ALTER TABLEstatement).

### 1.NOT NULL:

When a column is defined as NOTNULL, then that column becomes a mandatorycolumn. It implies that a value must be entered into the column if the record is to be accepted for storageinthe table.

# Syntax:
    CREATE TABLE Table_Name (column_name data_type (size) NOT NULL, );

### 2.UNIQUE: 
The purpose of a unique key is to ensure that information in the column(s) is uniquei.e. a value entered in column(s) defined in the unique constraint must not be repeated across the column(s). A table may have many unique keys. 

# Syntax:
    CREATE TABLE Table_Name(column_name data_type(size) UNIQUE, ….);

### 3.CHECK: 
Specifies a condition that each row in the table must satisfy. To satisfy the constraint, eachrow in the table must make the condition either TRUE or unknown (due to a null). 

# Syntax:
    CREATE TABLE Table_Name(column_name data_type(size) CHECK(logicalexpression), ….);

### 4.PRIMARY KEY: 

A field which is used to identify a record uniquely. A column or combinationof columns can be created as primary key, which can be used as a reference from other tables. Atable
contains primary key is known as Master Table.     
      ● It must uniquely identify each record in a table. 
      ● It must contain unique values. 
      ● It cannot be a null field.
      ● It cannot be a multi port field. 
      ● It should contain a minimum number of fields necessary to be called unique.

## Syntax:
    CREATE TABLE Table_Name(column_name data_type(size) PRIMARY KEY, ….);

### 5.FOREIGN KEY: 

It is a table level constraint. We cannot add this at column level. To referenceanyprimary key column from other table this constraint can be used. The table in which the foreignkeyisdefined is called a detail table. The table that defines the primary key and is referenced by the foreignkeyis called the master table. 

# Syntax:
    
    CREATE TABLE Table_Name(column_name data_type(size)FOREIGNKEY(column_name)REFERENCES table_name);

### 6.DEFAULT : The DEFAULT constraint is used to insert a default value into a column. Thedefault value will be added to all new records, if no other value is specified.

# Syntax:
    CREATE TABLE Table_Name(col_name1,col_name2,col_name3 DEFAULT ‘’);

### Question 1:
    
    Write a SQL Query for Creating a table name as "Employee" with the following attributeseid as primarykey with autoincrement
name as varchar(50)
designation as varchar(30)

# Answer:
   CREATE TABLE Employee(
   eid INTEGER PRIMARY KEY AUTOINCREMENT, 
   name VARCHAR(50), 
   designation VARCHAR(30)
);

### Output:

<img width="764" height="143" alt="image" src="https://github.com/user-attachments/assets/678e1353-24ff-426e-a6fc-353f70eea525" />

### Question 2:
   Consider a situation already created a table "customer" from that create a newtable"customerbackup" with all the attributes available in the table "customer" 
   Create a table name as "customerbackup" with all the attributes available in the table"customer"

### Answer:
  CREATE TABLE customerbackup AS
  SELECT * FROM customer;

### Output:
<img width="755" height="137" alt="image" src="https://github.com/user-attachments/assets/42497e0d-991f-4c75-8132-db4b777f6561" />

### Question 3:
   
   Write a SQL Query for creating a table "Students" which already exists so use proper keywordinorder to avoid error message
   
   Create a table name as "Students" with the following attributes ,use default keywordintheattribute year as 2
   id as number
   grade as varchar(50)
   year as integer


### Answer:
   CREATE TABLE IF NOT EXISTS Students(
   id number, grade varchar(50),
   year integer
);

# output

<img width="742" height="113" alt="image" src="https://github.com/user-attachments/assets/0cdb7a3d-ae96-4683-95db-6455aa5ecfba" />

### Question 4:
   
   Create a table name as "Employee" with the following attributes
   eid as primarykey with autoincrement
   name as varchar(50)
   designation as varchar(30)
   dob as date
   doj as date

#### Answer:
   CREATE TABLE Employee(
   eid INTEGER PRIMARY KEY AUTOINCREMENT,
   name VARCHAR(50),
   designation VARCHAR(50),
   dob DATE,
   doj DATE,
);

### Output:
<img width="753" height="193" alt="image" src="https://github.com/user-attachments/assets/7365ab9b-a696-4edd-976d-3a7823afb794" />

### Question 5:

Write a SQL query to Add a new column mobilenumber as number in the Student_detailstable. 

#### Answer:
   
   ALTER TABLE Student_details
   ADD mobilenumber number;

# Output:

<img width="756" height="142" alt="image" src="https://github.com/user-attachments/assets/42babbbe-ac72-4a64-a2c5-ece215676c19" />

### Question 6:

   Write a SQL query to Add a new ParentsNumber column as number and Adhar_Number asNumber in the Student_details table. 
   
### Answer:
   
    ALTER TABLE Student_details
    ADD ParentsNumber number;
    ALTER TABLE Student_details
    ADD Adhar_Number number;

## Output:

<img width="755" height="148" alt="image" src="https://github.com/user-attachments/assets/3ef3492b-4b09-44da-9c5e-bd513b16e3a7" />

### Question 7:
    
    Write a SQL query to Add a new column Mobilenumber as number in the Student_detailstable. 
#### Answer:

    ALTER TABLE Student_details
    ADD Mobilenumber number;

### Output:

<img width="749" height="134" alt="image" src="https://github.com/user-attachments/assets/d57742af-396f-4e05-bdd7-3103f470b8aa" />

### Question 8:
    
    Write a SQL Query for inserting records with subquery
    
    Consider two tables, SourceTable and DestinationTable, where SourceTable contains informationaboutindividuals' ID, Name, and Age. Assume you want to insert records into DestinationTable fromSourceTablewhere the Name is Kumar. Provide the SQL query for achieving this insertion using a subquery.

#### Answer:
    
    INSERT INTO DestinationTable
    SELECT * FROM SourceTable
    WHERE Name=='Kumar' 

### Output:

<img width="768" height="101" alt="image" src="https://github.com/user-attachments/assets/1d0dca93-5be4-4c08-b60e-a2e7b313f35b" />

### Question 9:

   Write a SQL Query for inserting the below values as multiple row format in the table "Student" 
   
   Note: In the Student Table attribute year set as default 3
   
   Sample Table:" Student" 

RollNo          Name            Gender          Subject           MARKS   year
--------------- --------------- --------------- --------------- ----- ---- ------ 
3               Jeni             Female         English            96     3
4               Bob Johnson      Male           History            90     3
5               Sharvesh         Male           Botany             97     3
6               Mathew           Male           Science            85     3

#### Answer:
   INSERT INTO Student
   VALUES(3,'Jeni','Female','English',96,3);
   INSERT INTO Student
  VALUES(4,'Bob Johnson','Male','History',90,3);
  INSERT INTO Student
  VALUES(5,'Sharvesh','Male','Botany',97,3);
  INSERT INTO Student
  VALUES(6,'Mathew','Male','Science',85,3);

### Output:

<img width="763" height="128" alt="image" src="https://github.com/user-attachments/assets/c5de1b26-f3f0-4c63-abd2-34321d263bc5" />

### Question 10:
    
    Write a SQL query for inserting new customer details (customer_id, name, email) fromthe 'old_customers' table into the 'new_customers' table with the subquery. Ensure that only customer email as "---@gmail.com"areincluded in the transfer.
    
#### Answer:
    
    INSERT INTO new_customers (customer_id,name,email)
    SELECT customer_id , name,email
    FROM old_customers
    WHERE email LIKE ‘%@gmail.com’

### Output:

<img width="853" height="98" alt="image" src="https://github.com/user-attachments/assets/af54b1ac-7b1f-4901-8aea-977262b5d4ba" />

#### Result:

Thus , the SQL queries to implement different types of constraints and DDL commands have beenexecutedsuccessfully.
