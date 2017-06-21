Name: Revanth Chakilam
***
ClassID: 02
***
StudentID: 16241583    
***
Lab Assignment #2
***
### 1. Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.

### Input: 
### The dog saw John in the park.
### The little bear saw the fine fat trout in the rocky brook.

## Spark Tasks:
## a. Map vs FlatMap

The Map shows the data in different tuples and flat map resolves entire bulk data in to single result.

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/1a.jpg)

## b. Map Reduce

The test input has been processed and the final result can be viewed after the reduce function.

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/1b.jpg)

## c. Group by Starting Letter (Draw diagram how the spark methods used changes the data similar word count diagram as shown below)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/1c.jpg)

### 2. Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).
### a. Write a function F in Java using CoreNLP to extract Lemmatized Words 
### b. Call the function F from a Spark Transformation function
### c. Use 1 (c) diagram to guide the rest of the task.

The following are the tasks:

## a. Write a function F in Java using CoreNLP to extract Lemmatized Words

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/2a.JPG)

## b. Call the function F from a Spark Transformation function

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/2b.JPG)

## c. Use 1 (c) diagram to guide the rest of the task.

I have choosen a simple paragraph which will give the output as a sorted list with the same starting alaphabet. The output can be seen below

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/2c.JPG)

### 3. Create a simple question answering system as an extension of the dataset and tasks done in (2).  Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.

## NLP function and storing results in hashmap 

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3a.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3b.JPG)

## Detecting answer type and calling the nlp function in spark transformation function
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3c.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3d.JPG)

## Applying spark transformations and actions to get the output for each question provided for the system

### Question: "WHO" model question
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3e.JPG)

### Question: "WHERE" model question
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3f.JPG)

### Question: "WHAT" model question
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/3g.JPG)

## Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process.

### Answering system: 
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/ans_sys.JPG)

### Questioning system:
![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab2/Documentation/ques_sys.JPG)

***
                                                     END  
***