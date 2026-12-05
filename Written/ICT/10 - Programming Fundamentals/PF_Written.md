# 👨‍💻 Programming Fundamentals: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 10):** C/C++ Data Types, Operators · Control Statements, Functions · Arrays, Strings, Pointers · Recursion, Structures, Unions · Storage Classes, Scope · Dynamic Memory Allocation · File Handling, Operator Precedence · Output Prediction · Compiler vs Interpreter · Java Basics (JVM, JRE, JDK)
> (Reference texts: Kernighan & Ritchie *The C Programming Language*; Balagurusamy *Programming in ANSI C*; Yashavant Kanetkar *Let Us C*; Herbert Schildt *Java: The Complete Reference*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/04 - Structured and Object-Oriented Programming/Programming_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = output prediction / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)
>
> Assume a typical 64-bit system: `int` = 4 bytes, `char` = 1, `float` = 4, `double` = 8, pointer = 8, unless stated otherwise.
>
> 🔗 OOP concepts (classes, inheritance, polymorphism, exceptions) are covered in `02 - Object-Oriented Programming`.

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For output-prediction questions, **trace variables in a table** step by step. For programs, write clean code with comments and mention time complexity.

---

### Q1. ⭐⭐⭐ Differentiate Compiler, Interpreter and Assembler.

| Point | Compiler | Interpreter |
|---|---|---|
| Translation | Whole program at once | Line by line / statement by statement |
| Output | Object code / executable file | No separate object file |
| Execution speed | Fast (already translated) | Slower |
| Error reporting | After compiling the whole program | Stops at the first error |
| Memory | Needs more (object code) | Less |
| Re-run | No re-translation needed | Translated every time |
| Examples | C, C++, Go, Rust | Python, JavaScript (traditionally), Ruby, PHP |

**Assembler:** translates assembly language (mnemonics) into machine code.\
**Hybrid:** Java (compile to bytecode → JVM interprets + JIT); Python (compiles to `.pyc` bytecode → PVM).\
**Linker:** combines object files and libraries into an executable. **Loader:** loads it into memory for execution.

---

### Q2. ⭐⭐⭐ 🧮 Predict the output of the following programs.

**(a)**
```c
#include <stdio.h>
int main() {
    int a = 5, b = 10;
    a = a + b;   // 15
    b = a - b;   // 5
    a = a - b;   // 10
    printf("%d %d\n", a, b);
}
```
**Output:** `10 5` (swap without a temporary variable).

**(b)**
```c
int main() {
    int i = 1;
    while (i <= 10) {
        if (i % 4 == 0) break;
        if (i % 2 == 0) { i++; continue; }
        printf("%d ", i);
        i++;
    }
}
```
**Trace:** i=1 print 1 → i=2 skip → i=3 print 3 → i=4 break. **Output:** `1 3`

**(c)**
```c
int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int *p = arr + 1;
    printf("%d ", *p++);   // prints 2, p → arr[2]
    printf("%d ", *++p);   // p → arr[3], prints 4
    printf("%d", ++*p);    // arr[3] becomes 5, prints 5
}
```
**Output:** `2 4 5`

**(d)**
```c
#define SQUARE(x) x * x
int main() { printf("%d", SQUARE(2 + 3)); }
```
**Expansion:** `2 + 3 * 2 + 3` = 2 + 6 + 3 = **11** (not 25). Fix: `#define SQUARE(x) ((x) * (x))`.

**(e)**
```c
int main() {
    int x = 10;
    {
        int x = 20;
        printf("%d ", x);
    }
    printf("%d", x);
}
```
**Output:** `20 10` (inner block variable shadows the outer one).

**(f)**
```c
int main() {
    char str[] = "Bangladesh";
    char *p = str;
    p += 4;
    printf("%s %c %d", p, *p, (int)(p - str));
}
```
**Output:** `ladesh l 4`

---

### Q3. ⭐⭐⭐ Explain storage classes in C.

