# 🌳 Data Structures and Algorithms: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **4 of 12** · 🔴 **P1** · about **5–7 of 70** Preliminary MCQs; traversals, sorting traces and shortest paths are written-exam numericals.\
> **Practice:** `Preliminary/ICT/01 - Data Structures and Algorithms/DSA_MCQ` · **Written:** `Written/ICT/01 - Data Structures and Algorithms/DSA_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. Complexity

**Growth order:** O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!) < O(nⁿ)\
**Notation:** Big-O = upper bound (worst) · Big-Ω = lower bound (best) · Big-Θ = tight bound.

| Sort | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Bubble | n (with swap flag) | n² | n² | 1 | ✅ |
| Selection | n² | n² | n² | 1 | ❌ (fewest swaps: n − 1) |
| Insertion | n | n² | n² | 1 | ✅ (best for nearly sorted) |
| Merge | n log n | n log n | n log n | **n** | ✅ |
| Quick | n log n | n log n | **n²** (sorted input, end pivot) | log n | ❌ |
| Heap | n log n | n log n | n log n | 1 | ❌ |
| Counting | n + k | n + k | n + k | k | ✅ |
| Radix | d(n + k) | d(n + k) | d(n + k) | n + k | ✅ |

| Operation | Array | Linked list | Hash table | BST (avg / worst) | Balanced BST | Binary heap |
|---|---|---|---|---|---|---|
| Access / search | O(1) index / O(n) search | O(n) | O(1) avg, O(n) worst | log n / n | log n | O(n) |
| Insert | O(n) | O(1) at head | O(1) avg | log n / n | log n | log n |
| Find min | O(n) | O(n) | O(n) | log n / n | log n | **O(1)** (min-heap) |

**Searching:** linear O(n) · binary O(log n) (sorted array only). **Build heap** = O(n).

## 🔴 2. Stack and queue

| Stack (LIFO) | Queue (FIFO) |
|---|---|
| push / pop at **top** | enqueue at **rear**, dequeue at **front** |
| Function calls, recursion, undo, browser back, parenthesis matching, expression evaluation, **DFS** | CPU/printer scheduling, buffers, **BFS** |

- **Circular queue** (size n): full when `(rear + 1) % n == front`; empty when `front == -1` (or `front == rear` in the one-slot-empty version).
- **Deque:** insert/delete at both ends. **Priority queue:** served by priority (implemented with a heap).

**Infix → postfix / prefix**

| Infix | Postfix | Prefix |
|---|---|---|
| `A + B * C` | `ABC*+` | `+A*BC` |
| `(A + B) * C` | `AB+C*` | `*+ABC` |
| `A + B * C - D / E` | `ABC*+DE/-` | `-+A*BC/DE` |

**Postfix evaluation (use a stack):** `2 3 4 * +` → push 2, 3, 4; `*` → 12; `+` → **14**.

## 🔴 3. Trees

```
        A          Preorder  (N L R): A B D E C F
       / \         Inorder   (L N R): D B E A C F
      B   C        Postorder (L R N): D E B F C A
     / \   \       Level order      : A B C D E F
    D   E   F
