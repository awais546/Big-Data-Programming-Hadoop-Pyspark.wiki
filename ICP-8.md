# **Spark/Pyspark**

## **Introduction**

In this ICP we learned about Spark/Pyspark. In the first half of the ICP we learned about the installation of Spark/Pyspark. For this ICP I am using Pyspark. For Pyspark the things needed for installation are as follows.
* Python (https://www.python.org/)
* Pycharm (https://www.jetbrains.com/pycharm/download/#section=windows)
* Spark (http://spark.apache.org/downloads.html)
* Winutils (http://public-repo-1.hortonworks.com/hdp-win-alpha/winutils.exe)

After the installation of these you have to make the folders to make the use of Spark and winutils easy. Extract the spark file in the folder. Put the winutils.exe file in 'bin' folder inside the new folder. After saving these files make the environment vairables of these. Make the environment vairables by the names highlighted in the below screenshot.

![](https://user-images.githubusercontent.com/44099157/66888737-5ff45080-efa5-11e9-88d0-780d35d61ba7.JPG)

## **Tasks**

After the installation of Pyspark we had to perform some operations using it. The main operations included the following.

* Transformations
* Actions

### **Transformations**

Transformation refers to the operation applied on a RDD to create new RDD. Filter, groupBy and map are the examples of transformations.

### **Actions**

Actions refer to an operation which also applies on RDD, that instructs Spark to perform computation and send the result back to driver. This is an example of action.

I used the Shakespeare.txt file as an input and performed the following transformations and actions.

1. In order to count the number of words occurring in the input use the following code. The result will be in the form of list.

**word_count_1 = lines.flatMap(lambda x: x.split(' ')).map(lambda x: (x, 1)).reduceByKey(add)**

![](https://user-images.githubusercontent.com/44099157/66889015-751daf00-efa6-11e9-944e-ef6c01aa1c61.JPG)

2. There is another method to count the number of word. This line of code will give the output in the form of dictionaries.

**word_count_2 = lines.flatMap(lambda x: x.split(' ')).countByValue()**

![](https://user-images.githubusercontent.com/44099157/66889016-751daf00-efa6-11e9-8f20-5604b0f7a2da.JPG)

3. If you want to filter out only one single word then use the following line of code by giving that specific word in the filter method.

**filter_one_word = lines.flatMap(lambda x: x.split(' ')).filter(lambda x: x == 'The').countByValue()**

![](https://user-images.githubusercontent.com/44099157/66889174-11e04c80-efa7-11e9-947c-fb7b25807d68.JPG)

4. Count all the uppercase letters in the input.

**counts = lines.flatMap(lambda x: x if str(x).isupper() else '').map(lambda x: (x, 1)).reduceByKey(add)**

Use the following command to save the output in a text file.

**counts.saveAsTextFile("output1")**

![](https://user-images.githubusercontent.com/44099157/66889294-756a7a00-efa7-11e9-9f05-b96fdce8fd25.JPG)


5. Count a single character in the input file and give the output in the form of tupple.

**temp = lines.flatMap(lambda x: x).filter(lambda x: x == 'a').map(lambda x: (x, 1)).reduceByKey(add).collect()**

![](https://user-images.githubusercontent.com/44099157/66889337-a5198200-efa7-11e9-9ee7-c546ad7fd37e.JPG)

6. Count a single character and return the count in the form of number only.

**count_a = lines.flatMap(lambda x: x).filter(lambda x: x == 'a').count()**

![](https://user-images.githubusercontent.com/44099157/66889449-148f7180-efa8-11e9-99e9-a93af4c26dea.JPG)

7. Secondary Sorting

In Secondary sorting we have to sort on the basis of value and not by keys. Following is the code used for secondary sorting.

**counts = lines.flatMap(lambda x: x.split(' ')).map(lambda x: (x, 1)).reduceByKey(add).sortBy(lambda x: x[1])**

![](https://user-images.githubusercontent.com/44099157/66889545-751eae80-efa8-11e9-8e52-4e9622e82c8b.JPG)