| Storage class | Storage | Default value | Scope | Lifetime | Linkage |
|---|---|---|---|---|---|
| `auto` | Stack (memory) | Garbage | Block | Until block exits | None |
| `register` | CPU register (if available) | Garbage | Block | Until block exits | None; no `&` |
| `static` (local) | Data segment | 0 | Block | Entire program | None |
| `static` (global) | Data segment | 0 | File | Entire program | Internal |
| `extern` | Data segment | 0 | Program (all files) | Entire program | External |

```c
// file1.c
int total = 100;            // definition (external linkage)
static int hidden = 5;      // visible only in file1.c

// file2.c
extern int total;           // declaration: refers to file1's total
void f() {
    static int calls = 0;   // keeps value across calls
    register int i;         // hint: keep in register
    auto int temp = 3;      // same as: int temp = 3;
}
```

**Memory layout of a C program:** Text (code) | Initialized data | BSS (uninitialized/zero) | Heap (grows up, malloc) | … | Stack (grows down, locals & calls).

---

### Q4. ⭐⭐⭐ Differentiate Structure and Union.

| Point | Structure | Union |
|---|---|---|
| Keyword | `struct` | `union` |
| Memory | Separate memory for each member | All members share one memory location |
| Size | ≥ sum of member sizes (+ padding) | Size of the largest member (+ padding) |
| Access | All members can hold values simultaneously | Only one member valid at a time |
| Modification | Changing one member doesn't affect others | Changing one overwrites the others |
| Initialization | Many members at once | Only the first member (or a designated one) |
| Use | Records (student, account) | Memory saving, variant data, type punning, hardware registers |

```c
struct Account { int id; float balance; char type; };   // sizeof = 12 (with padding)
union  Value   { int i; float f; char c; };             // sizeof = 4

union Value v;
v.i = 65;
printf("%c", v.c);   // 'A' on little-endian: shares the low byte
```

---

### Q5. ⭐⭐⭐ Explain pointers: declaration, arithmetic, pointer to pointer, pointers and arrays, and function pointers.

```c
int x = 10;
int *p = &x;        // p stores address of x
printf("%d", *p);   // dereference → 10
*p = 20;            // x becomes 20

int **pp = &p;      // pointer to pointer
**pp = 30;          // x becomes 30
```

**Pointer arithmetic:** `p + n` advances by `n * sizeof(*p)` bytes. Allowed: pointer ± integer, pointer − pointer (same array, gives element count), comparisons. Not allowed: pointer + pointer, multiplication.

**Pointers and arrays:**
```c
int a[5] = {1, 2, 3, 4, 5};
int *q = a;                         // a decays to &a[0]
for (int i = 0; i < 5; i++)
    printf("%d ", *(q + i));        // same as a[i]
```
Difference: `a` is a constant (cannot do `a++`); `q` is a variable. `sizeof(a)` = 20, `sizeof(q)` = 8.

**Function pointer:**
```c
int add(int a, int b) { return a + b; }
int (*fp)(int, int) = add;
printf("%d", fp(2, 3));   // 5  → used for callbacks, e.g. qsort comparator
```

**Types of pointers:** NULL, void (generic), wild (uninitialized), dangling (freed/out-of-scope memory).

---

### Q6. ⭐⭐ Explain dynamic memory allocation with an example.

| Function | Prototype | Purpose |
|---|---|---|
| `malloc` | `void *malloc(size_t bytes)` | Allocate uninitialized block |
| `calloc` | `void *calloc(size_t n, size_t size)` | Allocate n × size bytes, zero-initialized |
| `realloc` | `void *realloc(void *p, size_t new_size)` | Resize a block (may move it) |
| `free` | `void free(void *p)` | Release memory |

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n;
    scanf("%d", &n);
    int *arr = (int *)malloc(n * sizeof(int));
    if (arr == NULL) { printf("Allocation failed"); return 1; }

    for (int i = 0; i < n; i++) arr[i] = i * i;

    arr = (int *)realloc(arr, 2 * n * sizeof(int));   // grow
    // (production code: assign realloc to a temp pointer to avoid losing arr on failure)

    free(arr);
    arr = NULL;   // avoid dangling pointer
    return 0;
}
```

**C++ equivalent:** `int *a = new int[n]; … delete[] a;`

| Stack | Heap |
|---|---|
| Automatic allocation/deallocation | Manual (malloc/free, new/delete) or GC |
| Fast | Slower |
| Limited size | Large |
| Local variables, function calls | Dynamic data structures |
| No fragmentation | Can fragment |

---

### Q7. ⭐⭐⭐ Write a C program to check whether a number is prime, and to print the Fibonacci series.

```c
#include <stdio.h>
#include <stdbool.h>

