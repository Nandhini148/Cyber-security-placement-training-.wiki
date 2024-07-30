# DAY 10

## SQL BASIC COMMANDS

### Commands used to create, update and manage database.

1.  Install and setup SQL workbench to create a database.

![Untitled-3](https://github.com/user-attachments/assets/33a6164a-aabc-4351-b291-2f3a15f091e3)


2.  Use the below command to create a database. 
          create database <database_name>;    

3.  Use "show <database_name>; " , "use <database_name>;" to view and update the database

4.  Now create a table under the database and input the informations.

eg:  create table table_1(
      id int primary key auto_increment,
      email varchar(255) not null unique,
      bio text, country varchar(255)
       );


![Untitled-3](https://github.com/user-attachments/assets/6b679941-e8b5-4f5f-bac1-bdfbb50f9115)


5.   Use the below command to input the data to the table. 

eg : insert into table_1 (email,bio,cuntry)
    values('helo@123','jdhaklf','ind'),('ahd@334','ajhdk','ajhd');
      
![Untitled-3](https://github.com/user-attachments/assets/552e1b3f-8128-4535-90d7-9814eabdbfe4)


![Untitled-3](https://github.com/user-attachments/assets/238262da-5eda-403b-a5df-d96d04af0966)


6.  To view the datas inserted,

eg:  select * from <table_name>;

![Untitled-3](https://github.com/user-attachments/assets/b9ab194c-a943-4732-9dce-4ad38c9cd13d)


7.  To select datas specifically,
 
   I.  select id,email from table_1;
  II.  select id,email from table_1 order by asd;
 III.  select id,email from table_1 order by desc;


![Untitled-3](https://github.com/user-attachments/assets/c9cba33d-fa13-4813-8d9f-5121d351897a)


![Untitled-3](https://github.com/user-attachments/assets/44c7a6bd-f067-4495-878b-0a33f42908c8)


8.  To use "where" condition,
 
select id,email from table_1 where id>1;
select id,email from table_1 id<=4;
select id,email from table_1 where countyr='xxx' and email like 'h%';

![Untitled-3](https://github.com/user-attachments/assets/dea60422-de78-43ef-8e83-983e8e8db2b6)


![Untitled-3](https://github.com/user-attachments/assets/365439d5-f6b5-4632-94a6-984be485cd02)


![Untitled-3](https://github.com/user-attachments/assets/cb36d6f7-49a3-47e6-9c16-d33cf89c8000)
