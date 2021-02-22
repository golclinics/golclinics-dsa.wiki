Stacks and Queues
# 1. Stacks - Liyosi
```
Tuesday: Feb 23, 2021, 8:00 - 9 am EAT
```

## Content and Plan

> ℹ Have a time keeper

### Tools
 - Use python and python notebook / notes and code snippets

### Lesson plan
- 5 min: ice-break : Pancake lovers:
  - Suppose you have a stack of pancakes. What can you do?
     - Eat the pancake on top (you now have one less pancake)
     - Put another pancake on top (you now have one more pancake)
     - Check if any pancakes are left (is your plate empty?)
     - Count the number of pancakes on the plate

- 10 min: warm up challenge - [Evaluate a mathematical expression](https://github.com/golclinics/golclinics-dsa/blob/main/02-stacks-and-queues/stacks/_class_work.md)
- 10 min: Introduce stack data structure:
    - LIFO concept
    - Stack operations: `push`, `pop`
    - Example of Stacks
         - Plates 
         - Browser history

- 20 min: How it's implemented
  - Array based implementation:
       - Cons -> Inefficient:
            - `push` operation has `O(n)` worst case time complexity because of array resizes
            - `pop` operation has `O(n)` space complexity. Popping creates "holes" in the array, that are not re-claimed. Re-claiming them
               leads to `O(n)` worst case time complexity
        - Pros -> Locality of reference:
               - Successive pop operations can be first since adjacent cells have already been pre-fetched into the registers
  - LinkedList based implementation
       - Preferred implementation approach
         - Props: 
             - `pop` and `push` operations have `O(1)` time complexity
             - No "holes" / "tombstones" since nodes are automatically GC'ed and memory re-claimed
         - Cons:
             - No locality of reference
  
- 10 min: Applications/Use cases for stacks:
   - Function invocation (Recursion - later)
  
## Assignments
- Complete [these assignments](https://github.com/golclinics/golclinics-dsa/blob/main/assignments/03-stacks.md)  by Thursday 02/25.


## Further reading

- https://app.codility.com/programmers/lessons/7-stacks_and_queues/



# 2. Queues - George

```
Thursday: Feb 24, 2021, 8:00 - 9 am EAT
```
> ℹ Have a time keeper

### Tools
 - Use python and python notebook
### Lesson plan
- 5 min: ice-break
- 10 min: warm up challenge - // todo
  - Bank queue analogy (FIFO)
- 10 min: Introduce queue data structure:
    - Queue 
    - Deque (Homework item)
     - Priority Queues( Just mention)
     

- 20 min: How it's implemented
   - Gradual progress from fundamentals (lists)
   - Better ways to implement
- 10 min: Applications/Use cases for queues:
   - Fair scheduling (how we can actually achieve true fairness - priority queue)
  
_Further reading_
 - Dequeu
 - priority queue
 - alternative implementations(using linked list)
-  https://app.codility.com/programmers/lessons/7-stacks_and_queues/
## In-class challenges

- Looking for balancing parenthesis
- // todo

## Assignments
 - Implement a queue using a two stacks - 
Finish add hackerrank [challenge](https://www.hackerrank.com/challenges/queue-using-two-stacks/problem) by Monday 03/01.


## Further reading

- https://introcs.cs.princeton.edu/java/43stack/
- https://medium.com/techie-delight/queue-data-structure-practice-problems-and-interview-questions-f459bf0578db


Todo
- Do a jupyter notebook for queues (G)  and stacks(C)  (From 11:30 - 12: 30 dry run)