bool isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; i * i <= n; i++)      // only up to √n → O(√n)
        if (n % i == 0) return false;
    return true;
}

void fibonacci(int n) {                    // first n terms, iterative O(n)
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) {
        printf("%ld ", a);
        long next = a + b;
        a = b;
        b = next;
    }
}

int fibRec(int n) {                        // recursive O(2^n)
    return n <= 1 ? n : fibRec(n - 1) + fibRec(n - 2);
}

int main() {
    printf("%d\n", isPrime(29));   // 1
    fibonacci(10);                 // 0 1 1 2 3 5 8 13 21 34
    return 0;
}
```

---

### Q8. ⭐⭐ Write programs for string operations without library functions: length, reverse, palindrome.

```c
#include <stdio.h>

int length(const char *s) {
    int n = 0;
    while (s[n] != '\0') n++;
    return n;
}

void reverse(char *s) {
    int i = 0, j = length(s) - 1;
    while (i < j) {
        char t = s[i]; s[i] = s[j]; s[j] = t;
        i++; j--;
    }
}

int isPalindrome(const char *s) {
    int i = 0, j = length(s) - 1;
    while (i < j)
        if (s[i++] != s[j--]) return 0;
    return 1;
}

int main() {
    char str[] = "madam";
    printf("%d %d\n", length(str), isPalindrome(str));   // 5 1
    reverse(str);
    printf("%s\n", str);                                 // madam
}
```

**Common `<string.h>` functions:** `strlen`, `strcpy`/`strncpy`, `strcat`/`strncat`, `strcmp` (returns <0, 0, >0), `strchr`, `strstr`, `strtok`.

---

### Q9. ⭐⭐ Explain recursion. Write recursive functions for factorial, GCD and Tower of Hanoi.

**Recursion:** a function calling itself; needs a **base case** and progress toward it. Each call uses a stack frame.

```c
long fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }          // O(n)

int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }       // Euclid, O(log min)

void hanoi(int n, char from, char to, char via) {                   // 2^n − 1 moves
    if (n == 0) return;
    hanoi(n - 1, from, via, to);
    printf("Move disk %d from %c to %c\n", n, from, to);
    hanoi(n - 1, via, to, from);
}
```

🧮 **Trace gcd(48, 18):** gcd(18, 12) → gcd(12, 6) → gcd(6, 0) → **6**.\
🧮 **Hanoi with n = 3:** 2³ − 1 = **7 moves**.

| Recursion | Iteration |
|---|---|
| Function calls itself | Loop repeats |
| Uses stack (overhead, risk of overflow) | No call overhead |
| Elegant for trees, divide & conquer | Usually faster, less memory |
| Base case terminates | Loop condition terminates |

**Tail recursion:** recursive call is the last operation; compilers can optimize it into a loop.

---

### Q10. ⭐⭐ Explain file handling in C with an example.

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("accounts.txt", "w");
    if (fp == NULL) { perror("open"); return 1; }
    fprintf(fp, "%d %s %.2f\n", 101, "Rahim", 5000.50);
    fclose(fp);

    fp = fopen("accounts.txt", "r");
    int id; char name[50]; float bal;
    while (fscanf(fp, "%d %49s %f", &id, name, &bal) == 3)
        printf("%d %s %.2f\n", id, name, bal);
    fclose(fp);
    return 0;
}
```

| Function | Purpose |
|---|---|
| `fopen` / `fclose` | Open / close |
| `fprintf` / `fscanf` | Formatted write / read |
| `fputc` / `fgetc`, `fputs` / `fgets` | Character / string I/O |
| `fwrite` / `fread` | Binary block I/O (structs) |
| `fseek`, `ftell`, `rewind` | Random access |
| `feof`, `ferror` | Status |

**Text vs binary files:** text files store human-readable characters (newline translation on some systems); binary files store raw bytes (exact memory image, compact, faster).

