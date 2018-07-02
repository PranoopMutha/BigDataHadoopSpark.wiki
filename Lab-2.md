                                      <h3>Lab Assignment 2</h3>
**Team Members:**

* Team - 8
* Pranoop Mutha, nmgfg@mail.umkc.edu,14
* Lozier Walter, wlz6c@mail.umkc.edu,8 

<hr>

<h3>Introduction:</h3>
The main core concept for executing the Lab 2 Assignment is to implement the Hive/solr table including the complex data types. And also implemented 10 intuitive queries using various datasets (pattern recognition, topic discussion, most important terms, etc )

**Objectives:**
To code for the 2 questions the below concepts are implemented.

* Hive Table
* Solr collections
* 10 intuitive queries using various datasets (pattern recognition, topic discussion, most important terms.
* Time execution for the queries
* Approaches /Methods:
* Cloudera, Hive and Solr

**Workflow &Datasets/Parameters and Evaluation:**
The below each question will follow different approaches to solve. Coding is done to perform the evaluation of each individual snippet to execute the datasets which are provided as the input parameters.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/ques%201.JPG)

**Queries Implemented:**

* i. Introduction - For this lab I used Hive as a means of storing and querying large data sets.
* ii. Objectives - The objectives for this lab was to create a number of tables and import a data set into them using Hive. Then, again using Hive and the built-in functions, come up with 10 queries of the data set.
* iii. Approaches and Methods - For this lab, the approach I used was to rely on my previous SQL experience and simply modify the queries I am used to into the Hive syntax, which is actually incredibly similar.
* iv. Workflow - The workflow for this lab was very simple 1. Download data sets from https://www.kaggle.com/claudiodavi/superhero-set/data#heroes_information.csv 2. Create tables in hive based on the data set (same number of columns and types) 3. Import data into hive tables 4. Run queries on the tables
* v. Data sets - https://www.kaggle.com/claudiodavi/superhero-set/data#heroes_information.csv
* vi. Parameters - The parameters for this lab were to use one of the assigned data sets. Use Hive built-in functions for your queries. And run at least 10 queries to answer interesting questions about the data.
* vii. Evaluation and Discussion - It is hard for me to truly evaluate the performance of Hive since it is necessary for me to run Hive through a virtual machine, which has severe performance impacts. For the medium sized data sets I worked on in this lab, the performance was not very good compared to SQL queries. Perhaps with much larger data sets the performance differences would become more apparent.
* viii. Conclusions - Hive is a powerful tool for analyzing very large data sets while keeping the familiar syntax and operation of SQL. Sub-queries were more difficult for me in Hive than I was used to in SQL, but joins are still very simple.


**ScreenShots:**

<p>On the whole, we have used some built in functions, some nested queries using JOIN, count(), sum() etc.</p>

**Query 1:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query1.JPG)

**Result1:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results1.JPG)

**Query 2:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query2.JPG)

**Results 2:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results2.JPG)


**Query 3:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query3.JPG)

**Results 3:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results3.JPG)

**Query 4:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query4.JPG)

**Result 4:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results4.JPG)

**Query 5:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query5.JPG)

**Results 5:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results5.JPG)


**Query 6**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query6.JPG)

**Results 6:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results6.JPG)

**Query 7:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query7.JPG)

**Result 7:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/results7.JPG)

**Query and Result 8:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query_results8.JPG)


**Query 9 and Result 9:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/Q1_nestedquery1.PNG)


**Query 10:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/query10.JPG)


**Result 10:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/part1/resul10.JPG)


                                                   ### SOLR

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/ques%202.JPG)

**Queries implemented::**
<p>Below are the queries that has been implemented on the data sets SuperHeros and episodes.</p>

* The table creation has been done in to the Solr Admin.
* And the data has been loaded in to the Solr for performing the respective queries
* Built in functions and nested queries


**WorkFlow:**

**1. Creating Collection, Instance Directory and loading Collection:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/commands%20for%20collection.JPG)

**2. Loading Data**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/solr%20loading%20data.JPG)

Once we load the data, we start querying:

**Query 1:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/publisher%20different.JPG)

**Query 2:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/proximity%20search.JPG)

**Query 3:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/pattern%20recognition.JPG)

**Query 4:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/name%20has%20mister.JPG)

**Query 5:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/marvel%20publishers%20based%20on%20alignment.JPG)

**Query 6:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/height%20and%20sort.JPG)

**Query 7:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/gender%20in%20DC%20comics.JPG)

**Query 8:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/different%20publishers%20-%20facet.JPG)


**Query 9:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/boost%20queries.JPG)


**Query 10:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB2/documentation/Lab2/Q2_q6.PNG)


