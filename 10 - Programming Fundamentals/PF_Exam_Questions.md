# 👨‍💻 Programming Fundamentals: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 10):** C/C++ Data Types, Operators · Control Statements, Functions · Arrays, Strings, Pointers · Recursion, Structures, Unions · Storage Classes, Scope · Dynamic Memory Allocation · File Handling, Operator Precedence · Output Prediction · Compiler vs Interpreter · Java Basics (JVM, JRE, JDK)
> (Reference texts: Kernighan & Ritchie *The C Programming Language*; Balagurusamy *Programming in ANSI C*; Yashavant Kanetkar *Let Us C*; Herbert Schildt *Java: The Complete Reference*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = output prediction / trace problem (written exam favourite)
>
> Assume a typical 64-bit system: `int` = 4 bytes, `char` = 1, `float` = 4, `double` = 8, pointer = 8, unless stated otherwise.
>
> 🔗 OOP concepts (classes, inheritance, polymorphism, exceptions) are covered in `02 - Object-Oriented Programming`.

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Data Types, Operators, Precedence](#a1-data-types-operators-precedence)
  - [A2. Control Statements and Functions](#a2-control-statements-and-functions)
  - [A3. Arrays, Strings, Pointers](#a3-arrays-strings-pointers)
  - [A4. Recursion, Structures, Unions](#a4-recursion-structures-unions)
  - [A5. Storage Classes, Dynamic Memory, File Handling](#a5-storage-classes-dynamic-memory-file-handling)
  - [A6. Compiler vs Interpreter, Java Basics](#a6-compiler-vs-interpreter-java-basics)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. Data Types, Operators, Precedence

**1.** ⭐ The range of a signed `char` (8 bits) in C is:
- (a) 0 to 255
- (b) −128 to 127
- (c) −127 to 127
- (d) −256 to 255

<details><summary>Answer</summary>

**(b) −128 to 127.** `unsigned char`: 0 to 255. Whether plain `char` is signed is implementation-defined.
</details>

**2.** ⭐ 🧮 Output?
```c
int a = 10, b = 3;
printf("%d %d %.2f", a / b, a % b, (float)a / b);
```
- (a) 3 1 3.33
- (b) 3.33 1 3.33
- (c) 3 1 3.00
- (d) 3 0 3.33

<details><summary>Answer</summary>

**(a) 3 1 3.33:** integer division truncates; the cast makes the division floating-point.
</details>

**3.** 🧮 `printf("%d", -7 % 3);` prints (C99 and later):
- (a) 1
- (b) −1
- (c) 2
- (d) −2

<details><summary>Answer</summary>

**(b) −1:** the result of `%` has the sign of the dividend (since division truncates toward zero). `7 % -3` = 1.
</details>

**4.** ⭐ 🧮 Output?
```c
int x = 5;
int y = x++ + ++x;
```
- (a) y = 11
- (b) y = 12
- (c) Undefined behaviour
- (d) y = 10

<details><summary>Answer</summary>

**(c) Undefined behaviour:** `x` is modified twice without a sequence point. (Many compilers print 12, but exam answer: undefined.) Contrast: `int y = x++; y += ++x;` is well-defined.
</details>

**5.** ⭐ 🧮 Output?
```c
int i = 5;
printf("%d ", i++);
printf("%d ", ++i);
printf("%d", i);
```
- (a) 5 7 7
- (b) 6 7 7
- (c) 5 6 7
- (d) 6 6 7

<details><summary>Answer</summary>

**(a) 5 7 7:** post-increment returns old value (5, i becomes 6); pre-increment makes 7 and returns 7.
</details>

**6.** ⭐ Which operator has the highest precedence?
- (a) `*`
- (b) `+`
- (c) `()` / `[]` / `->` (postfix)
- (d) `=`

<details><summary>Answer</summary>

**(c) Postfix operators.** Order (high → low): postfix → unary (`! ~ ++ -- sizeof` cast `*` `&`) → `* / %` → `+ -` → `<< >>` → relational → `== !=` → `&` → `^` → `|` → `&&` → `||` → `?:` → assignment → `,`.
</details>

**7.** 🧮 Output?
```c
int a = 2, b = 3, c = 4;
printf("%d", a + b * c - c / b);
```
- (a) 13
- (b) 19
- (c) 12
- (d) 6

<details><summary>Answer</summary>

**(a) 13:** b·c = 12, c/b = 1 → 2 + 12 − 1 = 13.
</details>

**8.** 🧮 Output?
```c
int x = 0;
if (x = 5) printf("Yes"); else printf("No");
```
- (a) Yes
- (b) No
- (c) Compile error
- (d) Nothing

<details><summary>Answer</summary>

**(a) Yes:** `x = 5` is assignment, value 5 → true. Classic bug (should be `==`).
</details>

**9.** 🧮 Output?
```c
int a = 0, b = 5;
if (a && b++) {}
printf("%d", b);
```
- (a) 6
- (b) 5
- (c) 0
- (d) 1

<details><summary>Answer</summary>

**(b) 5:** **short-circuit**: `a` is 0, so `b++` is never evaluated. For `||`, the right side is skipped when the left is true.
</details>

**10.** 🧮 `printf("%d", 5 >> 1 | 2 << 1);` prints:
- (a) 6
- (b) 2
- (c) 4
- (d) 7

<details><summary>Answer</summary>

**(a) 6:** shifts bind tighter than `|`. 5 >> 1 = 2 (010), 2 << 1 = 4 (100); 010 | 100 = 110 = 6.
</details>

**11.** 🧮 Output?
```c
unsigned int u = 1;
int s = -1;
if (s < u) printf("less"); else printf("greater");
```
- (a) less
- (b) greater
- (c) Compile error
- (d) Undefined

<details><summary>Answer</summary>

**(b) greater:** `s` is converted to unsigned → 4294967295 > 1. Usual arithmetic conversions.
</details>

**12.** 🧮 `printf("%d", sizeof(3.14));` prints:
- (a) 4
- (b) 8
- (c) 2
- (d) 10

<details><summary>Answer</summary>

**(b) 8:** floating literals are `double` by default; `3.14f` is float (4). (Strictly `%zu` should be used for `sizeof`.)
</details>

## A2. Control Statements and Functions

**13.** ⭐ 🧮 Output?
```c
int i = 2;
switch (i) {
    case 1: printf("one ");
    case 2: printf("two ");
    case 3: printf("three ");
    default: printf("default");
}
```
- (a) two
- (b) two three default
- (c) two three
- (d) default

<details><summary>Answer</summary>

**(b) two three default:** no `break` → **fall-through**.
</details>

**14.** 🧮 How many times does the loop body execute?
```c
for (int i = 0; i < 10; i += 3) printf("*");
```
- (a) 3
- (b) 4
- (c) 10
- (d) 9

<details><summary>Answer</summary>

**(b) 4:** i = 0, 3, 6, 9.
</details>

**15.** A `do-while` loop executes its body:
- (a) Zero or more times
- (b) At least once
- (c) Exactly once
- (d) Never

<details><summary>Answer</summary>

**(b) At least once** (exit-controlled). `while` and `for` are entry-controlled.
</details>

**16.** 🧮 Output?
```c
int i;
for (i = 0; i < 5; i++);
printf("%d", i);
```
- (a) 0 1 2 3 4
- (b) 5
- (c) 4
- (d) Infinite loop

<details><summary>Answer</summary>

**(b) 5:** the `;` after `for` makes an empty body; printf runs once after the loop.
</details>

**17.** ⭐ In C, function arguments are passed by:
- (a) Reference always
- (b) Value (pointers allow simulating pass-by-reference)
- (c) Name
- (d) Result

<details><summary>Answer</summary>

**(b) Call by value.** C++ adds true references (`int &x`). Java: always pass-by-value (object references are copied).
</details>

**18.** 🧮 Output?
```c
void swap(int a, int b) { int t = a; a = b; b = t; }
int main() { int x = 1, y = 2; swap(x, y); printf("%d %d", x, y); }
```
- (a) 2 1
- (b) 1 2
- (c) 1 1
- (d) 2 2

<details><summary>Answer</summary>

**(b) 1 2:** copies are swapped. Use `swap(&x, &y)` with `int *a, int *b`.
</details>

**19.** `continue` inside a loop:
- (a) Exits the loop
- (b) Skips the rest of the current iteration and moves to the next
- (c) Exits the function
- (d) Restarts the program

<details><summary>Answer</summary>

**(b).** `break` exits the innermost loop/switch; `return` exits the function; `goto` jumps to a label.
</details>

**20.** An inline function in C++ is:
- (a) A function defined inside a class only
- (b) A request to the compiler to expand the function body at the call site
- (c) A recursive function
- (d) A function with no return

<details><summary>Answer</summary>

**(b).** Reduces call overhead; the compiler may ignore it. Macros (`#define`) are expanded by the preprocessor without type checking.
</details>

## A3. Arrays, Strings, Pointers

**21.** ⭐ For `int a[10];`, `a[i]` is equivalent to:
- (a) `*(a + i)`
- (b) `&a + i`
- (c) `*a + i`
- (d) `a + *i`

<details><summary>Answer</summary>

**(a) `*(a + i)`,** which also equals `*(i + a)` = `i[a]`.
</details>

**22.** 🧮 Output?
```c
int a[] = {10, 20, 30, 40, 50};
int *p = a;
printf("%d %d %d", *p, *(p + 2), *p + 2);
```
- (a) 10 30 12
- (b) 10 30 30
- (c) 10 20 12
- (d) 10 12 30

<details><summary>Answer</summary>

**(a) 10 30 12:** `*(p+2)` = a[2]; `*p + 2` = 10 + 2.
</details>

**23.** ⭐ 🧮 `int arr[20];` — what is `sizeof(arr) / sizeof(arr[0])`?
- (a) 80
- (b) 20
- (c) 4
- (d) 8

<details><summary>Answer</summary>

**(b) 20** (number of elements). Caution: inside a function where `arr` is a parameter, it decays to a pointer, so this trick fails.
</details>

**24.** 🧮 Output?
```c
char s[] = "Bank";
printf("%zu %zu", sizeof(s), strlen(s));
```
- (a) 4 4
- (b) 5 4
- (c) 4 5
- (d) 8 4

<details><summary>Answer</summary>

**(b) 5 4:** `sizeof` includes the terminating `'\0'`; `strlen` does not.
</details>

**25.** 🧮 Output?
```c
int x = 10;
int *p = &x;
int **q = &p;
**q = 20;
printf("%d", x);
```
- (a) 10
- (b) 20
- (c) Address of x
- (d) Error

<details><summary>Answer</summary>

**(b) 20:** `q` → `p` → `x`; double dereference modifies x.
</details>

**26.** ⭐ A pointer that points to memory that has been freed is a:
- (a) Null pointer
- (b) Dangling pointer
- (c) Void pointer
- (d) Wild pointer

<details><summary>Answer</summary>

**(b) Dangling pointer.** Wild pointer = uninitialized. Void pointer = generic (`void *`, must cast before dereference). Null pointer = points to nothing (`NULL`). Fix: set `p = NULL` after `free(p)`.
</details>

**27.** 🧮 `int *p;` and p holds address 1000. After `p++`, p holds (int = 4 bytes):
- (a) 1001
- (b) 1004
- (c) 1008
- (d) 1002

<details><summary>Answer</summary>

**(b) 1004:** pointer arithmetic scales by `sizeof(*p)`. For `char *` → 1001; `double *` → 1008.
</details>

**28.** `const int *p` vs `int * const p`:
- (a) Same
- (b) First: value pointed to is constant; second: pointer itself is constant
- (c) First: pointer constant; second: value constant
- (d) Both invalid

<details><summary>Answer</summary>

**(b).** Read right-to-left: `p` is a pointer to const int; `p` is a const pointer to int. `const int * const p` = both.
</details>

**29.** 🧮 Output?
```c
char *s = "HELLO";
printf("%s %c %c", s + 2, *(s + 1), s[4]);
```
- (a) LLO E O
- (b) HELLO E O
- (c) LLO H L
- (d) LO E O

<details><summary>Answer</summary>

**(a) LLO E O.** Note: modifying a string literal (`s[0] = 'J'`) is undefined behaviour; use `char s[] = "HELLO";` instead.
</details>

**30.** ⭐ Which function safely reads a line of input into a buffer with a size limit?
- (a) `gets()`
- (b) `fgets()`
- (c) `scanf("%s")`
- (d) `getch()`

<details><summary>Answer</summary>

**(b) `fgets(buf, size, stdin)`.** `gets()` has no bounds check (buffer overflow) and was removed in C11.
</details>

**31.** 🧮 For a 2-D array `int a[3][4];` stored in row-major order starting at address 2000, the address of `a[2][1]` is:
- (a) 2036
- (b) 2024
- (c) 2040
- (d) 2009

<details><summary>Answer</summary>

**(a) 2036:** base + (i × cols + j) × size = 2000 + (2 × 4 + 1) × 4 = 2000 + 36. C uses row-major; Fortran uses column-major.
</details>

## A4. Recursion, Structures, Unions

**32.** ⭐ 🧮 Output?
```c
int f(int n) { if (n <= 1) return 1; return n * f(n - 1); }
printf("%d", f(5));
```
- (a) 120
- (b) 24
- (c) 5
- (d) 720

<details><summary>Answer</summary>

**(a) 120** (5!).
</details>

**33.** 🧮 Output?
```c
void fun(int n) {
    if (n == 0) return;
    printf("%d ", n);
    fun(n - 1);
    printf("%d ", n);
}
fun(3);
```
- (a) 3 2 1
- (b) 3 2 1 1 2 3
- (c) 1 2 3 3 2 1
- (d) 3 2 1 3 2 1

<details><summary>Answer</summary>

**(b) 3 2 1 1 2 3:** prints on the way down, then again while the stack unwinds.
</details>

**34.** Recursion without a proper base case causes:
- (a) Heap overflow
- (b) Stack overflow
- (c) Compile error
- (d) Memory leak only

<details><summary>Answer</summary>

**(b) Stack overflow** (each call pushes an activation record).
</details>

**35.** ⭐ 🧮 What is `sizeof` the following union?
```c
union U { int i; char c; double d; };
```
- (a) 13
- (b) 8
- (c) 16
- (d) 4

<details><summary>Answer</summary>

**(b) 8:** a union's size = its largest member (plus alignment padding). Members share the same memory; only one is valid at a time.
</details>

**36.** ⭐ 🧮 What is `sizeof` the following struct (typical alignment)?
```c
struct S { char c; int i; char d; };
```
- (a) 6
- (b) 8
- (c) 12
- (d) 9

<details><summary>Answer</summary>

**(c) 12:** c (1) + 3 padding + i (4) + d (1) + 3 trailing padding. Reordering to `int i; char c; char d;` gives 8.
</details>

**37.** Accessing a structure member through a pointer uses:
- (a) `.`
- (b) `->`
- (c) `::`
- (d) `*.`

<details><summary>Answer</summary>

**(b) `p->x`,** equivalent to `(*p).x`.
</details>

**38.** `typedef` is used to:
- (a) Allocate memory
- (b) Create an alias name for an existing type
- (c) Define a macro
- (d) Declare a variable as constant

<details><summary>Answer</summary>

**(b).** e.g. `typedef struct Node Node;`. `enum` defines named integer constants (start at 0 by default).
</details>

## A5. Storage Classes, Dynamic Memory, File Handling

**39.** ⭐ The four storage classes in C are:
- (a) auto, register, static, extern
- (b) public, private, protected, default
- (c) int, char, float, double
- (d) local, global, heap, stack

<details><summary>Answer</summary>

**(a).** (C11 adds `_Thread_local`.) Default for local variables = `auto`.
</details>

**40.** ⭐ 🧮 Output?
```c
void count() { static int c = 0; c++; printf("%d ", c); }
int main() { count(); count(); count(); }
```
- (a) 1 1 1
- (b) 1 2 3
- (c) 0 1 2
- (d) 3 3 3

<details><summary>Answer</summary>

**(b) 1 2 3:** a `static` local is initialized once and keeps its value between calls.
</details>

**41.** Which storage class gives a variable default value 0, file/program lifetime and is declared in another file?
- (a) auto
- (b) register
- (c) extern
- (d) None

<details><summary>Answer</summary>

**(c) extern** (declaration; definition is elsewhere). `static` globals are limited to the file (internal linkage). `auto` locals hold garbage if uninitialized.
</details>

**42.** You cannot apply the `&` (address-of) operator to a ______ variable.
- (a) static
- (b) register
- (c) extern
- (d) global

<details><summary>Answer</summary>

**(b) register** (in C; it may live in a CPU register).
</details>

**43.** ⭐ `malloc` vs `calloc`:
- (a) Same
- (b) `calloc` initializes memory to zero and takes (count, size); `malloc` leaves it uninitialized and takes total bytes
- (c) `malloc` initializes to zero
- (d) `calloc` allocates on the stack

<details><summary>Answer</summary>

**(b).** `realloc` resizes; `free` releases. All allocate on the **heap**. Return `NULL` on failure.
</details>

**44.** ⭐ Allocating memory and never freeing it (losing the pointer) causes a:
- (a) Dangling pointer
- (b) Memory leak
- (c) Stack overflow
- (d) Segmentation fault always

<details><summary>Answer</summary>

**(b) Memory leak.** C++: every `new` needs `delete` (`new[]` → `delete[]`); prefer smart pointers (`unique_ptr`, `shared_ptr`). Java/Python use garbage collection.
</details>

**45.** The file-open mode that opens for appending (creating the file if needed) is:
- (a) "r"
- (b) "w"
- (c) "a"
- (d) "r+"

<details><summary>Answer</summary>

**(c) "a".** "r" = read (file must exist); "w" = write (truncates/creates); "r+" = read+write existing; "w+" truncate read+write; "a+" read+append; add "b" for binary.
</details>

**46.** Which function moves the file position indicator?
- (a) `ftell`
- (b) `fseek`
- (c) `feof`
- (d) `fclose`

<details><summary>Answer</summary>

**(b) `fseek(fp, offset, SEEK_SET/SEEK_CUR/SEEK_END)`.** `ftell` returns position; `rewind` goes to the start; `feof` tests end-of-file.
</details>

## A6. Compiler vs Interpreter, Java Basics

**47.** ⭐ Which translates the whole program before execution and reports all errors together?
- (a) Interpreter
- (b) Compiler
- (c) Assembler only
- (d) Loader

<details><summary>Answer</summary>

**(b) Compiler** (C, C++). Interpreter executes line by line, stops at the first error (Python, classic BASIC). Assembler translates assembly → machine code.
</details>

**48.** ⭐ The correct order of the C build process is:
- (a) Compiler → Preprocessor → Linker → Assembler
- (b) Preprocessor → Compiler → Assembler → Linker → Loader
- (c) Linker → Compiler → Loader
- (d) Assembler → Compiler → Preprocessor

<details><summary>Answer</summary>

**(b).** `.c` → (preprocessor) `.i` → (compiler) `.s` → (assembler) `.o` → (linker) executable → (loader) memory.
</details>

**49.** ⭐ The Java compiler converts source code into:
- (a) Machine code
- (b) Bytecode (.class) executed by the JVM
- (c) Assembly
- (d) C code

<details><summary>Answer</summary>

**(b) Bytecode,** which the JVM interprets/JIT-compiles → "Write Once, Run Anywhere".
</details>

**50.** ⭐ Relationship between JDK, JRE and JVM:
- (a) JVM ⊃ JRE ⊃ JDK
- (b) JDK ⊃ JRE ⊃ JVM
- (c) All are the same
- (d) JRE ⊃ JDK ⊃ JVM

<details><summary>Answer</summary>

**(b) JDK = JRE + development tools** (javac, javadoc, jdb); **JRE = JVM + class libraries**; **JVM** executes bytecode. (Since Java 11, Oracle no longer ships a separate JRE, but the concept is still asked.)
</details>

**51.** The JVM component that converts frequently used bytecode to native code at run time is the:
- (a) Class loader
- (b) JIT compiler
- (c) Garbage collector
- (d) Bytecode verifier

<details><summary>Answer</summary>

**(b) JIT (Just-In-Time) compiler.**
</details>

**52.** 🧮 Java output?
```java
String a = "hi";
String b = "hi";
String c = new String("hi");
System.out.println((a == b) + " " + (a == c) + " " + a.equals(c));
```
- (a) true true true
- (b) true false true
- (c) false false true
- (d) true false false

<details><summary>Answer</summary>

**(b) true false true:** literals share the **string pool**; `new` creates a separate object; `==` compares references, `equals` compares content.
</details>

**53.** 🧮 Java output?
```java
System.out.println(1 + 2 + "3" + 4 + 5);
```
- (a) 12345
- (b) 3345
- (c) 339
- (d) 15

<details><summary>Answer</summary>

**(b) 3345:** evaluated left to right: 1 + 2 = 3 → "3" + "3" = "33" → "334" → "3345".
</details>

**54.** The size of `int` in Java is:
- (a) Platform-dependent
- (b) Always 32 bits
- (c) 16 bits
- (d) 64 bits

<details><summary>Answer</summary>

**(b) Always 32 bits.** Java primitives: byte 8, short 16, int 32, long 64, float 32, double 64, char **16** (UTF-16), boolean (JVM-dependent).
</details>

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
