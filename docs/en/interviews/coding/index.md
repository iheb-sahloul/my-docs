# Live Coding & Algorithms

This module takes you from zero to interview-ready. Read the pages in order: each one only uses what came before. In a live-coding interview you rarely need exotic algorithms. You need to turn a problem into clean, tested code while talking, pick the right data structure and say what it costs.

## Learning path

| Step | Page | You learn |
|---|---|---|
| 1 | [Getting started](getting-started.md) | the method, Big-O, Java tools, testing |
| 2 | [Arrays, strings & hashing](arrays-strings-hashing.md) | the basics and the `HashMap` trick |
| 3 | [Two pointers & windows](two-pointers-windows.md) | two pointers, sliding window, prefix sums |
| 4 | [Sorting & searching](sorting-searching.md) | sorts, binary search, quickselect |
| 5 | [Stacks, queues & lists](stacks-queues-lists.md) | order of processing, linked lists |
| 6 | [Recursion & backtracking](recursion-backtracking.md) | recursion, subsets, permutations |
| 7 | [Trees & heaps](trees-heaps.md) | trees, BST, tries, top K |
| 8 | [Graphs](graphs.md) | BFS, DFS, ordering, union-find, Dijkstra |
| 9 | [Greedy & intervals](greedy-intervals.md) | local choices, bookings |
| 10 | [Dynamic programming](dynamic-programming.md) | reuse answers to smaller problems |
| 11 | [Bits, maths & matrices](bits-math-matrix.md) | XOR, primes, grids |
| 12 | [Design & concurrency](design-concurrency.md) | build a class, threads |
| 13 | [Streams](streams.md) | Java stream exercises |
| 14 | [Real-world problems](real-world-problems.md) | bookings, huge files |
| 15 | [Code review & take-home](review-take-home.md) | review, refactor, assignments |
| 16 | [Front-end exercises](frontend-exercises.md) | React and Angular tasks |
| 17 | [SQL exercises](sql-exercises.md) | queries asked live |

Classic TDD katas are in [Coding Patterns & Katas](../../notes/coding-patterns.md).

## Which pattern?

