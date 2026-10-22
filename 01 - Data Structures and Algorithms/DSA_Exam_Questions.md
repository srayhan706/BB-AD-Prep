# 🧮 Data Structures & Algorithms: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 1):** Stack, Queue, Linked List, Array, Tree · Binary Search Tree, Heap, Graph, Hashing · Sorting and Searching Algorithms · Recursion, BFS, DFS · Time Complexity, Space Complexity · Big-O Notation
> (Reference texts: Cormen *et al.* *Introduction to Algorithms*; Lipschutz *Data Structures* (Schaum); Weiss *Data Structures and Algorithm Analysis*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Array, Stack, Queue, Linked List](#a1-array-stack-queue-linked-list)
  - [A2. Tree, Binary Search Tree, Heap](#a2-tree-binary-search-tree-heap)
  - [A3. Graph, BFS, DFS](#a3-graph-bfs-dfs)
  - [A4. Hashing](#a4-hashing)
  - [A5. Sorting & Searching](#a5-sorting--searching)
  - [A6. Recursion, Time/Space Complexity, Big-O](#a6-recursion-timespace-complexity-big-o)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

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

# Part B: Written & Problem-Solving Questions

### Q1. ⭐⭐⭐ What is a data structure? Classify data structures with examples.

**Answer:**
A **data structure** is a way of organizing and storing data in memory so that it can be accessed and modified efficiently. Choice of data structure decides the time and space cost of operations.

```
Data Structures
├── Primitive: int, float, char, boolean, pointer
└── Non-Primitive
    ├── Linear (elements in sequence)
    │   ├── Static: Array
    │   └── Dynamic: Linked List, Stack, Queue
    └── Non-Linear (hierarchical / network)
        ├── Tree (Binary Tree, BST, AVL, Heap, B-Tree, Trie)
        └── Graph (directed, undirected, weighted)
```

**Abstract Data Type (ADT):** a logical description of data and operations without implementation details (e.g. Stack ADT: push, pop, peek, isEmpty). A stack can be *implemented* by an array or a linked list.

---

### Q2. ⭐⭐⭐ Differentiate Array and Linked List.

| Basis | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Non-contiguous (nodes linked by pointers) |
| Size | Fixed (static array) | Dynamic, grows/shrinks at run time |
| Access | Random, O(1) | Sequential, O(n) |
| Insert/Delete at beginning | O(n) (shifting) | O(1) |
| Insert/Delete in middle | O(n) shifting | O(1) once position known (O(n) to find it) |
| Extra memory | None | Pointer(s) per node |
| Cache locality | Good | Poor |
| Binary search | Possible | Not efficient |

**Use array** when size is known and frequent indexed access is needed. **Use linked list** when frequent insertion/deletion and unknown size.

---

### Q3. ⭐⭐⭐ Differentiate Stack and Queue. Write the algorithms for PUSH and POP (array).

| Stack | Queue |
|---|---|
| LIFO | FIFO |
| One end (top) for insert & delete | Insert at **rear**, delete at **front** |
| Operations: push, pop, peek | enqueue, dequeue, front |
| Uses: recursion, undo, expression evaluation, backtracking, DFS | CPU/printer scheduling, BFS, buffers, call centers |

```
PUSH(STACK, TOP, MAX, ITEM)
1. If TOP == MAX - 1 then print "Overflow" and return
2. TOP = TOP + 1
3. STACK[TOP] = ITEM

POP(STACK, TOP)
1. If TOP == -1 then print "Underflow" and return
2. ITEM = STACK[TOP]
3. TOP = TOP - 1
4. Return ITEM
```
All operations O(1).

---

### Q4. ⭐⭐ 🧮 Convert the infix expression `A + (B * C - (D / E ^ F) * G) * H` to postfix using a stack.

**Rules:** operand → output; `(` → push; `)` → pop until `(`; operator → pop operators with **higher or equal** precedence (except `^`, which is right-associative) then push. Precedence: `^` > `* /` > `+ -`.

| Symbol | Stack | Postfix |
|---|---|---|
| A | | A |
| + | + | A |
| ( | + ( | A |
| B | + ( | AB |
| * | + ( * | AB |
| C | + ( * | ABC |
| - | + ( - | ABC* |
| ( | + ( - ( | ABC* |
| D | + ( - ( | ABC*D |
| / | + ( - ( / | ABC*D |
| E | + ( - ( / | ABC*DE |
| ^ | + ( - ( / ^ | ABC*DE |
| F | + ( - ( / ^ | ABC*DEF |
| ) | + ( - | ABC*DEF^/ |
| * | + ( - * | ABC*DEF^/ |
| G | + ( - * | ABC*DEF^/G |
| ) | + | ABC*DEF^/G*- |
| * | + * | ABC*DEF^/G*- |
| H | + * | ABC*DEF^/G*-H |
| end | | **ABC*DEF^/G*-H*+** |

**Postfix: `A B C * D E F ^ / G * - H * +`**

---

### Q5. ⭐⭐ Write an algorithm/code to reverse a singly linked list.

```c
struct Node { int data; struct Node *next; };

struct Node* reverse(struct Node *head) {
    struct Node *prev = NULL, *curr = head, *next = NULL;
    while (curr != NULL) {
        next = curr->next;   // save next
        curr->next = prev;   // reverse link
        prev = curr;         // move prev forward
        curr = next;         // move curr forward
    }
    return prev;             // new head
}
```
Time **O(n)**, space **O(1)**.

---

### Q6. ⭐⭐ Explain linear queue's limitation and how a circular queue solves it. Write enqueue/dequeue.

In a **linear array queue**, after several dequeues, `front` moves right and the freed slots at the beginning cannot be reused. `rear == MAX-1` reports "full" even when space exists.

A **circular queue** wraps indices with `% MAX`, reusing freed slots.

```c
#define MAX 5
int q[MAX], front = -1, rear = -1;

void enqueue(int x) {
    if ((rear + 1) % MAX == front) { printf("Overflow"); return; }
    if (front == -1) front = 0;
    rear = (rear + 1) % MAX;
    q[rear] = x;
}

int dequeue() {
    if (front == -1) { printf("Underflow"); return -1; }
    int x = q[front];
    if (front == rear) front = rear = -1;   // queue became empty
    else front = (front + 1) % MAX;
    return x;
}
```

---

### Q7. ⭐⭐⭐ Define binary tree, full, complete, perfect and skewed binary trees. Explain tree traversals with an example.

- **Binary tree:** each node has at most 2 children.
- **Full (strict) binary tree:** every node has 0 or 2 children.
- **Complete binary tree:** all levels full except possibly the last, which is filled left to right (heaps are complete).
- **Perfect binary tree:** all internal nodes have 2 children and all leaves at the same level (2ʰ⁺¹ − 1 nodes).
- **Skewed tree:** every node has only one child (behaves like a linked list).

**Example tree:**
```
        1
       / \
      2   3
     / \   \
    4   5   6
```
| Traversal | Order | Result |
|---|---|---|
| Preorder | Root, Left, Right | 1 2 4 5 3 6 |
| Inorder | Left, Root, Right | 4 2 5 1 3 6 |
| Postorder | Left, Right, Root | 4 5 2 6 3 1 |
| Level order (BFS) | level by level | 1 2 3 4 5 6 |

```c
void inorder(struct Node *r) {
    if (r == NULL) return;
    inorder(r->left);
    printf("%d ", r->data);
    inorder(r->right);
}
```

---

### Q8. ⭐⭐⭐ 🧮 Construct a BST by inserting `50, 30, 70, 20, 40, 60, 80, 35`. Then delete 30 and show the tree.

**After insertion:**
```
          50
        /    \
      30      70
     /  \    /  \
   20   40  60   80
        /
      35
```
**Delete 30** (two children): replace with inorder successor = smallest in right subtree of 30 = **35**. Remove 35 from its old position.
```
          50
        /    \
      35      70
     /  \    /  \
   20   40  60   80
```
**Three deletion cases:** (1) leaf → remove directly; (2) one child → link parent to the child; (3) two children → copy inorder successor/predecessor then delete it.

Inorder of final tree: `20 35 40 50 60 70 80` (sorted ✔).

---

### Q9. ⭐⭐ 🧮 Insert `10, 20, 30, 40, 50, 25` into an AVL tree. Show rotations.

1. Insert 10, 20, 30 → right-right imbalance at 10 → **RR (left) rotation**:
```
    20
   /  \
  10   30
```
2. Insert 40 → under 30 (balanced). Insert 50 → imbalance at 30 (RR) → **left rotate at 30**:
```
      20
     /  \
   10    40
        /  \
      30    50
```
3. Insert 25 → goes 20 → 40 → 30 → left of 30. Now node 20 has BF = 1 − 3 = −2; the path is Right then Left (**RL case**). Right-rotate at 40, then left-rotate at 20:
```
        30
       /  \
     20    40
    /  \     \
  10   25     50
```
All balance factors ∈ {−1, 0, 1} ✔.

---

### Q10. ⭐⭐⭐ 🧮 Build a max-heap from `[4, 10, 3, 5, 1]` and then perform heap sort.

**Build-heap** (heapify from last non-leaf, index ⌊n/2⌋−1 = 1, down to 0):
- i = 1 (value 10): children 5, 1 → 10 is larger, no change. `[4, 10, 3, 5, 1]`
- i = 0 (value 4): children 10, 3 → swap with 10 → `[10, 4, 3, 5, 1]`; continue at i = 1: children 5, 1 → swap 4 and 5 → `[10, 5, 3, 4, 1]`

Max-heap: `[10, 5, 3, 4, 1]`

**Heap sort** (swap root with last, shrink heap, heapify root):
| Step | Array (heap │ sorted) |
|---|---|
| swap 10↔1, heapify | `[5, 4, 3, 1 │ 10]` |
| swap 5↔1, heapify | `[4, 1, 3 │ 5, 10]` |
| swap 4↔3, heapify | `[3, 1 │ 4, 5, 10]` |
| swap 3↔1 | `[1 │ 3, 4, 5, 10]` |

**Sorted: `[1, 3, 4, 5, 10]`.** Time O(n log n), space O(1), not stable.

---

### Q11. ⭐⭐⭐ Differentiate BFS and DFS. 🧮 Traverse the graph from A.

```
A — B — D
|   |
C — E — F
```
Adjacency (alphabetical): A:{B,C}, B:{A,D,E}, C:{A,E}, D:{B}, E:{B,C,F}, F:{E}

**BFS from A** (queue):
| Dequeue | Queue after enqueuing neighbors | Visited |
|---|---|---|
| A | B, C | A |
| B | C, D, E | A B |
| C | D, E | A B C |
| D | E | A B C D |
| E | F | A B C D E |
| F | | A B C D E F |

**BFS: A B C D E F**

**DFS from A** (recursive, alphabetical): A → B → D (dead end, back to B) → E → C (back to E) → F
**DFS: A B D E C F**

| BFS | DFS |
|---|---|
| Queue | Stack / recursion |
| Level by level | Goes deep first, then backtracks |
| Shortest path in unweighted graph | Cycle detection, topological sort, connected components, maze/puzzle solving |
| More memory for wide graphs | More memory for deep graphs |
| Both O(V + E) with adjacency list | |

---

### Q12. ⭐⭐ 🧮 Find the shortest path from A to all vertices using Dijkstra's algorithm.

Edges: A–B 4, A–C 2, B–C 1, B–D 5, C–D 8, C–E 10, D–E 2, D–F 6, E–F 2

| Step | Pick | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|
| Init | – | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | A | 0 | 4 | **2** | ∞ | ∞ | ∞ |
| 2 | C (2) | | **3** (2+1) | ✔ | 10 | 12 | ∞ |
| 3 | B (3) | | ✔ | | **8** (3+5) | 12 | ∞ |
| 4 | D (8) | | | | ✔ | **10** (8+2) | 14 |
| 5 | E (10) | | | | | ✔ | **12** (10+2) |
| 6 | F (12) | | | | | | ✔ |

**Result:** A=0, C=2 (A→C), B=3 (A→C→B), D=8 (A→C→B→D), E=10 (…→D→E), F=12 (…→E→F).
Complexity with binary heap: **O((V + E) log V)**. Greedy; fails with negative weights.

---

### Q13. ⭐⭐ What is hashing? Explain hash functions and collision resolution techniques.

**Hashing** maps a key to a table index using a **hash function** `h(k)`, enabling average O(1) insert/search/delete.

**Good hash function:** fast, uniform distribution, deterministic, minimizes collisions.
- **Division:** `h(k) = k mod m` (m should be a prime not close to a power of 2)
- **Mid-square:** square the key, take middle digits
- **Folding:** split the key into parts and add them
- **Multiplication:** `h(k) = ⌊m (kA mod 1)⌋`, 0 < A < 1

**Collision resolution:**
1. **Separate chaining:** each slot holds a linked list. Simple; α can exceed 1; extra memory for pointers.
2. **Open addressing** (all keys in the table itself):
   - **Linear probing:** `h(k, i) = (h(k) + i) mod m` → primary clustering
   - **Quadratic probing:** `h(k, i) = (h(k) + c₁i + c₂i²) mod m` → secondary clustering
   - **Double hashing:** `h(k, i) = (h₁(k) + i·h₂(k)) mod m` → best distribution

**Applications:** symbol tables in compilers, database indexing, caches, password storage (cryptographic hash), sets/dictionaries.

---

### Q14. ⭐⭐⭐ Compare sorting algorithms.

| Algorithm | Best | Average | Worst | Space | Stable | In-place | Method |
|---|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✔ | ✔ | Exchange |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ✘ | ✔ | Selection |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✔ | ✔ | Insertion |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✔ | ✘ | Divide & conquer |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ✘ | ✔ | Divide & conquer |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ✘ | ✔ | Selection (heap) |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | ✔ | ✘ | Non-comparison |
| Radix | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | ✔ | ✘ | Non-comparison |

**Stable** = equal keys keep their original relative order.
**When to use:** small/nearly sorted → insertion; guaranteed n log n + stable (linked lists, external sort) → merge; general in-memory fastest → quick (randomized pivot); O(1) space guaranteed → heap; small integer range → counting/radix.

---

### Q15. ⭐⭐⭐ 🧮 Sort `[38, 27, 43, 3, 9, 82, 10]` using Merge Sort. Write the algorithm.

**Divide:**
```
[38 27 43 3 9 82 10]
[38 27 43 3]        [9 82 10]
[38 27] [43 3]      [9 82] [10]
[38][27][43][3]     [9][82][10]
```
**Merge:**
```
[27 38] [3 43]      [9 82] [10]
[3 27 38 43]        [9 10 82]
[3 9 10 27 38 43 82]
```
```
MERGE-SORT(A, l, r)
  if l < r
     m = (l + r) / 2
     MERGE-SORT(A, l, m)
     MERGE-SORT(A, m+1, r)
     MERGE(A, l, m, r)      // merge two sorted halves using a temp array
```
Recurrence `T(n) = 2T(n/2) + O(n)` → **O(n log n)**; extra space O(n).

---

### Q16. ⭐⭐⭐ 🧮 Sort `[10, 80, 30, 90, 40, 50, 70]` using Quick Sort (Lomuto partition, last element as pivot). Show the first partition.

**Pivot = 70**, `i = -1`. Scan j = 0..5; if `A[j] < pivot`, `i++` and swap `A[i], A[j]`.

| j | A[j] | < 70? | i | Array |
|---|---|---|---|---|
| 0 | 10 | ✔ | 0 | 10 80 30 90 40 50 70 |
| 1 | 80 | ✘ | 0 | 10 80 30 90 40 50 70 |
| 2 | 30 | ✔ | 1 | 10 30 80 90 40 50 70 |
| 3 | 90 | ✘ | 1 | 10 30 80 90 40 50 70 |
| 4 | 40 | ✔ | 2 | 10 30 40 90 80 50 70 |
| 5 | 50 | ✔ | 3 | 10 30 40 50 80 90 70 |

Swap `A[i+1] = A[4]` with pivot → `[10 30 40 50 | 70 | 90 80]`. Pivot 70 is at its final position.
Recurse on `[10 30 40 50]` and `[90 80]` → **`[10 30 40 50 70 80 90]`**.

```c
int partition(int a[], int lo, int hi) {
    int pivot = a[hi], i = lo - 1;
    for (int j = lo; j < hi; j++)
        if (a[j] < pivot) swap(&a[++i], &a[j]);
    swap(&a[i + 1], &a[hi]);
    return i + 1;
}
void quickSort(int a[], int lo, int hi) {
    if (lo < hi) {
        int p = partition(a, lo, hi);
        quickSort(a, lo, p - 1);
        quickSort(a, p + 1, hi);
    }
}
```
**Worst case O(n²)** on sorted input with this pivot choice; avoided by random or median-of-three pivot.

---

### Q17. ⭐⭐⭐ Write the binary search algorithm. 🧮 Search for 23 in `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]`.

```c
int binarySearch(int a[], int n, int key) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;   // avoids integer overflow
        if (a[mid] == key) return mid;
        else if (a[mid] < key) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```
| lo | hi | mid | a[mid] | Action |
|---|---|---|---|---|
| 0 | 9 | 4 | 16 | 23 > 16 → lo = 5 |
| 5 | 9 | 7 | 56 | 23 < 56 → hi = 6 |
| 5 | 6 | 5 | 23 | **Found at index 5** |

3 comparisons. Time O(log n), space O(1) iterative.

| Linear Search | Binary Search |
|---|---|
| Unsorted or sorted | Must be sorted |
| O(n) | O(log n) |
| Works on linked lists | Needs random access |

---

### Q18. ⭐⭐ What is recursion? Compare recursion and iteration. 🧮 Solve Tower of Hanoi for 3 disks.

**Recursion:** a function calling itself, with a **base case** (stops) and a **recursive case** (moves toward the base case).

| Recursion | Iteration |
|---|---|
| Function calls itself | Loop repeats a block |
| Uses call stack → extra O(depth) space | O(1) extra space usually |
| Risk of stack overflow | Risk of infinite loop |
| Short, elegant for trees, divide & conquer, backtracking | Generally faster (no call overhead) |

**Tower of Hanoi:** move n disks from A to C using B.
```c
void hanoi(int n, char from, char to, char via) {
    if (n == 1) { printf("Move disk 1 %c->%c\n", from, to); return; }
    hanoi(n - 1, from, via, to);
    printf("Move disk %d %c->%c\n", n, from, to);
    hanoi(n - 1, via, to, from);
}
```
n = 3 (A→C): A→C, A→B, C→B, A→C, B→A, B→C, A→C → **7 moves**.
`T(n) = 2T(n−1) + 1` → **2ⁿ − 1 moves**, O(2ⁿ).

---

### Q19. ⭐⭐⭐ Define time and space complexity. Explain Big-O, Big-Ω and Big-Θ with examples.

- **Time complexity:** how running time grows with input size n (counted as basic operations).
- **Space complexity:** total memory needed = fixed part (code, constants) + variable part (recursion stack, dynamic data). **Auxiliary space** = extra space excluding the input.

**Asymptotic notations:**
- **Big-O (upper bound):** `f(n) = O(g(n))` if ∃ c > 0, n₀ such that `f(n) ≤ c·g(n)` ∀ n ≥ n₀. Used for **worst case**.
- **Big-Ω (lower bound):** `f(n) ≥ c·g(n)` ∀ n ≥ n₀. Best-case-like guarantee.
- **Big-Θ (tight bound):** `c₁·g(n) ≤ f(n) ≤ c₂·g(n)`; both O and Ω.

**Example:** `f(n) = 3n² + 5n + 2`.
For n ≥ 1, `3n² + 5n + 2 ≤ 3n² + 5n² + 2n² = 10n²` → **O(n²)** with c = 10, n₀ = 1. Also `f(n) ≥ 3n²` → Ω(n²). Hence **Θ(n²)**.
Rule: drop constants and lower-order terms.

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Array index, stack push |
| O(log n) | Logarithmic | Binary search, BST (balanced) |
| O(n) | Linear | Linear search, traversal |
| O(n log n) | Linearithmic | Merge sort, heap sort |
| O(n²) | Quadratic | Bubble/insertion sort, nested loops |
| O(2ⁿ) | Exponential | Naive Fibonacci, subsets |
| O(n!) | Factorial | All permutations (brute-force TSP) |

---

### Q20. ⭐⭐ 🧮 Solve recurrences using the Master Theorem.

For `T(n) = aT(n/b) + f(n)`, a ≥ 1, b > 1, compare f(n) with `n^(log_b a)`:
1. If `f(n) = O(n^(log_b a − ε))` → `T(n) = Θ(n^(log_b a))`
2. If `f(n) = Θ(n^(log_b a))` → `T(n) = Θ(n^(log_b a) · log n)`
3. If `f(n) = Ω(n^(log_b a + ε))` (and regularity holds) → `T(n) = Θ(f(n))`

| Recurrence | a, b, n^(log_b a) | Case | Result | Algorithm |
|---|---|---|---|---|
| T(n) = 2T(n/2) + n | 2, 2, n | 2 | Θ(n log n) | Merge sort |
| T(n) = T(n/2) + 1 | 1, 2, 1 | 2 | Θ(log n) | Binary search |
| T(n) = 8T(n/2) + n² | 8, 2, n³ | 1 | Θ(n³) | Naive matrix mult. (D&C) |
| T(n) = 7T(n/2) + n² | 7, 2, n^2.81 | 1 | Θ(n^2.81) | Strassen |
| T(n) = 2T(n/2) + n² | 2, 2, n | 3 | Θ(n²) | |

Not solvable by Master theorem: `T(n) = T(n−1) + n` → substitution gives **Θ(n²)** (quick sort worst case).

---

### Q21. ⭐⭐ What are the applications of each data structure? (Short note)

| Data Structure | Applications |
|---|---|
| Array | Lookup tables, matrices, buffers, implementing other DS |
| Stack | Function calls, undo/redo, browser back, expression evaluation, DFS, syntax parsing |
| Queue | CPU/disk scheduling, print spooling, BFS, message queues |
| Linked List | Dynamic memory, polynomial representation, music playlist, LRU cache (with hash map) |
| Tree / BST | File systems, hierarchical data, sorted data, expression trees |
| Heap | Priority queues, heap sort, Dijkstra, top-k problems, OS job scheduling |
| Graph | Networks, maps/GPS, social networks, dependency resolution |
| Hash table | Dictionaries, caches, DB indexing, symbol tables, duplicate detection |
| Trie | Autocomplete, spell-check, IP routing (longest prefix match) |
| B/B+ Tree | Database and file-system indexes |

---

# Part C: Last-Minute Cheat Sheet

**Operation complexities (average / worst):**

| DS | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| Sorted array | O(1) | O(log n) | O(n) | O(n) |
| Linked list | O(n) | O(n) | O(1)* | O(1)* |
| Stack / Queue | O(n) | O(n) | O(1) | O(1) |
| BST | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) |
| AVL / Red-Black | O(log n) | O(log n) | O(log n) | O(log n) |
| Binary heap | – | O(n) | O(log n) | O(log n) (root) |
| Hash table | – | O(1) / O(n) | O(1) / O(n) | O(1) / O(n) |

\* given the position/pointer

**Must-remember facts:**
- Stack = LIFO (recursion, DFS, postfix). Queue = FIFO (BFS, scheduling).
- Infix → postfix uses an **operator stack**; postfix evaluation uses an **operand stack**.
- Circular queue: full `(rear+1)%n == front`; empty `front == -1`.
- Binary tree: max nodes at level l = 2ˡ; max nodes height h = 2ʰ⁺¹ − 1; leaves = deg-2 nodes + 1; min height with n nodes = ⌊log₂ n⌋.
- Inorder of BST = sorted. Preorder/postorder + inorder → unique tree. (Preorder + postorder alone does not uniquely define a general binary tree.)
- AVL BF ∈ {−1, 0, 1}; rotations LL, RR, LR, RL.
- Heap: complete tree; build-heap O(n); insert/delete O(log n); array children 2i+1, 2i+2.
- Graph: undirected max edges n(n−1)/2; tree has n−1 edges; sum of degrees = 2E.
- BFS → queue, shortest path in unweighted graph. DFS → stack, cycle detection, topological sort.
- Dijkstra (no negative weights, greedy) · Bellman-Ford (negative OK, O(VE)) · Floyd-Warshall (all pairs, O(V³)) · Prim & Kruskal (MST, greedy).
- Hashing: chaining vs open addressing; linear probing → primary clustering.
- Stable sorts: **Bubble, Insertion, Merge, Counting, Radix**. Unstable: **Selection, Quick, Heap**.
- Only O(n log n) worst case comparison sorts: **Merge, Heap**. Comparison sort lower bound Ω(n log n).
- Binary search: sorted + random access; ⌈log₂(n+1)⌉ max comparisons; `mid = lo + (hi-lo)/2`.
- Growth order: `1 < log n < √n < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ`.
- O = upper bound, Ω = lower bound, Θ = tight bound.
- Paradigms: **D&C** (merge, quick, binary search) · **Greedy** (Prim, Kruskal, Dijkstra, Huffman, fractional knapsack) · **DP** (Fibonacci memo, LCS, 0/1 knapsack, Floyd-Warshall, Bellman-Ford) · **Backtracking** (N-Queens, Sudoku).
- Tower of Hanoi: 2ⁿ − 1 moves. Catalan number Cₙ = number of distinct binary trees with n nodes.
