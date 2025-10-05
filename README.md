Assignment 2 — Insertion Sort (with Binary Search Optimization)

Report of Analysis Marlen's algorithm: https://github.com/gulnaz8888/assignment2-insertion-sort/blob/main/Analysis-report.pdf

Overview
This project implements an optimized version of the Insertion Sort algorithm in Java.
The optimization uses binary search to find the correct insertion position, reducing the number of comparisons and improving performance on nearly-sorted data.
The program also collects performance metrics for analysis and benchmarking.

Features
• Performance metrics tracking: comparisons, swaps, array accesses
• In-place sorting (no additional memory usage)
• Binary search insertion optimization
• Unit tests using JUnit 5
• Command-line interface for benchmarking
• Clear modular structure following Maven standards

Usage
To compile and run the program using Maven:
mvn compile exec:java -Dexec.mainClass=“cli.BenchmarkRunner” -Dexec.args=“1000”
Replace 1000 with the desired array size.

Example Output
Array sorted successfully.
Comparisons: 12456
Swaps: 6543
Array accesses: 18000
Time: 1.243 ms

Performance data is saved to CSV for later analysis.

Optimization: Binary Search Insertion
Instead of linearly finding the position for each element, binary search is used:
	1.	Divide the sorted portion of the array in half repeatedly.
	2.	Find the correct position in O(log n) time.
	3.	Shift elements and insert.

This optimization improves the number of comparisons, especially for large and nearly sorted arrays.

Complexity Analysis
| Case                 | Time Complexity | Space Complexity | Notes                               |
|----------------------|----------------|----------------|------------------------------------|
| Best (sorted input)  | O(n)           | O(1)           | Only one comparison per iteration  |
| Average              | O(n²)          | O(1)           | Typical insertion behavior         |
| Worst (reverse input)| O(n²)          | O(1)           | Full shifting required             |
| Stable               | Yes            | —              | Insertion sort preserves order of equal elements |

Testing
Unit tests created using JUnit 5 include:
	•	Empty array
	•	Single element
	•	Randomized input
	•	Already sorted array
	•	Reverse sorted array

To run tests:
mvn test

Project Structure
```text
assignment2-insertion-sort/
├── pom.xml
├── README.md 
├── src/
│   ├── main/java/algorithms/InsertionSort.java
│   ├── main/java/metrics/PerformanceTracker.java
│   ├── main/java/cli/BenchmarkRunner.java
│   └── test/java/algorithms/InsertionSortTest.java
└── docs/analysis-report.pdf

