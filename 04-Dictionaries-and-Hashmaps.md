Dictionaries and Hashmaps
# 1. Introduction - Collins Liyosi
```
Tuesday: March 9th, 2021, 8:00 - 9 am EAT
```

## Content and Plan

> ℹ Have a time keeper

### Tools
 - Use python and python notebook

### Lesson plan
- 5 min: ice-break :  Favorite Data Structure
  - So far we've covered the following data structures: [Arrays, Stacks, Queues, LinkedLists]. What's the favorite data structure and why?

- 10 min: Warm up challenge - [Word Frequency](https://github.com/golclinics/golclinics-dsa/blob/main/05-dictionaries-and-hashmaps/introduction/_class_work.md)
- 40 min: Introduce symbol tables (Dictionaries):
    - Key-Value store concept
    - Using an array to store key-value pairs (Numeric keys)
    - Array restrictions for having any arbitrary "keys"
    - Overcoming this restriction :  Hashing
    - Problems with Hashing: Collision
    - Overcoming collision problems:
       - Chaining
       - Open addressing
    - How do you hash "objects": Properties of a good hash key
    - Properties of a good hash function
    - Formalizing the `Symbol Table` data structure:
       - Operations:
           - `void put(key, value)`:   Associate a value with a key
           - `Value get(key)`: Retrieve a value associated with the provided key
           - `void remove(key)`: Remove the key and its associated value
           - `bool contains(key)`: Check if there's a value associated with the provided key
           - `int size()`: Number of key-value pairs
           - `Iterable<Key> keys()`:  Return all keys in the symbol table
           - `Iterable<Entry> entries()`: Return all entries(key-value pairs) in the symbol table
       - Implementation mechanisms(Thur)
           - Hashing (HashTables/HashMaps)
           - Linked List
           - Binary Search Trees(BST)
           - Arrays(Two arrays)
       - Nice to have "Operations" on a symbol table:(Given that hash keys have "total order" property):
           - `Key min()` - Get the minimum key
           - `Key max()` - Get the maximum key
           - `int rank(key)` - Number of keys less than the provided key
           - `Key select(int k)` - kth smallest key in the symbol table
           - `Key floor(key)` - The largest key `<=` to `key`
           - `Key ceiling(key)` - The smallest key `>=` to `key`
                 
           
  
  
## Assignments
- Complete [these assignments](https://github.com/golclinics/golclinics-dsa/blob/main/assignments/05-dictionaries-and-queues.md)  by Thursday 03/11.


## Further reading
- [Symbol Tables](https://introcs.cs.princeton.edu/java/44st/)
- [Elementary Symbol table - Coursera](https://www.coursera.org/learn/algorithms-part1#syllabus)
- [Hashing](https://www.geeksforgeeks.org/hashing-set-1-introduction/)


# 2. Implementation of Dictionaries and Hashmaps - George

```
Thursday: March 11, 2021, 8:00 - 9 am EAT
```
> ℹ Have a time keeper

### Tools
 - Use python and python notebook
### Lesson plan
