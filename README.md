# Heap Sort Implementation

This C++ program implements the heap sort algorithm and benchmarks it on a dataset of 10 million random integers.

## Features

- Implements heapify and heapSort functions.
- Generates random data for testing.
- Measures and displays sorting execution time.

## Compilation

Compile using g++:

```
g++ heapsort.cpp -o heapsort.exe
```

## Running

Execute the program:

```
./heapsort.exe
```

The program will:
1. Generate 10,000,000 random integers.
2. Sort them using heap sort.
3. Display the execution time in seconds.

## Algorithm Overview

Heap sort builds a max-heap and repeatedly extracts the maximum element to sort the array. It has O(n log n) time complexity and is an in-place sort.