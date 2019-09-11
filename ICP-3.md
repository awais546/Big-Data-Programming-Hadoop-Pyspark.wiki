# Big Data Programming ICP-3
## Task
In this ICP the task was to multiply the two matrices using Map Reducer function.

In the code there are three classes and the names are as follows.
* MatrixMultiply
* Map
* Reduce

MatrixMultiply is the main class through which the job is created and the mapper and reducer functions are called by it.
### Input Files
There are two input files. Each input file contains one matrix. The M matrix is of 2x3 and N matrix is of 3x2.

Working
MatrixMultiply will get two arguments. First argument is the input directory containing the two text files. The second argument is the output directory in which our output file will be saved.
We will create a configuration variable and will set some parameters inside it. We will set the values of rows and columns of our matrix in it. The screenshot below shows the setting of the configuration parameters.

Mapper function will get the input in the exact format which is present in the text files. The mapper function will pick up each line and split it on the basis of comma. After that it will create the key value pairs. In the case of mapper it will generate keys with list of values. 