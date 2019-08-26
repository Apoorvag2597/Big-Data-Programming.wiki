## Name - Apoorva Geetanjali Avadhanula

## Class ID - 34

Aim :
1. Install Sqoop.
2. Use Sqoop to import and export mySQL tables to HDFS.
3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
4. Perform three queries from databases.

### Part 1-
 We have to first create a database with a name db1
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-create%20db.png)

Create a table acad and insert values into it.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-create%20table.png)

Output of the table 

Importing table into HDFS

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-sqoop%20import1.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-sqoop%20import2.png)

Listing the files on Hadoop System
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-hadoop%20ls%20commands.png)

Importing into target directory
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-importing%20into%20target%20directory1.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-importing%20into%20target%20directory2.png)

Creating a table employee
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-create%20table%20for%20exporting1.png)

Exporting the table employee from Hadoop file system to mySQL.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-sqoop%20export%20command.png)

Result 
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-sqoop%20export%20result.png)

Display the employee table
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/1-table%20employee%20result.png)

### Part 2

Open Hive
Create table part 2 in mySQL.

Import the part2 table from mySQL to hive.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-sqoop%20import1.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-sqoop%20import2.png)

Show and describe tables
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-show%20and%20describe%20table.png)


Display the table part2.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-start%20hive.png)

Create a table 'emp' in hive, and load the data from acad table.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-table%20emp%20and%20load%20data%20inpath.png)

Use the hadoop ls command to find the location of the emp table.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-location%20of%20hive%20tables.png)

Export the table from hive to mySQL using sqoop to empNew.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-hivetosql1.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-hivetosql2.png)

Display the exported table empNew.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/2-hive%20to%20mysql%20table%20result.png)

### Part 3

Create a SQL table part3, and loading the shakespeare.txt data into the table.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-create%20sql%20part3%20table%20load%20shakespeare%20data.png)

Import the part3 table into the hive.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-sql%20import%20part3%201.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-sql%20import%20part3%202.png)

Show tables command results shows that the part3 is imported successfully into hive.

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-imported%20part3%20to%20hive.png)

To perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20creation%201.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20creation%202.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20creation%203.png)

![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-show%20tables%20command.png)

Command and its result to perform statistics on the data.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-perform%20statistics.png)

Command and the output to perform wordcount on the data.
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20result%201.png)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20result%202.png)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20result%203.png)
![](https://github.com/Apoorvag2597/Big-Data-Programming/blob/master/Phase-1/ICP5/icp%205/3-table%20wordcount%20result%204.png)