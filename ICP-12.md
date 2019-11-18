# **Big Data Programming Hadoop/Pyspark**

# **GraphX and GraphFrames**

## **Introduction**

GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. The difference between GraphX and GraphFrames are as follows.

![](https://user-images.githubusercontent.com/44099157/69001236-9bce4e80-08a0-11ea-8c7d-2d1ecbf54201.JPG)

## **Installations**

For this ICP we first had to download some packages. Download the graphframes jar file from the following link.

_**https://spark-packages.org/package/graphframes/graphframes**_

Add the following line in code or make an environment variable.

_**os.environ["PYSPARK_SUBMIT_ARGS"]  = ("--packages graphframes:graphframes:0.5.0-spark2.0-s_2.11 pyspark-shell")**_

In python you can download the packages through pip as well. Run the following command in command prompt.

_**python -m pip install graphframes**_

## **ICP Task**

In this ICP we had to perform graphframes functions on a dataset. To download the datasets use the following link.

_**https://umkc.app.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb**_

The ICP tasks had 10 parts. The description of each part and the output of screenshot is given below.

**1. Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created. Use the following commands to load the csv files.**

_**df_station = sqlContext.read.csv("201508_station_data.csv", inferSchema = True, header = True)**_

_**df_trip = sqlContext.read.csv("201508_trip_data.csv", inferSchema = True, header = True)**_

To make the graph use the following command.

g = GraphFrame(df_station, df_trip) #(vertices,edges)

Make sure in the vertices dataframe there must be column names as follows.

* id

In the edges dataframe there should be the following column names.

* src
* dst

**2. Concatenate chunks into list & convert to DataFrame**

In order to join the two columns use the following command. I have joined two columns. **'lat'** and **'long'**.

![](https://user-images.githubusercontent.com/44099157/69001237-9c66e500-08a0-11ea-9e48-41290015e579.JPG)

**3. Remove duplicates.**

To remove the duplicates use the following line.

_**df_duplicate = df.dropDuplicates()**_

![](https://user-images.githubusercontent.com/44099157/69001238-9c66e500-08a0-11ea-8953-ab3460a4b00a.JPG)

**4. Name Columns**

Use the following code for renaming the columns and save it in a dataframe.

_**df_4 = df.selectExpr("joined as new_joined", "lat as latitute","long as longitute")**_

![](https://user-images.githubusercontent.com/44099157/69001239-9c66e500-08a0-11ea-9f60-b719e10140df.JPG)

**5. Output DataFrame.**

In order to print the dataframe use the following command.

_**df_trip.show()**_

![](https://user-images.githubusercontent.com/44099157/69001240-9c66e500-08a0-11ea-9690-1fc0dcdb8bde.JPG)

**6. Create vertices.**

Graph vertices are made when we make the graph. In the above example df_station dataframe is the vertices dataframe. 

_g = GraphFrame(**df_station**, df_trip) #(vertices,edges)_

**7. Show Vertices.**

When the graph object is made we can show the vertices of it by executing the following line.

_**g.vertices.show()**_

![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP5/question_6%20vertices.JPG?fbclid=IwAR1Qb5_FPQTDv3Bm3zqol_eC8gWp-ahhPb2Z5eQqeX5elgJbxZqKlqNXP_s)

**8. Show edges.**

In order to show the edges use the following command.

_**g.edges.show()**_

![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP5/question_7_edges.JPG?fbclid=IwAR25-47iyxae6NGLr6JSdyvBy6apNwYWld8y8uL99YaB4y0KTZQ4d9gyHIc)

**9. Vertex in-Degree**

Run the following command to show the Degrees.

_**g.degrees.show()**_

![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP5/question%208%20degrees.JPG?fbclid=IwAR2IYf-xQeU4ZlN2FeGFdkJPp5fqiwup6PtvNPEB416O6LGeFzf1c1vLF_s)

**10. Vertex in degree and out degree.**

_**g.indegrees.show()**_

_**g.outdegrees.show()**_

![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP5/question%208%20indegrees.JPG?fbclid=IwAR1sLB2X8idnRAlrLUVwkWw2PuVsWmFfAaK5Fu3CkwE9YJ6m-S5mwMKp5Ec)

**11. Apply the motif findings.**

In order to find the paths of two vertices (find motifs). Use the following line of code. In my example I am showing all the possible paths from **50 to 70**.

_**g.find("(50)-[]->(70)").show()**_

![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP5/question_11_motifs.JPG?fbclid=IwAR0pcSY2iEVNX2zQOBuc7AwK8QxgQ_Z95qcOoYxsTV7iA1mhh8WR-cOrkzY)