## Name - Apoorva Geetanjali Avadhanula

## Class ID - 34

## Objective - 

To do the Matrix Multiplication using Map-Reduce Program

## Feature Steps-

In this task, we have three functions mainly, MatrixMap, MatrixReduce and MatrixMultiplication. The inputs for this are two matrices m (ixj) , n(jxk). The output matrix will be p(ixk). In the first MatrixMap phase, it will take the two input matrices and with the two input matrices it forms a key-value pairs. The obtained key values are stored which will be given to MatrixReduce phase. In MatrixReduce phase, it will take the key-value pairs. The Matrix Multiplication between both the matrices is usually done in this step. The Matrices with their respective columns are multiplied and the ouput value is stored. In the MatrixMultiplication phase, the output from Reducer Phase is taken and showed it in here. 


## Inputs -
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP3/Documentation/attachments/input_m.JPG)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP3/Documentation/attachments/input_n.JPG)

## Output-

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP3/Documentation/attachments/output.JPG)

## Configurations-

1.create the project and add the JAR files to it using the following steps:

*create new java project > Add external libraries> usr> lib> hadoop>(All hadoop libraries)

*Add external libraries> usr> lib> hadoop>client>(All hadoop libraries)>finish.

2.Export the project as a jar file using the following steps:

*RightClick on projectName>Export>java>jar file>browse>finish.

## Limitations- 
It can perform only limited operations.