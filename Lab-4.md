**Team Id : 8**
<hr>

**Member 1 : Pranoop Mutha**

**Class Id : 14**

**Member 2 : Lozier, Walter**

**Class Id : 8**

<hr>

**Source Code:** [Spark Classification](https://github.com/PranoopMutha/BigDataHadoopSpark/tree/master/Lab%20Assignment/LAB4/part1/source)

[Video Link](https://youtu.be/9KX8o8nDf4Q)

**Introduction:**

MLlib is Spark’s machine learning (ML) library. Its goal is to make practical machine learning scalable and easy. At a high level, it provides tools such as:

* ML Algorithms: common learning algorithms such as classification, regression, clustering, and collaborative filtering
* Featurization: feature extraction, transformation, dimensionality reduction, and selection
* Pipelines: tools for constructing, evaluating, and tuning ML Pipelines
* Persistence: saving and load algorithms, models, and Pipelines
* Utilities: linear algebra, statistics, data handling, etc.

**Objective:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/ques.JPG)

**Procedure:**
1. Read the data set and convert the column data from string to float/double type. We perform the classification based on the columns "Month of Absence", "Day of the week", "Height", "Travel expenses", "Distance" ,"Body Mass Index".
1. We split the data into train-70%, Test-30%. Finally we evaluate the model and predict the results of the test data set. Then calculate the confusion matrix using the above columns and find the precision and recall values.

**1. Decision Tree:**

Decision trees and their ensembles are popular methods for the machine learning tasks of classification and regression. Decision trees are widely used since they are easy to interpret, handle categorical features, extend to the multiclass classification setting, do not require feature scaling, and are able to capture non-linearities and feature interactions. Tree ensemble algorithms such as random forests and boosting are among the top performers for classification and regression tasks.

"spark.mllib" supports decision trees for binary and multi class classification and for regression, using both continuous and categorical features. The implementation partitions data by rows, allowing distributed training with millions of instances.

The decision tree is a greedy algorithm that performs a recursive binary partitioning of the feature space. The tree predicts the same label for each bottommost (leaf) partition. Each partition is chosen greedily by selecting the best split from a set of possible splits, in order to maximize the information gain at a tree node.

**Decision Tree Code:**

We create a vector assembler on input data columns "label (Height)" and "Distance" and use the DecisionTreeClassifier on indexedlabel and indexed features

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/dt%20code.JPG)

**Decison Tree Confusion Matrix:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/Decision%20Tree.png)


**Decision Tree Results:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/DT%20params.png)

<hr>

**1. Naive Bayes:**

Naive Bayes is a simple multiclass classification algorithm with the assumption of independence between every pair of features. Naive Bayes can be trained very efficiently. Within a single pass to the training data, it computes the conditional probability distribution of each feature given label, and then it applies Bayes’ theorem to compute the conditional probability distribution of label given an observation and use it for prediction.

"spark.mllib" supports multinomial naive Bayes and Bernoulli naive Bayes. These models are typically used for document classification. Within that context, each observation is a document and each feature represents a term whose value is the frequency of the term (in multinomial naive Bayes) or a zero or one indicating whether the term was found in the document (in Bernoulli naive Bayes). Feature values must be nonnegative. The model type is selected with an optional parameter “multinomial” or “bernoulli” with “multinomial” as the default. Additive smoothing can be used by setting the parameter λ (default to 1.0). For document classification, the input feature vectors are usually sparse, and sparse vectors should be supplied as input to take advantage of sparsity. Since the training data is only used once, it is not necessary to cache it.

**Naive Bayes Code:**

NaiveBayes implements multinomial naive Bayes. It takes an RDD of LabeledPoint and an optionally smoothing parameter lambda as input, and output a NaiveBayesModel, which can be used for evaluation and prediction.

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/nb%20code.JPG)


**Naive Bayes Results:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/Naive%20Bayes.png)

<hr>

**3. Random Forest:**

Random forests are ensembles of decision trees. Random forests are one of the most successful machine learning models for classification and regression. They combine many decision trees in order to reduce the risk of overfitting. Like decision trees, random forests handle categorical features, extend to the multiclass classification setting, do not require feature scaling, and are able to capture non-linearities and feature interactions.

spark.mllib supports random forests for binary and multiclass classification and for regression, using both continuous and categorical features. spark.mllib implements random forests using the existing decision tree implementation. Please see the decision tree guide for more information on trees.

**Random Forest Code:**
The first two parameters we mention are the most important, and tuning them can often improve performance:

**numTrees: Number of trees in the forest.**
Increasing the number of trees will decrease the variance in predictions, improving the model’s test-time accuracy.
Training time increases roughly linearly in the number of trees.

**maxDepth: Maximum depth of each tree in the forest.**
Increasing the depth makes the model more expressive and powerful. However, deep trees take longer to train and are also more prone to overfitting.
In general, it is acceptable to train deeper trees when using random forests than when using a single decision tree. One tree is more likely to overfit than a random forest (because of the variance reduction from averaging multiple trees in the forest).

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/rf%20code.JPG)

**Random Forest Confusion Matrix:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/RF%20Params.png)


**Random Forest Results:**
![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/RF.png)

**Conclusion:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part1/documentation/summary.JPG)

From the above three results, we achieved highest accuracy for Decision Tree. It also has the least error rate around 5%.

This was a bit unexpected for me. Since the Random Forests are a ensemble of decision trees, it should give the optimum accuracy and ouptut values. But surprisingly, Decison Tree has more accuracy than the Random Forests. This may be due to the percentage error which is the least for Decision Tree.

<hr>
<hr>

**Part - 2**

**Objective: **

The objective of this lab was to use SparkStreaming to track word usage across twitter.  SparkStreaming gives us the ability to process data in real-time, as it is coming in (on selected time intervals).  This can be very useful for things such as stock market analysis, or customer sentiment.

**Data Description:**

The data consists of all tweets submitted to twitter that occur while the program is running.  Unfortunately, in order to access twitters API and get access to the twitter stream, you need a developer account.  I created a new twitter, and applied for a developer account, but the delay between application and approval can take a while.   Without API access, it is impossible to access the twitter stream, making the actual runnning of this program impossible.

**Code:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part2/DOCUMENTATION/code.JPG)

**Streaming:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part2/DOCUMENTATION/streaming.JPG)

**Word Count:**

![](https://github.com/PranoopMutha/BigDataHadoopSpark/blob/master/Lab%20Assignment/LAB4/part2/DOCUMENTATION/word%20count.JPG)


**Evaluation:**

The actual wordCount part of the program was dead simple.  We first have to pull in the tweets as Json objects.  Then we convert them to strings, split along the white space.   We can flatmap these split strings and create a ‘list’ of all words used.  Then we can do a very simple map reduce, where we map each word to the value of 1 originally, then reduce them by key to combine the values of all same words.  The results are then printed to console.


**Conclusion:**

The actual mapReduce part of this assignment was quite simple at this point.  But the connecting to twitter was somewhat more involved.  I was able to find tons of good resources to help, the main one being  http://adilmoujahid.com/posts/2014/07/twitter-analytics/ .  However, what I was completely unable to find was a way to connect to twitters API without first having access_keys and consumer_tokens.  From the looks of older results, it used to be much easier to access the API, however with the rise of BOTS and the twitter events surrounding the 2016 election, I can understand twitter controlling api access much more closely now.





