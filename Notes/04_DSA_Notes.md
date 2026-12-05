# 🌳 Data Structures and Algorithms: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **4 of 12** · 🔴 **P1** · about **5–7 of 70** Preliminary MCQs, plus traversal, sorting-trace, shortest-path and complexity numericals in the 150-mark written paper.\
> **Syllabus sub-topics:** Complexity analysis and asymptotic notation · Arrays and linked lists · Stacks and queues · Expression conversion · Trees: binary tree, BST, AVL, heap, B-tree · Graphs: BFS, DFS, shortest paths, MST · Searching and sorting · Hashing · Algorithm design: divide and conquer, greedy, dynamic programming, backtracking · P, NP, NP-complete.\
> **Practice after reading:** `Preliminary/ICT/01 - Data Structures and Algorithms/DSA_MCQ` · **Written model answers:** `Written/ICT/01 - Data Structures and Algorithms/DSA_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All traces and numerical answers below were checked by running them.

---

## 📑 Contents

1. 🔴 Basics and complexity analysis
2. 🟠 Arrays and linked lists
3. 🔴 Stack and expression conversion
4. 🔴 Queue and its variants
5. 🔴 Trees: terminology, binary trees and traversals
6. 🔴 Binary search tree and balanced trees
7. 🔴 Heap and priority queue
8. 🔴 Graphs: representation, BFS and DFS
9. 🔴 Shortest paths and minimum spanning trees
10. 🔴 Searching
11. 🔴 Sorting
12. 🟠 Hashing
13. 🟠 Algorithm design paradigms
14. 🟢 Complexity classes: P, NP, NP-complete
15. ⚠️ Exam traps and quick revision

---

## 🔴 1. Basics and complexity analysis

### 1.1 Data structures

A **data structure** is a way of organising data in memory so that it can be used efficiently. An **Abstract Data Type (ADT)** defines **what** operations are allowed (e.g. a stack has push, pop, peek) without saying **how** they are implemented (array or linked list).

```
                        Data structures
                 /                          \
           Primitive                     Non-primitive
   (int, float, char, pointer)        /                \
                                   Linear             Non-linear
                     (array, linked list, stack,    (tree, graph,
                      queue: elements in sequence)   heap: hierarchy/network)
```

- **Static** (fixed size, e.g. array) vs **dynamic** (grows and shrinks, e.g. linked list).
- **Common operations:** traversal, insertion, deletion, searching, sorting, merging.

### 1.2 Algorithm and its properties

An **algorithm** is a finite sequence of well-defined steps that solves a problem. Properties (Knuth): **input** (zero or more), **output** (at least one), **definiteness** (each step is clear), **finiteness** (terminates), **effectiveness** (each step is basic enough to be done).

### 1.3 Asymptotic notation

Complexity describes how running time (or memory) grows with the input size n, ignoring constants and lower-order terms.

| Notation | Meaning | Bound | Read as |
|---|---|---|---|
| **Big-O** O(g(n)) | f(n) ≤ c·g(n) for large n | **Upper** bound | "at most" (worst case is usually quoted in O) |
| **Big-Omega** Ω(g(n)) | f(n) ≥ c·g(n) for large n | **Lower** bound | "at least" |
| **Big-Theta** Θ(g(n)) | Both O and Ω | **Tight** bound | "exactly, up to constants" |
| Little-o o(g(n)) | Strictly smaller growth | Strict upper | |
| Little-omega ω(g(n)) | Strictly larger growth | Strict lower | |

📝 Examples: 3n² + 5n + 2 = **O(n²)** = Θ(n²). Also 3n² + 5n + 2 = O(n³) (true, but not tight). log₂ n and log₁₀ n differ only by a constant, so all logarithms are O(log n).

**Growth order (slowest → fastest):**\
O(1) < O(log log n) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!) < O(nⁿ)

| n | log₂ n | n log₂ n | n² | 2ⁿ |
|---|---|---|---|---|
| 8 | 3 | 24 | 64 | 256 |
| 16 | 4 | 64 | 256 | 65,536 |
| 1,024 | 10 | 10,240 | ~10⁶ | ~10³⁰⁸ |

### 1.4 Best, average, worst case

- **Best case:** minimum time over all inputs of size n (linear search: target at the first position → O(1)).
- **Worst case:** maximum time (target absent → O(n)). Most commonly quoted, because it is a guarantee.
- **Average case:** expected time over all inputs (target equally likely anywhere → about n/2 comparisons → O(n)).
- **Amortised analysis:** average cost per operation over a **sequence** of operations. Example: appending to a dynamic array that doubles when full is **O(1) amortised**, even though one append occasionally costs O(n).

### 1.5 Counting loops (📝 frequent)

| Code pattern | Complexity |
|---|---|
| `for (i = 0; i < n; i++)` | O(n) |
| `for (i = 0; i < n; i++) for (j = 0; j < n; j++)` | O(n²) |
| `for (i = 0; i < n; i++) for (j = 0; j < i; j++)` | O(n²) (n(n − 1)/2 iterations) |
| `for (i = 1; i < n; i *= 2)` or `while (n > 1) n /= 2;` | **O(log n)** |
| `for (i = 0; i < n; i++) for (j = 1; j < n; j *= 2)` | **O(n log n)** |
| `for (i = 1; i * i <= n; i++)` | **O(√n)** |
| `for (i = 0; i < n; i++) for (j = 0; j < 100; j++)` | O(n) (inner loop is a constant) |
| Two separate loops of n one after another | O(n) + O(n) = O(n) |
| Recursive `f(n) = f(n − 1) + f(n − 1)` | O(2ⁿ) |

**Rules:** sequential statements → add (keep the largest); nested loops → multiply; constants are dropped.

### 1.6 Recurrences and the Master theorem

| Recurrence | Solution | Algorithm |
|---|---|---|
| T(n) = T(n/2) + 1 | **O(log n)** | Binary search |
| T(n) = T(n − 1) + 1 | O(n) | Linear recursion (factorial) |
| T(n) = 2T(n/2) + 1 | O(n) | Tree traversal, finding max recursively |
| T(n) = 2T(n/2) + n | **O(n log n)** | Merge sort, quick sort (best case) |
| T(n) = T(n − 1) + n | **O(n²)** | Quick sort worst case, selection sort |
| T(n) = 2T(n − 1) + 1 | **O(2ⁿ)** | Tower of Hanoi (2ⁿ − 1 moves) |
| T(n) = T(n − 1) + T(n − 2) + 1 | O(2ⁿ) (≈ 1.618ⁿ) | Naive Fibonacci |
| T(n) = 7T(n/2) + n² | O(n^2.81) | Strassen matrix multiplication |

**Master theorem:** for T(n) = a·T(n/b) + f(n), with a ≥ 1, b > 1, compare f(n) with **n^(log_b a)**:

| Case | Condition | Result |
|---|---|---|
| 1 | f(n) grows **slower** than n^(log_b a) | T(n) = Θ(n^(log_b a)) |
| 2 | f(n) = Θ(n^(log_b a)) | T(n) = Θ(n^(log_b a) · log n) |
| 3 | f(n) grows **faster** (plus a regularity condition) | T(n) = Θ(f(n)) |

**Examples:**\
T(n) = 4T(n/2) + n → n^(log₂ 4) = n² > n → case 1 → **Θ(n²)**\
T(n) = 2T(n/2) + n → n^(log₂ 2) = n = f(n) → case 2 → **Θ(n log n)**\
T(n) = 2T(n/2) + n² → n¹ < n² → case 3 → **Θ(n²)**\
T(n) = T(n/2) + 1 → n⁰ = 1 = f(n) → case 2 → **Θ(log n)**

### 1.7 Space complexity

Memory used by an algorithm as a function of n: fixed part (code, constants) + variable part (input-dependent data, **recursion stack**). Merge sort needs O(n) extra space; recursive binary search O(log n) stack; iterative binary search O(1). An algorithm that needs only O(1) extra space is **in-place**.

---

## 🟠 2. Arrays and linked lists

### 2.1 Arrays

- Elements of the same type in **contiguous** memory; index from 0. Address of a[i] = base + i × element size (2D formulas in `03_Programming_Notes` §6.2).
- **Access by index O(1)** (random access). **Insert/delete in the middle O(n)** (shifting). Search O(n) unsorted, O(log n) sorted.
- **Sparse matrix:** most elements are zero; store only non-zeros as (row, column, value) triplets or in linked form to save space.
- Special matrices: lower/upper triangular (n(n + 1)/2 non-zero elements), diagonal, tridiagonal (3n − 2 elements).

### 2.2 Linked lists

A **linked list** is a chain of **nodes**, each holding data and a pointer to the next node. Memory need not be contiguous; size can change at run time.

```
 Singly:    head -> [10 | •] -> [20 | •] -> [30 | NULL]

 Doubly:    NULL <- [• | 10 | •] <-> [• | 20 | •] <-> [• | 30 | •] -> NULL

 Circular:  head -> [10 | •] -> [20 | •] -> [30 | •] --+
              ^                                       |
              +---------------------------------------+
