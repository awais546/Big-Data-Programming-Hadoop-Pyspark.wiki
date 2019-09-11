# Big Data Programming ICP-3
## Task
In this ICP the task was to multiply the two matrices using Map Reducer function.

In the code there are three classes and the names are as follows.
* MatrixMultiply
* Map
* Reduce

**MatrixMultiply** is the main class through which the job is created and the mapper and reducer functions are called by it.

![](https://user-images.githubusercontent.com/44099157/64670215-e0191a80-d429-11e9-9067-b3f3f77a15d3.PNG)

### Input Files
There are two input files. Each input file contains one matrix. The **M** matrix is of **2x3** and N matrix is of **3x2**.

![](https://user-images.githubusercontent.com/44099157/64670407-97159600-d42a-11e9-9731-47ff9d7a6385.PNG)

![](https://user-images.githubusercontent.com/44099157/64670408-97159600-d42a-11e9-9d23-225c290b425d.PNG)

### Working
MatrixMultiply will get two arguments. First argument is the input directory containing the two text files. The second argument is the output directory in which our output file will be saved.
We will create a configuration variable and will set some parameters inside it. We will set the values of rows and columns of our matrix in it. The screenshot below shows the setting of the configuration parameters.

![](https://user-images.githubusercontent.com/44099157/64670410-97159600-d42a-11e9-8267-a1196b958332.PNG)

**Mapper function** will get the input in the exact format which is present in the text files. The mapper function will pick up each line and split it on the basis of comma. After that it will create the key value pairs. 

![](https://user-images.githubusercontent.com/44099157/64670217-e0b1b100-d429-11e9-9ccd-962da086f7be.PNG)

**Shuffling** is the process where it will take the keys values and convert it into keys and list of values by combining the values with same keys. 

![](https://user-images.githubusercontent.com/44099157/64670575-3f2b5f00-d42b-11e9-9ef4-7d93bcb3dde2.PNG)

**Reducer** will take the keys and list of values and do the multiplication and corresponding addition which will give the final output having **2x2**.

![](https://user-images.githubusercontent.com/44099157/64670216-e0b1b100-d429-11e9-9c9d-8d6aa342adee.PNG)

For Reference the go to the following link.

(https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/)