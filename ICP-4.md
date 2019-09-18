# Big Data Programming Hadoop/Spark (Hive)

## Introduction

General introduction about the Hive was delivered. Hive is SQL based, which lies on top of Hadoop or mapper reducer function. Hive is comparatively easy to use and faster.

## Lab Task

Following are the lab tasks performed.
* Run the SQL queries on Petrol dataset.
* Run the SQL queries on Olympic dataset.
* Run the SQL queries on Movies dataset.

## Question 1

**1. Creation Of Table**

For running the hive commands we first have to make a table with all the required columns and their respective data types. After that we have to separate it out on the basis of a delimiter based on the type of the file. After that we have to specify the format of the file.
Screen of creating a table is given below.

![](https://user-images.githubusercontent.com/44099157/65168826-f36c4d00-da0a-11e9-9f5e-dcff987c0f91.JPG)

![](https://user-images.githubusercontent.com/44099157/65168827-f36c4d00-da0a-11e9-9746-f4826ad7eeed.JPG)


**2. In real life what is the total amount  of petrol in volume  sold by every distributor?**

All the queries related to select are done in the mapper and all the queries like group by, order by are done by the reducer. Below is the query and the screenshot of the result.

**SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;**

![](https://user-images.githubusercontent.com/44099157/65168828-f404e380-da0a-11e9-821b-fe47f15c4d12.JPG)

**3. Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?**

**SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desclimit 10;**

![](https://user-images.githubusercontent.com/44099157/65168838-f5361080-da0a-11e9-9422-a78d7580a442.JPG)

**4. Find real life 10 distributor name who sold petrol in the least amount.**

**SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT limit 10;**

![](https://user-images.githubusercontent.com/44099157/65168837-f5361080-da0a-11e9-9e1b-2cbf03267a90.JPG)


**5. List all distributors who have this difference, along with the year and the difference which they have in that year.**

**SELECT distributer_name,Year, (vol_IN-vol_OUT) FROM petrol WHERE (vol_IN-vol_OUT)>400;**

![](https://user-images.githubusercontent.com/44099157/65168832-f404e380-da0a-11e9-9f43-fd7c41010a26.JPG)

## Question 2

**1.  Using the dataset list the total number of medals won by each country in swimming.**

**select country,SUM(total) from olympic where sport = “Swimming” GROUP BY country;**

![](https://user-images.githubusercontent.com/44099157/65170467-54e1eb00-da0e-11e9-829d-ea576e9de4b1.JPG)

**2. Display real life number of medals India won year wise.**

**select year,SUM(total) from olympicwhere country = “India” GROUP BY year**

![](https://user-images.githubusercontent.com/44099157/65168831-f404e380-da0a-11e9-9d25-05550e21bdf1.JPG)

**3. Find the total number of medals each country won display the name along with total medals.**

**select country,SUM(total) from olympic GROUP BY country;**

![](https://user-images.githubusercontent.com/44099157/65168835-f49d7a00-da0a-11e9-82e7-d6098962e6be.JPG)

**4. Find the real life number of gold medals each country won.**

**select country,SUM(gold) from olympic GROUP BY country;**

![](https://user-images.githubusercontent.com/44099157/65168836-f49d7a00-da0a-11e9-95b2-1268a21e8669.JPG)

**5. Which country got medals for Shooting, year wise classification?**

**select country,Year, SUM(total) from olympic where sport = "Shootring" group by Year, country;**

![](https://user-images.githubusercontent.com/44099157/65168825-f36c4d00-da0a-11e9-9916-7cb9f24f9674.JPG)

## Question 3

**1. For movies table:**

**select title,Year from movies where genre = "Action" and genre = "Drama";**
For this filter query you can also use "Like" and "%" sign where the number of filters are more.

![](https://user-images.githubusercontent.com/44099157/65168834-f49d7a00-da0a-11e9-8852-3da494088b0f.JPG)

![](https://user-images.githubusercontent.com/44099157/65168833-f404e380-da0a-11e9-9e5f-e9a06b66f752.JPG)

**2. For Ratings table:**

**select c.title,o.rating from movies c join ratings c on (c.movieId = o.movieId) where o.rating = 5 order by c.tittle desc limit 11;**

![](https://user-images.githubusercontent.com/44099157/65168841-f5361080-da0a-11e9-92e9-d80111192224.JPG)

**3. Find top 11 average rated "Action" movies with descending order of rating.**

**select c.title, o.rating from movies c join ratings - on (c.movieId = o.movieId) where c.genre = "Action" order by c.title desc limit 11;**

![](https://user-images.githubusercontent.com/44099157/65168830-f404e380-da0a-11e9-8458-1edcde1ebe03.JPG)