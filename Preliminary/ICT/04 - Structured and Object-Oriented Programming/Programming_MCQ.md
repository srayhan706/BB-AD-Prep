# 👨‍💻 Structured & Object-Oriented Programming: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Structured and Object-Oriented Programming* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: C data types, operators, control flow, functions · Arrays, strings, pointers · Structures, unions, storage classes · Class, object, constructor · Inheritance, polymorphism, encapsulation, abstraction · Interface, exception handling, access modifiers · Java (JVM/JRE/JDK)
> (Reference texts: Kernighan & Ritchie *The C Programming Language*; E. Balagurusamy *Programming in ANSI C*; Herbert Schildt *Java: The Complete Reference*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Data Types, Operators, Precedence](#a1-data-types-operators-precedence)
  - [A2. Control Statements and Functions](#a2-control-statements-and-functions)
  - [A3. Arrays, Strings, Pointers](#a3-arrays-strings-pointers)
  - [A4. Recursion, Structures, Unions](#a4-recursion-structures-unions)
  - [A5. Storage Classes, Dynamic Memory, File Handling](#a5-storage-classes-dynamic-memory-file-handling)
  - [A6. Compiler vs Interpreter, Java Basics](#a6-compiler-vs-interpreter-java-basics)
  - [A7. Class, Object, Constructor, Destructor](#a7-class-object-constructor-destructor)
  - [A8. Inheritance, Polymorphism, Encapsulation](#a8-inheritance-polymorphism-encapsulation)
  - [A9. Abstraction, Overloading, Overriding, Abstract Class](#a9-abstraction-overloading-overriding-abstract-class)
  - [A10. Interface & Exception Handling](#a10-interface--exception-handling)
  - [A11. Access Modifiers & Keywords](#a11-access-modifiers--keywords)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. C Basics: Data Types, Operators, I/O](#b1-c-basics-data-types-operators-io)
  - [B2. Control Flow, Functions and Recursion](#b2-control-flow-functions-and-recursion)
  - [B3. Arrays, Strings and Pointers](#b3-arrays-strings-and-pointers)
  - [B4. Structures, Unions, Storage, Memory and Preprocessor](#b4-structures-unions-storage-memory-and-preprocessor)
  - [B5. OOP Concepts](#b5-oop-concepts)
  - [B6. Java and C++ Specifics, Exceptions](#b6-java-and-c-specifics-exceptions)
  - [B7. Previous-Exam Questions](#b7-previous-exam-questions)

---

# Part A: Core MCQs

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

## A7. Class, Object, Constructor, Destructor

**55.** ⭐ Which of the following is **not** one of the four pillars of OOP?
- (a) Encapsulation
- (b) Inheritance
- (c) Compilation
- (d) Polymorphism

<details><summary>Answer</summary>

**(c) Compilation.** The four pillars: **Encapsulation, Abstraction, Inheritance, Polymorphism** (mnemonic **"A PIE"**).
</details>

**56.** ⭐ A **class** is best described as:
- (a) An instance of an object
- (b) A blueprint/template that defines attributes and methods
- (c) A memory location
- (d) A function

<details><summary>Answer</summary>

**(b) A blueprint.** An **object** is an instance of a class: it has **state** (fields), **behavior** (methods) and **identity**.
</details>

**57.** Memory for an object's instance variables is allocated when:
- (a) The class is declared
- (b) The object is created (instantiated)
- (c) The program is compiled
- (d) A method is called

<details><summary>Answer</summary>

**(b) When the object is created** (e.g. `new` in Java; objects live on the heap). A class declaration itself allocates no instance memory.
</details>

**58.** ⭐ A constructor:
- (a) Has a return type `void`
- (b) Has the same name as the class and no return type
- (c) Must be called explicitly
- (d) Can be declared `abstract`

<details><summary>Answer</summary>

**(b)** Same name as the class, **no return type** (not even void), called **automatically** at object creation. Cannot be `abstract`, `static` or `final` in Java.
</details>

**59.** If a class defines **no constructor**, the compiler provides:
- (a) A copy constructor only
- (b) A default (no-argument) constructor
- (c) A parameterized constructor
- (d) Nothing; it is a compile error

<details><summary>Answer</summary>

**(b) A default no-argument constructor.** Once you define **any** constructor, the default one is **no longer** generated.
</details>

**60.** ⭐ Which constructor is called in C++ for `Box b2 = b1;`?
- (a) Default constructor
- (b) Parameterized constructor
- (c) Copy constructor
- (d) Destructor

<details><summary>Answer</summary>

**(c) Copy constructor:** `Box(const Box &other)`. Also invoked when passing/returning objects by value.
</details>

**61.** Why must a C++ copy constructor take its argument **by reference**?
- (a) For speed only
- (b) Passing by value would call the copy constructor recursively (infinitely)
- (c) References are mandatory for all parameters
- (d) To allow modification of the source

<details><summary>Answer</summary>

**(b)** Pass-by-value would itself need a copy → infinite recursion.
</details>

**62.** ⭐ A **destructor** in C++:
- (a) Can be overloaded
- (b) Takes parameters
- (c) Has the name `~ClassName()`, no parameters, no return type
- (d) Is called when the object is created

<details><summary>Answer</summary>

**(c)** Exactly **one** destructor per class; cannot be overloaded; called automatically when the object goes out of scope or is `delete`d. Used to release resources.
</details>

**63.** 🖥️ (C++) What is the output?
```cpp
class A { public: A(){cout<<"A";} ~A(){cout<<"~A";} };
class B : public A { public: B(){cout<<"B";} ~B(){cout<<"~B";} };
int main(){ B obj; }
```
- (a) `AB~A~B`
- (b) `AB~B~A`
- (c) `BA~B~A`
- (d) `BA~A~B`

<details><summary>Answer</summary>

**(b) `AB~B~A`.** Constructors run **base → derived**; destructors run in **reverse** order (derived → base).
</details>

**64.** Java has no destructor. Which mechanism handles memory release?
- (a) `delete` operator
- (b) Garbage Collector
- (c) `free()` function
- (d) `~` method

<details><summary>Answer</summary>

**(b) Garbage Collector** reclaims unreachable objects. `finalize()` is deprecated; use **try-with-resources** / `close()` for resources.
</details>

**65.** ⭐ The `this` keyword refers to:
- (a) The parent class
- (b) The current object
- (c) A static variable
- (d) The main method

<details><summary>Answer</summary>

**(b) The current object.** Used to resolve name conflicts (`this.name = name`), call another constructor (`this(...)`), or pass the current object.
</details>

**66.** A `static` variable in a class is:
- (a) Separate for each object
- (b) Shared by all objects of the class
- (c) Allocated only inside methods
- (d) Always constant

<details><summary>Answer</summary>

**(b) Shared:** one copy per class (class variable). Static methods can be called without an object and **cannot use `this`** or access instance members directly.
</details>

**67.** Constructor chaining in Java within the same class uses:
- (a) `super()`
- (b) `this()`
- (c) `extends`
- (d) `chain()`

<details><summary>Answer</summary>

**(b) `this()`.** `super()` calls the parent constructor. Either must be the **first statement**; you cannot use both in one constructor.
</details>

## A8. Inheritance, Polymorphism, Encapsulation

**68.** ⭐ Inheritance represents which relationship?
- (a) HAS-A
- (b) IS-A
- (c) USES-A
- (d) PART-OF

<details><summary>Answer</summary>

**(b) IS-A** (Car IS-A Vehicle). **HAS-A** = composition/aggregation (Car HAS-A Engine).
</details>

**69.** ⭐ Java does **not** support multiple inheritance through classes mainly to avoid:
- (a) Memory leaks
- (b) The Diamond problem (ambiguity)
- (c) Slow compilation
- (d) Polymorphism

<details><summary>Answer</summary>

**(b) Diamond problem.** Java achieves multiple inheritance of type via **interfaces**. C++ allows it and resolves the diamond with **virtual base classes**.
</details>

**70.** Class C extends B, and B extends A. This is:
- (a) Multiple inheritance
- (b) Hierarchical inheritance
- (c) Multilevel inheritance
- (d) Hybrid inheritance

<details><summary>Answer</summary>

**(c) Multilevel.** Hierarchical = many children of one parent. Multiple = one child, many parents. Hybrid = combination.
</details>

**71.** The keyword used to inherit a class in Java is:
- (a) `implements`
- (b) `inherits`
- (c) `extends`
- (d) `super`

<details><summary>Answer</summary>

**(c) `extends`.** A class `implements` interfaces; an interface `extends` other interfaces.
</details>

**72.** ⭐ Which members of a superclass are **not inherited** (not accessible) in a subclass?
- (a) public
- (b) protected
- (c) private
- (d) default (same package)

<details><summary>Answer</summary>

**(c) private** members are not accessible in the subclass (accessible only via public/protected getters). **Constructors are also not inherited.**
</details>

**73.** ⭐ Polymorphism means:
- (a) One name, many forms
- (b) Data hiding
- (c) Many classes, one object
- (d) Code reuse only

<details><summary>Answer</summary>

**(a) One name, many forms.** Compile-time (static) = **overloading**; Run-time (dynamic) = **overriding**.
</details>

**74.** ⭐ Run-time polymorphism is achieved through:
- (a) Method overloading
- (b) Method overriding (dynamic method dispatch)
- (c) Constructor overloading
- (d) Operator overloading

<details><summary>Answer</summary>

**(b) Method overriding:** the call is resolved at run time based on the **actual object type**, not the reference type (late/dynamic binding).
</details>

**75.** 🖥️ What is printed?
```java
class Animal { void sound(){ System.out.print("Animal"); } }
class Dog extends Animal { void sound(){ System.out.print("Bark"); } }
public class T { public static void main(String[] a){ Animal x = new Dog(); x.sound(); } }
```
- (a) Animal
- (b) Bark
- (c) AnimalBark
- (d) Compile error

<details><summary>Answer</summary>

**(b) Bark:** dynamic dispatch uses the object type (Dog). This is **upcasting**.
</details>

**76.** In C++, to achieve run-time polymorphism, the base class function must be declared:
- (a) `static`
- (b) `virtual`
- (c) `inline`
- (d) `friend`

<details><summary>Answer</summary>

**(b) `virtual`.** Implemented with a **vtable** (virtual table) and **vptr**. In Java, all non-static, non-final, non-private methods are virtual by default.
</details>

**77.** ⭐ Encapsulation is achieved by:
- (a) Making all fields public
- (b) Making fields private and exposing public getters/setters
- (c) Using only static methods
- (d) Using inheritance

<details><summary>Answer</summary>

**(b)** Bundling data + methods in one unit and restricting direct access (**data hiding**). Example: Java Bean / POJO with private fields.
</details>

**78.** Data hiding is mainly provided by:
- (a) Inheritance
- (b) Access modifiers (`private`)
- (c) Polymorphism
- (d) Constructors

<details><summary>Answer</summary>

**(b) Access modifiers.**
</details>

**79.** Which is an example of **composition** (strong HAS-A)?
- (a) Department and Teacher (teacher can exist without department)
- (b) House and Room (room cannot exist without house)
- (c) Dog extends Animal
- (d) Interface implementation

<details><summary>Answer</summary>

**(b) House–Room.** Composition: part's lifetime depends on the whole. **Aggregation** (weak HAS-A): part can exist independently (Department–Teacher).
</details>

## A9. Abstraction, Overloading, Overriding, Abstract Class

**80.** ⭐ Abstraction means:
- (a) Showing all implementation details
- (b) Hiding implementation details and showing only essential features
- (c) Making variables private
- (d) Creating multiple objects

<details><summary>Answer</summary>

**(b)** "What it does" not "how." Achieved with **abstract classes** and **interfaces**. (Encapsulation = hiding *data*; abstraction = hiding *complexity*.)
</details>

**81.** ⭐ Method **overloading** requires methods with the same name but different:
- (a) Return types only
- (b) Parameter lists (number, type or order)
- (c) Access modifiers
- (d) Class names

<details><summary>Answer</summary>

**(b) Parameter lists.** Changing **only the return type** is **not** overloading → compile error.
</details>

**82.** 🖥️ Which call is made?
```java
void f(int x){ System.out.print("int"); }
void f(double x){ System.out.print("double"); }
... f(5);   f(5.0f);
```
- (a) int int
- (b) int double
- (c) double double
- (d) Compile error

<details><summary>Answer</summary>

**(b) int double.** `5` matches `int` exactly; `5.0f` (float) has no exact match, so it is **widened** to `double`.
</details>

**83.** ⭐ Method **overriding** rules in Java. Which is **false**?
- (a) Same name and same parameter list
- (b) Overriding method cannot have a weaker access modifier
- (c) `static` methods can be overridden
- (d) `final` methods cannot be overridden

<details><summary>Answer</summary>

**(c) is false.** Static methods are **hidden**, not overridden (method hiding, resolved at compile time). Private methods are not inherited, so not overridden either. Return type must be the same or a **covariant** (subclass) type.
</details>

**84.** ⭐ An **abstract class** in Java:
- (a) Can be instantiated
- (b) Cannot be instantiated, may have both abstract and concrete methods, and may have constructors
- (c) Cannot have constructors
- (d) Must have only abstract methods

<details><summary>Answer</summary>

**(b).** Its constructor runs when a subclass object is created. A class with even one abstract method must be declared abstract.
</details>

**85.** A subclass of an abstract class that does **not** implement all abstract methods must be:
- (a) final
- (b) static
- (c) declared abstract itself
- (d) private

<details><summary>Answer</summary>

**(c) Declared abstract.**
</details>

**86.** In C++, a class becomes abstract when it has at least one:
- (a) Static function
- (b) Pure virtual function (`virtual void f() = 0;`)
- (c) Friend function
- (d) Inline function

<details><summary>Answer</summary>

**(b) Pure virtual function.** C++ has no `abstract` keyword.
</details>

**87.** Which combination is **illegal** in Java?
- (a) `abstract` + `public`
- (b) `abstract` + `final`
- (c) `final` + `static`
- (d) `public` + `static`

<details><summary>Answer</summary>

**(b) abstract + final:** abstract must be overridden/extended, final forbids it. Also illegal: `abstract` + `private`, `abstract` + `static`.
</details>

**88.** Operator overloading is supported in:
- (a) Java
- (b) C++
- (c) Both
- (d) Neither

<details><summary>Answer</summary>

**(b) C++** (e.g. `operator+`). Java does not support user-defined operator overloading (only built-in `+` for String concatenation). Operators that **cannot** be overloaded in C++: `::`, `.`, `.*`, `?:`, `sizeof`.
</details>

## A10. Interface & Exception Handling

**89.** ⭐ By default, variables in a Java interface are:
- (a) private
- (b) protected
- (c) `public static final`
- (d) instance variables

<details><summary>Answer</summary>

**(c) `public static final`** (constants). Abstract methods are implicitly `public abstract`.
</details>

**90.** Since Java 8, an interface can contain:
- (a) Only abstract methods
- (b) `default` and `static` methods with bodies
- (c) Constructors
- (d) Instance variables

<details><summary>Answer</summary>

**(b) `default` and `static` methods** (Java 9 also allows `private` methods). Interfaces still cannot have constructors or instance state.
</details>

**91.** ⭐ A class can implement:
- (a) Only one interface
- (b) Multiple interfaces
- (c) No interface if it extends a class
- (d) Interfaces only if it is abstract

<details><summary>Answer</summary>

**(b) Multiple interfaces:** `class A extends B implements I1, I2 { }`.
</details>

**92.** An interface with **exactly one abstract method** is called a:
- (a) Marker interface
- (b) Functional interface
- (c) Abstract interface
- (d) Static interface

<details><summary>Answer</summary>

**(b) Functional interface** (e.g. `Runnable`, `Comparator`); usable with lambdas. A **marker interface** has no methods (e.g. `Serializable`, `Cloneable`).
</details>

**93.** ⭐ Which block **always executes** whether or not an exception occurs?
- (a) try
- (b) catch
- (c) finally
- (d) throw

<details><summary>Answer</summary>

**(c) finally** (except if `System.exit()` is called or the JVM crashes). Used for cleanup (closing files, connections).
</details>

**94.** ⭐ Difference between `throw` and `throws`:
- (a) Both are the same
- (b) `throw` explicitly throws an exception object; `throws` declares exceptions a method may throw
- (c) `throws` throws an object; `throw` declares
- (d) `throw` is used only for checked exceptions

<details><summary>Answer</summary>

**(b).** `throw new IllegalArgumentException("x");` vs `void read() throws IOException`.
</details>

**95.** ⭐ Which is a **checked** exception in Java?
- (a) `NullPointerException`
- (b) `ArithmeticException`
- (c) `IOException`
- (d) `ArrayIndexOutOfBoundsException`

<details><summary>Answer</summary>

**(c) `IOException`.** Checked exceptions (checked at compile time): IOException, SQLException, ClassNotFoundException, FileNotFoundException. Unchecked = `RuntimeException` and its subclasses.
</details>

**96.** The root class of all exceptions and errors in Java is:
- (a) `Exception`
- (b) `Error`
- (c) `Throwable`
- (d) `Object`

<details><summary>Answer</summary>

**(c) `Throwable`** → subclasses `Exception` and `Error`. (`Object` is the root of all classes.) `Error` (e.g. `OutOfMemoryError`, `StackOverflowError`) should normally not be caught.
</details>

**97.** 🖥️ What is the output?
```java
try { int x = 10 / 0; System.out.print("A"); }
catch (ArithmeticException e) { System.out.print("B"); }
finally { System.out.print("C"); }
System.out.print("D");
```
- (a) ABCD
- (b) BCD
- (c) BC
- (d) ACD

<details><summary>Answer</summary>

**(b) BCD.** `10/0` throws before "A"; caught → "B"; finally → "C"; normal flow continues → "D".
</details>

**98.** When multiple `catch` blocks are used, they should be ordered:
- (a) From most general to most specific
- (b) From most specific (subclass) to most general (superclass)
- (c) Any order
- (d) Alphabetically

<details><summary>Answer</summary>

**(b) Specific → general.** Putting `catch (Exception e)` first makes later catches unreachable → compile error.
</details>

**99.** 🖥️ What does this method return?
```java
int f() { try { return 1; } finally { return 2; } }
```
- (a) 1
- (b) 2
- (c) Compile error
- (d) Exception

<details><summary>Answer</summary>

**(b) 2.** `finally` runs before the method returns and its `return` overrides the try's return (bad practice, but legal).
</details>

## A11. Access Modifiers & Keywords

**100.** ⭐ Which Java access modifier gives the **most restricted** access?
- (a) public
- (b) protected
- (c) default (package-private)
- (d) private

<details><summary>Answer</summary>

**(d) private:** class only. Order (most → least restrictive): **private < default < protected < public**.
</details>

**101.** ⭐ A `protected` member in Java is accessible in:
- (a) Same class only
- (b) Same package only
- (c) Same package and subclasses in other packages
- (d) Everywhere

<details><summary>Answer</summary>

**(c) Same package + subclasses (even in other packages).**
</details>

**102.** If no access modifier is specified for a Java class member, it is:
- (a) private
- (b) public
- (c) package-private (default)
- (d) protected

<details><summary>Answer</summary>

**(c) Default (package-private):** accessible only within the same package. In C++, class members default to **private**, struct members to **public**.
</details>

**103.** A top-level Java class can be declared:
- (a) private
- (b) protected
- (c) public or default only
- (d) Any modifier

<details><summary>Answer</summary>

**(c) public or default.** (It can also be `abstract` or `final`.) Nested classes may be private/protected.
</details>

**104.** ⭐ The `final` keyword applied to a **class** means:
- (a) It cannot be instantiated
- (b) It cannot be inherited
- (c) All methods are static
- (d) It must be abstract

<details><summary>Answer</summary>

**(b) Cannot be inherited** (e.g. `String`). `final` variable = constant; `final` method = cannot be overridden.
</details>

**105.** In C++, a `friend` function:
- (a) Is a member of the class
- (b) Is not a member but can access private and protected members
- (c) Can only access public members
- (d) Is inherited

<details><summary>Answer</summary>

**(b).** Friendship is not inherited, not mutual and not transitive. It weakens encapsulation.
</details>

**106.** Which keyword refers to the **immediate parent class** object in Java?
- (a) this
- (b) super
- (c) parent
- (d) base

<details><summary>Answer</summary>

**(b) super:** `super.method()`, `super.field`, `super(args)`. (C# uses `base`.)
</details>

---

# Part B: Practice Set

## B1. C Basics: Data Types, Operators, I/O

**107.** ⭐ 🧮 What is the behaviour of this C code?
```c
int x = 10;
printf("%d %d", x++, ++x);
```
- (a) Prints `10 12`
- (b) Prints `11 12`
- (c) Prints `10 11`
- (d) Undefined behaviour

<details><summary>Answer</summary>

**(d) Undefined behaviour:** `x` is modified twice with no sequence point between the two arguments (argument evaluation is unsequenced). Compilers may print different results, so any fixed answer is wrong.
</details>

**108.** 🧮 `printf("%d", 10 / 3 * 3);` prints:
- (a) 10
- (b) 9
- (c) 3
- (d) 1

<details><summary>Answer</summary>

**(b) 9:** Integer division first: 10 / 3 = 3 (the fraction is discarded), then 3 × 3 = 9.
</details>

**109.** 🧮 Output?
```c
float f = 7 / 2;
printf("%.1f", f);
```
- (a) 3.5
- (b) 3.0
- (c) 4.0
- (d) 7.0

<details><summary>Answer</summary>

**(b) 3.0:** `7 / 2` is integer division (= 3) **before** the result is stored in the float. Write `7.0 / 2` to get 3.5.
</details>

**110.** 🧮 `printf("%d %c", 'A' + 2, 'a' - 32);` prints:
- (a) `67 A`
- (b) `C A`
- (c) `67 a`
- (d) `65 A`

<details><summary>Answer</summary>

**(a) `67 A`:** 'A' = 65, so 65 + 2 = 67 printed as `%d`. 'a' = 97, and 97 − 32 = 65 printed as `%c` is 'A'.
</details>

**111.** 🧮 `int a = 5, b = 2; printf("%d", a % b * a / b);` prints:
- (a) 2
- (b) 5
- (c) 12
- (d) 0

<details><summary>Answer</summary>

**(a) 2:** `%`, `*` and `/` have equal precedence and group left to right: (5 % 2) = 1 → 1 × 5 = 5 → 5 / 2 = 2.
</details>

**112.** ⭐ 🧮 `printf("%d", 3 > 2 > 1);` prints:
- (a) 1
- (b) 0
- (c) 3
- (d) 2

<details><summary>Answer</summary>

**(b) 0:** (3 > 2) evaluates to 1, then 1 > 1 is 0. C does not chain comparisons the way mathematics does (recent Clang versions even reject this line by default as a likely bug).
</details>

**113.** 🧮 On a system with 32-bit `unsigned int`, `unsigned int u = -1; printf("%u", u);` prints:
- (a) -1
- (b) 0
- (c) 4294967295
- (d) 65535

<details><summary>Answer</summary>

**(c) 4294967295:** −1 converts to UINT_MAX = 2³² − 1. Unsigned arithmetic wraps modulo 2ⁿ.
</details>

**114.** ⭐ 🧮 Output?
```c
int x = 0;
if (x = 5) printf("yes"); else printf("no");
```
- (a) yes
- (b) no
- (c) Compile error
- (d) Nothing

<details><summary>Answer</summary>

**(a) yes:** `x = 5` is an assignment whose value is 5 (non-zero, so true). A common bug: `==` was intended.
</details>

**115.** ⭐ 🧮 Output?
```c
int i = 0, j = 0;
if (i++ && j++) ;
printf("%d %d", i, j);
```
- (a) 1 1
- (b) 1 0
- (c) 0 0
- (d) 0 1

<details><summary>Answer</summary>

**(b) 1 0:** `i++` yields 0 (false), so `&&` short-circuits and `j++` never runs. `i` is still incremented to 1.
</details>

**116.** 🧮 `printf("%d", ~5);` prints:
- (a) -5
- (b) -6
- (c) 4
- (d) 250

<details><summary>Answer</summary>

**(b) -6:** In 2's complement, ~x = −x − 1, so ~5 = −6.
</details>

**117.** 🧮 `printf("%d", 6 & 3 ^ 5);` prints:
- (a) 7
- (b) 2
- (c) 1
- (d) 4

<details><summary>Answer</summary>

**(a) 7:** `&` binds tighter than `^`: (6 & 3) = 2, then 2 ^ 5 = 010 ^ 101 = 111 = 7.
</details>

**118.** 🧮 `printf("%x %o", 255, 8);` prints:
- (a) `ff 10`
- (b) `FF 8`
- (c) `255 10`
- (d) `ff 8`

<details><summary>Answer</summary>

**(a) `ff 10`:** `%x` is lower-case hexadecimal (`%X` gives FF); `%o` is octal, and 8 = 10₈.
</details>

**119.** 🧮 `printf("[%6.2f]", 3.14159);` prints:
- (a) `[3.14]`
- (b) `[  3.14]`
- (c) `[3.14  ]`
- (d) `[3.141590]`

<details><summary>Answer</summary>

**(b) `[  3.14]`:** Precision .2 gives "3.14" (4 characters); width 6 right-justifies it with two leading spaces. `%-6.2f` would left-justify.
</details>

**120.** Which is a **valid** C identifier?
- (a) `2total`
- (b) `my-var`
- (c) `_total1`
- (d) `int`

<details><summary>Answer</summary>

**(c) `_total1`:** Identifiers start with a letter or underscore and contain letters, digits and underscores. Keywords are reserved.
</details>

**121.** 🧮 Output?
```c
int x = 5;
printf("%d", x > 3 ? x < 10 ? 1 : 2 : 3);
```
- (a) 1
- (b) 2
- (c) 3
- (d) 5

<details><summary>Answer</summary>

**(a) 1:** It parses as `x > 3 ? (x < 10 ? 1 : 2) : 3`. Both conditions are true, giving 1.
</details>

**122.** 🧮 `int x = (1, 2, 3); printf("%d", x);` prints:
- (a) 1
- (b) 3
- (c) 6
- (d) Compile error

<details><summary>Answer</summary>

**(b) 3:** The comma operator evaluates left to right and yields the last value. The brackets matter: without them, `int x = 1, 2, 3;` is a syntax error.
</details>

**123.** ⭐ 🧮 `printf("%d", printf("hello"));` prints:
- (a) `hello`
- (b) `5hello`
- (c) `hello5`
- (d) `5`

<details><summary>Answer</summary>

**(c) `hello5`:** The inner `printf` runs first, printing "hello" and returning the number of characters (5), which the outer call then prints.
</details>

**124.** The correct format specifiers for `long long` and `long double` are:
- (a) `%ld` and `%lf`
- (b) `%lld` and `%Lf`
- (c) `%ll` and `%LF`
- (d) `%d` and `%f`

<details><summary>Answer</summary>

**(b) `%lld` and `%Lf`:** `%lf` is for `double` in `scanf`; in `printf`, `%f` already handles a double.
</details>

**125.** `sizeof(char)` in C is:
- (a) Always 1
- (b) 1 or 2 depending on the compiler
- (c) Always 2
- (d) Always 8

<details><summary>Answer</summary>

**(a) Always 1:** By definition `sizeof(char) == 1` byte; a byte is CHAR_BIT bits (almost always 8). The other type sizes are implementation-defined.
</details>

## B2. Control Flow, Functions and Recursion

**126.** ⭐ 🧮 Output?
```c
int x = 2;
switch (x) {
  case 1: printf("A");
  case 2: printf("B");
  case 3: printf("C"); break;
  default: printf("D");
}
```
- (a) B
- (b) BC
- (c) BCD
- (d) ABCD

<details><summary>Answer</summary>

**(b) BC:** Execution jumps to `case 2` and falls through to `case 3` until it hits `break`.
</details>

**127.** 🧮 `for (i = 0; i < 10; i += 3) printf("%d", i);` prints:
- (a) 0369
- (b) 036912
- (c) 0123456789
- (d) 369

<details><summary>Answer</summary>

**(a) 0369:** i takes 0, 3, 6, 9; then 12 fails the test i < 10.
</details>

**128.** ⭐ 🧮 Output?
```c
int i;
for (i = 0; i < 5; i++);
printf("%d", i);
```
- (a) 01234
- (b) 5
- (c) 4
- (d) 012345

<details><summary>Answer</summary>

**(b) 5:** The `;` after the `for` header is an empty loop body. The loop runs to completion, then `printf` runs once with i = 5.
</details>

**129.** 🧮 Output?
```c
int n = 10, c = 0;
while (n) { n /= 2; c++; }
printf("%d", c);
```
- (a) 3
- (b) 4
- (c) 5
- (d) 10

<details><summary>Answer</summary>

**(b) 4:** n: 10 → 5 → 2 → 1 → 0, giving four iterations. In general this is ⌊log₂ n⌋ + 1 (the number of bits in n).
</details>

**130.** A `break` inside the inner loop of two nested loops:
- (a) Exits both loops
- (b) Exits only the innermost loop
- (c) Exits the function
- (d) Restarts the outer loop

<details><summary>Answer</summary>

**(b) Exits only the innermost loop:** Leaving nested loops needs a flag, a `goto`, a `return`, or (in Java) a labelled `break`.
</details>

**131.** ⭐ 🧮 Output?
```c
void f(int *a, int b) { *a = *a + b; b = *a; }
int main() { int x = 3, y = 4; f(&x, y); printf("%d %d", x, y); }
```
- (a) 7 7
- (b) 7 4
- (c) 3 4
- (d) 3 7

<details><summary>Answer</summary>

**(b) 7 4:** `x` is passed by address, so the change persists. `y` is copied, so `b = *a` changes only the local copy.
</details>

**132.** 🧮 What does `f(1234)` return?
```c
int f(int n) { return n == 0 ? 0 : n % 10 + f(n / 10); }
```
- (a) 1234
- (b) 4321
- (c) 10
- (d) 24

<details><summary>Answer</summary>

**(c) 10:** It sums the digits: 4 + 3 + 2 + 1 = 10.
</details>

**133.** ⭐ 🧮 What does `g(48, 18)` return?
```c
int g(int a, int b) { return b == 0 ? a : g(b, a % b); }
```
- (a) 2
- (b) 6
- (c) 18
- (d) 144

<details><summary>Answer</summary>

**(b) 6:** Euclid's GCD: g(48, 18) → g(18, 12) → g(12, 6) → g(6, 0) = 6.
</details>

**134.** 🧮 How many numbers does `f(3)` print?
```c
void f(int n) { if (n > 0) { f(n - 1); printf("%d ", n); f(n - 1); } }
```
- (a) 3
- (b) 6
- (c) 7
- (d) 8

<details><summary>Answer</summary>

**(c) 7:** P(n) = 2P(n − 1) + 1 with P(0) = 0, giving 2ⁿ − 1 = 7 (the Tower of Hanoi pattern). It prints `1 2 1 3 1 2 1`.
</details>

**135.** The main purpose of a **function prototype** in C is to:
- (a) Allocate memory for the function
- (b) Let the compiler check argument types and the return type before the definition is seen
- (c) Make the function inline
- (d) Export the function to other programs

<details><summary>Answer</summary>

**(b) Let the compiler check argument types and the return type before the definition is seen:** Example: `int add(int, int);` placed before `main`.
</details>

**136.** `return 0;` from `main` conventionally means:
- (a) The program failed
- (b) Successful termination reported to the operating system
- (c) Restart the program
- (d) Nothing; it is ignored

<details><summary>Answer</summary>

**(b) Successful termination reported to the operating system:** A non-zero value (e.g. `EXIT_FAILURE`) signals an error to the shell or calling script.
</details>

**137.** Functions such as `printf` that accept a **variable number of arguments** are declared with:
- (a) `...` (an ellipsis), using the macros in `<stdarg.h>`
- (b) Function overloading
- (c) Default arguments
- (d) An array parameter

<details><summary>Answer</summary>

**(a) `...` (an ellipsis), using the macros in `<stdarg.h>`:** `va_list`, `va_start`, `va_arg` and `va_end` read the extra arguments.
</details>

## B3. Arrays, Strings and Pointers

**138.** ⭐ 🧮 Output (`%zu` prints a `size_t`)?
```c
char s[] = "hello";
printf("%zu %zu", sizeof(s), strlen(s));
```
- (a) 5 5
- (b) 6 5
- (c) 5 6
- (d) 8 5

<details><summary>Answer</summary>

**(b) 6 5:** `sizeof` counts the terminating '\0' (6 bytes); `strlen` counts characters before it (5).
</details>

**139.** ⭐ What happens here?
```c
char *p = "hello";
p[0] = 'H';
```
- (a) `p` becomes "Hello"
- (b) Compile error
- (c) Undefined behaviour: string literals must not be modified (often a crash)
- (d) Only the copy changes

<details><summary>Answer</summary>

**(c) Undefined behaviour: string literals must not be modified (often a crash):** The literal usually lives in read-only memory. Use `char p[] = "hello";` to get a modifiable copy.
</details>

**140.** ⭐ 🧮 Output?
```c
int a[] = {5, 10, 15};
int *p = a;
printf("%d ", *p++);
printf("%d", *p);
```
- (a) 5 10
- (b) 6 6
- (c) 10 10
- (d) 5 5

<details><summary>Answer</summary>

**(a) 5 10:** Postfix `++` binds tighter than `*`, but it yields the old pointer: `*p++` reads a[0] and then moves p to a[1]. `(*p)++` would increment the value instead.
</details>

**141.** 🧮 `int a[5] = {1, 2}; printf("%d", a[4]);` prints:
- (a) Garbage
- (b) 0
- (c) 2
- (d) Compile error

<details><summary>Answer</summary>

**(b) 0:** With a partial initialiser, the remaining elements are zero-initialised.
</details>

**142.** 🧮 `int a[10]; printf("%td", &a[7] - &a[2]);` prints:
- (a) 20
- (b) 5
- (c) 28
- (d) 7

<details><summary>Answer</summary>

**(b) 5:** Subtracting pointers gives the number of **elements** between them, not bytes.
</details>

**143.** 🧮 Output?
```c
int x = 10; int *p = &x; int **q = &p;
**q = 20;
printf("%d", x);
```
- (a) 10
- (b) 20
- (c) Address of x
- (d) Compile error

<details><summary>Answer</summary>

**(b) 20:** `*q` is `p`, and `**q` is `*p`, which is `x`.
</details>

**144.** A `void *` pointer:
- (a) Can be dereferenced directly
- (b) Is a generic pointer that must be cast before dereferencing
- (c) Always holds NULL
- (d) Points only to functions

<details><summary>Answer</summary>

**(b) Is a generic pointer that must be cast before dereferencing:** `malloc` returns `void *`. Pointer arithmetic on `void *` is not allowed in standard C.
</details>

**145.** For `int a[10];`, the statement `a++;` is:
- (a) Valid: it moves `a` to the next element
- (b) Invalid: an array name is not a modifiable lvalue
- (c) Valid only inside functions
- (d) Equivalent to `a[0]++`

<details><summary>Answer</summary>

**(b) Invalid: an array name is not a modifiable lvalue:** `a` decays to a pointer value but is not a pointer variable. With `int *p = a;`, `p++` is fine.
</details>

**146.** ⭐ `int *a[10];` and `int (*b)[10];` declare, respectively:
- (a) Pointer to an array; array of pointers
- (b) Array of 10 pointers to int; pointer to an array of 10 ints
- (c) Both are arrays of 10 ints
- (d) Both are pointers to int

<details><summary>Answer</summary>

**(b) Array of 10 pointers to int; pointer to an array of 10 ints:** `[]` binds tighter than `*`, so brackets are needed to make b a pointer.
</details>

**147.** The correct declaration of a pointer to a function taking two ints and returning int is:
- (a) `int *fp(int, int);`
- (b) `int (*fp)(int, int);`
- (c) `(int *)fp(int, int);`
- (d) `int fp*(int, int);`

<details><summary>Answer</summary>

**(b) `int (*fp)(int, int);`:** Option (a) declares a function that returns `int *`.
</details>

**148.** 🧮 `strcmp("apple", "banana")` returns:
- (a) 0
- (b) A negative value
- (c) A positive value
- (d) 1 always

<details><summary>Answer</summary>

**(b) A negative value:** 'a' < 'b' at the first differing character. 0 means the strings are equal.
</details>

**149.** 🧮 Output?
```c
char *s = "BANGLADESH";
printf("%s", s + 6);
```
- (a) BANGLA
- (b) DESH
- (c) ADESH
- (d) H

<details><summary>Answer</summary>

**(b) DESH:** `s + 6` points to index 6 (B0 A1 N2 G3 L4 A5 D6), and printing continues to '\0'.
</details>

**150.** 🧮 `printf("%c", *("ICT" + 1));` prints:
- (a) I
- (b) C
- (c) T
- (d) Compile error

<details><summary>Answer</summary>

**(b) C:** A string literal is an array, so `*("ICT" + 1)` is `"ICT"[1]`.
</details>

**151.** 🧮 With 4-byte `int`, `int a[3][4]; printf("%zu", sizeof(a));` prints:
- (a) 12
- (b) 48
- (c) 7
- (d) 16

<details><summary>Answer</summary>

**(b) 48:** 3 × 4 × 4 = 48 bytes. `sizeof(a[0])` (one row) = 16.
</details>

**152.** `strcpy(dest, src)` is risky because:
- (a) It is slow
- (b) It does not check that `dest` is large enough, which can cause a buffer overflow
- (c) It changes `src`
- (d) It ignores '\0'

<details><summary>Answer</summary>

**(b) It does not check that `dest` is large enough, which can cause a buffer overflow:** Use `strncpy`, `strlcpy` or `snprintf` with a size limit. Buffer overflows are a classic security bug.
</details>

## B4. Structures, Unions, Storage, Memory and Preprocessor

**153.** ⭐ 🧮 Output?
```c
#define SQ(x) x * x
printf("%d", SQ(2 + 3));
```
- (a) 25
- (b) 11
- (c) 10
- (d) 13

<details><summary>Answer</summary>

**(b) 11:** Plain text substitution: `2 + 3 * 2 + 3` = 2 + 6 + 3 = 11. Writing `#define SQ(x) ((x) * (x))` gives 25.
</details>

**154.** `#include <stdio.h>` vs `#include "myfile.h"`:
- (a) No difference
- (b) Angle brackets search the system include directories; quotes search the current/project directory first
- (c) Quotes are for C++ only
- (d) Angle brackets include the file twice

<details><summary>Answer</summary>

**(b) Angle brackets search the system include directories; quotes search the current/project directory first:** Both are handled by the preprocessor before compilation.
</details>

**155.** `#ifndef X` / `#define X` / `#endif` around a header file is used to:
- (a) Define a constant
- (b) Prevent the header from being included more than once (an include guard)
- (c) Make functions inline
- (d) Comment out code

<details><summary>Answer</summary>

**(b) Prevent the header from being included more than once (an include guard):** Many compilers also accept `#pragma once`.
</details>

**156.** 🧮 The maximum value of the bit-field `unsigned a : 3;` is:
- (a) 3
- (b) 7
- (c) 8
- (d) 255

<details><summary>Answer</summary>

**(b) 7:** 3 bits hold 0 to 2³ − 1 = 7.
</details>

**157.** 🧮 Output?
```c
enum color { RED, GREEN = 5, BLUE };
printf("%d %d", RED, BLUE);
```
- (a) 0 2
- (b) 0 6
- (c) 1 6
- (d) 0 5

<details><summary>Answer</summary>

**(b) 0 6:** Enumerators start at 0 and each continues from the previous value: RED = 0, GREEN = 5, BLUE = 6.
</details>

**158.** The `extern` keyword in C:
- (a) Allocates memory for a new global variable
- (b) Declares a variable that is defined in another file or elsewhere
- (c) Makes a variable constant
- (d) Makes a function private

<details><summary>Answer</summary>

**(b) Declares a variable that is defined in another file or elsewhere:** `static` at file scope does the opposite: it limits visibility to the current file.
</details>

**159.** ⭐ In a running C program, local variables, `malloc`'d blocks and initialised global variables are stored respectively in:
- (a) Heap, stack, BSS
- (b) Stack, heap, data segment
- (c) Data segment, stack, heap
- (d) Registers, heap, stack

<details><summary>Answer</summary>

**(b) Stack, heap, data segment:** Uninitialised globals and statics go in BSS (zero-filled). Code is in the text segment.
</details>

**160.** Calling `free()` twice on the same pointer causes:
- (a) Nothing
- (b) Undefined behaviour (a "double free", which can corrupt the heap)
- (c) A compile error
- (d) Automatic reallocation

<details><summary>Answer</summary>

**(b) Undefined behaviour (a "double free", which can corrupt the heap):** Setting the pointer to NULL after `free` prevents it, because `free(NULL)` is a no-op.
</details>

**161.** `realloc(p, newSize)`:
- (a) Always extends the block in place
- (b) Resizes the block, possibly moving it to a new address and copying the contents
- (c) Frees p and returns NULL always
- (d) Initialises new memory to zero

<details><summary>Answer</summary>

**(b) Resizes the block, possibly moving it to a new address and copying the contents:** Always use the returned pointer. If it returns NULL, the old block is still valid, so do not overwrite `p` directly.
</details>

**162.** The `volatile` qualifier tells the compiler that:
- (a) The variable is constant
- (b) The variable's value may change outside the program's control, so it must not be optimised away or cached
- (c) The variable is stored in ROM
- (d) The variable is thread-safe

<details><summary>Answer</summary>

**(b) The variable's value may change outside the program's control, so it must not be optimised away or cached:** It is used for hardware registers and variables changed by signal handlers. It does **not** provide atomicity.
</details>

**163.** Opening an existing file with `fopen(name, "w")`:
- (a) Appends to the end
- (b) Truncates the file to zero length
- (c) Fails because the file exists
- (d) Opens it read-only

<details><summary>Answer</summary>

**(b) Truncates the file to zero length:** Use "a" to append and "r+" to read and write without truncating. `fopen` returns NULL on failure.
</details>

**164.** `fgetc` returns an `int` rather than a `char` because:
- (a) It is faster
- (b) It must be able to return every character value plus the distinct value EOF (usually −1)
- (c) `char` is unsigned in C
- (d) Of historical accident only

<details><summary>Answer</summary>

**(b) It must be able to return every character value plus the distinct value EOF (usually −1):** Storing the result in a `char` can make the loop miss EOF or stop early on byte 0xFF.
</details>

## B5. OOP Concepts

**165.** Every object has three characteristics:
- (a) Class, method, variable
- (b) State, behaviour, identity
- (c) Public, private, protected
- (d) Constructor, destructor, copy

<details><summary>Answer</summary>

**(b) State, behaviour, identity:** State = field values, behaviour = methods, identity = a distinct existence (its own address or reference).
</details>

**166.** ⭐ **Dynamic (late) binding** means:
- (a) The method to call is chosen at compile time
- (b) The method to call is chosen at run time based on the actual object type
- (c) Variables are bound to memory at load time
- (d) Libraries are linked statically

<details><summary>Answer</summary>

**(b) The method to call is chosen at run time based on the actual object type:** This is how overriding/virtual functions work. Overloading uses static (early) binding.
</details>

**167.** ⭐ A Department and its Professors (professors can exist without the department) is an example of:
- (a) Composition
- (b) Aggregation
- (c) Inheritance
- (d) Dependency

<details><summary>Answer</summary>

**(b) Aggregation:** Aggregation is a weak HAS-A whose parts can outlive the whole. In composition (e.g. a House and its Rooms), the parts die with the whole.
</details>

**168.** ⭐ In Java, a **static** method:
- (a) Can use `this`
- (b) Belongs to the class and cannot directly access instance members
- (c) Must be overridden
- (d) Is called only through objects

<details><summary>Answer</summary>

**(b) Belongs to the class and cannot directly access instance members:** It has no `this`, because no object is involved. It is called as `ClassName.method()`.
</details>

**169.** Can a constructor be **private**?
- (a) No, never
- (b) Yes; it prevents outside instantiation, as in the Singleton pattern
- (c) Only in abstract classes
- (d) Only in interfaces

<details><summary>Answer</summary>

**(b) Yes; it prevents outside instantiation, as in the Singleton pattern:** Utility classes and factories also use private constructors.
</details>

**170.** Which statement is TRUE about constructors in Java?
- (a) Constructors are inherited
- (b) Constructors cannot be inherited, but a subclass can call one with `super(...)`
- (c) Constructors can be `abstract`
- (d) Constructors must return `void`

<details><summary>Answer</summary>

**(b) Constructors cannot be inherited, but a subclass can call one with `super(...)`:** Constructors have no return type at all. Writing `void` makes the method an ordinary method, not a constructor.
</details>

**171.** Can an **abstract class** have a constructor in Java?
- (a) No
- (b) Yes; it runs when a concrete subclass is instantiated
- (c) Only if it has no abstract methods
- (d) Only a private one

<details><summary>Answer</summary>

**(b) Yes; it runs when a concrete subclass is instantiated:** You still cannot write `new AbstractClass()` directly.
</details>

**172.** ⭐ In C++, when an object of a derived class is created, the constructors run:
- (a) Derived first, then base
- (b) Base first, then derived; destructors run in the reverse order
- (c) Only the derived constructor runs
- (d) In random order

<details><summary>Answer</summary>

**(b) Base first, then derived; destructors run in the reverse order:** The base part must exist before the derived part can be built.
</details>

**173.** ⭐ Why should a C++ base class with virtual functions have a **virtual destructor**?
- (a) To make the class abstract
- (b) So that deleting a derived object through a base-class pointer also calls the derived destructor
- (c) To speed up destruction
- (d) To prevent copying

<details><summary>Answer</summary>

**(b) So that deleting a derived object through a base-class pointer also calls the derived destructor:** Without it, `delete basePtr;` is undefined behaviour and typically leaks the derived part's resources.
</details>

**174.** A **pure virtual function** in C++ is declared as:
- (a) `virtual void f() {}`
- (b) `virtual void f() = 0;`
- (c) `void f() = virtual;`
- (d) `abstract void f();`

<details><summary>Answer</summary>

**(b) `virtual void f() = 0;`:** A class with at least one pure virtual function is abstract.
</details>

**175.** The C++ **diamond problem** (two copies of a common base class) is solved with:
- (a) Friend classes
- (b) Virtual inheritance (`class B : virtual public A`)
- (c) Templates
- (d) Operator overloading

<details><summary>Answer</summary>

**(b) Virtual inheritance (`class B : virtual public A`):** Virtual inheritance keeps a single shared A subobject. Java avoids the problem by allowing only single class inheritance.
</details>

**176.** ⭐ **Shallow copy** vs **deep copy**:
- (a) Shallow copies the pointers, so both objects share the same heap data; deep copy duplicates the pointed-to data
- (b) Shallow is slower
- (c) Deep copy copies only primitive fields
- (d) They are identical

<details><summary>Answer</summary>

**(a) Shallow copies the pointers, so both objects share the same heap data; deep copy duplicates the pointed-to data:** The default C++ copy constructor is shallow, which can cause double-delete. Classes owning resources need the Rule of Three/Five.
</details>

**177.** **Object slicing** in C++ happens when:
- (a) A derived object is assigned by value to a base object, losing the derived parts
- (b) An object is deleted twice
- (c) A pointer is cast to `void *`
- (d) A template is instantiated

<details><summary>Answer</summary>

**(a) A derived object is assigned by value to a base object, losing the derived parts:** Pass by reference or pointer to keep polymorphic behaviour.
</details>

**178.** Can a **static** method be overridden in Java?
- (a) Yes, like any method
- (b) No; a subclass static method with the same signature **hides** it (resolved at compile time)
- (c) Only if declared final
- (d) Only in interfaces

<details><summary>Answer</summary>

**(b) No; a subclass static method with the same signature **hides** it (resolved at compile time):** The reference type decides which static method runs, not the object type.
</details>

**179.** Since Java 5, an overriding method may return a **subtype** of the original return type. This is a:
- (a) Covariant return type
- (b) Contravariant parameter
- (c) Generic method
- (d) Bridge interface

<details><summary>Answer</summary>

**(a) Covariant return type:** Example: `Animal create()` in the parent can be overridden as `Dog create()`.
</details>

**180.** The first object-oriented programming language is generally considered to be:
- (a) C++
- (b) Smalltalk
- (c) Simula 67
- (d) Java

<details><summary>Answer</summary>

**(c) Simula 67:** Simula introduced classes and objects. Smalltalk (1970s) popularised the purely object-oriented style.
</details>

**181.** **Generics** (Java) and **templates** (C++) support:
- (a) Run-time polymorphism only
- (b) Parametric polymorphism: code written once for many types
- (c) Multiple inheritance
- (d) Garbage collection

<details><summary>Answer</summary>

**(b) Parametric polymorphism: code written once for many types:** Example: `List<String>`, `vector<int>`. Java generics use type erasure; C++ templates generate code for each type.
</details>

**182.** ⭐ Which feature lets the **same operator** work differently on different types, e.g. `+` on numbers and on strings?
- (a) Encapsulation
- (b) Overloading (ad-hoc polymorphism)
- (c) Abstraction
- (d) Inheritance

<details><summary>Answer</summary>

**(b) Overloading (ad-hoc polymorphism):** Java overloads `+` for String concatenation internally, but does not let programmers overload operators. C++ does.
</details>

## B6. Java and C++ Specifics, Exceptions

**183.** ⭐ The correct signature of Java's entry point is:
- (a) `public void main(String args)`
- (b) `public static void main(String[] args)`
- (c) `static int main(String[] args)`
- (d) `public static main(String[] args)`

<details><summary>Answer</summary>

**(b) `public static void main(String[] args)`:** It must be `static`, because the JVM calls it without creating an object.
</details>

**184.** In Java, an `int` **field** that is never initialised has the value ______, while an uninitialised **local** `int`:
- (a) 0; causes a compile error when used
- (b) Garbage; is 0
- (c) null; is 0
- (d) 0; is also 0

<details><summary>Answer</summary>

**(a) 0; causes a compile error when used:** Fields get default values (0, false, null). Local variables must be definitely assigned before use.
</details>

**185.** ⭐ Which Java class is **mutable and not synchronised** (fastest for building strings in one thread)?
- (a) String
- (b) StringBuffer
- (c) StringBuilder
- (d) CharSequence

<details><summary>Answer</summary>

**(c) StringBuilder:** `String` is immutable; `StringBuffer` is mutable and synchronised (thread-safe but slower).
</details>

**186.** ⭐ 🧮 Java output?
```java
String a = new String("BB");
String b = new String("BB");
System.out.println((a == b) + " " + a.equals(b));
```
- (a) true true
- (b) false true
- (c) false false
- (d) true false

<details><summary>Answer</summary>

**(b) false true:** `==` compares references (two distinct objects); `.equals()` compares contents.
</details>

**187.** ⭐ 🧮 Java: `System.out.println(1 + 2 + "3" + 4 + 5);` prints:
- (a) 15
- (b) 12345
- (c) 3345
- (d) 339

<details><summary>Answer</summary>

**(c) 3345:** Left to right: 1 + 2 = 3 (numeric), then "3" + "3" = "33", and after that everything is string concatenation: "3345".
</details>

**188.** 🧮 Java: `System.out.println(7 / 2 * 2.0);` prints:
- (a) 7.0
- (b) 6.0
- (c) 7
- (d) 6

<details><summary>Answer</summary>

**(b) 6.0:** `7 / 2` is integer division (3), then 3 × 2.0 = 6.0 (a double).
</details>

**189.** 🧮 Java: `char c = 'A'; c += 1; System.out.println(c);` prints:
- (a) 66
- (b) B
- (c) A1
- (d) Compile error

<details><summary>Answer</summary>

**(b) B:** Compound assignment includes an implicit cast back to `char`. Writing `c = c + 1;` would not compile.
</details>

**190.** 🧮 Java: `byte b = (byte) 130; System.out.println(b);` prints:
- (a) 130
- (b) -126
- (c) 126
- (d) -130

<details><summary>Answer</summary>

**(b) -126:** A byte ranges from −128 to 127; 130 − 256 = −126 (the value wraps).
</details>

**191.** 🧮 Java: `int[] a = new int[3]; System.out.println(a.length + a[1]);` prints:
- (a) 3
- (b) 4
- (c) 31
- (d) Runtime error

<details><summary>Answer</summary>

**(a) 3:** Array elements default to 0, so 3 + 0 = 3. Note that `length` is a field, not a method `length()`.
</details>

**192.** `ArrayIndexOutOfBoundsException` and `NullPointerException` are:
- (a) Checked exceptions
- (b) Unchecked (RuntimeException) exceptions
- (c) Errors
- (d) Compile-time errors

<details><summary>Answer</summary>

**(b) Unchecked (RuntimeException) exceptions:** Unchecked exceptions need no `throws` declaration. IOException and SQLException are checked.
</details>

**193.** Which of these is an **Error**, not an Exception, in Java?
- (a) IOException
- (b) ArithmeticException
- (c) StackOverflowError
- (d) ClassNotFoundException

<details><summary>Answer</summary>

**(c) StackOverflowError:** Errors (OutOfMemoryError, StackOverflowError) signal serious JVM problems that applications usually should not catch.
</details>

**194.** ⭐ Java's **try-with-resources** (Java 7) automatically:
- (a) Retries the block on failure
- (b) Closes resources that implement `AutoCloseable` at the end of the block
- (c) Catches every exception
- (d) Runs the block in a new thread

<details><summary>Answer</summary>

**(b) Closes resources that implement `AutoCloseable` at the end of the block:** Example: `try (BufferedReader r = new BufferedReader(...)) { ... }`. It replaces manual `finally { r.close(); }`.
</details>

**195.** ⭐ Which Java collection allows **one null key** and is **not synchronised**?
- (a) Hashtable
- (b) HashMap
- (c) TreeMap (natural ordering)
- (d) Vector

<details><summary>Answer</summary>

**(b) HashMap:** Hashtable allows no null keys or values and is synchronised (legacy). TreeMap rejects a null key under natural ordering.
</details>

**196.** A Java object becomes eligible for **garbage collection** when:
- (a) `System.gc()` is called
- (b) No live reference to it remains
- (c) Its method returns
- (d) It is declared final

<details><summary>Answer</summary>

**(b) No live reference to it remains:** `System.gc()` only **requests** collection; the JVM decides when to run it.
</details>

**197.** A Java **static block** executes:
- (a) Every time an object is created
- (b) Once, when the class is loaded, before `main`
- (c) Only when called explicitly
- (d) After the program ends

<details><summary>Answer</summary>

**(b) Once, when the class is loaded, before `main`:** It is used to initialise static data. Instance initialiser blocks run on each `new`.
</details>

**198.** In a Java constructor, a call to `super(...)` or `this(...)`:
- (a) Can appear anywhere
- (b) Must be the first statement
- (c) Must be the last statement
- (d) Is not allowed

<details><summary>Answer</summary>

**(b) Must be the first statement:** If you write neither, the compiler inserts `super()` automatically.
</details>

**199.** Which Java package is imported **automatically**?
- (a) java.util
- (b) java.io
- (c) java.lang
- (d) java.net

<details><summary>Answer</summary>

**(c) java.lang:** It contains String, Math, System, Object, the wrapper classes and Thread.
</details>

**200.** In C++, memory allocated with `new[]` must be released with:
- (a) `free()`
- (b) `delete`
- (c) `delete[]`
- (d) Nothing; it is garbage-collected

<details><summary>Answer</summary>

**(c) `delete[]`:** Mixing `new` with `free`, or `new[]` with `delete`, is undefined behaviour. Modern C++ prefers `std::vector` and smart pointers.
</details>

**201.** In C++, the default member access in a `class` and in a `struct` is:
- (a) public, public
- (b) private, public
- (c) private, private
- (d) protected, public

<details><summary>Answer</summary>

**(b) private, public:** This is the only difference between the two keywords; both can have methods and inheritance.
</details>

**202.** A C++ **reference** variable:
- (a) Can be NULL
- (b) Must be initialised when declared and cannot be reseated to refer to another object
- (c) Is the same as a pointer and supports arithmetic
- (d) Uses the `->` operator

<details><summary>Answer</summary>

**(b) Must be initialised when declared and cannot be reseated to refer to another object:** Example: `int &r = x;`. Afterwards, `r = y;` assigns y's value to x; it does not rebind r.
</details>

**203.** The C++ **scope resolution** operator is:
- (a) `.`
- (b) `->`
- (c) `::`
- (d) `:`

<details><summary>Answer</summary>

**(c) `::`:** Used for `std::cout`, `ClassName::staticMember`, and defining methods outside the class: `void A::f() {}`.
</details>

**204.** In C++, `catch (...)` catches:
- (a) Only `std::exception`
- (b) Any exception type
- (c) No exception
- (d) Only integer exceptions

<details><summary>Answer</summary>

**(b) Any exception type:** Place it last, after the specific handlers.
</details>

## B7. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025**, **BB Assistant Programmer 2023** and **49th BCS Computer Science (2025)** papers. Every output was checked by compiling and running the code. Already in this bank: `do-while` runs at least once (Q15), `continue` (Q19), encapsulation and data hiding (Q77, Q78).

**205.** ⭐ 🧮 📜 Output? *(BB AD ICT 2025)*
```cpp
int fun(int *p) { *p = *p + 10; return *p; }
int main() { int x = 5; cout << fun(&x); }
```
- (a) 15
- (b) 10
- (c) 25
- (d) 5

<details><summary>Answer</summary>

**(a) 15:** `fun` receives the address of `x`, adds 10 to it through the pointer and returns the new value: 5 + 10 = 15 (and `x` is now 15 too).
</details>

**206.** 🧮 📜 Output? *(BB AD ICT 2025)*
```cpp
int x = 3, y = 2;
if (x == 3) y = 2; else y = 3;
cout << x << " " << y;
```
- (a) 3 3
- (b) 3 2
- (c) 2 3
- (d) 3 1

<details><summary>Answer</summary>

**(b) 3 2:** `x == 3` is true, so `y = 2`; `x` is unchanged. The 2025 written paper used the same idea with `if (x == 2)`, and the answer was still 3 2.
</details>

**207.** 📜 Which does **not** achieve encapsulation? *(BB AD ICT 2025)*
- (a) Using the private access specifier
- (b) Using classes
- (c) Using getter and setter methods
- (d) Using global variables

<details><summary>Answer</summary>

**(d) Using global variables:** Global variables can be read and changed from anywhere, which is the opposite of hiding data behind an interface.
</details>

**208.** 📜 Which operator is normally overloaded as a **global (non-member)** function rather than a member? *(BB AD ICT 2025)*
- (a) Postfix ++
- (b) Comparison ==
- (c) Stream insertion <<
- (d) Prefix ++

<details><summary>Answer</summary>

**(c) Stream insertion <<:** In `cout << obj` the left operand is an `ostream`, not your class, so `operator<<` must be a non-member (often a friend).
</details>

**209.** ⭐ 📜 To keep a local variable's value between function calls in C, declare it: *(49th BCS CS 2025)*
- (a) auto
- (b) extern
- (c) static
- (d) register

<details><summary>Answer</summary>

**(c) static:** A static local is initialised once, lives in the data segment and keeps its value across calls.
</details>

**210.** ⭐ 📜 Which is **compile-time** polymorphism? *(49th BCS CS 2025)*
- (a) Virtual function
- (b) Operator overloading
- (c) Function overriding
- (d) Dynamic binding

<details><summary>Answer</summary>

**(b) Operator overloading:** Overloading (functions and operators) is resolved by the compiler. Virtual functions, overriding and dynamic binding are run-time polymorphism.
</details>

**211.** ⭐ 🧮 📜 Output? *(49th BCS CS 2025)*
```c
int arr[5] = {1, 2, 3, 4, 5};
int *p = arr + 2;
printf("%d", p[-1]);
```
- (a) 2
- (b) 3
- (c) Undefined behaviour
- (d) Compilation error

<details><summary>Answer</summary>

**(a) 2:** `p` points to `arr[2]`; `p[-1]` = `*(p - 1)` = `arr[1]` = 2. A negative index is fine while the address stays inside the array.
</details>

**212.** 📜 Which correctly declares and initialises an array in C? *(49th BCS CS 2025)*
- (a) int arr(5) = {1,2,3,4,5};
- (b) int arr[5] = {1,2,3,4,5};
- (c) int arr() = 1,2,3,4,5;
- (d) Array arr(5);

<details><summary>Answer</summary>

**(b) int arr[5] = {1,2,3,4,5};:** C arrays use square brackets for the size and braces for the initialiser list.
</details>

**213.** 📜 Which C function writes a **single character** to a file? *(49th BCS CS 2025)*
- (a) fputs()
- (b) fprintf()
- (c) fputc()
- (d) fwrite()

<details><summary>Answer</summary>

**(c) fputc():** `fputc(ch, fp)` writes one character; `fputs` writes a string; `fprintf` formatted text; `fwrite` blocks of bytes.
</details>

**214.** ⭐ 🧮 📜 Output? *(49th BCS CS 2025)*
```c
#define MULTIPLY(a,b) a/b
int x = 5, y = 2, result;
result = MULTIPLY(y+x, y+x);
printf("%d", result);
```
- (a) 1
- (b) 7
- (c) 9
- (d) Runtime error

<details><summary>Answer</summary>

**(c) 9:** Macros substitute text without brackets: `y+x/y+x` = 2 + 5/2 + 5 = 2 + 2 + 5 = 9 (integer division).
</details>

**215.** 📜 The outputs of the **lexical analysis** and **syntax analysis** phases of a compiler are, respectively: *(49th BCS CS 2025)*
- (a) Tokens and a parse tree
- (b) A parse tree and tokens
- (c) A syntax tree and intermediate code
- (d) Tokens and error messages

<details><summary>Answer</summary>

**(a) Tokens and a parse tree:** The lexer turns characters into tokens; the parser builds a parse (syntax) tree from the tokens.
</details>

**216.** 📜 Which compiler phase performs **type checking**? *(49th BCS CS 2025)*
- (a) Lexical analysis
- (b) Syntax analysis
- (c) Semantic analysis
- (d) Code generation

<details><summary>Answer</summary>

**(c) Semantic analysis:** Semantic analysis checks meaning: types, declarations, scope and compatibility.
</details>

**217.** 📜 Which optimisation does **not** remove redundant code? *(49th BCS CS 2025)*
- (a) Dead-code elimination
- (b) Partial-redundancy elimination
- (c) Common-subexpression elimination
- (d) Constant folding

<details><summary>Answer</summary>

**(d) Constant folding:** Constant folding evaluates constant expressions at compile time (3 * 4 → 12); it does not remove redundant computations.
</details>

**218.** ⭐ 🧮 📜 Assume int is 4 bytes. Output? *(BB Asst. Programmer 2023)*
```c
int i = 12;
int j = sizeof(i++);
printf("%d %d", i, j);
```
- (a) 12 4
- (b) 13 4
- (c) Compiler error
- (d) 0 4

<details><summary>Answer</summary>

**(a) 12 4:** `sizeof` is evaluated at compile time from the type, so `i++` is never executed: i stays 12.
</details>

**219.** 🧮 📜 Python: `print(9 // 2)` prints: *(BB Asst. Programmer 2023)*
- (a) 4.5
- (b) 4
- (c) 5
- (d) Error

<details><summary>Answer</summary>

**(b) 4:** `//` is floor division, giving the integer 4 (`9 / 2` would give 4.5).
</details>

**220.** ⭐ 📜 Which C++ operator **cannot** be overloaded? *(BB Asst. Programmer 2023)*
- (a) `>>=`
- (b) `&` (address-of)
- (c) `*` (indirection)
- (d) `.` (member access)

<details><summary>Answer</summary>

**(d) `.` (member access):** `.`, `::`, `.*`, `?:` and `sizeof` cannot be overloaded.
</details>

**221.** 🧮 📜 Java: what does this print? *(BB Asst. Programmer 2023)*
```java
int[] a = new int[0];
System.out.print(a.length);
```
- (a) 0
- (b) Compilation error: arrays cannot have size 0
- (c) Nothing
- (d) Compilation error: it is length() not length

<details><summary>Answer</summary>

**(a) 0:** A zero-length array is legal; `length` is a field and gives 0.
</details>

**222.** 🧮 📜 What happens when this C code is compiled? *(BB Asst. Programmer 2023)*
```c
struct xx { int x = 3; char name[] = "hello"; };
struct xx *s = malloc(sizeof(struct xx));
printf("%d%s", s->x, s->name);
```
- (a) Prints 3hello
- (b) Compiler error
- (c) Linker error
- (d) Prints garbage

<details><summary>Answer</summary>

**(b) Compiler error:** C does not allow initialisers inside a struct declaration (`int x = 3;` is a C++11 feature), so the compiler reports an error.
</details>

**223.** 📜 Which correctly accesses the **seventh** element of `int arr[100]`? *(BB Asst. Programmer 2023)*
- (a) arr[6]
- (b) arr[7]
- (c) arr{6}
- (d) arr{7}

<details><summary>Answer</summary>

**(a) arr[6]:** Indexing starts at 0, so the seventh element is `arr[6]`.
</details>
