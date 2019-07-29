### Name - Apoorva Geetanjali Avadhanula
### Class ID - 34

PART-1. To perform following executions on given dataset

1.  Import the dataset and create data frames directly on import. 

2.  Save data to file.

3.  Check for Duplicate records in the dataset.

4.  Apply Union operation on the dataset and order the output by CountryName alphabetically. 

5.  Use Groupby Query based on treatment.

Tools used - IntelliJ (Scala)

Approach used- 
Schema-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/11.PNG)


1. this we are first importing and creating a dataset on the imported one.

 2.We are saving the file.

3.we are finding if there are any duplicates present in the dataset. As there are no duplicates present, the output will be an empty list.


4. Union Function-
For this, we are first creating two dataframes with limit of 8 and 10. 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/Create%20Dataframes.png)

Output -
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/df1.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/df2.png)

On this, we are performing the union operation. The output is given alphabetically by Country name.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/Perform%20Union%20on%20two%20dataframes.png)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/2.PNG)

5. For OrderBy Country Name
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/Order%20By%20country%20for%20union.png)

Output-
![](![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/3.PNG))

6. GroupBy Query based on treatment-
 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/GroupBy%20query%20for%20treatment%20column.png)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/5.PNG)
 

Part 2- 
To perform following additional tasks on the dataset

1.  Apply the basic queries related to Joins and aggregate functions (at least 2)

2.  Write a query to fetch 13th Row in the dataset. 

1. Join Function - This is used to join two dataframes. For the join data, we need two sets of data. And it should have a same column for join function to take place. Here, we are joining two sets data and info.
Output-
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/9.PNG)

Inner Join- 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/InnerJoin%20Query.png)
 

Output-
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/10.PNG)

 

1b. Aggegreate of Max and Average age column - Aggegreate functions are nothing but sum, difference, maximum, minimum, average. Here we are calculating average function on Age column
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/Aggregate%20functions%20MAX%20AVG.png)
 
Maximum of Age-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/7.PNG)

Average of Age-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/8.PNG)
 

2. Query to fetch 13th row in the dataset - .last is a function that is used to display last rows in the dataset

 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/display%2013th%20row%20in%20dataset.png)

Output -
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/6.PNG)

Bonus Point -
A parseLine method is used to split the comma-delimited row and create a Data frame
In ParseLine method, three columns of the dataset are taken and passing them as comma-delimited. Then by using map transformation and parsing to 'toDF' to display as dataframe.

Output- 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP3/Documentation/Module%202-%20ICP3/12.PNG)

 














 