```

| Type | Feature | Use |
|---|---|---|
| **Singly linked** | Next pointer only; traverse one way | Stacks, simple lists |
| **Doubly linked** | Next + previous pointers; two-way traversal; delete a known node in O(1) | Browser back/forward, LRU cache |
| **Circular** | Last node points to the first | Round-robin scheduling, buffering |
| Circular doubly | Both | Deques |
| Header linked list | Extra dummy head node | Simplifies insertion/deletion code |

| Operation | Array | Singly linked list |
|---|---|---|
| Access k-th element | **O(1)** | O(n) |
| Insert/delete at beginning | O(n) | **O(1)** |
| Insert/delete at end | O(1) (if space) | O(n), or O(1) with a tail pointer |
| Insert/delete after a known node | O(n) | **O(1)** |
| Search | O(n) (O(log n) if sorted) | O(n) (**binary search not practical**) |
| Memory | Data only; may waste unused capacity | Extra pointer per node |
| Cache performance | Good (contiguous) | Poor (scattered nodes) |

**Classic operations:**
- **Reverse a singly linked list** iteratively with three pointers (prev, curr, next): O(n) time, O(1) space.
- **Find the middle:** slow pointer moves 1 step, fast pointer 2 steps; when fast reaches the end, slow is at the middle.
- **Detect a cycle:** Floyd's **tortoise and hare**: if slow and fast pointers ever meet, there is a loop.

---

## 🔴 3. Stack and expression conversion

### 3.1 Stack basics

A **stack** is a linear structure where insertion and deletion happen at one end, the **top**: **LIFO (Last In, First Out)**.

| Operation | Action | Time |
|---|---|---|
| `push(x)` | Add on top; on a full array stack → **overflow** | O(1) |
| `pop()` | Remove the top; on an empty stack → **underflow** | O(1) |
| `peek()` / `top()` | Read the top without removing | O(1) |
| `isEmpty()`, `isFull()` | Check state | O(1) |

- Array implementation: `top = -1` means empty; full when `top == MAX - 1`.
- Linked-list implementation: push/pop at the head; no overflow until memory runs out.

**Applications:** function calls and **recursion** (call stack) · **undo** in editors · browser **back** button · **parenthesis matching** · **expression conversion and evaluation** · **DFS** · backtracking (maze, N-Queens) · reversing a string.

📝 **Stack sequence question:** push 1, 2, 3 in order (pops allowed in between). Possible outputs include 3 2 1, 1 2 3, 2 1 3, 2 3 1, 1 3 2, but **3 1 2 is impossible** (after popping 3, the top is 2, not 1). The number of valid output orders of n elements is the **Catalan number** (2n)! / ((n + 1)! n!): n = 3 → **5**.

### 3.2 Notation

| Notation | Operator position | Example | Needs brackets? |
|---|---|---|---|
| **Infix** | Between operands | `A + B` | Yes |
| **Prefix (Polish)** | Before operands | `+ A B` | No |
| **Postfix (Reverse Polish)** | After operands | `A B +` | No |

**Precedence:** `^` (highest, **right-associative**) > `* /` > `+ -` (left-associative).

### 3.3 Infix → postfix algorithm

Scan left to right:
1. **Operand** → write it to the output.
2. **`(`** → push.
3. **`)`** → pop to the output until `(`; discard both brackets.
4. **Operator** → pop operators with **higher precedence** (or **equal** precedence and left-associative) to the output, then push the new operator.
5. At the end, pop everything left.

**Trace:** `A + B * ( C - D ) / E`

| Symbol | Stack | Output |
|---|---|---|
| A | | A |
| + | + | A |
| B | + | AB |
| * | + * | AB |
| ( | + * ( | AB |
| C | + * ( | ABC |
| - | + * ( - | ABC |
| D | + * ( - | ABCD |
| ) | + * | ABCD- |
| / | + / | ABCD-* (`*` popped: equal precedence, left-associative) |
| E | + / | ABCD-*E |
| end | | **ABCD-\*E/+** |

| Infix | Postfix | Prefix |
|---|---|---|
| `A + B * C` | `ABC*+` | `+A*BC` |
| `(A + B) * C` | `AB+C*` | `*+ABC` |
| `A * B + C * D` | `AB*CD*+` | `+*AB*CD` |
| `(A + B) * (C - D)` | `AB+CD-*` | `*+AB-CD` |
| `A ^ B ^ C` | `ABC^^` (right-associative) | `^A^BC` |
| `A + B * C - D / E` | `ABC*+DE/-` | `-+A*BC/DE` |

**Infix → prefix shortcut:** reverse the infix (swapping `(` and `)`), convert to postfix, then reverse the result. Or bracket fully and move each operator to the front of its bracket.

### 3.4 Evaluating postfix

Scan left to right: push operands; on an operator, **pop two** (first pop = right operand, second pop = left operand), compute, push the result.

**Example:** `6 2 3 + - 3 8 2 / + * 2 ^ 3 +`\
2 + 3 = 5 → 6 − 5 = 1 → 8 / 2 = 4 → 3 + 4 = 7 → 1 × 7 = 7 → 7 ^ 2 = 49 → 49 + 3 = **52**

**Prefix evaluation:** scan **right to left**; the first pop is the **left** operand.

### 3.5 Parenthesis matching

Push every opening bracket; on a closing bracket, the top must be the matching opener (pop it). Balanced if the stack is empty at the end. `{[()]}` ✓ · `{[(])}` ✗ · `((` ✗.

---

## 🔴 4. Queue and its variants

### 4.1 Linear queue

A **queue** inserts at the **rear** (enqueue) and deletes from the **front** (dequeue): **FIFO (First In, First Out)**. All operations O(1).

**Problem with a simple array queue:** after several dequeues, the front slots are empty but cannot be reused once `rear` reaches the end ("false overflow"). The **circular queue** fixes this.

### 4.2 Circular queue

```
          [0]  [1]  [2]  [3]  [4]
           E    -    -    C    D
           ^              ^
          rear           front          rear = (rear + 1) % n wraps around
```

| Condition | Test (array of size n) |
|---|---|
| Enqueue | `rear = (rear + 1) % n` |
| Dequeue | `front = (front + 1) % n` |
| **Full** | `(rear + 1) % n == front` (version that keeps one slot empty) |
| Empty | `front == rear` (same version), or `front == -1` in the counter version |
| Number of elements | `(rear − front + n) % n` |

📝 In the "one slot empty" version, a circular queue of size n holds at most **n − 1** elements.

### 4.3 Variants

| Variant | Description | Use |
|---|---|---|
| **Circular queue** | Rear wraps to the start | CPU scheduling, buffers |
| **Deque** (double-ended) | Insert/delete at **both** ends | Sliding-window problems, undo/redo |
| Input-restricted deque | Insert at one end, delete at both | |
| Output-restricted deque | Delete at one end, insert at both | |
| **Priority queue** | Highest (or lowest) priority served first, not FIFO | CPU priority scheduling, Dijkstra, Huffman; implemented with a **heap** |

**Priority queue implementations:**

| Implementation | Insert | Delete highest |
|---|---|---|
| Unsorted array | O(1) | O(n) |
| Sorted array | O(n) | O(1) |
| **Binary heap** | **O(log n)** | **O(log n)** |

**Applications of queues:** CPU and printer scheduling, **BFS**, buffers (keyboard, I/O), call-centre waiting lines, message queues between bank systems.

📝 A **queue can be built from two stacks** (enqueue on stack 1; to dequeue, if stack 2 is empty, move everything from stack 1 to stack 2, then pop stack 2). Amortised O(1) per operation. A stack can likewise be built from two queues.

---

## 🔴 5. Trees: terminology, binary trees and traversals

### 5.1 Terminology

```
                 A            <- root (level 0, depth 0)
               /   \
              B     C         <- level 1; B and C are siblings
             / \     \
            D   E     F       <- level 2; D, E, F are leaves (degree 0)
```

| Term | Meaning (on the tree above) |
|---|---|
| **Root** | Top node with no parent (A) |
| Parent / child | B is the parent of D and E |
| **Leaf (external node)** | Node with no children (D, E, F) |
| Internal node | Node with at least one child (A, B, C) |
| **Degree of a node** | Number of children (B = 2, C = 1) |
| Degree of a tree | Maximum node degree (2) |
| **Depth of a node** | Edges from the root to it (D = 2) |
| **Height of a node** | Edges on the longest path down to a leaf; **height of the tree** = height of the root (2) |
| Level | Root at level 0 (some books start at 1: check the question) |
| Ancestor / descendant | A is an ancestor of every node |
| Subtree | A node with all its descendants |
| Forest | A set of disjoint trees |

📝 A tree with n nodes has exactly **n − 1 edges**.

### 5.2 Types of binary tree

A **binary tree** is a tree where each node has **at most 2 children** (left and right).

| Type | Definition |
|---|---|
| **Full (strict / proper)** | Every node has **0 or 2** children |
| **Complete** | All levels completely filled **except possibly the last**, which is filled **from the left** (heaps are complete) |
| **Perfect** | All internal nodes have 2 children and **all leaves are at the same level** |
| **Degenerate (skewed)** | Every internal node has one child: behaves like a linked list (height n − 1) |
| **Balanced** | Heights of left and right subtrees of every node differ by at most a small amount (AVL: 1) |

### 5.3 Formulas (📝 numericals)

| Fact | Formula (root at level 0, height in edges) |
|---|---|
| Max nodes at level i | **2ⁱ** |
| Max nodes in a binary tree of height h | **2ʰ⁺¹ − 1** |
| Min nodes in a binary tree of height h | h + 1 (skewed) |
| Min height with n nodes | **⌈log₂(n + 1)⌉ − 1** = ⌊log₂ n⌋ |
| Max height with n nodes | n − 1 |
| Leaves vs nodes of degree 2 (any binary tree) | **n₀ = n₂ + 1** |
| Full binary tree with i internal nodes | Leaves = i + 1; total nodes = 2i + 1 |
| Perfect tree of height h | Leaves = 2ʰ |
| Complete binary tree with n nodes | Leaves = ⌈n/2⌉ |
| Number of distinct binary trees (unlabelled shapes) with n nodes | **Catalan: (2n)! / ((n + 1)! n!)** → 1, 2, **5**, 14, 42 for n = 1…5 |
| Labelled binary trees with n nodes | n! × Catalan(n) (n = 3 → 30) |
| Binary search trees with n distinct keys | Catalan(n) (n = 3 → 5) |
| Null pointers in a linked binary tree with n nodes | n + 1 |

**Example:** a binary tree has 20 leaves. How many nodes have two children? n₂ = n₀ − 1 = **19**.

### 5.4 Traversals

| Traversal | Order | Use |
|---|---|---|
| **Preorder** | **N**ode → **L**eft → **R**ight | Copy a tree; prefix expression |
| **Inorder** | **L**eft → **N**ode → **R**ight | **BST gives sorted order**; infix expression |
| **Postorder** | **L**eft → **R**ight → **N**ode | Delete/free a tree; postfix expression; directory sizes |
| **Level order** | Level by level, left to right (uses a **queue**) | BFS on trees, printing by level |

```
            A          Preorder  : A B D E C F G
          /   \        Inorder   : D B E A F C G
         B     C       Postorder : D E B F G C A
        / \   / \      Level     : A B C D E F G
       D   E F   G
```

All three depth-first traversals take O(n) time and O(h) stack space.

### 5.5 Rebuilding a tree from traversals

**Rule:** a unique binary tree is determined by **inorder + preorder** or **inorder + postorder**. **Preorder + postorder** is **not enough** in general (except for full binary trees).

**Example:** Preorder = A B D E C F G, Inorder = D B E A F C G
1. First of preorder = **A** = root. In inorder, left of A = {D, B, E}, right = {F, C, G}.
2. Next in preorder = **B** = root of the left part. Inorder D | B | E → D left, E right.
3. Next = **C** = root of the right part. Inorder F | C | G → F left, G right.
4. Result is the tree above; its postorder is **D E B F G C A**.

### 5.6 Expression trees

Leaves are operands, internal nodes are operators. For `(A + B) * (C - D)`: root `*`, left subtree `A + B`, right subtree `C - D`.\
Preorder → prefix `*+AB-CD` · inorder → infix · postorder → postfix `AB+CD-*`.

### 5.7 Threaded binary trees and other trees

- **Threaded binary tree:** the n + 1 null pointers are replaced by "threads" to the inorder predecessor/successor, so inorder traversal needs no stack or recursion.
- **General tree → binary tree:** left-child, right-sibling representation.
- **Trie (prefix tree):** each edge is a character; used for dictionaries, autocomplete, IP routing. Search time O(length of key).
- **Segment tree / Fenwick tree:** range queries (sum, minimum) in O(log n).

---

## 🔴 6. Binary search tree and balanced trees

### 6.1 Binary search tree (BST)

**BST property:** for every node, all keys in the **left** subtree are **smaller** and all keys in the **right** subtree are **larger**. Therefore **inorder traversal gives keys in sorted order**.

**Insert 50, 30, 70, 20, 40, 60, 80:**

```
              50
            /    \
          30      70
         /  \    /  \
        20  40  60   80          Inorder: 20 30 40 50 60 70 80
```

**Search:** compare with the root; go left if smaller, right if larger. **Minimum** = leftmost node; **maximum** = rightmost node.

**Deletion: three cases**
1. **Leaf** (e.g. 20): just remove it.
2. **One child:** replace the node with its child.
3. **Two children** (e.g. 50): replace its key with the **inorder successor** (smallest key in the right subtree = **60**) or the **inorder predecessor** (largest in the left = 40), then delete that node (which has at most one child).

| Operation | Average (balanced) | Worst (skewed) |
|---|---|---|
| Search, insert, delete | **O(log n)** | **O(n)** |

📝 Inserting **already sorted** keys (10, 20, 30, 40 …) produces a **skewed** tree with height n − 1, so every operation becomes O(n). Balanced trees prevent this.

### 6.2 AVL tree

An **AVL tree** (Adelson-Velsky and Landis, 1962) is a self-balancing BST where for every node the **balance factor = height(left) − height(right) ∈ {−1, 0, +1}**. Height is always O(log n), so search/insert/delete are O(log n).

After an insertion, find the first unbalanced node from the bottom and apply a rotation:

| Case | Inserted into | Fix |
|---|---|---|
| **LL** | Left subtree of the left child | **Single right rotation** |
| **RR** | Right subtree of the right child | **Single left rotation** |
| **LR** | Right subtree of the left child | **Left rotation on the child, then right rotation** (double) |
| **RL** | Left subtree of the right child | **Right rotation on the child, then left rotation** (double) |

```
 RR case: insert 10, 20, 30           Left rotation at 10
     10  (bf -2)                            20
       \                                   /  \
        20                     ===>       10   30
          \
           30
```

Insert 30, 20, 10 → LL → right rotation → root 20. Insert 10, 30, 20 → RL → double rotation → root 20.

📝 **Minimum nodes in an AVL tree of height h:** N(h) = N(h − 1) + N(h − 2) + 1, with N(0) = 1, N(1) = 2 → N(2) = 4, N(3) = 7, **N(4) = 12**, N(5) = 20. The maximum height of an AVL tree is about **1.44 log₂ n**.

### 6.3 Red-black tree

A self-balancing BST in which each node is red or black:
1. Every node is red or black.
2. The **root is black**.
3. Every leaf (NIL) is black.
4. A red node has **only black children** (no two reds in a row).
5. Every path from a node to its descendant NIL leaves has the **same number of black nodes** (black height).

Height ≤ **2 log₂(n + 1)**. It needs fewer rotations than AVL on insert/delete (AVL is more strictly balanced, so slightly faster lookups). Used in Java's `TreeMap`, C++ `std::map`, the Linux scheduler.

### 6.4 B-tree and B+ tree

Multi-way balanced search trees designed for **disks**: each node holds many keys (one disk block), so the tree is very shallow. A **B-tree of order m** has at most m children and m − 1 keys per node; every non-root internal node has at least ⌈m/2⌉ children; all leaves at the same level. **B+ trees** keep all data pointers in linked leaves and are used for **database indexes** and file systems. Details and order calculations: `02_DBMS_Notes` §13.3.

### 6.5 Other trees

- **Splay tree:** recently accessed node is moved to the root (amortised O(log n)); good for caches.
- **2-3 tree:** every internal node has 2 or 3 children (a B-tree of order 3).

---

## 🔴 7. Heap and priority queue

### 7.1 Binary heap

A **binary heap** is a **complete binary tree** that satisfies the **heap property**:
- **Max-heap:** every parent ≥ its children → the **maximum is at the root**.
- **Min-heap:** every parent ≤ its children → the **minimum is at the root**.

Because it is complete, it is stored in an **array** with no pointers:

| Relation | 0-based index | 1-based index |
|---|---|---|
| Left child of i | **2i + 1** | 2i |
| Right child of i | **2i + 2** | 2i + 1 |
| Parent of i | **⌊(i − 1)/2⌋** | ⌊i/2⌋ |
| Leaves (n elements) | indices ⌊n/2⌋ to n − 1 | ⌊n/2⌋ + 1 to n |

### 7.2 Heap operations

| Operation | How | Time |
|---|---|---|
| Find max/min | Read the root | **O(1)** |
| Insert | Add at the end, **sift up** (swap with parent while larger) | O(log n) |
| Delete max/min | Move the last element to the root, **sift down (heapify)** | O(log n) |
| **Build heap** from n elements | Heapify from the last internal node (⌊n/2⌋ − 1) down to the root | **O(n)** (not n log n) |
| Search for an arbitrary key | Scan | O(n) |

**Build max-heap from [4, 10, 3, 5, 1]:** last internal node is index 1 (value 10): children 5, 1 → fine. Index 0 (value 4): larger child 10 → swap → [10, 4, 3, 5, 1]; 4's children 5, 1 → swap with 5 → **[10, 5, 3, 4, 1]**.

```
         10
        /  \
       5    3
      / \
     4   1
```

### 7.3 Heap sort

1. Build a max-heap: O(n).
2. Repeat n − 1 times: swap the root (max) with the last element, shrink the heap by one, heapify the root: O(log n) each.

Total **O(n log n)** in best, average and worst cases; **in-place** (O(1) extra space); **not stable**.

### 7.4 Huffman coding (greedy, uses a min-heap)

**Huffman coding** builds an optimal **prefix-free** variable-length code: frequent characters get shorter codes.\
**Algorithm:** put all characters in a min-heap by frequency; repeatedly remove the two smallest, join them under a new node whose frequency is their sum, and insert it back; the final tree gives the codes (left = 0, right = 1).

**Example:** a:5, b:9, c:12, d:13, e:16, f:45 (100 characters)

| Character | Frequency | Code | Bits |
|---|---|---|---|
| f | 45 | 0 | 45 × 1 = 45 |
| c | 12 | 100 | 36 |
| d | 13 | 101 | 39 |
| a | 5 | 1100 | 20 |
| b | 9 | 1101 | 36 |
| e | 16 | 111 | 48 |
| **Total** | | | **224 bits** |

A fixed-length code needs 3 bits × 100 = 300 bits, so Huffman saves about 25%. Time **O(n log n)**.

---

## 🔴 8. Graphs: representation, BFS and DFS

### 8.1 Terminology

A **graph** G = (V, E) is a set of **vertices** (nodes) and **edges** (links).

| Term | Meaning |
|---|---|
| **Directed / undirected** | Edges have a direction (u → v) or not |
| **Weighted** | Edges carry a cost/distance |
| **Degree** | Edges at a vertex; directed graphs have **in-degree** and **out-degree** |
| Path / cycle | Sequence of edges / a path that returns to its start |
| **Connected** | A path exists between every pair of vertices (undirected) |
| Strongly connected | Directed path both ways between every pair |
| **DAG** | Directed Acyclic Graph (task scheduling, dependencies) |
| **Complete graph Kₙ** | Every pair connected: **n(n − 1)/2 edges** |
| Tree | Connected, acyclic, **n − 1 edges** |
| Sparse / dense | E close to V / E close to V² |
| Bipartite | Vertices split into two sets, edges only between sets (no odd cycle) |

📝 **Handshaking lemma:** sum of all degrees = **2E**, so the number of odd-degree vertices is always even.\
📝 Max edges: undirected simple graph n(n − 1)/2; directed graph n(n − 1).\
📝 **Euler path** uses every **edge** once (exists if 0 or 2 vertices have odd degree; an Euler circuit needs all even). **Hamiltonian path** visits every **vertex** once (NP-complete to find).

### 8.2 Representation

| Basis | Adjacency matrix | Adjacency list |
|---|---|---|
| Structure | V × V matrix; a[i][j] = 1 (or weight) if edge | Array of lists; list i holds i's neighbours |
| Space | **O(V²)** | **O(V + E)** |
| Check if edge (u, v) exists | **O(1)** | O(degree of u) |
| List all neighbours | O(V) | O(degree) |
| Best for | **Dense** graphs | **Sparse** graphs (most real graphs) |

For an undirected graph the matrix is **symmetric**. Other forms: incidence matrix (V × E), edge list.

### 8.3 Breadth-First Search (BFS)

Visit the start vertex, then **all its neighbours**, then their neighbours: **level by level**. Uses a **queue**.

```
   Graph (neighbours in alphabetical order):
        A
       / \             BFS from A: A B C D E F
      B   C            DFS from A: A B D E F C
     / \   \
    D   E---F
```

- Time **O(V + E)** with adjacency lists (O(V²) with a matrix).
- Finds the **shortest path (fewest edges) in an unweighted graph**.
- Uses: shortest path in unweighted graphs, level-order traversal, finding connected components, testing bipartiteness, web crawlers, social-network "degrees of separation", broadcasting in networks.

### 8.4 Depth-First Search (DFS)

Go **as deep as possible** along one branch, then **backtrack**. Uses a **stack** (or recursion).

- Time **O(V + E)**.
- Uses: **cycle detection**, **topological sort**, connected and strongly connected components, path finding, maze solving, detecting articulation points/bridges.
- Edge types in DFS of a directed graph: tree, back (→ cycle), forward, cross edges.

| Basis | BFS | DFS |
|---|---|---|
| Data structure | **Queue** | **Stack** / recursion |
| Order | Level by level | Deep first, then backtrack |
| Shortest path (unweighted) | ✅ Yes | ❌ No |
| Memory | More (whole frontier) | Less (one path) |
| Tree analogue | Level order | Preorder |
| Typical use | Shortest path, nearest neighbour | Cycles, topological sort, puzzles |

### 8.5 Topological sort

A **linear ordering** of the vertices of a **DAG** such that for every edge u → v, u comes before v (e.g. course prerequisites, build order, job scheduling).
- **Kahn's algorithm:** repeatedly output a vertex with **in-degree 0** and remove its edges (uses a queue).
- **DFS method:** order vertices by decreasing finishing time.
- Possible **only if the graph has no cycle**; a DAG may have several valid orders. Time O(V + E).

---

## 🔴 9. Shortest paths and minimum spanning trees

### 9.1 Shortest-path algorithms

| Algorithm | Problem | Negative edges? | Technique | Time |
|---|---|---|---|---|
| **BFS** | Single source, **unweighted** | – | Queue | O(V + E) |
| **Dijkstra** | Single source, weighted | **❌ No** | **Greedy** + min-priority queue | O((V + E) log V) with a binary heap; O(V²) with an array |
| **Bellman-Ford** | Single source | **✅ Yes**; detects negative cycles | **Dynamic programming**: relax all edges V − 1 times | O(V·E) |
| **Floyd-Warshall** | **All pairs** | ✅ Yes (no negative cycles) | Dynamic programming over intermediate vertices | **O(V³)** |
| DAG shortest path | Single source in a DAG | ✅ Yes | Topological order + relaxation | O(V + E) |

**Relaxation:** if dist[u] + w(u, v) < dist[v], then dist[v] = dist[u] + w(u, v).

**Dijkstra example** (undirected): A–B 4, A–C 2, B–C 1, B–D 5, C–D 8, C–E 10, D–E 2. Source A.

```
            4
       A ------- B
       |       / |
     2 |    1 /  | 5
       |     /   |
       C ------- D
       |    8    |
    10 |         | 2
       +--- E ---+
```

| Step | Vertex finalised | A | B | C | D | E |
|---|---|---|---|---|---|---|
| 0 | – | **0** | ∞ | ∞ | ∞ | ∞ |
| 1 | A | 0 | 4 | **2** | ∞ | ∞ |
| 2 | C (2) | 0 | **3** (via C) | 2 | 10 | 12 |
| 3 | B (3) | 0 | 3 | 2 | **8** (via B) | 12 |
| 4 | D (8) | 0 | 3 | 2 | 8 | **10** (via D) |
| 5 | E (10) | 0 | 3 | 2 | 8 | 10 |

Shortest distances from A: **B = 3 (A→C→B), C = 2, D = 8 (A→C→B→D), E = 10 (A→C→B→D→E)**.

📝 Dijkstra **fails with negative edge weights** because it finalises a vertex permanently and never revisits it. Routing protocol **OSPF uses Dijkstra**; **RIP uses Bellman-Ford** (see `01_Networking_Notes`).

### 9.2 Minimum spanning tree (MST)

A **spanning tree** of a connected, undirected graph is a subgraph that is a tree and includes **all V vertices** with exactly **V − 1 edges**. The **MST** is the spanning tree with the **minimum total edge weight**. Use: designing the cheapest network (cables connecting bank branches), clustering.

| Basis | **Kruskal** | **Prim** |
|---|---|---|
| Idea | Sort all edges; add the smallest edge that does **not form a cycle** | Start from one vertex; repeatedly add the cheapest edge connecting the tree to a **new** vertex |
| Grows | A **forest** that merges | A **single tree** |
| Cycle check | **Union-Find** (disjoint sets) | Not needed (only new vertices added) |
| Time | **O(E log E)** | O(E log V) with a binary heap; O(V²) with a matrix |
| Better for | **Sparse** graphs | **Dense** graphs |
| Technique | Greedy | Greedy |

**Kruskal on the graph above:** sorted edges B–C 1, A–C 2, D–E 2, A–B 4, B–D 5, C–D 8, C–E 10\
Take B–C (1) ✓ · A–C (2) ✓ · D–E (2) ✓ · A–B (4) ✗ cycle · B–D (5) ✓ → 4 edges = V − 1, stop.\
**MST = {B–C, A–C, D–E, B–D}, total weight = 10.**

**Prim from A:** A–C (2) → C–B (1) → B–D (5) → D–E (2): same MST, weight 10.

📝 If all edge weights are **distinct**, the MST is **unique**. The number of spanning trees of the complete graph Kₙ is **nⁿ⁻²** (Cayley's formula): K₄ has 16. Removing any MST edge disconnects the tree; adding any edge creates exactly one cycle.

---

## 🔴 10. Searching

### 10.1 Linear search

Check each element in turn. Works on **unsorted** data and linked lists.\
Best O(1) · average O(n) (≈ n/2 comparisons for a successful search) · worst O(n).

### 10.2 Binary search

Works only on a **sorted array** (needs random access, so not efficient on a linked list). Compare with the middle element and discard half the array each step.

```c
int binarySearch(int a[], int n, int key) {
    int low = 0, high = n - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;    /* avoids integer overflow of (low + high) */
        if (a[mid] == key) return mid;
        else if (a[mid] < key) low = mid + 1;
        else high = mid - 1;
    }
    return -1;                               /* not found */
}
```

**Trace:** a = [3, 8, 15, 23, 42, 56, 71, 89, 94], key = 71\
low 0, high 8 → mid 4 (42) < 71 → low = 5\
low 5, high 8 → mid 6 (**71**) → found after **2** comparisons.

- Time **O(log n)**: maximum comparisons = ⌊log₂ n⌋ + 1 (n = 9 → 4; n = 1,000 → **10**; n = 1,000,000 → 20).
- Space O(1) iterative, O(log n) recursive.
- Recurrence T(n) = T(n/2) + 1.

### 10.3 Other searches

| Search | Idea | Time |
|---|---|---|
| **Interpolation search** | Guesses the position from the key's value (like looking up a name in a phone book); needs sorted, **uniformly distributed** data | O(log log n) average, O(n) worst |
| Jump search | Jump √n steps, then linear search back | O(√n) |
| Exponential search | Find a range by doubling, then binary search | O(log n) |
| Hash table lookup | Compute the location directly | O(1) average |
| BST search | | O(log n) balanced, O(n) skewed |

---

## 🔴 11. Sorting

### 11.1 Terms

- **Stable sort:** keeps the original relative order of **equal** keys (important when sorting records by a second key, e.g. transactions by date then amount).
- **In-place:** needs only O(1) (or O(log n)) extra memory.
- **Internal** (data fits in RAM) vs **external** sorting (data on disk: external merge sort).
- **Comparison sort lower bound:** any comparison-based sort needs **Ω(n log n)** comparisons in the worst case. Counting, radix and bucket sort beat it by **not comparing** (they need assumptions about the keys).

### 11.2 Simple O(n²) sorts

**Bubble sort:** repeatedly compare **adjacent** elements and swap if out of order; after each pass the largest remaining element "bubbles" to the end. With a **swapped flag**, it stops early → best case **O(n)** on sorted input.

[5, 1, 4, 2, 8] → pass 1: **[1, 4, 2, 5, 8]** → pass 2: **[1, 2, 4, 5, 8]** → pass 3: no swaps → stop.\
Worst-case comparisons = n(n − 1)/2 (n = 5 → 10).

**Selection sort:** find the **minimum** of the unsorted part and swap it to the front.\
[64, 25, 12, 22, 11] → [**11**, 25, 12, 22, 64] → [11, **12**, 25, 22, 64] → [11, 12, **22**, 25, 64] → done.\
Always n(n − 1)/2 comparisons (O(n²) even for sorted input), but at most **n − 1 swaps** (fewest swaps of all simple sorts; good when writes are expensive). **Not stable.**

**Insertion sort:** take the next element and **insert** it into its correct place in the sorted left part (like arranging playing cards).\
[12, 11, 13, 5, 6] → [11, 12, 13, 5, 6] → [11, 12, 13, 5, 6] → [5, 11, 12, 13, 6] → [5, 6, 11, 12, 13].\
Best **O(n)** (already sorted), worst O(n²) (reverse sorted). **Stable, in-place, online**; the best choice for **small or nearly sorted** arrays.

### 11.3 Merge sort (divide and conquer)

1. **Divide** the array into two halves.
2. **Conquer:** sort each half recursively.
3. **Combine:** **merge** the two sorted halves (O(n)).

```
            [38 27 43 3 9 82 10]
             /                \
       [38 27 43 3]        [9 82 10]
        /       \           /      \
    [38 27]   [43 3]     [9 82]   [10]
     /  \      /  \       /  \
   [38] [27] [43] [3]   [9] [82]
     \  /      \  /       \  /
   [27 38]   [3 43]     [9 82]   [10]
        \       /           \      /
      [3 27 38 43]        [9 10 82]
              \              /
          [3 9 10 27 38 43 82]
```

T(n) = 2T(n/2) + n → **O(n log n) in all cases**; needs **O(n) extra space** (not in-place); **stable**. Best for **linked lists** and **external sorting** of huge files.

### 11.4 Quick sort (divide and conquer)

1. Choose a **pivot**.
2. **Partition:** put smaller elements to its left and larger ones to its right; the pivot is now in its **final position**.
3. Recursively sort the two parts (no merge step needed).

**Lomuto partition, last element as pivot:** [10, 80, 30, 90, 40, 50, 70], pivot 70 → **[10, 30, 40, 50, 70, 90, 80]**; 70 is at index 4, its final place.

| Case | When | Time |
|---|---|---|
| Best / average | Pivot splits the array roughly in half | **O(n log n)** |
| **Worst** | Pivot is always the smallest or largest: **already sorted (or reverse-sorted) input with the first/last element as pivot**, or all elements equal | **O(n²)** (T(n) = T(n − 1) + n) |

- Space O(log n) average (recursion stack); in-place; **not stable**.
- Avoid the worst case with a **random pivot** or **median-of-three**.
- In practice usually the fastest comparison sort (good cache behaviour, small constants).

### 11.5 Non-comparison sorts

| Sort | Idea | Time | Space | Condition |
|---|---|---|---|---|
| **Counting sort** | Count occurrences of each key, then compute positions | O(n + k) | O(k) | Integer keys in a small range 0…k |
| **Radix sort** | Sort digit by digit (LSD first) using a stable sort (counting) | O(d(n + k)) | O(n + k) | d-digit keys (account numbers, dates) |
| **Bucket sort** | Spread into buckets, sort each, concatenate | O(n + k) average, O(n²) worst | O(n + k) | Uniformly distributed values |

### 11.6 Comparison table (📝 memorise)

| Algorithm | Best | Average | Worst | Extra space | Stable | In-place | Method |
|---|---|---|---|---|---|---|---|
| Bubble | **n** | n² | n² | 1 | ✅ | ✅ | Exchange |
| Selection | n² | n² | n² | 1 | ❌ | ✅ | Selection |
| Insertion | **n** | n² | n² | 1 | ✅ | ✅ | Insertion |
| Merge | n log n | n log n | n log n | **n** | ✅ | ❌ | Merging |
| Quick | n log n | n log n | **n²** | log n | ❌ | ✅ | Partitioning |
| Heap | n log n | n log n | n log n | 1 | ❌ | ✅ | Selection (heap) |
| Shell | n log n | ~n^1.25–n^1.5 | n² (depends on gaps) | 1 | ❌ | ✅ | Insertion with gaps |
| Counting | n + k | n + k | n + k | k | ✅ | ❌ | Counting |
| Radix | d(n + k) | d(n + k) | d(n + k) | n + k | ✅ | ❌ | Digit-wise |

**Which sort when?**
- Nearly sorted or small data → **insertion sort**.
- Guaranteed O(n log n) with O(1) extra memory → **heap sort**.
- Guaranteed O(n log n) and stability, linked lists, external data → **merge sort**.
- General-purpose fastest in practice → **quick sort** (randomised). Library sorts use hybrids: **Timsort** (merge + insertion; Python, Java objects), **Introsort** (quick + heap + insertion; C++).
- Small integer range → **counting/radix sort**.

---

## 🟠 12. Hashing

### 12.1 Hash table

A **hash table** stores key-value pairs in an array; a **hash function** h(k) maps each key to an index (bucket). Search, insert and delete are **O(1) on average**, O(n) in the worst case (all keys collide).

**Good hash function:** fast, spreads keys uniformly, uses the whole key, deterministic.

| Method | h(k) | Note |
|---|---|---|
| **Division** | k mod m | Choose m a **prime** not close to a power of 2 |
| Multiplication | ⌊m × frac(k × A)⌋, 0 < A < 1 | Knuth suggests A ≈ 0.618 |
| Mid-square | Middle digits of k² | |
| Folding | Split k into parts and add them | Long keys (phone numbers) |

**Load factor α = n / m** (keys / table size). As α grows, collisions increase; tables are usually **resized (rehashed)** when α exceeds about 0.7–0.75.

### 12.2 Collision resolution

A **collision** happens when two keys hash to the same index.

**1. Separate chaining (open hashing):** each slot holds a linked list of all keys that hash there. α may exceed 1. Average search O(1 + α). Simple; deletion is easy.

**2. Open addressing (closed hashing):** all keys stay in the table itself (α ≤ 1); on a collision, **probe** for another slot.

| Probing | Sequence for attempt i | Problem |
|---|---|---|
| **Linear probing** | (h(k) + i) mod m | **Primary clustering**: long runs of occupied slots |
| **Quadratic probing** | (h(k) + i²) mod m | **Secondary clustering** (keys with the same h(k) follow the same path); may not reach every slot |
| **Double hashing** | (h₁(k) + i × h₂(k)) mod m | Best spread; h₂(k) must never be 0 |

**Example:** insert 23, 43, 13, 27 into a table of size 10 with h(k) = k mod 10.

| Method | 23 | 43 | 13 | 27 |
|---|---|---|---|---|
| Linear probing | 3 | 3 taken → **4** | 3, 4 taken → **5** | **7** |
| Quadratic probing | 3 | 3 + 1² = **4** | 3, 4 taken, 3 + 2² = **7** | 7 taken → 7 + 1² = **8** |
| Double hashing, h₂(k) = 7 − (k mod 7) | 3 | h₂ = 6 → 3 + 6 = **9** | h₂ = 1 → 3 + 1 = **4** | **7** |

📝 In open addressing, deleted slots are marked with a "**tombstone**" (deleted marker), not emptied, or later searches would stop too early.

### 12.3 Uses

Symbol tables in compilers, database **hash indexes** and hash joins, caches, password storage (with cryptographic hashes, see `06_Security_Notes`), duplicate detection, `HashMap`/`dict`. Hash tables are **not good for range queries or sorted output** (use a balanced BST or B+ tree).

---

## 🟠 13. Algorithm design paradigms

### 13.1 Divide and conquer

Split the problem into **independent** sub-problems of the same type, solve them recursively, and combine the results.\
Examples: **merge sort, quick sort, binary search**, Strassen's matrix multiplication, closest pair of points, Karatsuba multiplication, finding max and min together (3n/2 − 2 comparisons).

### 13.2 Greedy method

At each step, take the choice that looks **best right now** (locally optimal) and never reconsider it. Works only when the problem has the **greedy-choice property** and **optimal substructure**.

Examples: **Kruskal, Prim, Dijkstra, Huffman coding, fractional knapsack, activity selection**, job sequencing with deadlines, coin change with standard denominations.

**Fractional knapsack:** capacity W = 50; items (value, weight) = (60, 10), (100, 20), (120, 30).\
Value/weight ratios = 6, 5, 4 → take item 1 fully (60), item 2 fully (100), then 20/30 of item 3 (80) → maximum value **240**.

**Activity selection:** sort activities by **finishing time**; repeatedly pick the next activity that starts after the last chosen one finishes.

📝 Greedy fails for the **0/1 knapsack** (items cannot be split): use dynamic programming.

### 13.3 Dynamic programming (DP)

Solve problems with **overlapping sub-problems** and **optimal substructure** by solving each sub-problem **once** and storing the answer.
- **Memoisation (top-down):** recursion + cache.
- **Tabulation (bottom-up):** fill a table iteratively.

Naive recursive Fibonacci is O(2ⁿ); with DP it is **O(n)**.

**0/1 knapsack:** weights {1, 3, 4, 5}, values {1, 4, 5, 7}, capacity 7.\
Best choice = items with weights 3 and 4 → value 4 + 5 = **9**. DP table of size (n + 1) × (W + 1) → **O(nW)** time (pseudo-polynomial).

**Longest Common Subsequence (LCS):** X = "ABCBDAB", Y = "BDCABA" → length **4** (e.g. "BCBA"). Time O(mn).

**Matrix-chain multiplication:** A (10 × 30), B (30 × 5), C (5 × 60).\
(AB)C = 10·30·5 + 10·5·60 = 1,500 + 3,000 = **4,500** multiplications.\
A(BC) = 30·5·60 + 10·30·60 = 9,000 + 18,000 = 27,000. The order matters; DP finds the best in O(n³).

**Other DP problems:** Floyd-Warshall, Bellman-Ford, edit distance, longest increasing subsequence, coin change (number of ways / minimum coins), optimal BST, travelling salesman (O(n²2ⁿ)).

| Basis | Greedy | Dynamic programming | Divide and conquer |
|---|---|---|---|
| Choice | One local choice per step, never revised | Considers all choices via sub-problem results | Splits, solves, combines |
| Sub-problems | – | **Overlapping** (reused) | **Independent** |
| Optimal? | Only for some problems | Always (when optimal substructure holds) | Depends |
| Speed / memory | Fast, little memory | Slower, uses a table | Recursion |
| Example | Fractional knapsack, Dijkstra | 0/1 knapsack, LCS | Merge sort |

### 13.4 Backtracking and branch-and-bound

- **Backtracking:** build a solution step by step; as soon as a partial solution cannot lead to a valid one, **undo the last step** and try another option (DFS of the state-space tree). Examples: **N-Queens**, Sudoku, subset sum, graph colouring, Hamiltonian cycle, maze solving.
- **Branch and bound:** explores the state-space tree (often BFS/best-first) and **prunes** branches whose bound shows they cannot beat the best solution found so far. Used for optimisation: 0/1 knapsack, travelling salesman, job assignment.

**N-Queens:** place N queens on an N × N board so none attack each other; 4-Queens has **2** solutions, 8-Queens has **92**.

### 13.5 Other techniques

- **Brute force:** try every possibility (simple but slow).
- **Randomised algorithms:** use random choices (randomised quick sort). **Las Vegas** = always correct, random time; **Monte Carlo** = fixed time, may be wrong with small probability.
- **Two pointers / sliding window**, **prefix sums**: common O(n) tricks for array problems.

---

## 🟢 14. Complexity classes: P, NP, NP-complete

| Class | Meaning | Examples |
|---|---|---|
| **P** | Solvable in **polynomial time** by a deterministic algorithm | Sorting, shortest path, MST, matrix multiplication |
| **NP** | A proposed solution can be **verified** in polynomial time (nondeterministic polynomial) | All of P, SAT, Sudoku, subset sum |
| **NP-hard** | At least as hard as every NP problem (may not even be in NP) | Halting problem, optimisation TSP |
| **NP-complete** | In NP **and** NP-hard: the hardest problems in NP | **SAT** (first proved, **Cook 1971**), 3-SAT, vertex cover, clique, Hamiltonian cycle, TSP (decision version), graph 3-colouring, subset sum, 0/1 knapsack (decision) |

```
   If P ≠ NP (widely believed):
   +--------------------------------------------+
   |                    NP                      |
   |   +-----------+            +-----------+   |      NP-hard extends outside NP
   |   |     P     |            |NP-complete|---+-----> (e.g. the halting problem)
   |   +-----------+            +-----------+   |
   +--------------------------------------------+
```

- **P ⊆ NP.** Whether **P = NP** is the most famous open problem in computer science (a Clay Millennium Prize problem).
- **Reduction:** to prove a problem X is NP-complete, show X ∈ NP and reduce a known NP-complete problem to X in polynomial time.
- If **any one** NP-complete problem is solved in polynomial time, then **P = NP**.
- **Undecidable** problems cannot be solved by any algorithm at all, e.g. the **halting problem** (Turing, 1936).
- In practice, NP-hard problems are tackled with **approximation algorithms**, heuristics (genetic algorithms, simulated annealing) or exponential algorithms for small inputs.

---

## ⚠️ 15. Exam traps and quick revision

### Exam traps

1. Quick sort's worst case O(n²) occurs on **already sorted** input with the first/last element as pivot.
2. **Dijkstra fails with negative edges**; use Bellman-Ford (which also detects negative cycles).
3. Merge sort is **stable but not in-place**; heap sort is **in-place but not stable**; quick sort is neither stable nor guaranteed O(n log n).
4. **BFS uses a queue; DFS uses a stack.** BFS (not DFS) gives shortest paths in unweighted graphs.
5. Binary search needs a **sorted array**; it is not practical on a linked list.
6. **Build-heap is O(n)**, not O(n log n). Finding the max in a max-heap is O(1); searching an arbitrary key is O(n).
7. **Inorder** traversal of a BST gives **sorted** output.
8. Preorder + postorder **cannot** uniquely rebuild a binary tree; inorder plus either one can.
9. n₀ = n₂ + 1 in every binary tree.
10. Insertion sort and bubble sort (with a flag) are **O(n)** on sorted input; selection sort is always O(n²).
11. Selection sort makes the **fewest swaps** (n − 1).
12. Comparison sorts cannot beat **Ω(n log n)**; counting/radix sort can because they do not compare.
13. A tree with n nodes has **n − 1** edges; an MST of V vertices has **V − 1** edges.
14. Kruskal → sparse graphs (sort edges + union-find); Prim → dense graphs.
15. Linear probing → **primary** clustering; quadratic → **secondary** clustering.
16. Greedy solves **fractional** knapsack; **0/1** knapsack needs DP.
17. In a circular queue that keeps one slot empty, a size-n array holds **n − 1** elements.
18. `^` is **right-associative**: `A ^ B ^ C` → `ABC^^`.
19. All NP-complete problems are NP-hard, but not all NP-hard problems are in NP.
20. AVL balance factor must be −1, 0 or +1; minimum nodes for height 4 = 12.

### Quick revision table

| Topic | Remember |
|---|---|
| Growth order | 1 < log n < √n < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ |
| Master theorem | Compare f(n) with n^(log_b a): smaller → n^(log_b a); equal → × log n; larger → f(n) |
| Stack / queue | LIFO (push, pop, top) / FIFO (enqueue rear, dequeue front) |
| Postfix | Operands out; operators by precedence; `(` push; `)` pop to `(` |
| Tree formulas | 2ⁱ at level i · 2ʰ⁺¹ − 1 max nodes · n₀ = n₂ + 1 · Catalan 1, 2, 5, 14, 42 |
| Traversals | Pre N-L-R · In L-N-R · Post L-R-N · Level (queue) |
| Heap (0-based) | Children 2i + 1, 2i + 2 · parent ⌊(i − 1)/2⌋ |
| Graph traversal | BFS queue O(V + E) · DFS stack O(V + E) |
| Shortest path | Dijkstra (greedy, no negatives) · Bellman-Ford (DP, VE) · Floyd-Warshall (all pairs, V³) |
| MST | Kruskal O(E log E) · Prim O(E log V) · V − 1 edges · Kₙ has nⁿ⁻² spanning trees |
| Search | Linear O(n) · Binary O(log n), max ⌊log₂ n⌋ + 1 comparisons |
| Sorting | n log n: merge, heap, quick (avg) · stable: bubble, insertion, merge, counting, radix |
| Hashing | Division k mod m (m prime) · α = n/m · chaining vs open addressing |
| Paradigms | D&C: merge/quick/binary search · Greedy: Kruskal/Prim/Dijkstra/Huffman · DP: 0/1 knapsack/LCS/Floyd |