---

### Q11. ⭐⭐⭐ Explain JVM, JRE and JDK. Why is Java platform independent?

```
┌───────────────────────── JDK ───────────────────────────┐
│  Development tools: javac, java, javadoc, jar, jdb, …   │
│  ┌──────────────────────── JRE ──────────────────────┐  │
│  │  Class libraries (java.lang, java.util, …)        │  │
│  │  ┌─────────────────── JVM ─────────────────────┐  │  │
│  │  │ Class loader → Bytecode verifier →           │  │  │
│  │  │ Execution engine (Interpreter + JIT) + GC    │  │  │
│  │  │ Runtime areas: Heap, Stack, Method area, PC  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

| | JVM | JRE | JDK |
|---|---|---|---|
| Full form | Java Virtual Machine | Java Runtime Environment | Java Development Kit |
| Purpose | Executes bytecode | Runs Java programs | Develops and runs Java programs |
| Contains | Class loader, execution engine, GC | JVM + libraries | JRE + compiler & tools |
| Platform dependent? | Yes (one per OS) | Yes | Yes |

**Platform independence:** `javac` compiles source to **bytecode** (`.class`), which is not tied to any CPU. Each platform has its own JVM that executes the same bytecode → **WORA (Write Once, Run Anywhere)**. The bytecode is platform-independent; the JVM is not.

**Process:** `Hello.java` → `javac` → `Hello.class` (bytecode) → `java Hello` → JVM loads, verifies, interprets/JIT-compiles → native execution.

---

### Q12. ⭐⭐ Differentiate C, C++ and Java.

| Point | C | C++ | Java |
|---|---|---|---|
| Paradigm | Procedural | Multi-paradigm (procedural + OOP) | Object-oriented (+ functional since 8) |
| Translation | Compiled | Compiled | Compiled to bytecode + JVM |
| Platform | Dependent | Dependent | Independent (bytecode) |
| Memory management | Manual (malloc/free) | Manual (new/delete), RAII, smart pointers | Automatic garbage collection |
| Pointers | Yes | Yes | No explicit pointers (references) |
| Multiple inheritance | N/A | Yes (classes) | Only via interfaces |
| Operator overloading | No | Yes | No |
| Exception handling | No (error codes) | Yes | Yes (checked + unchecked) |
| Header files | Yes | Yes | No (packages, `import`) |
| Pass by | Value | Value and reference | Value (references copied) |

---

### Q13. ⭐⭐⭐ 📜 Write a program (any language) to print the common elements of two arrays and the total number of common elements. Assume the elements of each array are distinct. *(BB AD ICT 2025 written)*

**Algorithm (nested loops):** for each element of A, search B; on a match print it, increase the count and stop searching (elements are distinct, so there is at most one match).

```c
#include <stdio.h>

int main(void) {
    int a[] = {10, 20, 30, 40, 50};
    int b[] = {30, 60, 20, 70};
    int n = sizeof(a) / sizeof(a[0]);
    int m = sizeof(b) / sizeof(b[0]);
    int count = 0;

    printf("Common elements:");
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            if (a[i] == b[j]) {          /* elements are distinct, so stop at the first match */
                printf(" %d", a[i]);
                count++;
                break;
            }
        }
    }
    printf("\nTotal common elements: %d\n", count);
    return 0;
}
```

**Output (verified):**
```
Common elements: 20 30
Total common elements: 2
```

**Complexity:** O(n × m) time, O(1) extra space.

**Better approaches (mention for full marks):**
- **Sort both arrays, then two pointers:** O(n log n + m log m) time. Advance the pointer at the smaller value; equal values are common.
- **Hashing:** put A in a hash set, then look up each element of B: O(n + m) average time, O(n) space. In Python: `common = set(a) & set(b); print(sorted(common), len(common))`.

---

### Q14. ⭐⭐ 📜 Given two integers A and B, write a program to compute their least common multiple (LCM). *(BB Assistant Programmer 2023 written)*

**Formula:** LCM(a, b) = a × b / GCD(a, b). GCD by Euclid's algorithm: GCD(a, b) = GCD(b, a mod b), and GCD(a, 0) = a.

**Trace:** GCD(14, 8): 14 mod 8 = 6 → GCD(8, 6) → 8 mod 6 = 2 → GCD(6, 2) → 6 mod 2 = 0 → **2**.\
LCM = 14 / 2 × 8 = **56**.

```c
#include <stdio.h>

