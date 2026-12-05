# 🧮 Data Structures & Algorithms: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 1):** Stack, Queue, Linked List, Array, Tree · Binary Search Tree, Heap, Graph, Hashing · Sorting and Searching Algorithms · Recursion, BFS, DFS · Time Complexity, Space Complexity · Big-O Notation
> (Reference texts: Cormen *et al.* *Introduction to Algorithms*; Lipschutz *Data Structures* (Schaum); Weiss *Data Structures and Algorithm Analysis*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/01 - Data Structures and Algorithms/DSA_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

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

### Q22. ⭐⭐⭐ 🧮 📜 Convert the array (56, 33, 48, 29, 99, 12, 344) into a min-heap. *(BB AD ICT 2025 written)*

**Min-heap property:** every parent ≤ its children; the tree is complete (filled level by level, left to right). Array (0-based): children of i are 2i + 1 and 2i + 2.

**Method 1: bottom-up heapify (Floyd, O(n)).** Start at the last internal node ⌊n/2⌋ − 1 = 2 and sift down each node to index 0.

```
 Initial tree               Step 1: i = 2 (48)          Step 2: i = 1 (33)          Step 3: i = 0 (56)
                            48 > 12, swap               33 > 29, swap               swap 12, then 48
        56                         56                          56                          12
      /    \                     /    \                      /    \                      /    \
    33      48                 33      12                  29      12                  29      48
   /  \    /  \               /  \    /  \                /  \    /  \                /  \    /  \
  29  99  12  344            29  99  48  344             33  99  48  344             33  99  56  344
```

| Step | Node | Action | Array |
|---|---|---|---|
| 0 | | Start | [56, 33, 48, 29, 99, 12, 344] |
| 1 | i = 2 (48) | Smaller child 12 → swap | [56, 33, **12**, 29, 99, **48**, 344] |
| 2 | i = 1 (33) | Smaller child 29 → swap | [56, **29**, 12, **33**, 99, 48, 344] |
| 3 | i = 0 (56) | Smaller child 12 → swap; 56 now at i = 2, smaller child 48 → swap | [**12**, 29, **48**, 33, 99, **56**, 344] |

**Final min-heap: [12, 29, 48, 33, 99, 56, 344]** (root 12; level 1: 29, 48; level 2: 33, 99, 56, 344).

**Method 2: insert one by one (sift up, O(n log n)).** Inserting 56, 33, 48, 29, 99, 12, 344 in order gives **[12, 33, 29, 56, 99, 48, 344]**. It is also a valid min-heap: the method changes the arrangement but not the root.

**Check:** 12 ≤ 29, 48 · 29 ≤ 33, 99 · 48 ≤ 56, 344 ✓. Both results were verified by running the algorithms.

---

### Q23. ⭐⭐ 🧮 📜 h(k) = k mod 13. Insert keys 10, 3, 6, 16, 17, 19 in order using linear probing. Show all work. *(BB Assistant Programmer 2023 written)*

**Linear probing:** if slot h(k) is taken, try h(k) + 1, h(k) + 2, … (mod 13).

| Key | h(k) = k mod 13 | Probes | Stored at |
|---|---|---|---|
| 10 | 10 | 10 free | **10** |
| 3 | 3 | 3 free | **3** |
| 6 | 6 | 6 free | **6** |
| 16 | 3 | 3 taken → 4 free | **4** |
| 17 | 4 | 4 taken → 5 free | **5** |
| 19 | 6 | 6 taken → 7 free | **7** |

```
 Index : 0   1   2   3   4   5   6   7   8   9   10  11  12
 Table : -   -   -   3   16  17  6   19  -   -   10  -   -
```

**Observations:** 10, 3 and 6 went straight in; 16, 17 and 19 each needed one extra probe. Keys 3, 16, 17, 6, 19 now form one run (indices 3–7): this is **primary clustering**, the main weakness of linear probing. Quadratic probing (h + i²) or double hashing spreads keys better. Load factor α = 6/13 ≈ 0.46.

---

### Q24. ⭐⭐ 🧮 📜 A complete binary tree has 7 vertices numbered 1–7 as in a binary heap. Write its adjacency list and the equivalent adjacency matrix. *(BB Assistant Programmer 2023 written)*

Heap numbering (1-based): children of i are 2i and 2i + 1, so the edges are 1–2, 1–3, 2–4, 2–5, 3–6, 3–7 (n − 1 = 6 edges).

```
            1
          /   \
         2     3
        / \   / \
       4   5 6   7
```

**Adjacency list (tree as an undirected graph):**\
1: 2, 3 · 2: 1, 4, 5 · 3: 1, 6, 7 · 4: 2 · 5: 2 · 6: 3 · 7: 3\
(If edges are directed parent → child, the list is 1: 2, 3 · 2: 4, 5 · 3: 6, 7 · 4–7: empty.)

**Adjacency matrix (undirected, symmetric):** a[i][j] = 1 if i and j are joined.

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| **1** | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| **2** | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| **3** | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| **4** | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| **5** | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| **6** | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| **7** | 0 | 0 | 1 | 0 | 0 | 0 | 0 |

For the **directed** (parent → child) version keep only rows 1–3 of the upper part: a[1][2] = a[1][3] = a[2][4] = a[2][5] = a[3][6] = a[3][7] = 1, everything else 0. Do not mix the two (a matrix with child edges in rows 1–3 and parent edges in rows 4–7 is inconsistent).

**Checks:** the undirected matrix has 2 × 6 = 12 ones (each edge twice); row sums give degrees (1: 2, 2: 3, 3: 3, leaves: 1). Space: matrix O(V²) = 49 cells vs list O(V + E).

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
