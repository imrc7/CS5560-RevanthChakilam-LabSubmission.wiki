Name: Revanth Chakilam
***
ClassID: 02
***
StudentID: 16241583    
***
Lab Assignment #3
***
### Introduction:

## TF-IDF :

During the process of Information Retrieval, tf–idf  a short form for term frequency–inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to the document in a collection or corpus. It is often used as a weighting factor in information retrieval, text mining, and user modeling. The tf-idf value increases proportionally to the number of times a word appears in the document, but is often offset by the frequency of the word in the corpus, which helps to adjust for the fact that some words appear more frequently in general.

## Word2vec :

"Word2vec" is a group of related models that are used to produce word embedding. These models are shallow, two-layer neural networks that are trained to reconstruct linguistic contexts of words. Word2vec takes as its input a large corpus of text and produces a vector space, typically of several hundred dimensions, with each unique word in the corpus being assigned a corresponding vector in the space.

## N-GRAM :

The N-gram is a contiguous sequence of n items from a given sequence of text or speech. The items can be phonemes, syllables, letters, words or base pairs according to the application. The n-grams typically are collected from a text or speech corpus.
***

### 1.In Class Question 

### Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.
### Input: 
### Doc#1: The dog saw John in the park
### Doc#2: The little bear saw the fine fat trout in the rocky brook.
### Doc#3: The dog started chasing John.
### Doc#4: The little bear caught a fish in the rocky brook.
### Tasks:
### a.Find out the top TF-IDF words for the above input.
### b.Find out the top TF-IDF words for the lemmatized input
### c.Find out the top TF-IDF words for the n-gram based input.
### Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)

## Solution: 

The top TF-IDF words for the above input

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/1a.JPG)

The top TF-IDF words for the lemmatized input

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/1b.JPG)

The top TF-IDF words for the n-gram based input

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/1d.JPG)

Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)

### 2.In Class Question
### Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

## Solution:

### a.Try without NLP

## Code Snippet:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/2a%20code.JPG)

## Output:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/2aop.JPG)

### b.Try with Lemmatization

## Code Snippet:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/2b%20code.JPG)

## Output:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/2bop.JPG)
### c.Try with NGrams

## Code Snippet:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/2c%20code.JPG)

## Output:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/2cop.JPG)

### 3.Take home Question
### Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.
### a.Use the Question Type(https://en.wikipedia.org/wiki/Interrogative_word).
### Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo AnswerDemo (https://answers.yahoo.com/). See additional details based Tutorial 3 PPT
### b.Q&A System

## Solution:

### Code Snippet

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3code.JPG)

### Question and Answer 1:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q1.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q1a.JPG)

### Question and Answer 2:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q2.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q2a.JPG)

### Question and Answer 3:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q3.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q3a.JPG)

### Question and Answer 4:

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q4.JPG)

![](https://github.com/revanthchakilam/CS5560-RevanthChakilam-LabSubmission/blob/master/Lab3/Documentation/3q4a.JPG)

***
                                                        END
***