long gcd(long a, long b) {           /* Euclid: gcd(a, b) = gcd(b, a mod b) */
    while (b != 0) {
        long r = a % b;
        a = b;
        b = r;
    }
    return a;
}

int main(void) {
    long a, b;
    printf("Enter two positive integers: ");
    if (scanf("%ld %ld", &a, &b) != 2 || a <= 0 || b <= 0) {
        printf("Invalid input\n");
        return 1;
    }
    long lcm = a / gcd(a, b) * b;    /* divide first to avoid overflow */
    printf("LCM of %ld and %ld is %ld\n", a, b, lcm);
    return 0;
}
```

**Sample runs (verified):** input `14 8` → `LCM of 14 and 8 is 56`; input `21 6` → `LCM of 21 and 6 is 42`.

**Why this method:** Euclid's GCD takes O(log min(a, b)) steps. The brute-force alternative (start at max(a, b) and increase until both divide it) is correct but can take up to a × b steps. Dividing before multiplying avoids integer overflow.

---

# Part C: Last-Minute Cheat Sheet

- **Sizes (typical 64-bit):** char 1, short 2, int 4, long 8 (Linux)/4 (Windows), float 4, double 8, pointer 8. `sizeof(char)` is always 1.
- **Literals:** `3.14` is double; `3.14f` float; `'A'` is int in C (char in C++).
- **Integer division** truncates toward zero; `%` sign follows the dividend.
- **Increment:** `i++` returns old value; `++i` returns new. Modifying a variable twice between sequence points → undefined.
- **Short-circuit:** `&&` stops at first false, `||` at first true.
- **Precedence (high → low):** postfix → unary → `* / %` → `+ -` → `<< >>` → `< <= > >=` → `== !=` → `&` → `^` → `|` → `&&` → `||` → `?:` → `= += …` → `,`. Unary, `?:` and assignment are right-to-left.
- **Mixed signed/unsigned** comparisons convert signed to unsigned.
- **switch** without `break` falls through. `do-while` runs at least once.
- **Arrays:** `a[i] == *(a + i)`; name decays to pointer (not in `sizeof`, `&`). Row-major address = base + (i·cols + j)·size.
- **Strings:** `sizeof("Bank")` = 5; `strlen` = 4. Use `fgets`, never `gets`.
- **Pointers:** `p++` adds `sizeof(*p)`. Null / void / wild / dangling. `const int *p` (data const) vs `int *const p` (pointer const).
- **Macros:** textual substitution; parenthesize: `#define SQ(x) ((x)*(x))`.
- **Recursion:** needs base case; uses stack; Hanoi moves = 2ⁿ − 1; recursive Fibonacci O(2ⁿ).
- **Struct size** includes padding; **union size** = largest member.
- **Storage classes:** auto (stack, garbage), register (no &), static (once, 0, persists), extern (other file).
- **Memory layout:** text | data | BSS | heap ↑ … ↓ stack.
- **Dynamic memory:** malloc (uninit), calloc (zeroed), realloc, free. Leak = never freed. Dangling = used after free.
- **File modes:** r, w (truncate), a (append), r+, w+, a+, add b for binary. fseek/ftell/rewind.
- **Build:** preprocessor → compiler → assembler → linker → loader.
- **Compiler** (whole program, fast exec) vs **interpreter** (line by line, stops at first error).
- **Java:** JDK ⊃ JRE ⊃ JVM; bytecode + JVM = platform independent; JIT speeds up; GC frees memory.
- **Java sizes:** byte 1, short 2, int 4, long 8, float 4, double 8, char 2, boolean ~1 bit (JVM-dependent).
- **Java strings:** `==` compares references, `.equals()` compares content; literals pooled; String is immutable (StringBuilder mutable).
- **Java `+`:** left to right; once a String appears, the rest concatenates (`1 + 2 + "3"` = "33").
- **Java `main`:** `public static void main(String[] args)`.