| The problem says… | Try |
|---|---|
| "find a pair / count occurrences / seen before / duplicates" | [Hashing](arrays-strings-hashing.md#hashing) |
| "sorted array", "pair with sum", "in place", "palindrome" | [Two pointers](two-pointers-windows.md#two-pointers) |
| "contiguous subarray / substring", "longest / shortest / at most K" | [Sliding window](two-pointers-windows.md#sliding-window) |
| "subarray sum equals K" (with negatives) | [Prefix sums + hashing](arrays-strings-hashing.md#hashing) |
| "linked list cycle", "middle of list" | [Fast & slow pointers](two-pointers-windows.md#fast-slow-pointers) |
| "sorted", "minimum X such that…", "maximum X such that…" | [Binary search](sorting-searching.md#binary-search) |
| "matching brackets", "next greater / smaller", "undo" | [Stack / monotonic stack](stacks-queues-lists.md#stack-monotonic-stack) |
| "intervals", "meetings", "bookings", "overlap" | [Intervals](greedy-intervals.md#intervals) |
| "top K", "K closest", "K-th largest", "merge K sorted" | [Heap](trees-heaps.md#heap-top-k) |
| "grid", "islands", "shortest path (unweighted)", "dependencies" | [BFS / DFS / topological sort](graphs.md#bfs-dfs-graphs-grids) |
| "all combinations / permutations / subsets", "generate every…" | [Backtracking](recursion-backtracking.md#backtracking) |
| "number of ways", "min / max cost", "longest subsequence" | [Dynamic programming](dynamic-programming.md#dynamic-programming) |
| "minimum number of steps / intervals", local choice looks safe | [Greedy](greedy-intervals.md#greedy) |
| "reverse / merge / reorder a list" | [Linked lists](stacks-queues-lists.md#linked-lists) |
| "tree", "depth", "path", "BST", "level by level" | [Trees](trees-heaps.md#trees) |

## Input size → target complexity

Ask for **n** first: it tells you which pattern the interviewer expects.

| n | Target | Typical patterns |
|---|---|---|
| ≤ 10–12 | O(n!) / O(2ⁿ·n) | Backtracking over permutations or subsets |
| ≤ 20–25 | O(2ⁿ) | Subsets, bitmask DP |
| ≤ 500 | O(n³) | Triple loop, interval DP |
| ≤ 5 000 | O(n²) | 2D DP, all pairs |
| ≤ 10⁶ | O(n log n) / O(n) | Sort + scan, heap, hashing, two pointers, sliding window |
| ≥ 10⁹ (value range) | O(log n) | Binary search, math |

## 🎤 Oral quiz

Answer each **aloud in 2–3 minutes** without looking: context → options → decision → trade-offs. Then open the question and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks.

1. [Q1. 🟢 How do you approach a live-coding exercise?](getting-started.md#approach-live-coding-exercise)
2. [Q66. 🔴 Given a practitioner's working hours and their existing appointments, find the available slots.](real-world-problems.md#given-practitioner-working-hours-existing)
3. [Q7. 🟢 When do you use a hash map to turn O(n²) into O(n)? Solve "two sum".](arrays-strings-hashing.md#hash-map-turn-o-n2)
4. [Q18. 🟢 What are the two-pointer and sliding-window patterns? Solve "longest substring without repeating characters".](two-pointers-windows.md#two-pointer-sliding-window-patterns)
5. [Q38. 🟢 BFS vs DFS — when do you use each? Solve "number of islands".](graphs.md#bfs-dfs-each-solve-number)
6. [Q4. 🟡 Which Java pitfalls cost candidates points in live coding?](getting-started.md#java-pitfalls-cost-candidates-points)
7. [Q46. 🟡 What is dynamic programming, and how do you spot a DP problem?](dynamic-programming.md#dynamic-programming-spot-dp-problem)
8. [Q52. 🟡 Implement an LRU cache with O(1) `get` and `put`.](design-concurrency.md#implement-lru-cache-o-1)
9. [Q54. 🔴 Design and code a rate limiter class for a single service instance.](design-concurrency.md#design-code-rate-limiter-class)
10. [S2. Your solution passes the examples, but the interviewer says it's too slow for the real input size](two-pointers-windows.md#solution-passes-examples-but-interviewer)

## 📌 Cheat-sheet

### Process

> **Start here:** clarify → examples → brute force → plan → code → test → complexity, all out loud.

- **Clarify** — size, empty/null, duplicates, negatives, sorted? *Ask n first, it sets the target complexity.*
- **Test** — trace one example, then empty, single, all equal, extremes.
- **Stuck** — say it, trace the failing case, state the invariant, fall back to brute force.

### Patterns

> **Start here:** match the problem shape to a pattern before writing code.

- **Lookup/pairs/counts** — `HashMap`/`HashSet`, O(n).
- **Contiguous range** — sliding window; **sorted pairs** — two pointers.
- **Sorted or monotonic answer** — binary search (lower-bound template).
- **Shortest path, unweighted** — BFS; **components, cycles, backtracking** — DFS.
- **Top K, merge K, scheduling** — heap (`PriorityQueue`).
- **Ways/min cost/subsequence** — DP: state, transition, base case.
- **Intervals** — sort by start, then merge; `TreeMap` for streams.

### Java

> **Start here:** use the right collection and avoid the classic overflows.

- **Collections** — `ArrayDeque` (stack/queue), `PriorityQueue`, `TreeMap` (floor/ceiling), `int[]` for counts.
- **Idioms** — `merge`, `getOrDefault`, `computeIfAbsent`, `Integer.compare`, `StringBuilder`.
- **Traps** — `int` overflow, `Integer ==`, `a - b` comparators, recursion depth, `Arrays.asList` is fixed-size.
- **Free slots** — sort bookings by start, sweep from the start of working hours and emit each gap `>=` slot length; clamp to working hours. *O(n log n); ask about time zones, overlaps and adjacency.*
