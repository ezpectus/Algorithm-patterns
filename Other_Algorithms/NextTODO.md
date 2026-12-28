
## new ideas -> https://www.geeksforgeeks.org/blogs/how-to-prepare-for-acm-icpc/
```
LCS / Edit Distance / LIS / LDS / LBS / LPS / LRS
Maximum Subarray (Kadane's)
Maximum Product Subarray
Longest Common Substring
GCD/LCM (Euclidean) — базовый, удивительно отсутствует
Sieve of Eratosthenes — базовый
Fast Power (binary exponentiation) — базовый
BFS / DFS standalone — есть только через другие алго
Flood Fill
Topological Sort standalone
Cycle Detection standalone
Dutch National Flag
Trapping Rain Water
Two Pointers / Sliding Window
Activity Selection
Fractional Knapsack
Jump Game
Gas Station
Quick Select (kth element)
Counting Sort / Radix Sort standalone (есть Radix_Sort.md — проверь)
Merge Sort (count inversions)
Продвинутое для ICPC что отсутствует:
Sprague-Grundy / Nimber theory (теория игр)
Heavy path decomposition на строках
Sqrt of sqrt decompositions
Kinetic Tournament
Segment Tree Merging (DSU on Segment Tree)
Offline LCT (Link-Cut с offline запросами)
2D Convex Hull Trick
Aliens Trick (Lambda optimization)
Divide & Conquer DP
SMAWK Algorithm
Li Chao Tree standalone
Slope Trick
Berlekamp-Welch
Lyndon Words + applications
Palindrome Partition DP
Eertree + DP
Number Theoretic Transform standalone
Лукаса  теорема
```

## Прочее / системное:

---
```
Строки

LCS — Longest Common Subsequence
LCP — Longest Common Prefix
LPS — Longest Palindromic Subsequence
LRS — Longest Repeating Subsequence
Edit Distance (Levenshtein)
Longest Common Substring

Массивы / Subsequences

LIS — Longest Increasing Subsequence
LDS — Longest Decreasing Subsequence
LBS — Longest Bitonic Subsequence
Maximum Subarray (Kadane's)
Maximum Product Subarray

Two Pointer classics

Dutch National Flag
Trapping Rain Water
Merge Two Sorted Arrays

Sorting based

Merge Sort (count inversions)
Quick Select (kth element)
Counting Sort / Radix Sort

Greedy classics

Activity Selection
Fractional Knapsack
Jump Game
Gas Station

Math / Number

GCD / LCM (Euclidean)
Sieve of Eratosthenes
Fast Power (binary exponentiation)
Pascal's Triangle

Graph basics
miller rabin 
BFS / DFS
Flood Fill
Topological Sort
Cycle Detection 
```

---

## План на 2026-12-29 (завтра)

**Algorithm-patterns — аудит покрытия + недостающие базовые гайды:**
1. Пройтись по папкам (BFS_Pattern, DFS_Pattern, Two Pointers Pattern, Sliding-Window, GreedyPattern, Dynamic_Programming, Union_FIND, MergeSort, AlgoTricks, Other_Algorithms) — составить фактический список файлов.
2. Написать недостающие базовые гайды (по списку выше + из аудита): GCD/LCM (Euclid), Sieve of Eratosthenes, Fast Power, BFS/DFS standalone, Flood Fill, Topological Sort, Cycle Detection, Dutch National Flag, Trapping Rain Water, Quick Select, Counting Sort, Kadane, prefix sum, binary search, monotonic stack/queue, backtracking-база, heap/priority queue паттерн.
3. Коммит на каждый гайд, в конце пуш.

**LeetCode-solutions — продолжить очередь Medium:**
4. Следующий батч ниже 3542: 3527, 3524, 3523, 3521 (SQL), 3517, 3514, 3513, 3508, 3503, 3497...
5. Каждая задача: канон-формат, gen.js по примерам + свои брутфорс-стресстесты под задачу, коммит на каждую, трекер, пуш.

**Тесты:** под каждую задачу сам придумываю стресстесты (наивное решение vs оптимальное на случайных входах) — жёстко гонять, не полагаться только на примеры.
