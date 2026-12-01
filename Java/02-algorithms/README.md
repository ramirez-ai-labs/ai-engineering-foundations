# 02 - Algorithms

This folder is a practical algorithm refresher. It is intentionally small. The point is to understand the patterns you actually reuse, not to turn this repo into a giant interview problem bank.

This chapter is the next step in the repo's progression:

- take the data structures from `01`
- learn how to operate on them efficiently
- build the runtime intuition needed for retrieval, ranking, indexing, and scale-aware AI engineering decisions

Focus areas:

- searching
- sorting
- hash-map-based lookup patterns
- time complexity analysis
- recursion and divide-and-conquer thinking

## Progression To AI Engineering

This folder answers the next set of questions:

1. how do we search or transform data efficiently?
2. what does the runtime cost of that choice look like?
3. when is extra memory worth using to gain speed?

Those questions show up constantly in AI systems:

- search algorithms become retrieval and lookup behavior
- sorting and ranking appear in top-k selection and result ordering
- hash-map optimization patterns appear in indexing and caching paths
- Big-O reasoning determines whether a pipeline can scale beyond toy inputs

## Files In This Folder

| File | What It Teaches | Why It Matters |
|------|------------------|----------------|
| `Ex01TimeComplexityNotes.java` | examples of O(1), O(n), and O(n^2) | teaches how to reason about runtime from code shape |
| `Ex02BinarySearch.java` | binary search on sorted input | teaches logarithmic search and boundary reasoning |
| `Ex03TwoSum.java` | brute force vs hash map optimization | teaches how better data structures improve runtime |
| `Ex04MergeSort.java` | divide-and-conquer sorting | teaches recursion, merging, and O(n log n) analysis |

## Suggested Order

1. `Ex01TimeComplexityNotes.java`
2. `Ex02BinarySearch.java`
3. `Ex03TwoSum.java`
4. `Ex04MergeSort.java`

This order helps a beginner learn the runtime vocabulary first, then apply it.

## How To Run

From this folder:

```bash
javac *.java
java Ex01TimeComplexityNotes
java Ex02BinarySearch
java Ex03TwoSum
java Ex04MergeSort
java AlgorithmsTests
```

`java AlgorithmsTests` runs every test in this folder, and each `*Test.java` also runs on its own. The Two Sum tests run every case against both versions, and the merge sort tests compare against `Arrays.sort` on random input with a fixed seed. See [01-data-structures/README.md](../01-data-structures/README.md#testing) for how the tests work and how to use them to check a from-scratch rewrite.

## What To Pay Attention To

### Binary Search

- the array must already be sorted
- the algorithm throws away half the search space each step
- the loop condition `left <= right` matters
- midpoint calculation should avoid overflow in general code

### Two Sum

- brute force is easy to understand and useful as a baseline
- the hash map version is faster because it trades memory for speed
- storing what you have already seen is a common algorithmic pattern
- returning `[-1, -1]` is a simple way to show "not found"

### Merge Sort

- recursion breaks the problem into smaller subproblems
- merge sort is stable and predictable
- the merge step is where most bugs happen
- the runtime is O(n log n), not O(n^2), because each level does linear work and there are log n levels

### Time Complexity

- count the dominant operations
- constants matter less than growth rate when input gets large
- nested loops often indicate O(n^2), but not always
- runtime and memory are both worth tracking

## Beginner Mistakes To Avoid

- using binary search on unsorted input
- memorizing Big-O labels without understanding the loop behavior
- thinking recursion is magic instead of smaller repeated work
- optimizing too early before understanding the simple solution

## AI Engineering Connections

- binary search: threshold tuning, range selection, and sorted lookup problems
- hash-map patterns: retrieval shortcuts, counters, and indexing logic
- merge-sort thinking: divide large data processing into smaller chunks
- Big-O reasoning: estimating what will or will not scale in pipelines and services

## Practice Prompts

- `Ex01TimeComplexityNotes.java`: add an O(log n) example method
- `Ex02BinarySearch.java`: return the insertion position if the target is missing
- `Ex03TwoSum.java`: return all unique pairs instead of one pair
- `Ex04MergeSort.java`: sort an already sorted array and confirm the output stays correct

## Step-by-Step Algorithms

Every lesson in this chapter is written out as numbered, language-neutral steps in [resources/Algorithms.md](../../resources/Algorithms.md#02---algorithms). Write the steps from memory, check them against that file, then rebuild the code from your steps.

## Exit Criteria

Move on when you can:

- explain why one algorithm is faster than another
- identify the preconditions for each algorithm
- walk through one full example by hand
- modify the code without introducing off-by-one errors
