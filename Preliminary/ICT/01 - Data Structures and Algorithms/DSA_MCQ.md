# 🧮 Data Structures & Algorithms: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Data Structure; Digital Logic & Algorithms* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: Stack, Queue, Linked List, Array, Tree · BST, Heap, Graph, Hashing · Sorting & Searching · Recursion, BFS, DFS · Time & Space Complexity · Big-O
> (Reference texts: Cormen *et al.* *Introduction to Algorithms*; Lipschutz *Data Structures* (Schaum))
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Array, Stack, Queue, Linked List](#a1-array-stack-queue-linked-list)
  - [A2. Tree, Binary Search Tree, Heap](#a2-tree-binary-search-tree-heap)
  - [A3. Graph, BFS, DFS](#a3-graph-bfs-dfs)
  - [A4. Hashing](#a4-hashing)
  - [A5. Sorting & Searching](#a5-sorting--searching)
  - [A6. Recursion, Time/Space Complexity, Big-O](#a6-recursion-timespace-complexity-big-o)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Arrays, Stacks, Queues, Linked Lists](#b1-arrays-stacks-queues-linked-lists)
  - [B2. Trees, BST, Heaps](#b2-trees-bst-heaps)
  - [B3. Graphs](#b3-graphs)
  - [B4. Hashing](#b4-hashing)
  - [B5. Sorting & Searching](#b5-sorting--searching)
  - [B6. Algorithm Design, Recursion & Complexity](#b6-algorithm-design-recursion--complexity)
  - [B7. Previous-Exam Questions](#b7-previous-exam-questions)

---

# Part A: Core MCQs

## A1. Array, Stack, Queue, Linked List

**1.** ⭐ A stack follows which principle?
- (a) FIFO
- (b) LIFO
- (c) Random access
- (d) Priority order

<details><summary>Answer</summary>

**(b) LIFO** (Last In, First Out). Queue = FIFO.
</details>

**2.** ⭐ Which data structure is used to implement **function calls / recursion**?
- (a) Queue
- (b) Heap
- (c) Stack
- (d) Graph

<details><summary>Answer</summary>

**(c) Stack:** the call stack stores activation records (return address, local variables, parameters).
</details>

**3.** ⭐ The postfix form of `A + B * C` is:
- (a) `AB+C*`
- (b) `ABC*+`
- (c) `+A*BC`
- (d) `AB*C+`

<details><summary>Answer</summary>

**(b) `ABC*+`:** `*` has higher precedence, so `B*C → BC*`, then `A + (BC*) → ABC*+`. Prefix would be `+A*BC`.
</details>

**4.** Evaluate the postfix expression `6 2 3 + - 3 8 2 / + *`:
- (a) 7
- (b) 1
- (c) 14
- (d) 49

<details><summary>Answer</summary>

**(a) 7.** `2 3 + = 5` → `6 5 - = 1` → `8 2 / = 4` → `3 4 + = 7` → `1 * 7 = 7`.
</details>

**5.** Which data structure is best for checking **balanced parentheses**?
- (a) Queue
- (b) Stack
- (c) Tree
- (d) Hash table

<details><summary>Answer</summary>

**(b) Stack:** push on `(`, pop on `)`; balanced if stack is empty at end and never popped empty.
</details>

**6.** ⭐ Stack **overflow** occurs when:
- (a) Popping from an empty stack
- (b) Pushing onto a full stack
- (c) Reading the top element
- (d) Stack has one element

<details><summary>Answer</summary>

**(b)** Pushing onto a full stack. Popping from an empty stack = **underflow**.
</details>

**7.** In a **circular queue** of size `n` (array implementation, one slot kept empty), the queue is full when:
- (a) `front == rear`
- (b) `(rear + 1) % n == front`
- (c) `rear == n - 1`
- (d) `front == 0`

<details><summary>Answer</summary>

**(b) `(rear + 1) % n == front`.** `front == rear` means **empty**. Circular queue fixes the "wasted space" problem of a linear array queue.
</details>

**8.** A queue in which insertion and deletion can happen at **both ends** is a:
- (a) Priority queue
- (b) Circular queue
- (c) Deque
- (d) Stack

<details><summary>Answer</summary>

**(c) Deque** (Double-Ended Queue). Input-restricted deque = insert at one end only; output-restricted = delete at one end only.
</details>

**9.** ⭐ The most efficient way to implement a **priority queue** is a:
- (a) Sorted array
- (b) Linked list
- (c) Binary heap
- (d) Stack

<details><summary>Answer</summary>

**(c) Binary heap:** insert and delete-max/min both O(log n), peek O(1).
</details>

**10.** How many stacks are needed to implement a queue?
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(b) 2.** Enqueue → push to S1; Dequeue → if S2 empty, move all S1 to S2, then pop S2. Amortized O(1). (Similarly, a stack can be built with 2 queues.)
</details>

**11.** ⭐ Accessing the i-th element of an **array** takes:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n²)

<details><summary>Answer</summary>

**(a) O(1):** address = `Base + i × size` (random access). In a linked list it is O(n).
</details>

**12.** 🧮 A 2-D array `A[10][20]` of 4-byte integers is stored in **row-major** order starting at address 1000. Address of `A[5][8]` (0-based)?
- (a) 1432
- (b) 1428
- (c) 1232
- (d) 1528

<details><summary>Answer</summary>

**(a) 1432.** Row-major: `Base + (i × cols + j) × size = 1000 + (5×20 + 8)×4 = 1000 + 108×4 = 1432`.
Column-major would be `Base + (j × rows + i) × size = 1000 + (8×10+5)×4 = 1340`.
</details>

**13.** ⭐ Inserting a node at the **beginning** of a singly linked list takes:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n log n)

<details><summary>Answer</summary>

**(a) O(1):** `new->next = head; head = new;`. Insert at end is O(n) unless a tail pointer is kept.
</details>

**14.** Which linked list allows traversal in **both directions**?
- (a) Singly linked list
- (b) Doubly linked list
- (c) Circular singly linked list
- (d) Skip list

<details><summary>Answer</summary>

**(b) Doubly linked list:** each node has `prev` and `next` pointers (extra memory per node).
</details>

**15.** In a **circular linked list**, the last node's `next` points to:
- (a) NULL
- (b) Itself
- (c) The first node
- (d) The previous node

<details><summary>Answer</summary>

**(c) The first node (head).** Useful for round-robin scheduling.
</details>

**16.** Which is a **disadvantage** of linked list over array?
- (a) Dynamic size
- (b) Easy insertion/deletion
- (c) No random access and extra memory for pointers
- (d) No memory wastage

<details><summary>Answer</summary>

**(c)** No random access (O(n) to reach i-th node), extra pointer memory, poor cache locality.
</details>

**17.** Floyd's "tortoise and hare" algorithm is used to:
- (a) Sort a linked list
- (b) Detect a cycle in a linked list
- (c) Reverse a linked list
- (d) Merge two lists

<details><summary>Answer</summary>

**(b) Detect a cycle:** slow pointer moves 1 step, fast moves 2; if they meet, a cycle exists. O(n) time, O(1) space.
</details>

**18.** Which of the following is a **non-linear** data structure?
- (a) Array
- (b) Stack
- (c) Queue
- (d) Tree

<details><summary>Answer</summary>

**(d) Tree** (also Graph). Array, stack, queue, linked list are linear.
</details>

## A2. Tree, Binary Search Tree, Heap

**19.** ⭐ Maximum number of nodes in a binary tree of height `h` (root at height 0)?
- (a) 2ʰ
- (b) 2ʰ − 1
- (c) 2ʰ⁺¹ − 1
- (d) 2h

<details><summary>Answer</summary>

**(c) 2ʰ⁺¹ − 1.** If height is counted as number of levels (root = level 1), it is 2ʰ − 1. Read the question's convention carefully.
</details>

**20.** ⭐ A binary tree with `n` internal nodes (each with exactly 2 children, i.e. a full binary tree) has how many leaves?
- (a) n
- (b) n − 1
- (c) n + 1
- (d) 2n

<details><summary>Answer</summary>

**(c) n + 1.** In any binary tree, `leaves = (nodes of degree 2) + 1`.
</details>

**21.** ⭐ **Inorder** traversal of a BST gives:
- (a) Random order
- (b) Descending order
- (c) Ascending (sorted) order
- (d) Level order

<details><summary>Answer</summary>

**(c) Ascending sorted order.** Inorder = Left, Root, Right.
</details>

**22.** 🧮 Preorder: `A B D E C F`, Inorder: `D B E A F C`. The postorder is:
- (a) `D E B F C A`
- (b) `D B E F C A`
- (c) `E D B F C A`
- (d) `D E F B C A`

<details><summary>Answer</summary>

**(a) `D E B F C A`.** Root A (first in preorder). Left subtree inorder `D B E` (root B, children D, E). Right subtree inorder `F C` (root C, left child F). Postorder = Left, Right, Root.
</details>

**23.** Worst-case search time in a (non-balanced) BST with n nodes:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n log n)

<details><summary>Answer</summary>

**(c) O(n):** when keys are inserted in sorted order, the BST becomes a skewed chain. Balanced BSTs (AVL, Red-Black) guarantee O(log n).
</details>

**24.** ⭐ In an **AVL tree**, the balance factor of every node must be:
- (a) 0 only
- (b) −1, 0 or +1
- (c) −2 to +2
- (d) Any value

<details><summary>Answer</summary>

**(b) −1, 0 or +1.** Balance factor = height(left) − height(right). Restored by LL, RR, LR, RL rotations.
</details>

**25.** When deleting a BST node with **two children**, it is replaced by its:
- (a) Parent
- (b) Inorder successor (or inorder predecessor)
- (c) Left child always
- (d) Root

<details><summary>Answer</summary>

**(b) Inorder successor** (smallest in right subtree) or **inorder predecessor** (largest in left subtree).
</details>

**26.** ⭐ In a **max-heap**, the largest element is at the:
- (a) Last leaf
- (b) Root
- (c) Leftmost leaf
- (d) Any position

<details><summary>Answer</summary>

**(b) Root.** Heap property: parent ≥ children (max-heap). A heap is a **complete** binary tree.
</details>

**27.** In an array-based heap (0-indexed), the children of node `i` are at:
- (a) `i+1`, `i+2`
- (b) `2i`, `2i+1`
- (c) `2i+1`, `2i+2`
- (d) `i/2`, `i/2+1`

<details><summary>Answer</summary>

**(c) `2i+1`, `2i+2`;** parent = `⌊(i−1)/2⌋`. In 1-indexed arrays: children `2i`, `2i+1`, parent `⌊i/2⌋`.
</details>

**28.** ⭐ Time complexity of **building a heap** (bottom-up heapify) from n elements:
- (a) O(n log n)
- (b) O(n)
- (c) O(log n)
- (d) O(n²)

<details><summary>Answer</summary>

**(b) O(n).** Inserting one by one would be O(n log n), but bottom-up build-heap is O(n) because most nodes are near the leaves.
</details>

**29.** Which tree is used in **database indexing**?
- (a) AVL tree
- (b) B-Tree / B+ Tree
- (c) Binary heap
- (d) Trie

<details><summary>Answer</summary>

**(b) B-Tree / B+ Tree:** high fan-out, few disk reads. B+ tree keeps all data in leaves linked together (good for range queries).
</details>

**30.** A **Trie** is mainly used for:
- (a) Sorting numbers
- (b) Prefix/string search (autocomplete, dictionary)
- (c) Shortest path
- (d) Priority scheduling

<details><summary>Answer</summary>

**(b) Prefix search:** lookup time O(L) where L = word length.
</details>

**31.** Number of distinct binary trees (structures) possible with 3 nodes:
- (a) 3
- (b) 5
- (c) 6
- (d) 14

<details><summary>Answer</summary>

**(b) 5:** Catalan number `Cₙ = (2n)! / ((n+1)! n!)`, C₃ = 5. (C₄ = 14.)
</details>

## A3. Graph, BFS, DFS

**32.** ⭐ **BFS** uses which data structure?
- (a) Stack
- (b) Queue
- (c) Heap
- (d) Hash table

<details><summary>Answer</summary>

**(b) Queue.** **DFS** uses a **stack** (or recursion).
</details>

**33.** ⭐ Time complexity of BFS/DFS using an **adjacency list**:
- (a) O(V)
- (b) O(E)
- (c) O(V + E)
- (d) O(V²)

<details><summary>Answer</summary>

**(c) O(V + E).** With an adjacency **matrix**, it is O(V²).
</details>

**34.** Shortest path (fewest edges) in an **unweighted** graph is found by:
- (a) DFS
- (b) BFS
- (c) Prim's
- (d) Kruskal's

<details><summary>Answer</summary>

**(b) BFS:** explores level by level.
</details>

**35.** Space required for an adjacency matrix of a graph with V vertices:
- (a) O(V)
- (b) O(E)
- (c) O(V + E)
- (d) O(V²)

<details><summary>Answer</summary>

**(d) O(V²).** Adjacency list = O(V + E): better for sparse graphs.
</details>

**36.** ⭐ Maximum number of edges in a simple **undirected** graph with n vertices:
- (a) n − 1
- (b) n
- (c) n(n − 1)/2
- (d) n(n − 1)

<details><summary>Answer</summary>

**(c) n(n − 1)/2.** Directed: n(n − 1). A tree with n vertices has exactly **n − 1** edges.
</details>

**37.** **Topological sorting** is possible only for a:
- (a) Undirected graph
- (b) Directed Acyclic Graph (DAG)
- (c) Complete graph
- (d) Cyclic graph

<details><summary>Answer</summary>

**(b) DAG.** Done with DFS (reverse finishing order) or Kahn's algorithm (BFS with in-degrees).
</details>

**38.** ⭐ Dijkstra's algorithm fails when the graph has:
- (a) Cycles
- (b) Negative edge weights
- (c) More than 100 vertices
- (d) Directed edges

<details><summary>Answer</summary>

**(b) Negative edge weights.** Use **Bellman-Ford** (O(VE)), which also detects negative cycles.
</details>

**39.** Which algorithm finds **all-pairs** shortest paths?
- (a) Dijkstra
- (b) Prim
- (c) Floyd-Warshall
- (d) Kruskal

<details><summary>Answer</summary>

**(c) Floyd-Warshall:** O(V³), dynamic programming.
</details>

**40.** ⭐ Kruskal's MST algorithm uses which data structure to detect cycles?
- (a) Stack
- (b) Queue
- (c) Disjoint Set (Union-Find)
- (d) Trie

<details><summary>Answer</summary>

**(c) Union-Find.** Kruskal: sort edges, add smallest edge if it doesn't form a cycle, O(E log E). Prim grows the tree from a vertex using a priority queue.
</details>

**41.** Detecting a cycle in a directed graph using DFS relies on finding a:
- (a) Tree edge
- (b) Back edge
- (c) Cross edge
- (d) Forward edge

<details><summary>Answer</summary>

**(b) Back edge:** an edge to a vertex that is still on the recursion stack (grey).
</details>

## A4. Hashing

**42.** ⭐ Average time complexity for search in a hash table:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n log n)

<details><summary>Answer</summary>

**(a) O(1)** average. Worst case O(n) when all keys collide.
</details>

**43.** ⭐ When two keys map to the same index, it is called a:
- (a) Overflow
- (b) Collision
- (c) Underflow
- (d) Rehash

<details><summary>Answer</summary>

**(b) Collision.** Resolved by **chaining** (linked list per slot) or **open addressing** (linear probing, quadratic probing, double hashing).
</details>

**44.** **Primary clustering** is a problem of:
- (a) Chaining
- (b) Linear probing
- (c) Double hashing
- (d) Perfect hashing

<details><summary>Answer</summary>

**(b) Linear probing:** long runs of occupied slots form. Quadratic probing → secondary clustering. Double hashing reduces both.
</details>

**45.** 🧮 Hash table of size 7, `h(k) = k mod 7`, linear probing. Insert 50, 700, 76, 85, 92, 73, 101. Where is **101** stored?
- (a) 3
- (b) 4
- (c) 5
- (d) 6

<details><summary>Answer</summary>

**(c) 5.**
50→1, 700→0, 76→6, 85→1 (taken) →2, 92→1 →2 →3, 73→3 →4, 101→3 →4 →5.
Final: `[700, 50, 85, 92, 73, 101, 76]`.
</details>

**46.** The **load factor** α of a hash table is:
- (a) Table size / number of keys
- (b) Number of keys / table size
- (c) Number of collisions / keys
- (d) Keys × table size

<details><summary>Answer</summary>

**(b) n / m.** In open addressing α ≤ 1; tables are usually resized (rehashed) when α exceeds ~0.7.
</details>

## A5. Sorting & Searching

**47.** ⭐ Binary search requires the array to be:
- (a) Unsorted
- (b) Sorted
- (c) Of even length
- (d) Stored in a linked list

<details><summary>Answer</summary>

**(b) Sorted** (and random access). Time O(log n). Linear search: O(n), works on unsorted data.
</details>

**48.** 🧮 Maximum number of comparisons for binary search in a sorted array of 1000 elements:
- (a) 9
- (b) 10
- (c) 100
- (d) 500

<details><summary>Answer</summary>

**(b) 10:** `⌈log₂(1000 + 1)⌉ = 10` (2¹⁰ = 1024).
</details>

**49.** ⭐ Worst-case time complexity of **Quick Sort**:
- (a) O(n log n)
- (b) O(n²)
- (c) O(n)
- (d) O(log n)

<details><summary>Answer</summary>

**(b) O(n²):** when the pivot is always the smallest/largest (e.g. already sorted array with first/last element as pivot). Average O(n log n).
</details>

**50.** ⭐ Which sorting algorithm has **O(n log n) in all cases** and is **stable**?
- (a) Quick sort
- (b) Heap sort
- (c) Merge sort
- (d) Selection sort

<details><summary>Answer</summary>

**(c) Merge sort.** Heap sort is also O(n log n) in all cases but **not stable**. Merge sort needs O(n) extra space.
</details>

**51.** ⭐ Best-case complexity of **Insertion Sort** (already sorted input):
- (a) O(1)
- (b) O(n)
- (c) O(n log n)
- (d) O(n²)

<details><summary>Answer</summary>

**(b) O(n):** one comparison per element. Optimized bubble sort (with swap flag) is also O(n) on sorted input.
</details>

**52.** Which sort makes the **minimum number of swaps** (at most n − 1)?
- (a) Bubble sort
- (b) Insertion sort
- (c) Selection sort
- (d) Quick sort

<details><summary>Answer</summary>

**(c) Selection sort:** one swap per pass. Useful when writes are costly.
</details>

**53.** Which of the following is **not** a comparison-based sort?
- (a) Merge sort
- (b) Heap sort
- (c) Counting sort
- (d) Quick sort

<details><summary>Answer</summary>

**(c) Counting sort:** O(n + k). Radix and Bucket sort are also non-comparison. Comparison sorts have a lower bound of **Ω(n log n)**.
</details>

**54.** Which sorting algorithms are **in-place**?
- (a) Merge sort and counting sort
- (b) Quick sort, heap sort, insertion sort
- (c) Radix sort only
- (d) None

<details><summary>Answer</summary>

**(b)** Quick (O(log n) stack), Heap (O(1)), Insertion/Selection/Bubble (O(1)). Merge sort (array) needs O(n).
</details>

**55.** 🧮 After the **first pass** of bubble sort (ascending) on `[5, 1, 4, 2, 8]`, the array is:
- (a) `[1, 4, 2, 5, 8]`
- (b) `[1, 5, 4, 2, 8]`
- (c) `[1, 2, 4, 5, 8]`
- (d) `[5, 1, 4, 2, 8]`

<details><summary>Answer</summary>

**(a) `[1, 4, 2, 5, 8]`.** Largest element "bubbles" to the end each pass. (5,1)→swap, (5,4)→swap, (5,2)→swap, (5,8)→no swap.
</details>

**56.** Quick sort and merge sort are examples of which design paradigm?
- (a) Greedy
- (b) Dynamic programming
- (c) Divide and conquer
- (d) Backtracking

<details><summary>Answer</summary>

**(c) Divide and conquer.** Binary search too. Greedy: Kruskal, Prim, Dijkstra, Huffman. DP: Floyd-Warshall, LCS, 0/1 Knapsack.
</details>

## A6. Recursion, Time/Space Complexity, Big-O

**57.** ⭐ Every recursive function must have a:
- (a) Loop
- (b) Base case
- (c) Global variable
- (d) Pointer

<details><summary>Answer</summary>

**(b) Base case:** otherwise infinite recursion → **stack overflow**.
</details>

**58.** 🧮 What does `f(5)` return?
```c
int f(int n) { if (n <= 1) return 1; return n * f(n - 1); }
```
- (a) 5
- (b) 24
- (c) 120
- (d) 720

<details><summary>Answer</summary>

**(c) 120** (5! = 5×4×3×2×1).
</details>

**59.** ⭐ Time complexity of naive recursive Fibonacci `fib(n) = fib(n−1) + fib(n−2)`:
- (a) O(n)
- (b) O(n log n)
- (c) O(n²)
- (d) O(2ⁿ)

<details><summary>Answer</summary>

**(d) O(2ⁿ)** (tighter: O(φⁿ), φ ≈ 1.618). With memoization/DP it becomes **O(n)**.
</details>

**60.** A recursive call that is the **last operation** in the function is called:
- (a) Head recursion
- (b) Tail recursion
- (c) Indirect recursion
- (d) Nested recursion

<details><summary>Answer</summary>

**(b) Tail recursion:** compilers can optimize it into a loop (tail-call optimization), saving stack space.
</details>

**61.** ⭐ Arrange in increasing order of growth: `n log n, n², log n, 2ⁿ, n, n!`
- (a) `log n < n < n log n < n² < 2ⁿ < n!`
- (b) `n < log n < n log n < n² < n! < 2ⁿ`
- (c) `log n < n log n < n < n² < 2ⁿ < n!`
- (d) `log n < n < n² < n log n < 2ⁿ < n!`

<details><summary>Answer</summary>

**(a)** `1 < log n < √n < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ`.
</details>

**62.** ⭐ Big-O notation gives the:
- (a) Lower bound
- (b) Upper bound
- (c) Tight bound
- (d) Exact count

<details><summary>Answer</summary>

**(b) Upper bound.** Ω (Omega) = lower bound; Θ (Theta) = tight bound (both upper and lower).
</details>

**63.** 🧮 Time complexity of:
```c
for (i = 1; i < n; i = i * 2)
    sum++;
```
- (a) O(n)
- (b) O(log n)
- (c) O(n log n)
- (d) O(√n)

<details><summary>Answer</summary>

**(b) O(log n):** i takes values 1, 2, 4, …, 2ᵏ < n → k ≈ log₂ n iterations.
</details>

**64.** 🧮 Time complexity of:
```c
for (i = 0; i < n; i++)
    for (j = 0; j < i; j++)
        sum++;
```
- (a) O(n)
- (b) O(n log n)
- (c) O(n²)
- (d) O(n³)

<details><summary>Answer</summary>

**(c) O(n²):** total = 0 + 1 + … + (n−1) = n(n−1)/2.
</details>

**65.** 🧮 Solution of recurrence `T(n) = 2T(n/2) + n`:
- (a) O(n)
- (b) O(n log n)
- (c) O(n²)
- (d) O(log n)

<details><summary>Answer</summary>

**(b) O(n log n)** (Master theorem case 2: a = 2, b = 2, n^(log_b a) = n = f(n)). This is merge sort's recurrence.
</details>

**66.** 🧮 Solution of `T(n) = T(n/2) + 1`:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n log n)

<details><summary>Answer</summary>

**(b) O(log n):** binary search recurrence.
</details>

**67.** Space complexity of recursive binary search:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n²)

<details><summary>Answer</summary>

**(b) O(log n):** recursion depth. Iterative binary search uses O(1) space.
</details>

---

# Part B: Practice Set

## B1. Arrays, Stacks, Queues, Linked Lists

**68.** ⭐ The **prefix** form of `(A + B) * (C - D)` is:
- (a) `*+AB-CD`
- (b) `+*AB-CD`
- (c) `AB+CD-*`
- (d) `*AB+-CD`

<details><summary>Answer</summary>

**(a) `*+AB-CD`:** Convert each bracket first: `+AB` and `-CD`, then put `*` in front. `AB+CD-*` is the postfix form.
</details>

**69.** ⭐ The postfix form of `A * (B + C) / D` is:
- (a) `ABC+*D/`
- (b) `AB*C+D/`
- (c) `ABC+D/*`
- (d) `A*BC+D/`

<details><summary>Answer</summary>

**(a) `ABC+*D/`:** Bracket first: `BC+`; then `A * (BC+)` gives `ABC+*`; `*` and `/` are left-associative, so `/ D` comes last: `ABC+*D/`.
</details>

**70.** 🧮 Evaluate the prefix expression `+ * 2 3 4`:
- (a) 14
- (b) 10
- (c) 20
- (d) 9

<details><summary>Answer</summary>

**(b) 10:** Scan right to left (or read as `(2*3)+4`): 6 + 4 = 10.
</details>

**71.** During infix-to-postfix conversion, the **operators** are held temporarily in a:
- (a) Queue
- (b) Stack
- (c) Heap
- (d) Hash table

<details><summary>Answer</summary>

**(b) Stack:** Operands go straight to the output; operators wait on a stack until an operator of lower precedence or a `)` pops them.
</details>

**72.** 🧮 Starting with an empty stack: push 1, push 2, push 3, pop, push 4, pop, pop. The popped values, in order, are:
- (a) 3, 2, 1
- (b) 3, 4, 2
- (c) 1, 2, 3
- (d) 3, 4, 1

<details><summary>Answer</summary>

**(b) 3, 4, 2:** Stack after pushes: [1,2,3] → pop 3 → push 4 [1,2,4] → pop 4 → pop 2. Stack ends with [1].
</details>

**73.** ⭐ Input 1, 2, 3 is pushed onto a stack in that order (pops may happen at any time). Which output sequence is **impossible**?
- (a) 1, 2, 3
- (b) 3, 2, 1
- (c) 2, 3, 1
- (d) 3, 1, 2

<details><summary>Answer</summary>

**(d) 3, 1, 2:** To output 3 first, 1 and 2 must both be on the stack with 2 on top, so 2 must come before 1. `3,1,2` cannot happen.
</details>

**74.** 🧮 How many different output sequences can a stack produce from input 1, 2, 3?
- (a) 6
- (b) 5
- (c) 4
- (d) 3

<details><summary>Answer</summary>

**(b) 5:** The count is the Catalan number C₃ = 5. Only `3,1,2` of the 3! = 6 permutations is unreachable.
</details>

**75.** Which of the following is a **queue** application (not a stack one)?
- (a) Undo in a text editor
- (b) Printer spooling
- (c) Evaluating a postfix expression
- (d) Backtracking in a maze

<details><summary>Answer</summary>

**(b) Printer spooling:** Print jobs are served first-come first-served (FIFO). The other three use LIFO behaviour.
</details>

**76.** An **input-restricted deque** allows:
- (a) Insertion at one end only, deletion at both ends
- (b) Insertion at both ends, deletion at one end only
- (c) Insertion and deletion at one end only
- (d) Insertion and deletion only in the middle

<details><summary>Answer</summary>

**(a) Insertion at one end only, deletion at both ends:** Input-restricted limits insertion to one end. Output-restricted limits deletion to one end.
</details>

**77.** Deleting from an **empty** queue causes:
- (a) Overflow
- (b) Underflow
- (c) Segmentation of the queue
- (d) Rehashing

<details><summary>Answer</summary>

**(b) Underflow:** Removing from an empty structure is underflow; adding to a full one is overflow.
</details>

**78.** 🧮 A 2-D array `A[5][4]` (5 rows, 4 columns, 0-based) of 2-byte elements is stored in **column-major** order from address 1000. The address of `A[2][3]` is:
- (a) 1034
- (b) 1022
- (c) 1030
- (d) 1026

<details><summary>Answer</summary>

**(a) 1034:** Column-major offset = (j × rows + i) × size = (3 × 5 + 2) × 2 = 34, so 1000 + 34 = 1034. Row-major would give (2 × 4 + 3) × 2 = 22, so 1022 (the trap).
</details>

**79.** A **sparse matrix** is usually stored compactly as:
- (a) A full 2-D array
- (b) Triplets (row, column, value) of the non-zero elements
- (c) A stack of rows
- (d) A binary heap

<details><summary>Answer</summary>

**(b) Triplets (row, column, value) of the non-zero elements:** Only non-zero entries are kept, in a triplet array or a linked representation.
</details>

**80.** 🧮 Number of non-zero elements possible in an n × n **lower triangular** matrix:
- (a) n²
- (b) n(n − 1)/2
- (c) n(n + 1)/2
- (d) 2n − 1

<details><summary>Answer</summary>

**(c) n(n + 1)/2:** Row i has i elements: 1 + 2 + … + n = n(n + 1)/2 (diagonal included).
</details>

**81.** ⭐ Deleting the **last** node of a singly linked list when only the `head` pointer is known takes:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n²)

<details><summary>Answer</summary>

**(c) O(n):** You must walk to the second-last node to set its `next` to NULL. A tail pointer alone does not help, because a singly linked list cannot step backwards.
</details>

**82.** Reversing a singly linked list **iteratively** needs how much extra space?
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n²)

<details><summary>Answer</summary>

**(a) O(1):** Three pointers (`prev`, `curr`, `next`) are enough.
</details>

**83.** The **middle** node of a singly linked list can be found in one pass by:
- (a) Counting nodes twice
- (b) Moving one pointer 1 step and another 2 steps at a time
- (c) Sorting the list first
- (d) Using a hash table of addresses

<details><summary>Answer</summary>

**(b) Moving one pointer 1 step and another 2 steps at a time:** When the fast pointer reaches the end, the slow pointer is at the middle (the same "tortoise and hare" idea used for cycle detection).
</details>

**84.** A structure that contains a pointer to a structure of the **same type** is called:
- (a) Nested structure
- (b) Self-referential structure
- (c) Union
- (d) Array of structures

<details><summary>Answer</summary>

**(b) Self-referential structure:** `struct node { int data; struct node *next; };` is the classic example: it is the basis of linked lists and trees.
</details>

**85.** Implementing a stack with a singly linked list, push and pop are done at the:
- (a) Tail, for O(1)
- (b) Head, for O(1)
- (c) Middle
- (d) Tail for push, head for pop

<details><summary>Answer</summary>

**(b) Head, for O(1):** Inserting and deleting at the head are both O(1). Popping at the tail would need O(n) to find the new tail.
</details>

**86.** A **sentinel (dummy header) node** in a linked list is used to:
- (a) Store the list length only
- (b) Remove special cases for an empty list or for inserting/deleting at the front
- (c) Make the list circular
- (d) Speed up random access

<details><summary>Answer</summary>

**(b) Remove special cases for an empty list or for inserting/deleting at the front:** With a dummy head, every real node has a predecessor, so insertion and deletion code needs no `if (head == NULL)` branch.
</details>

**87.** Which data structure is most natural for representing a **polynomial** such as 5x⁴ + 3x² + 7?
- (a) Stack
- (b) Linked list of (coefficient, exponent) nodes
- (c) Queue
- (d) Binary heap

<details><summary>Answer</summary>

**(b) Linked list of (coefficient, exponent) nodes:** Each term becomes a node, and zero terms are skipped, which saves space for sparse polynomials.
</details>

**88.** The main **advantage** of an array over a linked list is:
- (a) Dynamic size
- (b) Easy insertion in the middle
- (c) O(1) random access by index
- (d) No wasted memory ever

<details><summary>Answer</summary>

**(c) O(1) random access by index:** Contiguous storage allows address = base + i × size. Linked lists need O(n) traversal to reach the i-th element.
</details>

## B2. Trees, BST, Heaps

**89.** ⭐ A binary tree with n nodes, stored with left/right pointers, has how many **NULL** pointers?
- (a) n
- (b) n − 1
- (c) n + 1
- (d) 2n

<details><summary>Answer</summary>

**(c) n + 1:** There are 2n pointer fields and n − 1 of them point to real nodes (one per edge), so 2n − (n − 1) = n + 1 are NULL.
</details>

**90.** ⭐ 🧮 In a binary tree, 10 nodes have exactly two children. The number of **leaf** nodes is:
- (a) 9
- (b) 10
- (c) 11
- (d) 20

<details><summary>Answer</summary>

**(c) 11:** For any binary tree, n₀ = n₂ + 1, so leaves = 10 + 1 = 11.
</details>

**91.** 🧮 A **full** binary tree has 20 leaves. Its total number of nodes is:
- (a) 39
- (b) 40
- (c) 41
- (d) 21

<details><summary>Answer</summary>

**(a) 39:** In a full (strict) binary tree, n = 2L − 1 = 39 (19 internal + 20 leaves).
</details>

**92.** 🧮 The minimum height of a binary tree with 15 nodes (root at height 0) is:
- (a) 3
- (b) 4
- (c) 7
- (d) 14

<details><summary>Answer</summary>

**(a) 3:** A perfect tree of height 3 holds 2⁴ − 1 = 15 nodes, so height = ⌈log₂(n + 1)⌉ − 1 = 3.
</details>

**93.** Maximum number of nodes at level `l` of a binary tree (root at level 0):
- (a) 2ˡ
- (b) 2ˡ − 1
- (c) 2ˡ⁺¹ − 1
- (d) l²

<details><summary>Answer</summary>

**(a) 2ˡ:** Each level can double: 1, 2, 4, 8, … The whole tree up to level l holds 2ˡ⁺¹ − 1 nodes.
</details>

**94.** ⭐ Level-order traversal of a binary tree uses a:
- (a) Stack
- (b) Queue
- (c) Priority queue
- (d) Hash table

<details><summary>Answer</summary>

**(b) Queue:** Level order is BFS on a tree: enqueue the root, then repeatedly dequeue a node and enqueue its children.
</details>

**95.** 🧮 Keys 50, 30, 70, 20, 40, 60, 80 are inserted into an empty BST in that order. Its **preorder** traversal is:
- (a) 20 30 40 50 60 70 80
- (b) 50 30 20 40 70 60 80
- (c) 20 40 30 60 80 70 50
- (d) 50 30 70 20 40 60 80

<details><summary>Answer</summary>

**(b) 50 30 20 40 70 60 80:** Preorder is root, left, right: 50, (30, 20, 40), (70, 60, 80). Option (a) is inorder, (c) postorder, (d) level order.
</details>

**96.** 🧮 Postorder: `D E B F G C A`, Inorder: `D B E A F C G`. The **preorder** is:
- (a) A B D E C F G
- (b) A B C D E F G
- (c) D B E A F C G
- (d) A C G F B E D

<details><summary>Answer</summary>

**(a) A B D E C F G:** The last postorder node A is the root. Inorder splits into left {D, B, E} (root B) and right {F, C, G} (root C), so preorder = A B D E C F G.
</details>

**97.** Which pair of traversals does **not** uniquely determine a general binary tree?
- (a) Inorder and preorder
- (b) Inorder and postorder
- (c) Inorder and level order
- (d) Preorder and postorder

<details><summary>Answer</summary>

**(d) Preorder and postorder:** Without inorder you cannot tell whether a single child is left or right. Preorder + postorder works only for full binary trees.
</details>

**98.** Visiting the nodes of a BST in **descending** order needs which traversal?
- (a) Preorder
- (b) Inorder (left, root, right)
- (c) Reverse inorder (right, root, left)
- (d) Level order

<details><summary>Answer</summary>

**(c) Reverse inorder (right, root, left):** Inorder gives ascending order, so mirroring it gives descending.
</details>

**99.** The **postorder** traversal of an expression tree gives the expression in:
- (a) Infix form
- (b) Prefix form
- (c) Postfix form
- (d) Fully bracketed infix form

<details><summary>Answer</summary>

**(c) Postfix form:** Preorder gives prefix (Polish); inorder gives infix; postorder gives postfix (Reverse Polish).
</details>

**100.** ⭐ Inserting 30, 10, 20 into an empty **AVL** tree causes which rotation?
- (a) Single right rotation (LL case)
- (b) Single left rotation (RR case)
- (c) Left-Right double rotation (LR case)
- (d) No rotation

<details><summary>Answer</summary>

**(c) Left-Right double rotation (LR case):** 20 is inserted as the right child of 30's left child (10), so it is an LR imbalance at 30. Left-rotate at 10, then right-rotate at 30; 20 becomes the root.
</details>

**101.** Which statement about a **red-black tree** is FALSE?
- (a) The root is black
- (b) A red node cannot have a red child
- (c) Every root-to-NULL path has the same number of black nodes
- (d) It is always perfectly balanced

<details><summary>Answer</summary>

**(d) It is always perfectly balanced:** Red-black trees are only roughly balanced (height ≤ 2 log₂(n + 1)), which still guarantees O(log n) operations.
</details>

**102.** In a **B-tree of order m**, each node can hold at most:
- (a) m keys and m + 1 children
- (b) m − 1 keys and m children
- (c) 2m keys
- (d) ⌈m/2⌉ keys

<details><summary>Answer</summary>

**(b) m − 1 keys and m children:** Every internal node except the root has at least ⌈m/2⌉ children. All leaves are at the same level.
</details>

**103.** In a **B+ tree**, the leaf nodes are linked together mainly to support:
- (a) Faster deletion of the root
- (b) Efficient range queries and sequential access
- (c) Storing duplicate keys only
- (d) Balancing without splits

<details><summary>Answer</summary>

**(b) Efficient range queries and sequential access:** All records live in the leaves, which form a linked list, so `BETWEEN 100 AND 200` means one search and then a walk along the leaves.
</details>

**104.** ⭐ Time to **insert** into, and to **find the maximum** of, a binary max-heap of n elements:
- (a) O(1) and O(log n)
- (b) O(log n) and O(1)
- (c) O(log n) and O(log n)
- (d) O(n) and O(1)

<details><summary>Answer</summary>

**(b) O(log n) and O(1):** Insert sifts up the height (log n); the maximum is always at the root. Extract-max is O(log n).
</details>

**105.** 🧮 Which array represents a valid **min-heap**?
- (a) [10, 20, 15, 30, 25]
- (b) [10, 15, 20, 12, 30]
- (c) [20, 10, 15, 30, 25]
- (d) [10, 20, 15, 18, 30, 5]

<details><summary>Answer</summary>

**(a) [10, 20, 15, 30, 25]:** Check every parent i ≤ children 2i+1, 2i+2. In (b) 15 > 12; in (c) root 20 > 10; in (d) 15 > 5.
</details>

**106.** A **threaded binary tree** uses the otherwise-NULL pointers to point to:
- (a) The root
- (b) The inorder predecessor or successor
- (c) The parent node
- (d) A free-list of nodes

<details><summary>Answer</summary>

**(b) The inorder predecessor or successor:** Threads allow inorder traversal without recursion or a stack.
</details>

**107.** ⭐ **Huffman coding** builds its tree using a:
- (a) Stack with backtracking
- (b) Min-priority queue, repeatedly merging the two least frequent symbols (greedy)
- (c) Max-heap of the most frequent symbols
- (d) Hash table of codes

<details><summary>Answer</summary>

**(b) Min-priority queue, repeatedly merging the two least frequent symbols (greedy):** The result is an optimal prefix code: no code is a prefix of another, so decoding is unambiguous.
</details>

**108.** 🧮 For the expression `(a + b) * c`, the **root** of the expression tree is:
- (a) `a`
- (b) `+`
- (c) `*`
- (d) `c`

<details><summary>Answer</summary>

**(c) `*`:** The operator applied last (lowest precedence after brackets) is the root; `+` is its left subtree.
</details>

## B3. Graphs

**109.** ⭐ 🧮 A simple graph has 6 vertices, each of degree 3. Its number of edges is:
- (a) 6
- (b) 9
- (c) 12
- (d) 18

<details><summary>Answer</summary>

**(b) 9:** Handshaking lemma: Σ degree = 2E, so 6 × 3 = 18 = 2E and E = 9.
</details>

**110.** ⭐ A tree (connected acyclic graph) with n vertices has exactly:
- (a) n edges
- (b) n − 1 edges
- (c) n + 1 edges
- (d) n(n − 1)/2 edges

<details><summary>Answer</summary>

**(b) n − 1 edges:** Adding any edge to a tree creates a cycle; removing one disconnects it. A spanning tree of a V-vertex graph therefore has V − 1 edges.
</details>

**111.** 🧮 The number of distinct (labelled) spanning trees of the complete graph K₄ is:
- (a) 4
- (b) 8
- (c) 12
- (d) 16

<details><summary>Answer</summary>

**(d) 16:** Cayley's formula: nⁿ⁻² = 4² = 16.
</details>

**112.** ⭐ Which shortest-path algorithm works with **negative edge weights** and can detect a negative cycle?
- (a) Dijkstra
- (b) Bellman-Ford
- (c) Prim
- (d) BFS

<details><summary>Answer</summary>

**(b) Bellman-Ford:** Bellman-Ford relaxes all edges V − 1 times (O(VE)); one more pass that still relaxes an edge proves a negative cycle.
</details>

**113.** ⭐ DFS is naturally implemented with a:
- (a) Queue
- (b) Stack (explicit or the recursion call stack)
- (c) Min-heap
- (d) Circular buffer

<details><summary>Answer</summary>

**(b) Stack (explicit or the recursion call stack):** BFS uses a queue; DFS goes deep first, which is LIFO behaviour.
</details>

**114.** The adjacency matrix of an **undirected** graph is always:
- (a) Diagonal
- (b) Symmetric
- (c) Upper triangular
- (d) Sparse

<details><summary>Answer</summary>

**(b) Symmetric:** Edge (u, v) means both A[u][v] and A[v][u] are 1.
</details>

**115.** ⭐ A connected graph has an **Euler circuit** if and only if:
- (a) Every vertex has even degree
- (b) Exactly two vertices have odd degree
- (c) It has no cycles
- (d) It is complete

<details><summary>Answer</summary>

**(a) Every vertex has even degree:** Exactly two odd-degree vertices gives an Euler path (not a circuit). This is the Königsberg bridges result.
</details>

**116.** Finding a **Hamiltonian cycle** (visit every vertex exactly once and return) is:
- (a) Solvable in O(V + E)
- (b) NP-complete
- (c) Solved by Dijkstra's algorithm
- (d) Possible only in trees

<details><summary>Answer</summary>

**(b) NP-complete:** Unlike the Euler circuit (easy degree test), no polynomial algorithm is known. TSP is its weighted version.
</details>

**117.** A graph is **bipartite** if and only if it has no:
- (a) Even-length cycle
- (b) Odd-length cycle
- (c) Vertex of degree 1
- (d) Self-loop

<details><summary>Answer</summary>

**(b) Odd-length cycle:** Bipartiteness can be tested by BFS 2-colouring; an odd cycle forces two adjacent vertices to get the same colour.
</details>

**118.** ⭐ Prim's algorithm using a binary heap runs in:
- (a) O(V²) always
- (b) O(E log V)
- (c) O(V + E)
- (d) O(E · V)

<details><summary>Answer</summary>

**(b) O(E log V):** Each edge may trigger a decrease-key, each costing log V. With an adjacency matrix and no heap, it is O(V²).
</details>

**119.** Kruskal's algorithm first:
- (a) Picks the vertex with minimum degree
- (b) Sorts all edges by weight
- (c) Runs BFS from every vertex
- (d) Builds an adjacency matrix

<details><summary>Answer</summary>

**(b) Sorts all edges by weight:** Edges are added in increasing weight if they join two different components (checked with union-find). Total O(E log E).
</details>

**120.** Strongly connected components of a directed graph are found by:
- (a) Prim's algorithm
- (b) Kosaraju's or Tarjan's algorithm (DFS-based)
- (c) Huffman's algorithm
- (d) Binary search

<details><summary>Answer</summary>

**(b) Kosaraju's or Tarjan's algorithm (DFS-based):** Both run in O(V + E). Kosaraju does two DFS passes (the second on the transposed graph).
</details>

**121.** 🧮 DAG edges: A→B, A→C, B→D, C→D. Which is a valid **topological order**?
- (a) B A C D
- (b) A D B C
- (c) A C B D
- (d) D C B A

<details><summary>Answer</summary>

**(c) A C B D:** Each vertex must come before every vertex it points to: A first, D last, B and C in either order.
</details>

**122.** 🧮 Edge weights: A–B 4, A–C 1, C–B 2, B–D 1, C–D 5. The shortest distance from A to D is:
- (a) 4
- (b) 5
- (c) 6
- (d) 3

<details><summary>Answer</summary>

**(a) 4:** Dijkstra: A→C = 1, A→C→B = 3 (better than 4), then B→D gives 3 + 1 = 4 (better than C→D = 6).
</details>

**123.** A vertex whose removal disconnects a connected graph is called a(n):
- (a) Pendant vertex
- (b) Articulation point (cut vertex)
- (c) Isolated vertex
- (d) Source

<details><summary>Answer</summary>

**(b) Articulation point (cut vertex):** An edge whose removal disconnects the graph is a bridge. Both are found with one DFS (Tarjan's low-link values).
</details>

**124.** The chromatic number of a cycle with an **odd** number of vertices (e.g. C₅) is:
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(b) 3:** Even cycles are bipartite (2 colours); an odd cycle needs a third colour. By the four-colour theorem, planar graphs need at most 4.
</details>

## B4. Hashing

**125.** For the division method `h(k) = k mod m`, the best choice of m is usually:
- (a) A power of 2
- (b) A prime not too close to a power of 2
- (c) A power of 10
- (d) Any even number

<details><summary>Answer</summary>

**(b) A prime not too close to a power of 2:** A power of 2 uses only the low-order bits of k; a prime spreads keys more evenly.
</details>

**126.** ⭐ Quadratic probing removes primary clustering but still suffers from:
- (a) Secondary clustering
- (b) Overflow chaining
- (c) Deadlock
- (d) Thrashing

<details><summary>Answer</summary>

**(a) Secondary clustering:** Keys with the same home slot follow the same probe sequence (h + 1², h + 2², …). Double hashing removes this as well.
</details>

**127.** In **double hashing**, the i-th probe location is:
- (a) (h₁(k) + i) mod m
- (b) (h₁(k) + i²) mod m
- (c) (h₁(k) + i · h₂(k)) mod m
- (d) h₁(h₂(k)) mod m

<details><summary>Answer</summary>

**(c) (h₁(k) + i · h₂(k)) mod m:** The step size h₂(k) depends on the key, so colliding keys follow different paths. h₂(k) must never be 0.
</details>

**128.** In **separate chaining**, the load factor α:
- (a) Must stay below 0.5
- (b) Can exceed 1
- (c) Is always exactly 1
- (d) Is not defined

<details><summary>Answer</summary>

**(b) Can exceed 1:** Each slot holds a linked list, so n can exceed m. Average successful search ≈ 1 + α/2. With open addressing, α ≤ 1.
</details>

**129.** ⭐ Worst-case search time in a hash table with n keys:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n log n)

<details><summary>Answer</summary>

**(c) O(n):** If every key collides into one chain or probe sequence, the search is linear. The average is O(1) with a good hash function.
</details>

**130.** In the **mid-square** hashing method, the hash value is obtained by:
- (a) Taking the middle digits of k²
- (b) Adding the digits of k
- (c) Taking k mod a prime
- (d) Reversing the digits of k

<details><summary>Answer</summary>

**(a) Taking the middle digits of k²:** Folding (splitting k into parts and adding) and division are the other textbook methods.
</details>

**131.** 🧮 Table size 10, `h(k) = k mod 10`, linear probing. Insert 12, 22, 32, 5. Where does **32** go?
- (a) Slot 2
- (b) Slot 3
- (c) Slot 4
- (d) Slot 5

<details><summary>Answer</summary>

**(c) Slot 4:** 12 → 2; 22 → 2 taken → 3; 32 → 2, 3 taken → 4; then 5 → 5.
</details>

**132.** 🧮 Table size 11, `h(k) = k mod 11`, **quadratic** probing (h + i²). Insert 22, 33, 44. Where does **44** go?
- (a) Slot 0
- (b) Slot 1
- (c) Slot 2
- (d) Slot 4

<details><summary>Answer</summary>

**(d) Slot 4:** All three hash to 0. 22 → 0; 33 → 0 + 1² = 1; 44 → 0 + 1 = 1 taken → 0 + 2² = 4.
</details>

**133.** **Rehashing** means:
- (a) Applying the hash function twice to every key
- (b) Building a larger table and reinserting all keys when the load factor gets too high
- (c) Deleting all keys with collisions
- (d) Converting chaining to probing

<details><summary>Answer</summary>

**(b) Building a larger table and reinserting all keys when the load factor gets too high:** Java's `HashMap` doubles its capacity when α exceeds 0.75. The cost is amortised O(1) per insert.
</details>

**134.** A hash function that produces **no collisions** for a fixed, known set of keys is called:
- (a) Universal hashing
- (b) Perfect hashing
- (c) Cryptographic hashing
- (d) Consistent hashing

<details><summary>Answer</summary>

**(b) Perfect hashing:** Perfect hashing gives O(1) worst-case lookup for static sets such as compiler keyword tables.
</details>

## B5. Sorting & Searching

**135.** ⭐ Time complexity of **selection sort** in the best, average and worst cases:
- (a) O(n), O(n²), O(n²)
- (b) O(n²) in all cases
- (c) O(n log n) in all cases
- (d) O(n) in all cases

<details><summary>Answer</summary>

**(b) O(n²) in all cases:** It always scans the unsorted part to find the minimum, even if the input is already sorted.
</details>

**136.** ⭐ Which sorting algorithm is **not stable**?
- (a) Merge sort
- (b) Insertion sort
- (c) Bubble sort
- (d) Heap sort

<details><summary>Answer</summary>

**(d) Heap sort:** Heap sort (and quick sort, selection sort) can reorder equal keys. Stable sorts keep equal keys in their original order.
</details>

**137.** Counting sort runs in:
- (a) O(n log n)
- (b) O(n + k), where k is the range of key values
- (c) O(n²)
- (d) O(log n)

<details><summary>Answer</summary>

**(b) O(n + k), where k is the range of key values:** It counts occurrences, so it suits small integer ranges. Radix sort applies it digit by digit: O(d(n + k)).
</details>

**138.** ⭐ Extra space used by standard (array) **merge sort**:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n²)

<details><summary>Answer</summary>

**(c) O(n):** Merging needs a temporary array. Quick sort uses only O(log n) average stack space, which is why it is often preferred in memory.
</details>

**139.** 🧮 Merging two sorted lists of sizes m and n takes at most how many comparisons?
- (a) m × n
- (b) m + n
- (c) m + n − 1
- (d) max(m, n)

<details><summary>Answer</summary>

**(c) m + n − 1:** Each comparison outputs one element; the last element needs no comparison.
</details>

**140.** Interpolation search on **uniformly distributed** sorted data takes on average:
- (a) O(log n)
- (b) O(log log n)
- (c) O(√n)
- (d) O(1)

<details><summary>Answer</summary>

**(b) O(log log n):** It guesses the position from the key's value (like looking up a name in a phone book). The worst case is O(n).
</details>

**141.** 🧮 Average number of comparisons for a **successful** linear search over n elements:
- (a) n
- (b) n/2
- (c) (n + 1)/2
- (d) log₂ n

<details><summary>Answer</summary>

**(c) (n + 1)/2:** The target is equally likely to be at positions 1…n: (1 + 2 + … + n)/n = (n + 1)/2.
</details>

**142.** 🧮 Insertion sort on `[4, 3, 2, 1]`. After the **first two passes** (inserting the 2nd and 3rd elements), the array is:
- (a) [3, 4, 2, 1]
- (b) [2, 3, 4, 1]
- (c) [1, 2, 3, 4]
- (d) [3, 2, 4, 1]

<details><summary>Answer</summary>

**(b) [2, 3, 4, 1]:** Pass 1: insert 3 → [3, 4, 2, 1]. Pass 2: insert 2 → [2, 3, 4, 1]. The first k + 1 elements are always sorted.
</details>

**143.** 🧮 Selection sort (ascending) on `[29, 10, 14, 37, 13]`. After the **first pass**:
- (a) [10, 29, 14, 37, 13]
- (b) [10, 14, 29, 37, 13]
- (c) [10, 13, 14, 29, 37]
- (d) [29, 10, 14, 13, 37]

<details><summary>Answer</summary>

**(a) [10, 29, 14, 37, 13]:** The minimum (10) is swapped with the first element (29). Only one swap per pass.
</details>

**144.** 🧮 Lomuto partition with the **last** element as pivot on `[3, 8, 2, 5, 1, 4]` gives:
- (a) [3, 2, 1, 4, 8, 5]
- (b) [1, 2, 3, 4, 5, 8]
- (c) [3, 2, 1, 4, 5, 8]
- (d) [4, 3, 8, 2, 5, 1]

<details><summary>Answer</summary>

**(a) [3, 2, 1, 4, 8, 5]:** Pivot 4. Elements ≤ 4 (3, 2, 1) move left in scan order: [3, 2, 1, 5, 8, 4]; then the pivot swaps into index 3, giving [3, 2, 1, 4, 8, 5]. The right side is not sorted yet.
</details>

**145.** 🧮 Minimum comparisons needed to find **both** the maximum and minimum of n elements (n even):
- (a) 2n − 2
- (b) 3n/2 − 2
- (c) n − 1
- (d) n log n

<details><summary>Answer</summary>

**(b) 3n/2 − 2:** Compare elements in pairs, then compare the larger with max and the smaller with min: 3 comparisons per 2 elements. Finding only the max needs n − 1.
</details>

**146.** Which sort is best for an array that is **almost sorted**?
- (a) Selection sort
- (b) Insertion sort
- (c) Heap sort
- (d) Quick sort with first element as pivot

<details><summary>Answer</summary>

**(b) Insertion sort:** Insertion sort runs in O(n + inversions), close to O(n). Quick sort with first/last pivot degrades to O(n²) on sorted input (the trap).
</details>

**147.** Data too large to fit in RAM is sorted with:
- (a) Bubble sort
- (b) External merge sort
- (c) Selection sort
- (d) Counting sort

<details><summary>Answer</summary>

**(b) External merge sort:** Sort chunks that fit in memory into "runs", write them to disk, then do a k-way merge of the runs.
</details>

**148.** **Shell sort** is a generalisation of:
- (a) Bubble sort
- (b) Insertion sort with decreasing gaps
- (c) Merge sort
- (d) Radix sort

<details><summary>Answer</summary>

**(b) Insertion sort with decreasing gaps:** Early large gaps move elements far quickly; the final gap of 1 is a plain insertion sort on nearly sorted data.
</details>

**149.** ⭐ The lower bound for any **comparison-based** sorting algorithm is:
- (a) Ω(n)
- (b) Ω(n log n)
- (c) Ω(n²)
- (d) Ω(log n)

<details><summary>Answer</summary>

**(b) Ω(n log n):** A decision tree must have n! leaves, so its height is at least log₂(n!) = Θ(n log n). Counting and radix sort beat it because they do not compare.
</details>

**150.** 🧮 Binary search for 23 in `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]` (mid = ⌊(lo + hi)/2⌋). How many elements are compared?
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(b) 3:** mid 4 (16) < 23 → lo = 5; mid 7 (56) > 23 → hi = 6; mid 5 (23) found. Three comparisons: 16, 56, 23.
</details>

**151.** 🧮 Bubble sort on `[3, 1, 2]` performs how many swaps in total?
- (a) 1
- (b) 2
- (c) 3
- (d) 0

<details><summary>Answer</summary>

**(b) 2:** Bubble sort swaps once per inversion. Inversions: (3, 1) and (3, 2), so 2 swaps.
</details>

**152.** **TimSort**, used by Python's `sort()` and Java's object sort, is a hybrid of:
- (a) Quick sort and heap sort
- (b) Merge sort and insertion sort
- (c) Radix sort and counting sort
- (d) Bubble sort and selection sort

<details><summary>Answer</summary>

**(b) Merge sort and insertion sort:** It finds natural sorted runs, extends short runs with insertion sort and merges them. It is stable, O(n log n) worst case and O(n) on sorted data.
</details>

## B6. Algorithm Design, Recursion & Complexity

**153.** ⭐ 🧮 Solve `T(n) = 4T(n/2) + n`:
- (a) Θ(n)
- (b) Θ(n log n)
- (c) Θ(n²)
- (d) Θ(n² log n)

<details><summary>Answer</summary>

**(c) Θ(n²):** Master theorem: a = 4, b = 2, n^(log₂ 4) = n², which dominates f(n) = n (case 1).
</details>

**154.** 🧮 Solve `T(n) = 3T(n/3) + n`:
- (a) Θ(n)
- (b) Θ(n log n)
- (c) Θ(n²)
- (d) Θ(log n)

<details><summary>Answer</summary>

**(b) Θ(n log n):** n^(log₃ 3) = n¹ = f(n), case 2, so Θ(n log n), like merge sort.
</details>

**155.** ⭐ 🧮 Solve `T(n) = T(n − 1) + n`, T(1) = 1:
- (a) Θ(n)
- (b) Θ(n log n)
- (c) Θ(n²)
- (d) Θ(2ⁿ)

<details><summary>Answer</summary>

**(c) Θ(n²):** T(n) = 1 + 2 + … + n = n(n + 1)/2. This is the recurrence of quick sort's worst case and of selection sort.
</details>

**156.** 🧮 Solve `T(n) = 2T(n − 1) + 1`, T(1) = 1:
- (a) Θ(n)
- (b) Θ(n²)
- (c) Θ(2ⁿ)
- (d) Θ(n log n)

<details><summary>Answer</summary>

**(c) Θ(2ⁿ):** T(n) = 2ⁿ − 1: the Tower of Hanoi recurrence.
</details>

**157.** 🧮 Time complexity of:
```c
for (i = n; i > 0; i /= 2)
    for (j = 0; j < i; j++)
        count++;
```
- (a) O(log n)
- (b) O(n)
- (c) O(n log n)
- (d) O(n²)

<details><summary>Answer</summary>

**(b) O(n):** The inner loop runs n + n/2 + n/4 + … < 2n times. The trap answer O(n log n) assumes every inner loop runs n times.
</details>

**158.** f(n) = 3n² + 5n + 2 is:
- (a) Θ(n)
- (b) Θ(n²)
- (c) Θ(n³)
- (d) Θ(n² log n)

<details><summary>Answer</summary>

**(b) Θ(n²):** Drop the lower-order terms and constants. It is also O(n³) and Ω(n), but Θ gives the tight bound.
</details>

**159.** ⭐ Which statement is **FALSE**?
- (a) 2ⁿ⁺¹ = O(2ⁿ)
- (b) n = O(n²)
- (c) 2²ⁿ = O(2ⁿ)
- (d) log n = O(√n)

<details><summary>Answer</summary>

**(c) 2²ⁿ = O(2ⁿ):** 2²ⁿ = 4ⁿ, and 4ⁿ/2ⁿ = 2ⁿ grows without bound. But 2ⁿ⁺¹ = 2 · 2ⁿ, which is only a constant factor larger.
</details>

**160.** log(n!) is:
- (a) Θ(n)
- (b) Θ(n log n)
- (c) Θ(n²)
- (d) Θ(log n)

<details><summary>Answer</summary>

**(b) Θ(n log n):** By Stirling's approximation, log n! ≈ n log n − n log e. This is why comparison sorting needs Ω(n log n).
</details>

**161.** ⭐ The **0/1 knapsack** problem is solved optimally by:
- (a) A greedy choice by value/weight ratio
- (b) Dynamic programming
- (c) Binary search
- (d) BFS

<details><summary>Answer</summary>

**(b) Dynamic programming:** Greedy by ratio is optimal only for **fractional** knapsack. 0/1 knapsack needs DP, O(nW) (pseudo-polynomial).
</details>

**162.** ⭐ A problem suits **dynamic programming** when it has:
- (a) Independent sub-problems and no optimal substructure
- (b) Overlapping sub-problems and optimal substructure
- (c) Only one sub-problem
- (d) A greedy-choice property only

<details><summary>Answer</summary>

**(b) Overlapping sub-problems and optimal substructure:** Divide and conquer suits independent sub-problems (merge sort). DP stores the answers to repeated sub-problems.
</details>

**163.** **Memoization** refers to:
- (a) Bottom-up table filling
- (b) Top-down recursion that caches results of solved sub-problems
- (c) Converting recursion into a loop
- (d) Storing a program in memory

<details><summary>Answer</summary>

**(b) Top-down recursion that caches results of solved sub-problems:** Tabulation is bottom-up. Both turn naive Fibonacci from O(2ⁿ) into O(n).
</details>

**164.** 🧮 Length of the longest common subsequence (LCS) of `ABCBDAB` and `BDCABA`:
- (a) 3
- (b) 4
- (c) 5
- (d) 6

<details><summary>Answer</summary>

**(b) 4:** One LCS is `BCBA` (others: `BDAB`, `BCAB`). The DP table takes O(mn) time.
</details>

**165.** 🧮 Multiplying a 10 × 20 matrix by a 20 × 30 matrix needs how many scalar multiplications?
- (a) 600
- (b) 6000
- (c) 2000
- (d) 60

<details><summary>Answer</summary>

**(b) 6000:** p × q × r = 10 × 20 × 30 = 6000. Matrix-chain DP chooses the bracketing that minimises this total.
</details>

**166.** The **N-Queens** problem is classically solved by:
- (a) Greedy method
- (b) Backtracking
- (c) Divide and conquer
- (d) Hashing

<details><summary>Answer</summary>

**(b) Backtracking:** Place one queen per row and backtrack as soon as a placement is attacked. Sudoku and subset-sum are also classic backtracking problems.
</details>

**167.** ⭐ The **activity-selection** problem is solved optimally by greedily picking the activity with the:
- (a) Earliest start time
- (b) Shortest duration
- (c) Earliest finish time
- (d) Latest start time

<details><summary>Answer</summary>

**(c) Earliest finish time:** Finishing earliest leaves the most room for the rest; this exchange argument proves the greedy choice optimal.
</details>

**168.** 🧮 What does `f(7)` return?
```c
int f(int n) { if (n <= 1) return 1; return n * f(n - 2); }
```
- (a) 5040
- (b) 105
- (c) 48
- (d) 35

<details><summary>Answer</summary>

**(b) 105:** f(7) = 7 × f(5) = 7 × 5 × f(3) = 7 × 5 × 3 × f(1) = 105 (a "double factorial"). 5040 = 7! is the trap.
</details>

**169.** 🧮 What does `p(10)` print?
```c
void p(int n) { if (n == 0) return; p(n / 2); printf("%d", n % 2); }
```
- (a) 0101
- (b) 1010
- (c) 10
- (d) 5210

<details><summary>Answer</summary>

**(b) 1010:** The print happens after the recursive call, so the remainders come out in reverse order of computation: the binary form of 10 is 1010.
</details>

**170.** Space complexity (recursion depth) of naive recursive Fibonacci `fib(n)`:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(2ⁿ)

<details><summary>Answer</summary>

**(c) O(n):** Time is exponential, but at most n calls are on the stack at once (the leftmost chain fib(n) → fib(n − 1) → … → fib(1)).
</details>

**171.** ⭐ Which of these problems is **not** NP-complete?
- (a) Boolean satisfiability (SAT)
- (b) Hamiltonian cycle
- (c) 0/1 knapsack (decision version)
- (d) Single-source shortest path with non-negative weights

<details><summary>Answer</summary>

**(d) Single-source shortest path with non-negative weights:** Dijkstra solves it in polynomial time, so it is in P. SAT was the first problem proved NP-complete (Cook–Levin).
</details>

**172.** 🧮 Appending to a **dynamic array** that doubles its capacity when full costs, amortised per append:
- (a) O(1)
- (b) O(log n)
- (c) O(n)
- (d) O(n log n)

<details><summary>Answer</summary>

**(a) O(1):** Copying costs 1 + 2 + 4 + … < 2n over n appends, so each append is O(1) on average even though one copy costs O(n).
</details>

## B7. Previous-Exam Questions

Questions from the **Bangladesh Bank AD (ICT) 2025** MCQ and written papers, the **Bangladesh Bank Assistant Programmer 2023** paper and the **49th BCS Computer Science (2025)** paper. Past-exam items already in this bank are not repeated: BFS uses a queue (Q32), best priority-queue structure is a heap (Q9), Huffman merges the two least-frequent nodes (Q107), deque allows both-end operations (Q8), all-pairs shortest path (Q39), non-linear structure (Q18), a tree has n − 1 edges (Q110), binary search needs a sorted array (Q47), queue application vs stack (Q75).

**173.** ⭐ 📜 For an n-element **min-heap**, which statement is true? *(49th BCS CS 2025)*
- (a) The smallest element can be anywhere in the tree
- (b) It is a type of binary search tree
- (c) Accessing (searching for) an arbitrary element is an O(n) operation
- (d) The largest element is always at the root

<details><summary>Answer</summary>

**(c) Accessing (searching for) an arbitrary element is an O(n) operation:** A heap is ordered only from parent to child, so finding an arbitrary key may need a scan of all nodes. The minimum is always at the root, and a heap is not a BST.
</details>

**174.** ⭐ 🧮 📜 Time complexity of this fragment? *(49th BCS CS 2025)*
```c
sum = 0;
for (i = 1; i <= n; i = i * 2)
    for (j = 1; j < n; j++)
        sum += i * j;
```
- (a) O(n)
- (b) O(log n)
- (c) O(n²)
- (d) O(n log n)

<details><summary>Answer</summary>

**(d) O(n log n):** The outer loop doubles `i`, so it runs about log₂ n times; the inner loop runs n − 1 times for each. Total O(n log n).
</details>

**175.** 📜 To delete all nodes of a tree so that every child is deleted **before its parent**, traverse in: *(49th BCS CS 2025)*
- (a) Preorder
- (b) Postorder
- (c) Inorder
- (d) Level order

<details><summary>Answer</summary>

**(b) Postorder:** Postorder visits left subtree, right subtree, then the node, so children are always processed first.
</details>

**176.** ⭐ 📜 In an array-based complete binary tree with **zero-based** indexing, the left child of node i is at index: *(49th BCS CS 2025)*
- (a) 2i
- (b) 2i + 1
- (c) i + 1
- (d) i − 1

<details><summary>Answer</summary>

**(b) 2i + 1:** Zero-based: left = 2i + 1, right = 2i + 2, parent = ⌊(i − 1)/2⌋. With one-based indexing the left child is 2i.
</details>

**177.** 📜 The extra space used by a recursive algorithm comes mainly from the: *(49th BCS CS 2025)*
- (a) Input size
- (b) Output size
- (c) Variables inside loops
- (d) Function call stack

<details><summary>Answer</summary>

**(d) Function call stack:** Every active call keeps a stack frame, so the maximum recursion depth decides the extra space.
</details>

**178.** 📜 Recursion is implemented internally using a: *(49th BCS CS 2025)*
- (a) Linked list
- (b) Stack
- (c) Queue
- (d) Array

<details><summary>Answer</summary>

**(b) Stack:** Calls are pushed and popped in LIFO order on the call stack; any recursive algorithm can be rewritten iteratively with an explicit stack.
</details>

**179.** ⭐ 📜 Which sort uses the **divide and conquer** approach? *(49th BCS CS 2025; also BB Asst. Programmer 2023)*
- (a) Insertion sort
- (b) Quick sort
- (c) Bubble sort
- (d) Selection sort

<details><summary>Answer</summary>

**(b) Quick sort:** Quick sort partitions around a pivot and sorts the two parts recursively; merge sort is the other classic divide-and-conquer sort.
</details>

**180.** ⭐ 📜 A complete (simple, undirected) graph with n vertices has how many edges? *(49th BCS CS 2025)*
- (a) n
- (b) n(n + 1)/2
- (c) n(n − 1)/2
- (d) n²

<details><summary>Answer</summary>

**(c) n(n − 1)/2:** Every pair of distinct vertices is joined once: C(n, 2) = n(n − 1)/2.
</details>

**181.** ⭐ 📜 Which algorithm finds shortest paths in a graph with **positive** edge weights? *(49th BCS CS 2025)*
- (a) Prim's
- (b) Kruskal's
- (c) Dijkstra's
- (d) DFS

<details><summary>Answer</summary>

**(c) Dijkstra's:** Dijkstra's algorithm solves single-source shortest paths with non-negative weights. Prim's and Kruskal's build minimum spanning trees.
</details>

**182.** 📜 Which is **not** a characteristic of problems suited to dynamic programming? *(49th BCS CS 2025)*
- (a) Overlapping subproblems
- (b) Optimal substructure
- (c) Independent subproblems
- (d) Repeated computation of the same subproblems

<details><summary>Answer</summary>

**(c) Independent subproblems:** DP pays off when subproblems overlap and are recomputed. Independent subproblems suit divide and conquer.
</details>

**183.** 📜 A greedy method is **guaranteed** to give an optimal solution when the problem has: *(49th BCS CS 2025)*
- (a) Overlapping subproblems
- (b) Optimal substructure and the greedy-choice property
- (c) A divide-and-conquer structure
- (d) Independent subproblems

<details><summary>Answer</summary>

**(b) Optimal substructure and the greedy-choice property:** The greedy-choice property means a locally best choice is part of some optimal solution; with optimal substructure, repeating it gives a global optimum.
</details>

**184.** 📜 Which data structure allows insertion at one end and deletion at the other? *(49th BCS CS 2025)*
- (a) Stack
- (b) Tree
- (c) Queue
- (d) Graph

<details><summary>Answer</summary>

**(c) Queue:** A queue enqueues at the rear and dequeues at the front (FIFO). A stack inserts and deletes at the same end.
</details>

**185.** 📜 The chromatic **number** (minimum colours for a proper vertex colouring) of a bipartite graph with at least one edge is: *(49th BCS CS 2025)*
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(b) 2:** The two parts can each take one colour, and one edge forces two colours. (The paper said "chromatic index"; strictly the edge-chromatic index of a bipartite graph equals its maximum degree, by Kőnig's theorem.)
</details>

**186.** ⭐ 📜 What is the advantage of linear search over binary search? *(BB AD ICT 2025)*
- (a) It needs the array to be ordered
- (b) It makes fewer comparisons
- (c) It has lower time and space complexity
- (d) It works whether or not the array is sorted

<details><summary>Answer</summary>

**(d) It works whether or not the array is sorted:** Linear search checks elements one by one, so it needs no ordering (and works on linked lists). Binary search is faster but needs sorted, randomly accessible data.
</details>

**187.** 🧮 📜 Worst-case time to insert n elements one by one into an initially empty linked list that must be kept **sorted**: *(BB AD ICT 2025)*
- (a) Θ(n)
- (b) Θ(n log n)
- (c) Θ(n²)
- (d) Θ(1)

<details><summary>Answer</summary>

**(c) Θ(n²):** Each insertion may scan the whole list to find its position: 0 + 1 + … + (n − 1) = Θ(n²).
</details>

**188.** 📜 Which is an application of the **stack** data structure? *(BB AD ICT 2025)*
- (a) Managing function calls
- (b) The stock span problem
- (c) Arithmetic expression evaluation
- (d) All of the above

<details><summary>Answer</summary>

**(d) All of the above:** All three rely on LIFO order: the call stack, the stock-span algorithm (pop smaller previous prices), and postfix/infix evaluation.
</details>

**189.** ⭐ 📜 Which sorting algorithm guarantees O(n log n) time in the **worst** case? *(BB AD ICT 2025)*
- (a) Quick sort
- (b) Bubble sort
- (c) Merge sort
- (d) Insertion sort

<details><summary>Answer</summary>

**(c) Merge sort:** Merge sort always splits in half and merges in linear time: Θ(n log n) in every case. Quick sort degrades to O(n²).
</details>

**190.** ⭐ 🧮 📜 Build a **min-heap** from the array [56, 33, 48, 29, 99, 12, 344] using bottom-up heapify. The resulting array is: *(BB AD ICT 2025 written)*
- (a) [12, 29, 48, 33, 99, 56, 344]
- (b) [12, 33, 29, 56, 99, 48, 344]
- (c) [12, 29, 33, 48, 56, 99, 344]
- (d) [344, 99, 56, 48, 33, 29, 12]

<details><summary>Answer</summary>

**(a) [12, 29, 48, 33, 99, 56, 344]:** Heapify from index 2 down to 0: 48 ↔ 12, then 33 ↔ 29, then 56 ↔ 12 and 56 ↔ 48. Inserting the keys one at a time gives a different valid heap, (b). This was a written question in the 2025 paper.
</details>

**191.** 🧮 📜 Hash table of size 13, h(k) = k mod 13, linear probing. Insert 10, 3, 6, 16, 17, 19 in order. At which index is **19** stored? *(BB Asst. Programmer 2023 written)*
- (a) 6
- (b) 7
- (c) 8
- (d) 9

<details><summary>Answer</summary>

**(b) 7:** 10→10, 3→3, 6→6, 16→3 taken→4, 17→4 taken→5, 19→6 taken→7.
</details>

**192.** 🧮 📜 In a complete k-ary tree every internal node has exactly k children. With n internal nodes, the number of leaves is: *(BB Asst. Programmer 2023)*
- (a) nk
- (b) (n − 1)k + 1
- (c) n(k − 1)
- (d) n(k − 1) + 1

<details><summary>Answer</summary>

**(d) n(k − 1) + 1:** Total nodes = nk + 1 (every node except the root is a child). Leaves = nk + 1 − n = n(k − 1) + 1. For k = 2 this gives n + 1.
</details>

**193.** 📜 Access time to a compiler's **symbol table** is logarithmic if the table is implemented as a: *(BB Asst. Programmer 2023)*
- (a) Linear list
- (b) Search tree (balanced)
- (c) Hash table
- (d) Self-organising list

<details><summary>Answer</summary>

**(b) Search tree (balanced):** A balanced search tree gives O(log n) lookup. A hash table gives O(1) on average; a linear list gives O(n).
</details>

**194.** 📜 Which is **not** a required condition for binary search? *(BB Asst. Programmer 2023)*
- (a) The list must be sorted
- (b) Direct access to the middle element of any sublist
- (c) A mechanism to insert and delete elements in the list
- (d) None of these

<details><summary>Answer</summary>

**(c) A mechanism to insert and delete elements in the list:** Binary search needs sorted data and random access to the middle element. It does not need insertion or deletion.
</details>
