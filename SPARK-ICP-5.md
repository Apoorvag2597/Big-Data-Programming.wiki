### Name - Apoorva Geetanjali Avadhanula
### Class ID - 34

Name – Apoorva Geetanjali Avadhanula
Class ID – 34
ICP 5
Problem Statement –

1.	Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
2.	Concatenate chunks into list & convert to DataFrame
3.	Remove duplicates
4.	Name Columns
5.	Output DataFrame
6.	Create vertices
7.	Show some vertices
8.	Show some edges
9.	Vertex in-Degree
10.	Vertex out-Degree
11.	Apply the motif findings.


Tools used – IntelliJ (Scala)

Approach Used-

Schema
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/1.PNG)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/2.PNG)
  

In this programming, we have first imported the data set and graphs are created from the loaded dataset.
 Concatenation operation is performed on the lat and lan from the dataframe named ‘ Stations’. 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/concat_code.png)
  
The duplicates is removed by using the function ‘distinct’.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Remove%20duplicates_code.png)
  
Output-
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/3.PNG)

Renaming of the edges can be done in this process with the command ‘ColumnRename’ 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Name%20columns%20_code.png)
 

It can also create graphs from the edges and vertices. Then output dataframe is created. 

 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Output%20Dataframes_code.png)

Vertices are created.  With the command show(), the edges and vertices are created.

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/TempDF_code.png)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Vertces%20show_code.png)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/edges%20show_code.png)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/4.PNG)
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/5.PNG)

 
 Vertex in and Vertex out degrees are found out by using some pre-defined functions InDegree and OutDegree. Their outputs are obtained.
 
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/InDegree_code.png)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/OutDegree_code.png)

Output-

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/6.PNG)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/7.PNG)
	
For the motif findings, i.e finding sub-graphs which can be traversed in either ways. Using pattern function it is found out.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Motifs_code.png)
 
Output-
 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/8.PNG)

Bonus Point –

Vertex degree – Finding of a particular degree with respect to a particular degree. It is done by Union operation.

 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Bonus%201-Vertex%20degree_code.png)

Output-
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/9.PNG)

Most Common Destinations – It is done by groupby operation. 

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Bonus%202-Most%20visited_code.png)

Output-
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/11.PNG)


3. The station with highest in degrees but fewest out degrees – It is done by join operation	
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Bonus%203-DegreeRatio_code.png)
 

Output –
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/12.PNG)
 

Saving output.
 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Vertices%20Output.png)
 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP5/Documentation/Edges%20Output.png)





 

