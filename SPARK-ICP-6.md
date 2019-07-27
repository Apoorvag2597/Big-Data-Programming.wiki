### Name – Apoorva Geetanjali Avadhanula

### Class ID - 34

ICP 6

Problem Statement-
To perform following operations on the given dataset
1.	Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
2.	Triangle Count
3.	Find Shortest Paths w.r.t. Landmarks
4.	Apply Page Rank algorithm on the dataset.
5.	Save graphs generated to a file.

Tools used – IntelliJ (Scala)

Approach Used-

Schema of the dataset
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/1.PNG)
  


1.First we’re importing dataset, creating the data frames and generating graphs out of it.
The corresponding vertices and edges are generated as output. The dataset used is ‘Stations’ and ‘Trips’. The vertices of the graph are Stations and edges are Trips. 
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/2.PNG)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/3.PNG)
  ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/4.PNG)

2. This is for the Triangle count. In the Triangle Count, the number of triangles that could b e formed with each node. It has 3 nodes. It is done by using pre-defined function ‘trianglecount’.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/Trainagle%20Count_Code.png)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/5.PNG)
 
 

3.  This is the code for shortest path considering all the landmarks. It has the pre-defined function ‘shortestpath.landmarks’ is used.
 
 ![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/ShortestPath_Code.png)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/6.PNG)

4. This is the code for pagerank. Pagerank for vertices and edges are shown by using the pre-defined function ‘pageRank.resetProbability’ is used. 
 'tolerance'
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/PageRank%20Tolerance_code.png)

'For fixed number of Iterations'
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/PageRank%20for%20maxItr_code.png)

'Davis at jackson'

 Output -
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/7.PNG)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/8.PNG)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/9.PNG)
 
5.This is for saving outputs of a file.

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/Save%20Data%20to%20file_Output.png)
 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/Save%20Data%20to%20file%20Vertices_Output.png)
 


Bonus Point –

To apply BFS algorithm on the graph. It is for searching mechanism between all the nodes in the graph. It is to find a single element in the whole graph. It consists of roots and neighbors.  

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/Bonus_BFS_Code.png)

Output-
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/14.PNG) 

2.Label Propagation Algorithm

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-
ICP6/Bonus_LPA_Code.png)

Output-
![](![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-2/ICP6/Documentation/Module%202-ICP6/13.PNG))