# **Big Data Programming Hadoop/PySpark**

## **Introduction**

In this ICP we continued the programming in Pyspark. In this ICP we learned the concepts of **dataframes**. Dataframes are just like tables having rows and columns. In Pyspark we focused the functions performed on dataframe in the **SQL Context**.
In SQL context we can use the SQL queries to perform the analysis on dataset in Pyspark.

## **Tasks**

The ICP involved two question. Each question has multiple parts. The screenshots of the code and result is shown below.

## **Question 1**

**1. Import the dataset and create data frames directly on import.**

Use the following line of code to import a csv file in the dataframe.

**_df = sql.read.csv("survey.csv", inferSchema = True, header = True)_**


![](https://user-images.githubusercontent.com/44099157/68001995-9df3a480-fc34-11e9-8862-1420196562cb.JPG)
**2. Save data to file.**

Use the following command to save the file in a folder

**_df.write.csv('mycsv')_**

![](https://user-images.githubusercontent.com/44099157/68001996-9df3a480-fc34-11e9-97c3-5005d647fd71.JPG)

**3. Check for Duplicate records in the dataset.**

Write the sql query to make a table which shows the number of duplicates on the basis of **country**and **state**.

**_df1 = sql.sql("select Country,state, COUNT(*) FROM survey group by Country, state having COUNT(*) >1")_**

![](https://user-images.githubusercontent.com/44099157/68001997-9df3a480-fc34-11e9-8acc-b66ad21c82f5.JPG)

**4. Apply Union operation on the dataset and order the output by CountryName alphabetically. **

For testing the union command make two dataframes. In my code I have split the main dataframe into two equal parts and the applied the union on the two dataframes. Use the following lines of code to split the dataframe and then make the union.

#get the length of the dataframe and divide it by 2

**_ab = int(df.count()/2)_**

**_main_df = df.take(df.count())_**

**_df_one = sql.createDataFrame(main_df[:ab])_**

**_df_two = sql.createDataFrame(main_df[ab:])_**

**_union_df = df_one.unionAll(df_two)_**

**_country_df = sql.sql("select* from uni order by Country")_**

![](https://user-images.githubusercontent.com/44099157/68002107-1d817380-fc35-11e9-9b43-e65d9857ad30.JPG)

![](https://user-images.githubusercontent.com/44099157/68002002-9e8c3b00-fc34-11e9-9f1e-2f4f4f741225.JPG)

**5 .Use Groupby Query based on treatment.**

Group By command is made through sql command. The results are as follow.

**_df1 = sql.sql("select Country,state, COUNT(*) FROM survey group by Country, state having COUNT(*) >1")_**

![](https://user-images.githubusercontent.com/44099157/68001998-9e8c3b00-fc34-11e9-89cd-eda1555807b2.JPG)

## **Question 2**

1. Apply the basic queries related to Joins and aggregate functions (at least 2)

Use the following command to join the two dataframes and then apply the aggregate functions.

**_joined=sql.sql("select * from df_one INNER JOIN df_two on df_one.Country = df_two.Country order by df_one.Country")_**

**_joined.createTempView(name='joined')_**

**_query1 = sql.sql("select min(Age) as minimumage from joined")_**

![](https://user-images.githubusercontent.com/44099157/68001999-9e8c3b00-fc34-11e9-9cfb-28666bc018c4.JPG)

**_query2 = sql.sql("select avg(Age) as averageage from joined")_**

![](https://user-images.githubusercontent.com/44099157/68002000-9e8c3b00-fc34-11e9-8c92-82c09763b471.JPG)

**2.Write a query to fetch 13th Row in the dataset. **

Use the take command to extract the desired row.

**_thirteen = df.take(13)_**

![](https://user-images.githubusercontent.com/44099157/68002001-9e8c3b00-fc34-11e9-818f-f144779d06d0.JPG)

