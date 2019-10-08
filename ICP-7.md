# **Apache Cassandra**

## **Introduction**

In this ICP our task was the installation of Cassandra. After the installation of Cassandra we got some of the basic overview of Cassandra and its working. After getting the basic understanding there were some tasks we had to perform which are as follows.

1. Making Cassandra Key Space
2. Making a table in the Key Space
3. Importing a CSV file in the table
4. Perform CQL queries

## **Cassandra Key Space**

The command used to make the Key Space in Cassandra is as follows.
**CREATE KEYSPACE KEYSPACENAME WITH REPLICATION = {'class':'SimpleStrategy','replication_factor':3};**

![](https://user-images.githubusercontent.com/44099157/66366925-ae776e80-e957-11e9-9977-94da65e47c89.JPG)

In order to see whether the key space is created or not use the following command

**DESC KEYSPACES**

![](https://user-images.githubusercontent.com/44099157/66366928-af100500-e957-11e9-966d-52f72a19b48a.JPG)

## **Create Table**

In order to create a table we have to define the name of the table. After that we have to define the name of the columns and their data types. An example is given below.

**CREATE TABLE employee1(employee_id int PRIMARY KEY, department text, lastname text, years_with_company text, hiredate text, jobtitle text, salary int, managerid int);**

![](https://user-images.githubusercontent.com/44099157/66366926-af100500-e957-11e9-8025-8cee7685d6e3.JPG)

## **Import CSV to Table**

After creating the table we have to import the CSV file to our created table. In order to do that use the following command.

**COPY employee(employee_id, department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'Path of csv' AND Header = TRUE;**

![](https://user-images.githubusercontent.com/44099157/66366927-af100500-e957-11e9-8fc4-e529ef582adb.JPG)

## **Tasks**
**1. List the empID,ename,jobtitle,and hiredate of employee from the employee table.**

![](https://user-images.githubusercontent.com/44099157/66366929-af100500-e957-11e9-9c3c-8213ca2d664e.JPG)

**2. List the name,salary of the employees who are clerks.**

![](https://user-images.githubusercontent.com/44099157/66366931-afa89b80-e957-11e9-8f82-39370197433d.JPG)

**3. List the name,job,salary of every employee joined on ‘february18,2000’**

![](https://user-images.githubusercontent.com/44099157/66366932-b0413200-e957-11e9-86ee-a0f11e8c1641.JPG)

**4. List name and annual salary of all the employees.**

![](https://user-images.githubusercontent.com/44099157/66366933-b0413200-e957-11e9-8af7-706e4b3634e6.JPG)

**5. Display employees’ names, salary and manager values of those employees whose salary is 45000from EMP table using SELECT statement.**

![](https://user-images.githubusercontent.com/44099157/66366934-b0413200-e957-11e9-9e6c-4bf13ab56d9e.JPG)