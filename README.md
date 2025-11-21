# PA11: Linked List
## Description/Instructions:
Develop a C++ program that implements a custom linked list data structure and performs various operations on it. This assignment will help you understand the dynamics of linked lists, memory management, and basic class design in C++.

For this assignment, you must follow directions exactly. 
All files should now be in your directory.
This includes:
- LinkedList.cpp - You **will** fill this file out.
- LinkedList.h - Do ***not*** edit this file
- Main.cpp - Do ***not*** edit this file. You may use it to help you test your program.
- Makefile - Do ***not*** edit this file


## Sample Input/Output:
There is none
##Hints/Advice:
* Here are some things to keep in mind:
  * Pointers do NOT point to NULL by default. The reason for this is the zero overhead principle.
    * This is the same reason why arrays don’t check for out of bound errors.
   * The head pointer should always point to the front of the queue.
   * You will need a variable that keeps track of the position in the linked list. This cannot be head, if you change head at the wrong time, you will lose the front of the line permanently.

## How to turn in:
1. git add .
2. git commit -m "your commit message"
3. git push

- reminder to check the autograder on github after your submission.

## Grading Criteria:
Lots of grading. It will also check to see if you have a memory leak.
