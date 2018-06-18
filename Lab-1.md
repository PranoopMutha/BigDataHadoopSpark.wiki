1.	Hadoop MapReduce Algorithm

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram as shown in Lesson Plan 2 : (https://umkc.box.com/s/epp04s3m6g8jw6ulnnb4meqgnbwbz5uc)
Write a report including your algorithm and result screenshots.

Finding Facebook common friends: Facebook has a list of friends (note that friends are a bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and they serve hundreds of millions of requests everyday. They've decided to pre-compute calculations when they can to reduce the processing time of requests. One common processing request is the "You and Joe have 230 friends in common" feature. When you visit someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on it's just a quick lookup. We've got lots of disk, it's cheap.
Example (What is the Key/Value Pair?) 
 
Assume the friends are stored as Person -> [List of Friends], our friends list is then:
A -> B C D
B -> A C D E
C -> A B D E
D -> A B C E
E -> B C D



The result after reduction is:
(A B) -> (C D)
(A C) -> (B D)
(A D) -> (B C)
(B C) -> (A D E)
(B D) -> (A C E)
(B E) -> (C D)
(C D) -> (A B E)
(C E) -> (B D)
(D E) -> (B C)
 
When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).


Working:
The main aim is to find the mutual friends in Facebook between two friends.

The input we have taken in such a way that we assumed there are 5 friends (A,B,C,D,E) and the connection between them.

### Input:
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(13).png)


### Mapper Code:

First thing we do is, iterate over the friend list, creating key value pairs with the user. Here the key will be the friend and the value will be the friends of friend in the key.
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(11).png)


![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(12).png)


### Reducer Code:
Now we read those key value pairs into an array and then reduce them by key comparing with the other friends.
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(10).png)


![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(8).png)

### Main Function:

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(7).png)

### Output:

Now, we can see the mutual friends output.
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB1/documentation/Screenshot%20(15).png)



<hr>
<hr>
<hr>


2.Use Case Based No SQL Comparison

Cassandra.
a)Consider one of the use case and use a simple dataset. Describe the use case considered based on your assumptions, report the dataset, its fields, datatype etc.


b)Use HBase to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important. 
c)Use Cassandrato implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.
d)Compare Cassandraand HBase for your use case. Present a table with comparison of your use case being implemented in bothNO SQL Systems.





