**Lab Assignment 3**

There are 2 main tasks in this assignment. 
1.  Implement Finding Facebook common friends using MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.
2. Create  a Spark  DataFrame  using  one  of  datasets,  trying  to  use  all  different StructType.Perform  10  intuitive  questions  in  Dataset  (e.g.:  pattern  recognition,  topic discussion,  most  important  terms,  etc.).  Use  your  innovation  to  think  out  of box.

**Part 1:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/ques%201.JPG)

**USE CASE:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/PART1/Documentation/use%20case.JPG)

**Source Code:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/PART1/Documentation/Code.png)

**Output:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/PART1/Documentation/Output.JPG)


**Part 2:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/ques%202.JPG)


**Procedure:**
There are 2 ways of doing here.One way is through data frames and other way is in RDD's. We have done a few using either of them. Lets compare them.

**In data frames:**
1. We create a spark session and then load csv/json file by creating data frame directly.
2. Now, we can query directly on the data frame itself or we can create a template view as a table and then query on it.
3. We can join two different tables, UNION different tables for querying.
4. We can use inbuilt functions also such as AVG(),SUM(),COUNT() etc.

**In RDD's:**
1. We create a spark session and then load text file.
2. Next, we map columns to the the column names with different Struct type, which is the main step in this process.
3. Then from that we can either query on schema or create template view and query on them.


**Creating Struct Type:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/Struct%20Type.png)

**Query 1:**

This query was directly done on the data frame.This query lets us know how many times each team has won the world cup till 2014.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/world%20cup%20winners.png)

**Query 2:**

This query gives the total number of goals scored by each team with the team scoring more goals as the first.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/Total%20Goals.png)

**Query 3:**

This query tells the average number of goals scored by team

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/Average%20goals%20per%20Team.png)


**Query 4:**

This query is bit about the pattern recognition. I found the matches where the matches have taken extra time to win the game.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/Matches%20won%20after%20extra%20time%20pattern.png)

**Query 5:**

In this query, I tried to find where the Home Team leads the Away Team by halftime but the Away Team wins the match.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/statistics.png)

**Query 6:**

In this query, I tried to find the max attendance for a stadium

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/Screenshot%20(25).png)

**Query 7:**

I tried find the teams who have scored more than 4 goals till date using the Built In functions

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/more%20than%204%20goals.png)


**Query 8:**

In this query I would like to know the goals between a particular range.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/AND.png)

**Query 9:**

I tried to find the max goals between a range of years

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/Max%20Goals.png)


**Query 10:**

I tried to find the teams and the years they won using **collect_set** function

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/years%20and%20team.png)


**Comparison between Spark RDD’s and the data frames:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/documentation/differences.JPG)


**Conclusion:**
As stated the above workflow with certain set of parameters is followed in solving the execution by implementing the core and basic concepts of Apache Spark.

[Source Code Link](https://github.com/PranoopMutha/BigDataHadoopSpark/tree/master/Lab%20Assignment/LAB3)

[Documentation Link](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/Lab%203%20new.pdf)

[Video Link](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB3/Lab%203%20new.pdf)