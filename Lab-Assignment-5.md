Name: Revanth Chakilam
***
ClassID: 02
***
StudentID: 16241583    
***
Lab Assignment #5
***

### Classification:

In machine learning and statistics, classification is the problem of identifying to which of a set of categories (sub-populations) a new observation belongs, on the basis of a training set of data containing observations (or instances) whose category membership is known. An example would be assigning a given email into "spam" or "non-spam" classes or assigning a diagnosis to a given patient as described by observed characteristics of the patient (gender, blood pressure, presence or absence of certain symptoms, etc.). Classification is an example of pattern recognition.

### Naive Bayes:

Naive Bayes is a simple technique for constructing classifiers: models that assign class labels to problem instances, represented as vectors of feature values, where the class labels are drawn from some finite set. It is not a single algorithm for training such classifiers, but a family of algorithms based on a common principle: all naive Bayes classifiers assume that the value of a particular feature is independent of the value of any other feature, given the class variable.

### Decision Tree:

Decision tree learning uses a decision tree (as a predictive model) to go from observations about an item (represented in the branches) to conclusions about the item's target value (represented in the leaves). It is one of the predictive modelling approaches used in statistics, data mining and machine learning.

### Random Forest:

Random forests or random decision forests[1][2] are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of over fitting to their training set.
***
### Clustering:

Clustering is the task of dividing the population or data points into a number of groups such that data points in the same groups are more similar to other data points in the same group than those in other groups. In simple words, the aim is to segregate groups with similar traits and assign them into clusters.

### K-Means Algorithm:

k-means clustering is a method of vector quantification, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into cells.
***

## 1.In Class Question

### Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.

### a.Dataset:Your own dataset

### b.Conduct and compare K-Means vs LDA

### c.Conduct and compare Different Feature Vectors

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

### d.Conduct and compare the followingClassification Algorithms using different feature vectors (FV1, FV2, FV3)

### 1)Random Forest

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

### 2)Naïve Bayes

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

### 3)Decision Tree

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

## Solution: 

### a) Own Dataset:
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1a.JPG)

### b) Conduct  and compare K-Means vs LDA
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1b1.JPG)

### Code:
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1b2.JPG)
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1b3.JPG)
### LDA:
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1b4.JPG)

### c) Conduct and compare Different Feature Vectors

### FV1: Data => NLP => TF==> Feature Vector 
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1c1.JPG)

### FV2: Data => NLP => TFIDF => Feature Vector 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1c2.JPG)

### FV3: Data => TFIDF  => Feature Vector

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/1c3.JPG)

### d) Conduct and compare the followingClassification Algorithms using different feature vectors (FV1, FV2, FV3)

### Random Forest:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/RF1.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/RF2.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/RF3.JPG)

### Naïve Bayes:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/NB1.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/NB2.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/NB3.JPG) 

### Decision Tree:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/DT1.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/DT2.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/DT3.JPG)
***

## 2.Take home Question

### Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).

### a.Using two datasets

### 1)Your own data

### 2)Yahoo! Answer data (The training datacontains 2,698 questions, already labeled with one of the following 7 categories.The test datacontains 1,874 questions that are unlabeled). Questions into one of the following 7 categories:

### 1)Business&Finance

### 2)Computers&Internet

### 3)Entertainment&Music

### 4)Family&Relationships

### 5)Education&Reference

### 6)Health

### 7)Science&Mathematics

### b.Report on the results on clustering your questions/answers datasets: K-Means vs LDA

### Using yahoo dataset

### c.Report on the results on the different Feature Vectors used in classification on your questions/answers datasets

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

### d.Report on the results and comparative evaluation on the following Classification algorithms using different feature vectors (FV1, FV2, FV3)

### 1)Random Forest

### Using yahoo dataset

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

### 2)Naïve Bayes

### Using yahoo dataset

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

### 3)Decision Tree

### Using yahoo dataset

### 1)FV1: Data => NLP => TF==> Feature Vector

### 2)FV2: Data => NLP => TFIDF => Feature Vector

### 3)FV3: Data => TFIDF => Feature Vector

## Solution:

### b) Report on the results on clustering your questions/answers datasets:  K-Means vs LDA

### K-means:
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2b1.JPG)

### LDA
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2b2.JPG)

### c) Report on the results on the different Feature Vectors used in classification on your questions/answers data sets

### FV1: Data => NLP => TF==> Feature Vector 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2c1.JPG)
### FV2: Data => NLP => TFIDF => Feature Vector 
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2c2.JPG)

### FV3: Data => TFIDF  => Feature Vector
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2c3.JPG)

### d) Report on the results and comparative evaluation on the following Classification algorithms using different feature vectors (FV1, FV2, FV3)

### Random Forest: 
### FV1
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d1a.JPG)
### FV2
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d1b.JPG)
### FV3 
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d1c.JPG)

### Naïve Bayes 

### FV1
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d2a.JPG)
### FV2
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d2b.JPG)
### FV3
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d2c.JPG)

### Decision Tree

### FV1
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d3a.JPG)

### FV2
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d3b.JPG)
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d3c.JPG)

### FV3
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab5/Documentation/2d3d.JPG)

## Question Answering system should be able to enrich the questions and answers based Machine Learning approaches (classification of questions and answers). Use the diagram to guide you.\

### > Question : 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q.JPG)

### > Answer : 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/qa.JPG)

### > Question :

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q1.JPG)

### > Answer : 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q1a.JPG)

### > Question : 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q2.JPG)

### > Answer : 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q2a.JPG)

### > Question :

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q3.JPG)

### > Answer : 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab4/Documentation/q3a.JPG)
***
***