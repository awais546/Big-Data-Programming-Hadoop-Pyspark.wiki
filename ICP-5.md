**# Big Data Programming Hadoop/Spar (ICP-5)**

## Introduction

In the class the topic of emphasis was **"Sqoop"** and interaction of **Sqoop with Hadoop**. Following are the tasks involved in the ICP-5.
* Import and Export from Sqoop (Mysql) to Hadoop
* Import and Export from Sqoop (Mysql) to Hive
* Apply statistical query on the table

## **1. Creation of SQL Table**

In order to make Mysql table make sure that Sqoop is installed. Cloudera comes with built in Sqoop.
Following are the commands used to enter in the Mysql mode.

**sudo service mysqldstart**
**mysql-u root -pcloudera**

Once the Mysql mode opens you have to create an SQL table. The SQL table is present in a database. There are some default databases present in Sqoop. You can also create a new database and use it to store new tables.
To make a new database use the following command.

**create database db1;**

**db1** is the name of the database.

In order to see all the databases use the following command.

**show databases;**

![](https://user-images.githubusercontent.com/44099157/65454640-2e0b2680-de0b-11e9-8a13-b4c5aa5597c9.JPG)

Following screenshot shows how to make an SQL table.

![](https://user-images.githubusercontent.com/44099157/65454107-1a12f500-de0a-11e9-94d1-18ffd1e7c2ba.JPG)

After creating the table we have to insert some values in it. Following screenshot shows the data entry in the table.

![](https://user-images.githubusercontent.com/44099157/65454112-1a12f500-de0a-11e9-9d9b-8cb8cb603e6e.JPG)

## 2. From SQL to Hadoop

Following command is used to export from SQL to hadoop.

**sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employee --m 1**

![](https://user-images.githubusercontent.com/44099157/65454118-1aab8b80-de0a-11e9-95da-ed9217f239b8.JPG)

![](https://user-images.githubusercontent.com/44099157/65454111-1a12f500-de0a-11e9-9332-7985e040cf33.JPG)

## 3. From Hadoop to SQL

Following command is used to transfer from Hadoop to SQL

**sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employee_1 --export-dir employee/part-m-00000**

![](https://user-images.githubusercontent.com/44099157/65454109-1a12f500-de0a-11e9-91d7-6888fb514d81.JPG)

## 4. From SQL to Hive

In order to transfer table from SQL to hive we first have to create a table in hive. After that use the following command to export from SQL to hive.

**LOAD DATA INPATH 'employee/' INTO TABLE EMP_NEW;**

![](https://user-images.githubusercontent.com/44099157/65454119-1aab8b80-de0a-11e9-8d3e-fe44be38f386.JPG)

## 5. From Hive to SQL

Exporting data from hive to SQL can be done by creating an empty SQL table and then using the following command to transfer the table data.

![](https://user-images.githubusercontent.com/44099157/65456620-539a2f00-de0f-11e9-950e-0a7bd0f83cf6.JPG)

![](https://user-images.githubusercontent.com/44099157/65456622-539a2f00-de0f-11e9-9da1-b3d7032b458c.JPG)

## 6. Statistical Query

In order to make a statistical query I am using the query of word count. For word count I have downloaded the dataset of shakespear.txt. After that I have created an SQL table and imported the data in the table.

![](https://user-images.githubusercontent.com/44099157/65454117-1aab8b80-de0a-11e9-8059-e6cff659d641.JPG)

After making the table export the table to hive. For that we have to export it to Hadoop and after that from hadoop to hive.

![](https://user-images.githubusercontent.com/44099157/65454115-1aab8b80-de0a-11e9-9c9e-394904ac11a2.JPG)

![](https://user-images.githubusercontent.com/44099157/65454116-1aab8b80-de0a-11e9-99fe-069d983dbf10.JPG)

After making the hive table use the following query for word count. 

![](https://user-images.githubusercontent.com/44099157/65454120-1aab8b80-de0a-11e9-9fc7-a0cbb6a191d3.JPG)

The result is as follows

![](https://user-images.githubusercontent.com/44099157/65454114-1aab8b80-de0a-11e9-85d0-3a54b80c2ffd.JPG)