```

| Fact | Formula |
|---|---|
| Max nodes at level i (root = level 0) | 2ⁱ |
| Max nodes in tree of height h (root height 0) | 2ʰ⁺¹ − 1 |
| Min height with n nodes | ⌈log₂(n + 1)⌉ − 1 |
| Edges in a tree with n nodes | n − 1 |
| Leaves vs degree-2 nodes (any binary tree) | n₀ = n₂ + 1 |
| Distinct binary trees with n unlabeled nodes | Catalan (2n)! / ((n + 1)! n!) → n = 3 gives **5** |

- **BST:** left < node < right; **inorder gives sorted order**. Delete with two children → replace by inorder successor (or predecessor).
- A unique tree needs **inorder + preorder** or **inorder + postorder** (pre + post alone is not enough).
- **Heap:** complete binary tree; max-heap parent ≥ children. Array (0-based): children `2i+1`, `2i+2`; parent `(i−1)/2`.
- **Complete** = all levels full except the last, filled left to right. **Full** = every node has 0 or 2 children.

## 🔴 4. Graphs

| Algorithm | Purpose | Data structure / idea | Complexity |
|---|---|---|---|
| **BFS** | Level-by-level; shortest path in **unweighted** graphs | Queue | O(V + E) |
| **DFS** | Deep first; cycle detection, topological sort | Stack / recursion | O(V + E) |
| **Dijkstra** | Single-source shortest path, **no negative edges** | Greedy + min-heap | O((V + E) log V) |
| **Bellman-Ford** | Handles negative edges; detects negative cycles | DP, relax V − 1 times | O(VE) |
| **Floyd-Warshall** | All-pairs shortest path | DP | O(V³) |
| **Kruskal** | MST | Sort edges + union-find | O(E log E) |
| **Prim** | MST | Grow from a vertex + min-heap | O(E log V) |

- MST of V vertices has **V − 1 edges**. Complete graph Kₙ has n(n − 1)/2 edges and nⁿ⁻² spanning trees (Cayley).
- **Representation:** adjacency matrix O(V²) space (dense graphs) · adjacency list O(V + E) (sparse graphs).
- Sum of degrees = 2E (handshaking lemma).

## 🟠 5. Hashing

- **Division method:** h(k) = k mod m (choose m prime). **Load factor** α = n / m.
- **Collisions:** chaining (linked list per slot) or open addressing: **linear probing** (primary clustering), **quadratic probing** (secondary clustering), **double hashing** (best spread).
- Example: insert 15, 25, 35 with h(k) = k mod 10 and linear probing → slots **5, 6, 7**.

## 🟠 6. Recurrences and design paradigms

| Recurrence | Solution | Algorithm |
|---|---|---|
| T(n) = T(n/2) + 1 | O(log n) | Binary search |
| T(n) = 2T(n/2) + n | O(n log n) | Merge sort |
| T(n) = 2T(n/2) + 1 | O(n) | Tree traversal |
| T(n) = T(n − 1) + n | O(n²) | Quick sort worst case |
| T(n) = 2T(n − 1) + 1 | O(2ⁿ) | Tower of Hanoi (2ⁿ − 1 moves) |

**Master theorem:** T(n) = aT(n/b) + f(n); compare f(n) with n^(log_b a): smaller → Θ(n^(log_b a)); equal → Θ(n^(log_b a) log n); larger → Θ(f(n)).

| Paradigm | Examples |
|---|---|
| **Divide and conquer** | Merge sort, quick sort, binary search, Strassen |
| **Greedy** | Kruskal, Prim, Dijkstra, Huffman coding, fractional knapsack, activity selection |
| **Dynamic programming** | 0/1 knapsack, LCS, matrix-chain, Floyd-Warshall, Bellman-Ford, Fibonacci (memo) |
| **Backtracking** | N-Queens, Sudoku, subset sum |

## 🟢 7. Advanced trees and complexity classes

- **AVL:** balance factor (height left − height right) ∈ {−1, 0, 1}; rotations LL, RR, LR, RL.
- **Red-black:** root and NIL leaves black; no two reds in a row; same black count on every root-to-leaf path; height ≤ 2 log(n + 1).
- **B-tree of order m:** at most m children and m − 1 keys per node; used in databases and file systems.
- **P** (solvable in polynomial time) ⊆ **NP** (verifiable in polynomial time). **NP-complete** = in NP and NP-hard (SAT was the first, Cook 1971; also TSP decision, vertex cover, 3-coloring).

## ⚠️ Exam traps

- Quick sort's worst case is **already sorted** input with first/last pivot.
- Dijkstra **fails** with negative edge weights.
- Merge sort is stable but **not** in-place; heap sort is in-place but **not** stable.
- BFS uses a **queue**; DFS uses a **stack**.
- Binary search needs a **sorted** array (and random access, so not a linked list).
