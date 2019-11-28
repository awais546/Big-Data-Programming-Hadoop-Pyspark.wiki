# **Big Data Prgramming Hadoop/Pyspark**

# **GraphFrames**

## **Introduction**

This ICP is the continuation of the previous ICP-12 of GraphFrames. In this lab we extended our functionalities and implemented some complex algorithms using graphframes. 

## **Tasks**

The tasks to perform in this lab are as follows.

**1. Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.**

To load the csv files in the data frame use the following command.

_**df_station = sqlContext.read.csv("Datasets\\201508_station_Data.csv", inferSchema = True, header = True)**_

_**df_trip = sqlContext.read.csv("Datasets\\201508_trip_data.csv", inferSchema = True, header = True)**_

To make a graphframe for the above made dataframes use the following command.

_**g2 = GraphFrame(df_station, df_trip)**_

![](https://user-images.githubusercontent.com/44099157/69833498-db2e6080-11f9-11ea-9b87-2dfc97f4c267.JPG)

**2. Triangle Count**

To use the Triangle Count algorithm use the following command.

_**result = g3.triangleCount()**_

![](https://user-images.githubusercontent.com/44099157/69833507-dc5f8d80-11f9-11ea-9dfa-dff1b722f859.JPG)

**3. Find Shortest Paths w.r.t. Landmarks**

In order to use this algorithm make sure that all data type of 'id', 'src' and 'dst' is string.

_**temp1 = df_station.withColumn("id", col("id").cast("string"))**_

The schema is as follows.

![](https://user-images.githubusercontent.com/44099157/69833505-dbc6f700-11f9-11ea-8361-0329b24a84f4.JPG)

The output is as follows.

![](https://user-images.githubusercontent.com/44099157/69833506-dbc6f700-11f9-11ea-951b-be00d66115bb.JPG)

**4. Apply Page Rank algorithm on the dataset.**

Use the following command for Page Rank.

_**result3 = g.pageRank(resetProbability=0.15,tol=0.01)**_

Page rank gives us a graphframe. 

![](https://user-images.githubusercontent.com/44099157/69833502-dbc6f700-11f9-11ea-820d-5d429dbadf01.JPG)

The vertices are as follows.

![](https://user-images.githubusercontent.com/44099157/69833501-dbc6f700-11f9-11ea-9c82-ff09aa64300b.JPG)

The edges are as follows.

![](https://user-images.githubusercontent.com/44099157/69833500-dbc6f700-11f9-11ea-83f1-8701688f3adc.JPG)

**5. Save graphs generated to a file.**

In order to save the graphframes we have to save the vertices and edges seperately.

_**g3.edges.write.parquet('saved_vertices')**_

_**g3.edges.write.parquet('saved_edges')**_

![](https://user-images.githubusercontent.com/44099157/69833503-dbc6f700-11f9-11ea-87a6-1dfab08d3147.JPG)


### **Bonuse Questions**

**1. Apply Label Propagation Algorithm**

Use the following command for label propagation.

_**result4 = g.labelPropagation(maxIter=5)**_

![](https://user-images.githubusercontent.com/44099157/69833499-dbc6f700-11f9-11ea-95c4-327f7b87f233.JPG)

**2. Apply BFS algorithm**

In order to use BFS make sure the filter column names do not have spaces in it.

![](https://user-images.githubusercontent.com/44099157/69833497-db2e6080-11f9-11ea-8809-3d3dd6a4a61d.JPG)