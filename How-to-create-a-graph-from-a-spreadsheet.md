How to create a graph from a spreadsheet
========================================

# Introduction
The decision tree is modelled as a graph where the questions are the nodes and the answers are the edges, in order to create it using a spreadsheet you can encode your questions and answers using the following conventions:

# Rows
The information is encoded in rows, the first column always contains the type of the item encoded and each type require a variable number of columns:

## type
Any row which type is **type** it is ignored but is visually useful for creating the file

Examples:

 type  | label | value | from  | to
-------|-------|-------|-------|----

 type  | label | id
-------|-------|----

 type  |  id
-------|-----

## question
The question to be asked

- type: question
- label: an statement to display to the user
- id: an identifier

Examples:

![](https://github.com/edina/eo-graph/blob/master/docs/wiki/img/question.png)

 type   | label            | id
--------|------------------|-------------
question| Did you hear it? |  heard

## root
The starting point into the tree, it can be visualized as an arrow starting from a point pointing to a question, a graph must have exactly one root

Examples:

 type  |  id
-------|-----
root   | heard

![](https://github.com/edina/eo-graph/blob/master/docs/wiki/img/root.png)

## answer
It is an answer to a question, this type can be visualized as an arrow that connecting two questions, if the **to** identifier is empty it is assumed that is a terminal question that will end the decision process, it requires four additional columns:

- type:  answer
- label: the label to display to the user
- value: the value that is going to be recorded when the user select this option
- from:  the question id

Examples:

 type  | label | value | from  | to
-------|-------|-------|-------|----
answer |  Yes  |  yes  | heard | descending
answer |  No   |  no   | heard | seen

![](https://github.com/edina/eo-graph/blob/master/docs/wiki/img/2_answers.png)



 type  | label | value | from  | to
-------|-------|-------|-------|----
answer |  Yes  |  yes  | heard | descending
answer |  No   |  no   | heard | 

![](https://github.com/edina/eo-graph/blob/master/docs/wiki/img/1_final_answer.png)



