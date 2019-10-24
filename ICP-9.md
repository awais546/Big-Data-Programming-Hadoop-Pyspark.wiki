# **Big Data Prgramming Pyspark**

## **Introduction**

In this ICP we continued our understanding about the Spark/Pyspark and tried to implement some basic algorithms in it.

## **Tasks**

The tasks performed are as follows.

* **Merge Sort Algorithm**
* **Depth First Search Algorithm**

### **Merge Sort Algorithm**

The diagram below shows the complete steps of how to perform the merge sort algorithm.

![](https://user-images.githubusercontent.com/44099157/67454555-3617db00-f5f0-11e9-9474-271d881cc887.JPG)

The input for the merge sort is as follows

**input1 = ['38,27,43,3,9,82,10']**

Below is the screenshot of the function needed to perform the merge sort.

![](https://user-images.githubusercontent.com/44099157/67454635-8ee77380-f5f0-11e9-8b37-760aa329c9b3.JPG)

In order to do it through pyspark we have to first parallelize it. To parallelize it use the following command.

**para1 = sc.parallelize(input1)**

To call any function through Pyspark we have to use **"RDD_object.map(function)"**.

The result of the merge sort is given below.

![](https://user-images.githubusercontent.com/44099157/67454792-2ea50180-f5f1-11e9-8246-e04bd13714f6.JPG)

### **Depth First Search**

The diagram below shows the complete steps of how to perform the Depth First Search algorithm.

![](https://user-images.githubusercontent.com/44099157/67454554-3617db00-f5f0-11e9-962c-29c2b2ecf76a.JPG)

The input for the merge sort is as follows

**dfs_input = ["{'A': ['B', 'S'],'B': ['A'],"**
              **"'C': ['D', 'E', 'F', 'S'],"**
              **"'D': ['C'],'E': ['C', 'H'],"**
              **"'F': ['C', 'G'],'G': ['F', 'S'],"**
              **"'H': ['E', 'G'],"**
              **"'S': ['A', 'C', 'G']}"]**

The function used for merge sort is as follows.

![](https://user-images.githubusercontent.com/44099157/67454636-8f800a00-f5f0-11e9-9fd9-80ddd8f7055a.JPG)

In order to do it through pyspark we have to first parallelize it. To parallelize it use the following command.

**df_para = sc.parallelize(dfs_input)**

To call any function through Pyspark we have to use **"RDD_object.map(function)"**.

The result of the merge sort is given below.

![](https://user-images.githubusercontent.com/44099157/67454791-2ea50180-f5f1-11e9-8721-294be1883d31.JPG)


