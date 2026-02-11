# Lab 04 - SOP/POS and KMaps
Names: Kaylee Rasmor and Maddox Dizdarevic

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

Summarize your learnings from the lab here.

In this lab we learned how to assign equations in verilog and then code that to a board in order to get a desired output. 

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?
The 1's or 0's groups that we select in KMaps are able to go across edges because of edge wrapping. Due to the format of KMaps, the bits on either edge only vary by one bit so you can group edges together.  

### Why are the names Sum of Products and Products of Sums?
The name for Sum of Products and Products of Sums are such because for Sum of Products, you are creating a function in terms of the products of minterms added together, and for the Product of sums, it is in terms of added togehter groups of maxterms where then those groups are multiplied togehter. 

### Open the test.v file – how are we able to check that the signals match using XOR?
We are able to check that the signals match using XOR because XOR is equal to one when inputs do not match so if the signals do not match then the function will return 1.
