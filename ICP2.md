## ICP2

### Name - Apoorva Geetanjali Avadhanula

### Class ID - 34

### Objective

1.Counting the frequency of words in the given input with Map-Reduce algorithm

2.Counting the frequency of odd number and even numbers in the given input with Map-Reduce algorithm.

3.Using use case 1 Count the frequency of characters in the given input with Map-Reduce algorithm.

### Feature Steps

For 1-

In this we have WordCount class, where we have mapper function and reducer function. In the Mapper function, the input file is taken and the key pairs are formed for the words given. In the Reducer function, The words are shuffled, count of the words is done and output is given.

Inputs given-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP2/Output/binin1.JPG)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP2/Output/binout1.JPG)


For 2-

In this, In the inputs given are taken, the number of even and odd numbers given are counted and given as output.
Similar to first one, we have mapper and reducer function. In the mapper function, it is checked whether the given number is even or odd. The key pairs are formed. In the reducer function, the number of even and odd numbers are counted.

Inputs given-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP2/Output/binin2.JPG)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP2/Output/binout2.JPG)


Bonus Point-

This is similar to the first one, but here the frequency of characters are counted.

Inputs given-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP2/Output/binin3.JPG)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP2/Output/binout3.JPG)

### Configurations:

1.create the project and add the JAR files to it using the following steps:

*create new java project > Add external libraries> usr> lib> hadoop>(All hadoop libraries)

*Add external libraries> usr> lib> hadoop>client>(All hadoop libraries)>finish.

2.Export the project as a jar file using the following steps:

*RightClick on projectName>Export>java>jar file>browse>finish.

### Limitations:

1.Word-Count and Character-Count both are case-sensitive.


