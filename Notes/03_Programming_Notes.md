# 💻 Structured and Object-Oriented Programming: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **3 of 12** · 🔴 **P1** · about **6–8 of 70** Preliminary MCQs (C output prediction and OOP/Java concepts), plus program-writing and OOP-theory questions in the 150-mark written paper.\
> **Syllabus sub-topics:** Programming paradigms · C fundamentals: data types, operators, control structures, functions, recursion, arrays, strings, pointers, structures, dynamic memory, files · OOP concepts: class, object, encapsulation, abstraction, inheritance, polymorphism · C++ features · Java: JVM, strings, exceptions, interfaces, collections, threads · Python basics.\
> **Practice after reading:** `Preliminary/ICT/04 - Structured and Object-Oriented Programming/Programming_MCQ` · **Written model answers:** `Written/ICT/10 - Programming Fundamentals/PF_Written`, `Written/ICT/02 - Object-Oriented Programming/OOP_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. **Every output shown below was checked by compiling and running it** (C with gcc/clang on a 64-bit machine, Java 17+, Python 3).

---

## 📑 Contents

1. 🟠 Programming paradigms and how programs run
2. 🔴 C fundamentals: tokens, data types, I/O
3. 🔴 Operators, precedence and output traps
4. 🟠 Control structures
5. 🟠 Functions, recursion and storage classes
6. 🔴 Arrays and strings
7. 🔴 Pointers and dynamic memory
8. 🟠 Structures, unions, enums and the preprocessor
9. 🟢 File handling and command-line arguments
10. 🔴 OOP concepts
11. 🟠 C++ specifics
12. 🔴 Java essentials
13. 🟠 Java exceptions, collections and threads
14. 🟢 Python quick facts
15. ⚠️ Exam traps and quick revision

---

## 🟠 1. Programming paradigms and how programs run

### 1.1 Language levels and history

| Level | Description | Example |
|---|---|---|
| Machine language | Binary instructions the CPU executes directly | `10110000 01100001` |
| Assembly language | Mnemonics for machine instructions; needs an **assembler** | `MOV AL, 61h` |
| High-level language | Close to human language; portable; needs a compiler/interpreter | C, Java, Python |

| Language | Creator, year | Note |
|---|---|---|
| FORTRAN | John Backus (IBM), 1957 | First widely used high-level language (scientific) |
| COBOL | 1959 (Grace Hopper's work) | Business data processing; still runs many bank mainframes |
| **C** | **Dennis Ritchie, Bell Labs, 1972** | Written to build UNIX; "mother of modern languages" |
| **C++** | **Bjarne Stroustrup**, 1979 ("C with Classes"), named C++ in 1983 | C + OOP |
| Python | Guido van Rossum, 1991 | Readable, interpreted, dynamically typed |
| **Java** | **James Gosling, Sun Microsystems, 1995** (first called Oak) | "Write once, run anywhere"; Oracle bought Sun in 2010 |
| C# | Microsoft (Anders Hejlsberg), 2000 | .NET platform |

### 1.2 Paradigms

| Paradigm | Idea | Languages |
|---|---|---|
| **Procedural / structured** | Program = sequence of procedures (functions); top-down design; only sequence, selection and iteration (no `goto`) | C, Pascal, FORTRAN |
| **Object-oriented** | Program = interacting objects that combine data and behaviour; bottom-up design | Java, C++, C#, Python |
| Functional | Computation = evaluating pure functions; no shared mutable state | Haskell, Lisp, (Scala, F#) |
| Logic | Facts + rules; the system infers answers | Prolog |
| Event-driven | Code runs in response to events (clicks, messages) | JavaScript in browsers, GUI apps |

📝 **Structured programming theorem (Böhm–Jacopini, 1966):** any algorithm can be written with only **sequence, selection and iteration**.

| Basis | Structured (procedural) | Object-oriented |
|---|---|---|
| Unit of program | Function | Object/class |
| Design approach | **Top-down** | **Bottom-up** |
| Data and functions | Separate; data often global | Bundled together (encapsulation) |
| Data security | Little data hiding | Access modifiers (`private`, `protected`) |
| Reuse | Function libraries | **Inheritance**, composition |
| Polymorphism | Not supported | Overloading and overriding |
| Real-world modelling | Weak | Strong (objects mirror real entities) |
| Suits | Small programs, system software | Large, evolving systems |
| Examples | C, Pascal | Java, C++, C# |

### 1.3 Compiler, interpreter and the build process

| Basis | Compiler | Interpreter |
|---|---|---|
| Translates | The **whole program** at once into machine code | **Line by line** (statement by statement) at run time |
| Output | Separate executable file | No separate file |
| Speed of execution | **Faster** | Slower |
| Error reporting | All errors after compiling | Stops at the first error |
| Examples | C, C++ (gcc), Go | Python, JavaScript (classic), BASIC |

📝 **Java uses both:** `javac` **compiles** source to **bytecode**, and the JVM **interprets** bytecode and **JIT-compiles** frequently used parts to native code.

**Stages of a C program:**

```
  hello.c --[preprocessor]--> hello.i --[compiler]--> hello.s --[assembler]--> hello.o
            expands #include,           C -> assembly          assembly -> object
            #define; strips comments                          (machine) code

  hello.o + library objects (printf) --[linker]--> hello (a.out / .exe) --[loader]--> RAM, runs
```

- **Syntax error:** breaks grammar rules (missing `;`) → caught by the **compiler**.
- **Linker error:** a function is declared but never defined (`undefined reference to 'foo'`).
- **Run-time error:** happens during execution (division by zero, null pointer, array out of bounds).
- **Logical error:** program runs but gives the wrong answer (`<` instead of `<=`); the hardest to find.

---

## 🔴 2. C fundamentals: tokens, data types, I/O

### 2.1 Structure of a C program

```c
#include <stdio.h>          /* preprocessor directive: header for printf */
#define RATE 0.05           /* symbolic constant (macro) */

int main(void) {            /* execution always starts at main() */
    float balance = 10000;
    printf("Interest = %.2f\n", balance * RATE);
    return 0;               /* 0 tells the OS the program succeeded */
}
```

### 2.2 Tokens

C's smallest units are **tokens**: keywords, identifiers, constants, string literals, operators and punctuators.

- **Keywords:** reserved words with fixed meaning; **C89/C90 has 32** (`auto break case char const continue default do double else enum extern float for goto if int long register return short signed sizeof static struct switch typedef union unsigned void volatile while`). C99 added 5 more (`inline`, `restrict`, `_Bool`, `_Complex`, `_Imaginary`).
- **Identifier rules:** letters, digits and underscore only; must **not start with a digit**; case-sensitive (`Sum` ≠ `sum`); cannot be a keyword. Valid: `_total`, `acc2`. Invalid: `2acc`, `acc-no`, `int`, `my var`.
- **Escape sequences:** `\n` new line · `\t` tab · `\\` backslash · `\'` · `\"` · `\0` null character (end of string) · `\a` bell · `\r` carriage return.

### 2.3 Data types and sizes

| Type | Typical size (64-bit Linux/macOS) | Range / note | Format specifier |
|---|---|---|---|
| `char` | **1 byte** (always) | −128 to 127 (signed) or 0 to 255 | `%c` (char), `%d` (code) |
| `short` | 2 bytes | −32,768 to 32,767 | `%hd` |
| `int` | **4 bytes** (standard says ≥ 2) | about ±2.1 × 10⁹ | `%d`, `%i` |
| `long` | 8 bytes (4 on Windows) | | `%ld` |
| `long long` | 8 bytes | | `%lld` |
| `float` | 4 bytes | ~6–7 significant digits | `%f`, `%e` |
| `double` | 8 bytes | ~15–16 significant digits | `%lf` (scanf), `%f` (printf) |
| pointer | 8 bytes (64-bit), 4 bytes (32-bit) | | `%p` |
| `unsigned int` | 4 bytes | 0 to 4,294,967,295 | `%u` |
| `size_t` (result of `sizeof`) | 8 bytes | unsigned | `%zu` |

Other specifiers: `%s` string · `%x`/`%X` hexadecimal · `%o` octal · `%%` a percent sign.

📝 Sizes depend on the compiler and machine; the standard only guarantees `sizeof(char) == 1` and `short ≤ int ≤ long ≤ long long`. Range of an n-bit signed type = −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1.

### 2.4 printf/scanf behaviour

| Code | Output |
|---|---|
| `printf("%x %o %X", 255, 8, 255);` | `ff 10 FF` |
| `printf("%5.2f\|%-5d\|%05d", 3.14159, 42, 42);` | ` 3.14\|42   \|00042` (width 5, left-justified, zero-padded) |
| `printf("%d", printf("hi"));` | `hi2` (`printf` returns the number of characters printed) |
| `printf("%d %d", 'A', '0');` | `65 48` |

- `scanf("%d", &x);` needs the **address** (`&x`); for a string `scanf("%s", name);` needs no `&` (an array name is already an address). `%s` stops at whitespace; `fgets` reads a whole line safely. **Never use `gets`** (no bounds check; removed in C11).
- `getchar()`/`putchar()` read/write one character.

### 2.5 Type conversion

- **Implicit (automatic) conversion / promotion:** in mixed expressions the smaller type is converted to the larger: `char`/`short` → `int` → `unsigned` → `long` → `float` → `double`.
- **Explicit conversion (type casting):** `(float) a / b` converts `a` before the division.

| Code | Output | Why |
|---|---|---|
| `float f = 5 / 2; printf("%.1f", f);` | `2.0` | `5 / 2` is integer division (2), then converted |
| `printf("%d", 7 / 2 * 2);` | `6` | 7 / 2 = 3, 3 × 2 = 6 |
| `printf("%.1f", 5 / 2 * 2.0);` | `4.0` | Integer division happens first |
| `printf("%.1f", (float) 5 / 2);` | `2.5` | Cast before dividing |
| `char c = 'A' + 2; printf("%c %d", c, 'a' - 'A');` | `C 32` | Characters are small integers |
| `unsigned char uc = 255; uc++;` → `uc` | `0` | Unsigned arithmetic wraps around |
| `unsigned int u = 0; printf("%u", u - 1);` | `4294967295` | Wraps to the maximum |
| `printf("%s", (-1 < 1u) ? "T" : "F");` | `F` | −1 converted to a huge **unsigned** value |
| `float f = 0.1f; f == 0.1` | false | 0.1 is not exact in binary; float and double approximations differ |
| `printf("%zu", sizeof('A'));` in **C** | `4` | A character constant has type **int** in C (it is 1 in C++) |

📝 **Signed integer overflow** (e.g. `INT_MAX + 1`) is **undefined behaviour** in C; unsigned overflow is well-defined (wraps modulo 2ⁿ).

---

## 🔴 3. Operators, precedence and output traps

### 3.1 Operator categories

| Category | Operators |
|---|---|
| Arithmetic | `+ - * / %` (`%` only for integers in C) |
| Relational | `< <= > >= == !=` (result is 1 or 0) |
| Logical | `&&` `\|\|` `!` (short-circuit) |
| Bitwise | `&` AND · `\|` OR · `^` XOR · `~` NOT · `<<` left shift · `>>` right shift |
| Assignment | `= += -= *= /= %= &= \|= ^= <<= >>=` |
| Increment/decrement | `++` `--` (prefix and postfix) |
| Conditional (ternary) | `cond ? a : b` (the only ternary operator) |
| Others | `sizeof`, comma `,`, address `&`, dereference `*`, member `.` and `->`, cast `(type)` |

### 3.2 Precedence and associativity (high → low)

| Level | Operators | Associativity |
|---|---|---|
| 1 | `()` `[]` `->` `.` postfix `++ --` | Left → right |
| 2 | Unary: `!` `~` prefix `++ --` unary `+ -` `*` `&` `(type)` `sizeof` | **Right → left** |
| 3 | `*` `/` `%` | Left → right |
| 4 | `+` `-` | Left → right |
| 5 | `<<` `>>` | Left → right |
| 6 | `<` `<=` `>` `>=` | Left → right |
| 7 | `==` `!=` | Left → right |
| 8 | `&` | Left → right |
| 9 | `^` | Left → right |
| 10 | `\|` | Left → right |
| 11 | `&&` | Left → right |
| 12 | `\|\|` | Left → right |
| 13 | `?:` | **Right → left** |
| 14 | `=` `+=` `-=` … | **Right → left** |
| 15 | `,` | Left → right |

**Memory aid:** "**U**nary **A**rithmetic **S**hift **R**elational **E**quality **B**itwise **L**ogical **T**ernary **A**ssignment **C**omma".\
📝 Bitwise `&`, `^`, `|` have **lower** precedence than `==`, so `x & 1 == 0` means `x & (1 == 0)`. Always use brackets.

### 3.3 Prefix vs postfix

- **Prefix `++x`:** increment first, then use the new value.
- **Postfix `x++`:** use the current value, then increment.

| Code | Output |
|---|---|
| `int x = 10; int y = x++ + 5;` → `y, x` | `15 11` |
| `int i = 3; int j = ++i * 2;` → `j, i` | `8 4` |

📝 **Undefined behaviour:** modifying a variable twice without a sequence point, e.g. `i = i++ + ++i;` or `printf("%d %d", i++, i);`. There is **no correct answer** in C; in MCQs choose "undefined/compiler dependent". (Java defines these: see section 12.)

### 3.4 Integer division, modulus and bitwise operations

| Code | Output | Why |
|---|---|---|
| `printf("%d %d", 10 / 3, 10 % 3);` | `3 1` | Integer division truncates |
| `printf("%d %d %d", -7 / 2, -7 % 2, 7 % -2);` | `-3 -1 1` | C99 truncates **toward zero**; `%` takes the **sign of the left operand** |
| `printf("%d %d", 3 << 2, 7 & 3 \| 8);` | `12 11` | `x << n` = x × 2ⁿ; `&` binds tighter than `\|`: (7 & 3) \| 8 = 3 \| 8 = 11 |
| `printf("%d %d", ~5, 5 ^ 3);` | `-6 6` | `~x` = −(x + 1) in two's complement; 101 ⊕ 011 = 110 |
| `printf("%d", !!5);` | `1` | Any non-zero value is true (1) |

**Useful bit tricks:** `x & 1` → 1 if odd · `n & (n − 1) == 0` → n is a power of two (16 → yes, 12 → no) · `x >> 1` = x / 2 for non-negative x · XOR swap `a ^= b; b ^= a; a ^= b;`.

### 3.5 Relational, logical and other traps

| Code | Output | Why |
|---|---|---|
| `printf("%d", 5 > 3 > 1);` | `0` | (5 > 3) = 1, then 1 > 1 = 0 |
| `printf("%d", 10 == 10.0);` | `1` | 10 is converted to double |
| `int a = 5, b = 0; if (a \|\| b++); printf("%d", b);` | `0` | **Short-circuit**: `a` is true, so `b++` never runs |
| `int i = 10; printf("%d", i > 5 && i < 20 \|\| i == 0);` | `1` | `&&` is evaluated before `\|\|` |
| `int x = (1, 2, 3); printf("%d", x);` | `3` | Comma operator returns the **last** value |
| `int x = 0; if (x = 0) puts("if"); else puts("else");` | `else` | `=` assigns 0, which is false. Use `==` |
| `int a = 5, b = 10; printf("%d", a > b ? a : b);` | `10` | Ternary picks the larger |

📝 `&&` stops at the first **false** operand; `||` stops at the first **true** operand. Side effects (`++`, function calls) in the skipped part never happen.

---

## 🟠 4. Control structures

### 4.1 Selection

- `if`, `if-else`, `else-if` ladder, nested `if`.
- **Dangling else:** an `else` belongs to the **nearest unmatched `if`**.

```c
int a = 0, b = 1;
if (a)
    if (b) printf("X");
else                       /* indentation lies: this else belongs to if (b) */
    printf("Y");
/* Output: nothing (the outer if is false, so the inner if-else is skipped) */
```

**switch rules:**
- The expression must be an **integer type** (`int`, `char`, `enum`); not `float`, not a string (strings allowed in Java 7+).
- `case` labels must be **constant** and **unique**.
- Without `break`, execution **falls through** into the next case.
- `default` is optional and may appear anywhere; it runs when no case matches.

| Code | Output |
|---|---|
| `x = 2; switch (x) { case 1: A; case 2: B; case 3: C; break; default: D; }` | `BC` (falls from 2 into 3) |
| `x = 5; switch (x) { case 1: A; default: D; case 2: B; break; }` | `DB` (default is entered, then falls through into case 2) |

### 4.2 Loops

| Loop | Condition checked | Minimum runs | Use when |
|---|---|---|---|
| `for` | Before each iteration (entry-controlled) | 0 | Count known |
| `while` | Before each iteration (entry-controlled) | 0 | Count unknown |
| `do-while` | After each iteration (**exit-controlled**) | **1** | Body must run at least once (menus) |

| Code | Output |
|---|---|
| `for (i = 0; i < 5; i++); printf("%d", i);` | `5` (the `;` is an empty body) |
| `i = 0; while (i++ < 3) printf("%d ", i);` then `i` | `1 2 3` and then i = **4** |
| `for (int i = 0; i < 10; i += 3) printf("%d ", i);` | `0 3 6 9` |
| `do { printf("A"); } while (0);` | `A` (runs once) |
| `for (;;)` | Infinite loop |

**Counting iterations (📝):** `for (i = 0; i < n; i++) for (j = i; j < n; j++) count++;` → n(n + 1)/2; for n = 4 → **10**.

### 4.3 Jump statements

- `break`: leaves the **innermost** loop or switch.
- `continue`: skips to the **next iteration** of the innermost loop (in a `for`, the update still runs).
- `goto label;`: jumps anywhere in the function (avoid; breaks structured programming).
- `return`: leaves the function.

---

## 🟠 5. Functions, recursion and storage classes

### 5.1 Function basics

```c
int add(int a, int b);            /* declaration (prototype) */
int add(int a, int b) {           /* definition */
    return a + b;
}
sum = add(3, 4);                  /* call: 3, 4 = actual arguments; a, b = formal parameters */
```

- **Advantages:** reuse, modularity, easier testing and debugging.
- A function returns at most **one value** (return a struct or use pointers for more). `void` = returns nothing.
- **Library functions** (`printf`, `sqrt`) vs **user-defined functions**.

### 5.2 Parameter passing

| Call by value | Call by reference (via pointers in C) |
|---|---|
| A **copy** of the value is passed | The **address** is passed |
| Changes inside do **not** affect the caller | Changes **do** affect the caller |
| `swap(a, b)` fails | `swap(&a, &b)` works |

```c
void swapv(int a, int b)   { int t = a; a = b; b = t; }      /* swaps copies only */
void swapp(int *a, int *b) { int t = *a; *a = *b; *b = t; }   /* swaps the originals */
int a = 1, b = 2;
swapv(a, b);  printf("%d %d ", a, b);     /* 1 2 */
swapp(&a, &b); printf("%d %d", a, b);     /* 2 1 */
```

📝 C has **only call by value**; passing a pointer simulates call by reference. C++ has true references (`void swap(int &a, int &b)`). Java passes **object references by value**.

### 5.3 Recursion

A **recursive** function calls itself. It needs a **base case** (stops recursion) and a **recursive case** that moves toward it. Each call gets a new **stack frame**; missing base case → **stack overflow**.

| Code | Output |
|---|---|
| `int s(int n){ if (n == 0) return 0; return n % 10 + s(n / 10); }` → `s(1234)` | `10` (sum of digits) |
| `void up(int n){ if (n > 0) { up(n - 1); printf("%d ", n); } }` → `up(3)` | `1 2 3` (print **after** the call) |
| `void down(int n){ if (n > 0) { printf("%d ", n); down(n - 1); } }` → `down(3)` | `3 2 1` (print **before** the call) |
| Naive `fib(5)` with `fib(n) = fib(n-1) + fib(n-2)` | value **5**, **15 calls** |

- **Tail recursion:** the recursive call is the **last** action; compilers can turn it into a loop.
- **Recursion vs iteration:** recursion is shorter and natural for trees, but uses more memory (stack) and is usually slower.
- Tower of Hanoi needs **2ⁿ − 1** moves (n = 3 → 7).

### 5.4 Scope and storage classes

**Scope** = where a name is visible (block, function, file). **Lifetime** = how long the variable exists.

| Storage class | Where stored | Default value | Scope | Lifetime |
|---|---|---|---|---|
| `auto` (default for locals) | Stack | **Garbage** | Block | Until the block ends |
| `register` | CPU register (a hint) | Garbage | Block | Block; **cannot take its address `&`** |
| `static` (local) | Data segment | **0** | Block | **Whole program**: keeps its value between calls |
| `static` (global) | Data segment | 0 | **This file only** (internal linkage) | Whole program |
| `extern` | Data segment | 0 | Global (declared here, defined elsewhere) | Whole program |

```c
int counter(void) { static int c = 0; return ++c; }
counter(); counter(); printf("%d", counter());     /* 3 */
```

📝 A `static` local is initialised **only once**. Global and static variables default to **0**; automatic locals hold **garbage**.

**Memory layout of a C program:** text (code) · initialised data · BSS (uninitialised globals/statics, zeroed) · **heap** (`malloc`, grows up) · **stack** (locals, return addresses, grows down).

---

## 🔴 6. Arrays and strings

### 6.1 Arrays

An **array** is a collection of elements of the **same type** in **contiguous** memory, accessed by index starting at **0**.

```c
int a[5] = {1, 2};          /* remaining elements become 0: {1, 2, 0, 0, 0} */
int b[] = {10, 20, 30};     /* size inferred = 3 */
int n = sizeof(a) / sizeof(a[0]);   /* 5 elements */
```

| Code | Output |
|---|---|
| `int a[5] = {1, 2}; printf("%d", a[3]);` | `0` |
| `sizeof(a) / sizeof(a[0])` | `5` |
| `sizeof(arr)` inside `int f(int arr[])` | `8` (array **decays to a pointer**) |
| `int arr[] = {10, 20, 30}; printf("%d", 2[arr]);` | `30` (`a[i]` = `*(a + i)` = `i[a]`) |

📝 C does **no bounds checking**: `a[10]` on a 5-element array compiles and gives undefined behaviour (a classic buffer-overflow cause).

### 6.2 Address calculation (📝 numerical)

For `A[R][C]` with base address B, element size w, indices from 0:
- **Row-major** (C, C++, Java): address of A[i][j] = B + (i × C + j) × w
- **Column-major** (FORTRAN, MATLAB): address of A[i][j] = B + (j × R + i) × w

**Example:** `int A[10][20]`, B = 1000, w = 4. Address of A[3][5]:\
Row-major = 1000 + (3 × 20 + 5) × 4 = 1000 + 260 = **1260**\
Column-major = 1000 + (5 × 10 + 3) × 4 = 1000 + 212 = **1212**

If indices start at a lower bound L (e.g. 1), use (i − L₁) and (j − L₂) instead of i and j.

### 6.3 Strings

A C string is a `char` array **terminated by `'\0'`** (null character).

```c
char s[] = "hello";     /* 6 bytes: h e l l o \0 */
char *p  = "hello";     /* pointer to a string literal (read-only memory) */
```

| Code | Output | Why |
|---|---|---|
| `sizeof(s)` / `strlen(s)` | `6` / `5` | `sizeof` counts `'\0'`; `strlen` does not |
| `sizeof(p)` / `strlen(p)` | `8` / `5` | `sizeof` gives the **pointer** size |
| `char s[] = "BANK"; printf("%s %c", s + 1, *(s + 2));` | `ANK N` | `s + 1` starts from the 2nd character |
| `strcmp("abc", "abd")` | negative | Compares character codes; 0 means equal |
| `char str[20] = "Dhaka"; strcat(str, "BD");` | `DhakaBD`, length 7 | Destination must be big enough |

| Function (`<string.h>`) | Does |
|---|---|
| `strlen(s)` | Length without `'\0'` |
| `strcpy(d, s)` / `strncpy` | Copy |
| `strcat(d, s)` / `strncat` | Append |
| `strcmp(a, b)` | 0 if equal, < 0 if a < b, > 0 if a > b |
| `strchr`, `strstr` | Find a character / substring |
| `strrev`, `strupr` | **Not standard C** (old Turbo C only) |

📝 Modifying a string literal through a pointer (`p[0] = 'H'`) is **undefined behaviour**; modifying the array `s[0] = 'H'` is fine. Strings cannot be compared with `==` (that compares addresses): use `strcmp`.

---

## 🔴 7. Pointers and dynamic memory

### 7.1 Basics

A **pointer** is a variable that stores the **address** of another variable.

```c
int x = 5;
int *p = &x;        /* & = address-of; p holds the address of x */
printf("%d", *p);   /* * = dereference (value at address): 5 */
*p = 20;            /* changes x to 20 */
int **pp = &p;      /* pointer to pointer */
**pp = 10;          /* x is now 10 */
```

### 7.2 Pointer arithmetic

Adding n to a pointer moves it by **n × sizeof(type)** bytes. If `int *p` holds 1000 and `int` is 4 bytes, `p + 1` = **1004**; a `char *` would give 1001; a `double *` 1008.

- Allowed: pointer ± integer, pointer − pointer (same array → number of **elements** between them), comparison.
- Not allowed: pointer + pointer, multiplying or dividing pointers.

| Code | Output |
|---|---|
| `int a[] = {10, 20, 30}; int *p = a; printf("%d ", *p++);` | `10` (use, then move) |
| then `printf("%d ", *p);` | `20` |
| then `printf("%d ", ++*p);` | `21` (increments the **value**) |
| then `printf("%d", *p);` | `21` |
| `&a[2] - &a[0]` | `2` (elements, not bytes) |

**Precedence summary:**
- `*p++` = `*(p++)`: use the value, then move the pointer.
- `(*p)++`: increment the value (pointer stays).
- `++*p` = `++(*p)`: increment the value first.
- `*++p` = `*(++p)`: move the pointer first, then use the value.

### 7.3 Pointers and arrays

- An array name is a **constant pointer** to its first element: `a` = `&a[0]`, `a[i]` = `*(a + i)`. You can write `p++` but not `a++`.
- `&a` has type "pointer to the whole array": `&a + 1` jumps past the **whole** array.
- **Array of pointers** `int *arr[5]` (5 pointers) vs **pointer to an array** `int (*arr)[5]` (one pointer to a 5-int array).

### 7.4 Special pointers

| Pointer | Meaning |
|---|---|
| **NULL pointer** | Points nowhere (`p = NULL`); dereferencing it crashes |
| **Dangling pointer** | Points to memory that has been **freed** or a local variable that went out of scope |
| **Wild pointer** | **Uninitialised** pointer holding a random address |
| **Void (generic) pointer** | `void *` can hold any address; must be **cast** before dereferencing; `malloc` returns `void *` |
| **Function pointer** | Holds a function's address: `int (*fp)(int, int) = add; fp(2, 3);` (used for callbacks) |

**const and pointers:**

| Declaration | Can change the value? | Can change the pointer? |
|---|---|---|
| `const int *p` (pointer to const) | ❌ | ✅ |
| `int *const p` (const pointer) | ✅ | ❌ |
| `const int *const p` | ❌ | ❌ |

Read right to left: `int *const p` = "p is a const pointer to int".

### 7.5 Dynamic memory allocation (`<stdlib.h>`)

| Function | Does | Initial contents |
|---|---|---|
| `malloc(size)` | Allocates `size` bytes on the **heap** | **Garbage** |
| `calloc(n, size)` | Allocates n × size bytes | **Zero** |
| `realloc(p, newsize)` | Resizes an existing block (may move it) | Old contents kept |
| `free(p)` | Releases the block | |

```c
int *arr = (int *) malloc(n * sizeof(int));
if (arr == NULL) { /* allocation failed */ }
/* ... use arr ... */
free(arr);
arr = NULL;           /* avoid a dangling pointer */
```

| Static allocation | Dynamic allocation |
|---|---|
| At compile time | At **run time** |
| Size fixed | Size can change (`realloc`) |
| Stack / data segment | **Heap** |
| Freed automatically | Programmer must call `free` |

📝 **Memory leak:** allocated memory is never freed (the pointer is lost). **Double free** and **use after free** are serious bugs and security holes. C++ uses `new`/`delete`; Java and Python use **garbage collection**.

---

## 🟠 8. Structures, unions, enums and the preprocessor

### 8.1 Structures

A **structure** groups related variables of **different types** under one name.

```c
struct Account {
    int  acc_no;
    char name[30];
    float balance;
};
struct Account a1 = {101, "Rahim", 5000.0f};
struct Account *p = &a1;
printf("%d %s", a1.acc_no, p->name);    /* . for variables, -> for pointers: p->name == (*p).name */
```

**Padding and alignment (📝):** the compiler inserts padding so each member starts at an address that is a multiple of its size, so `sizeof(struct)` can be larger than the sum of its members.

| Structure | sizeof (typical) | Why |
|---|---|---|
| `struct { char c; int i; char d; }` | **12** | 1 + 3 padding + 4 + 1 + 3 padding |
| `struct { int i; char c; char d; }` | **8** | 4 + 1 + 1 + 2 padding |

Ordering members from largest to smallest reduces padding.

### 8.2 Unions

A **union** stores all members in the **same memory**; only one member is valid at a time. Size = size of the **largest** member (plus padding).

| Basis | Structure | Union |
|---|---|---|
| Memory | Separate memory for each member | **Shared** memory |
| Size | ≥ sum of members | Size of the **largest** member |
| Members valid at once | All | Only one |
| Use | Records | Saving memory, variant data, type punning |

`union { int i; char c[8]; double d; }` → `sizeof` = **8**.

### 8.3 enum and typedef

```c
enum Color { RED, GREEN = 5, BLUE };    /* RED = 0, GREEN = 5, BLUE = 6 */
typedef unsigned long ulong;           /* new name for an existing type */
typedef struct Account Account;        /* now write Account instead of struct Account */
```

📝 Enum values continue from the previous value + 1.

### 8.4 Preprocessor

The preprocessor runs **before compilation**; directives start with `#`.

| Directive | Use |
|---|---|
| `#include <file>` / `"file"` | Insert a header (angle brackets: system paths; quotes: current folder first) |
| `#define PI 3.14` | Object-like macro (text substitution, no type, no memory) |
| `#define SQ(x) ((x) * (x))` | Function-like macro |
| `#ifdef`, `#ifndef`, `#if`, `#else`, `#endif` | Conditional compilation; include guards |
| `#undef`, `#pragma`, `#error` | Remove a macro; compiler-specific instructions; stop with an error |

**Macro trap (📝):** `#define SQ(x) x*x` → `SQ(2+3)` expands to `2+3*2+3` = **11**, not 25. Fix: `#define SQ(x) ((x)*(x))`. Even then, `SQ(i++)` increments `i` twice.

| Macro | Function |
|---|---|
| Expanded by the preprocessor (text substitution) | Compiled code, called at run time |
| No type checking | Type-checked |
| Faster (no call overhead), larger code | Slight call overhead, smaller code |
| Arguments may be evaluated several times | Arguments evaluated once |

`const int x = 5;` has a type and obeys scope; prefer it to `#define` for constants. **Inline functions** (C99/C++) give macro speed with function safety.

---

## 🟢 9. File handling and command-line arguments

```c
FILE *fp = fopen("txn.txt", "r");
if (fp == NULL) { perror("open failed"); return 1; }
char line[100];
while (fgets(line, sizeof line, fp) != NULL) printf("%s", line);
fclose(fp);
```

| Mode | Meaning | If the file does not exist |
|---|---|---|
| `"r"` | Read | Returns NULL |
| `"w"` | Write (**erases** existing contents) | Creates it |
| `"a"` | Append at the end | Creates it |
| `"r+"` | Read and write | Returns NULL |
| `"w+"` | Read and write, erases | Creates it |
| `"a+"` | Read and append | Creates it |
| add `b` (`"rb"`, `"wb"`) | Binary mode | |

- **Functions:** `fopen`/`fclose` · `fgetc`/`fputc` (character) · `fgets`/`fputs` (line) · `fprintf`/`fscanf` (formatted) · `fread`/`fwrite` (binary blocks) · `fseek`/`ftell`/`rewind` (random access) · `feof` (end of file).
- **Standard streams:** `stdin`, `stdout`, `stderr`.
- **Command-line arguments:** `int main(int argc, char *argv[])`. `argc` = number of arguments **including the program name**; `argv[0]` = program name. Running `./pay 500 BDT` gives argc = **3**.

---

## 🔴 10. OOP concepts

### 10.1 Class and object

- **Class:** a blueprint/template that defines data (**attributes, fields**) and behaviour (**methods**). It occupies no memory for data until objects are created.
- **Object:** an **instance** of a class with its own **state** (field values), **behaviour** (methods) and **identity**.
- Example: class `Account` → objects `acc1` (Rahim, Tk 5,000) and `acc2` (Karim, Tk 8,000).

```java
class Account {
    private String owner;          // state, hidden
    private double balance;

    Account(String owner, double opening) {    // constructor
        this.owner = owner;
        this.balance = opening;
    }
    void deposit(double amt) {                 // behaviour
        if (amt > 0) balance += amt;
    }
    double getBalance() { return balance; }    // controlled access
}
Account acc1 = new Account("Rahim", 5000);
```

### 10.2 The four pillars

| Pillar | Meaning | How it is achieved | Example |
|---|---|---|---|
| **Encapsulation** | Wrapping data and methods into one unit and **hiding** the data | `private` fields + public getters/setters | `balance` can change only through `deposit()`/`withdraw()` |
| **Abstraction** | Showing **what** an object does and hiding **how** | Abstract classes, interfaces | An ATM user presses "withdraw" without knowing the internal process |
| **Inheritance** | A new class **reuses** the fields and methods of an existing class ("**is-a**") | `extends` (Java), `:` (C++) | `SavingsAccount extends Account` |
| **Polymorphism** | "One interface, many forms": the same call behaves differently by object | Overloading (compile time), overriding (run time) | `calculateInterest()` differs for savings and FDR accounts |

📝 **Encapsulation vs abstraction:** encapsulation is about **hiding data** (implementation level: access modifiers); abstraction is about **hiding complexity** (design level: exposing only essential features).

**Other OOP terms:**
- **Message passing:** objects communicate by calling each other's methods.
- **Dynamic binding (late binding):** the method to run is chosen at **run time** based on the actual object.
- **Cohesion and coupling:** a good class is highly cohesive and loosely coupled (see `09_SE_Notes`).

### 10.3 Constructors and destructors

A **constructor** initialises a new object. It has the **same name as the class**, **no return type** (not even `void`), and runs automatically when the object is created.

| Type | Description |
|---|---|
| **Default constructor** | No parameters; the compiler provides one only if you write **no** constructor |
| **Parameterised constructor** | Takes arguments |
| **Copy constructor** (C++) | Creates an object as a copy of another: `Account(const Account &a)` |
| **Constructor overloading** | Several constructors with different parameter lists |
| **Constructor chaining** | `this(...)` calls another constructor of the same class; `super(...)` calls the parent's (must be the **first** statement) |

- Constructors are **not inherited** and cannot be `virtual` (C++), `static`, `abstract` or `final` (Java). They **can** be `private` (Singleton pattern).
- **Destructor** (C++): `~Account()`, called automatically when the object is destroyed; frees resources; no parameters, no overloading. Java has **no destructors**; the garbage collector reclaims memory (`finalize()` is deprecated).
- **Order:** constructors run **parent → child**; destructors run **child → parent**.

### 10.4 Inheritance

| Type | Structure | Java support |
|---|---|---|
| **Single** | B extends A | ✅ |
| **Multilevel** | C extends B extends A | ✅ |
| **Hierarchical** | B and C both extend A | ✅ |
| **Multiple** | C extends A **and** B | ❌ for classes (✅ through **interfaces**); ✅ in C++ |
| **Hybrid** | Combination | Only through interfaces |

**Diamond problem:** B and C both inherit from A, and D inherits from B and C. If B and C override the same method, D does not know which to use, and D may get two copies of A. Java avoids it by forbidding multiple class inheritance; C++ solves it with **virtual inheritance**.

**Benefits:** code reuse, extensibility, polymorphism. **Drawback:** tight coupling between parent and child ("favour composition over inheritance").

### 10.5 Polymorphism: overloading vs overriding

| Basis | Method overloading | Method overriding |
|---|---|---|
| Where | **Same class** (or inherited) | **Parent and child** classes |
| Method name | Same | Same |
| Parameters | **Must differ** (number, type or order) | **Must be the same** |
| Return type | Can differ (but cannot be the **only** difference) | Same or **covariant** (a subtype) |
| Binding | **Compile time** (static, early) | **Run time** (dynamic, late) |
| Polymorphism type | Compile-time | Run-time |
| Access modifier | Any | Cannot be **more restrictive** than the parent's |
| `static`/`private`/`final` methods | Can be overloaded | **Cannot be overridden** (static methods are **hidden**) |

```java
class Parent {
    String name = "P";
    static String s() { return "Ps"; }
    String show() { return "Parent"; }
}
class Child extends Parent {
    String name = "C";
    static String s() { return "Cs"; }
    String show() { return "Child"; }
}

Parent p = new Child();
System.out.println(p.show() + " " + p.name + " " + p.s());    // Child P Ps
```

📝 Only **instance methods** are chosen by the actual object (Child). **Fields** and **static methods** are chosen by the **reference type** (Parent).

**Upcasting** (child object in a parent reference) is automatic and safe. **Downcasting** needs an explicit cast and can throw `ClassCastException`; check with `instanceof` first.

### 10.6 Abstract class vs interface

An **abstract class** cannot be instantiated; it may have abstract (body-less) and concrete methods. An **interface** is a pure contract of what a class can do.

| Basis | Abstract class | Interface (Java 8+) |
|---|---|---|
| Keyword | `abstract class` | `interface` |
| Methods | Abstract + concrete | Abstract, `default`, `static` (Java 8), `private` (Java 9) |
| Variables | Any kind (instance, static, final) | Only `public static final` constants |
| Constructor | ✅ Yes | ❌ No |
| Access of members | Any | Methods `public` by default |
| Inheritance | A class `extends` **only one** | A class `implements` **many** |
| Use when | Classes share code and state ("is-a") | Unrelated classes share a capability ("can-do": `Comparable`, `Runnable`) |

📝 An interface method is implicitly `public abstract`; a class implementing it must declare the method `public`. A **functional interface** has exactly one abstract method and can be used with a lambda.

### 10.7 Relationships between classes

| Relationship | Meaning | Strength | Example | UML |
|---|---|---|---|---|
| **Association** | Objects use or know each other | Weak | Customer — Bank | Plain line |
| **Aggregation** | "**Has-a**"; the part **can exist independently** | Weak whole–part | Department has Teachers (teachers survive if the department closes) | Hollow diamond ◇ |
| **Composition** | "**Part-of**"; the part **cannot exist** without the whole | Strong whole–part | House has Rooms; Loan has Instalments | Filled diamond ◆ |
| **Inheritance** | "**Is-a**" | | SavingsAccount is an Account | Hollow triangle |
| Dependency | One class temporarily uses another (e.g. as a parameter) | Weakest | Report uses Printer | Dashed arrow |

### 10.8 Access specifiers

| Modifier (Java) | Same class | Same package | Subclass (other package) | Everywhere |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| default (no keyword, "package-private") | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

**C++:** `private`, `protected`, `public` (no package level). Class members are **private by default**, struct members **public by default**. Inheritance mode (`public`, `protected`, `private` inheritance) limits how inherited members are seen.

### 10.9 static, this, super, final

- **static:** belongs to the **class**, not to objects; one copy shared by all objects. Static methods can access only static members directly and **cannot use `this` or `super`**. Use for counters, constants, utility methods (`Math.sqrt`).
- **this:** reference to the **current object**; resolves name clashes (`this.balance = balance`), passes the current object, calls another constructor (`this(...)`).
- **super:** reference to the **parent** part; calls the parent's constructor or overridden method.
- **final** (Java): variable → **constant**; method → **cannot be overridden**; class → **cannot be inherited** (e.g. `String`).

---

## 🟠 11. C++ specifics

### 11.1 Virtual functions and run-time polymorphism

```cpp
class Account {
public:
    virtual double interest() { return 0; }    // virtual: decided at run time
    virtual ~Account() {}                       // virtual destructor
};
class Savings : public Account {
public:
    double interest() override { return 0.05; }
};
Account *a = new Savings();
a->interest();     // 0.05 (Savings version), because interest() is virtual
delete a;          // calls ~Savings then ~Account, because the destructor is virtual
```

- Without `virtual`, the call is bound at compile time by the **pointer type** (Account) → 0.
- The compiler implements virtual calls with a **vtable** (table of function pointers per class) and a hidden **vptr** in each object.
- **Pure virtual function:** `virtual void f() = 0;` → the class becomes **abstract** (cannot be instantiated).
- **Virtual destructor:** needed when deleting a derived object through a base pointer; otherwise only the base destructor runs (resource leak). **Constructors cannot be virtual.**
- **Object slicing:** assigning a derived object to a base **object** (not pointer/reference) cuts off the derived part.

### 11.2 Other C++ features

| Feature | Description |
|---|---|
| **Reference** `int &r = x;` | An alias; must be initialised; cannot be reseated or NULL (unlike a pointer) |
| **Operator overloading** | Give operators meaning for classes: `Money operator+(const Money&)`. Cannot overload `::`, `.`, `.*`, `?:`, `sizeof` |
| **Friend function/class** | A non-member granted access to private members (breaks encapsulation on purpose) |
| **Copy constructor; shallow vs deep copy** | A shallow copy copies pointer values (both objects share memory → double free); a **deep copy** allocates new memory and copies the contents |
| **Templates** | Generic programming: `template <typename T> T max(T a, T b)` (compile-time) |
| **STL** | Containers (`vector`, `list`, `map`, `set`), iterators, algorithms (`sort`, `find`) |
| **Namespaces** | Avoid name clashes: `std::cout` |
| **Inline function** | Request to expand the body at the call site |
| **Default arguments** | `void f(int a, int b = 10)` (defaults from the right) |
| `new` / `delete` | Allocate/free with constructor/destructor calls (vs `malloc`/`free`, which do not call them) |
| Exception handling | `try`, `throw`, `catch` |
| Scope resolution `::` | Access a global variable or define a member outside the class |

### 11.3 C vs C++ vs Java

| Basis | C | C++ | Java |
|---|---|---|---|
| Paradigm | Procedural | Multi-paradigm (procedural + OOP) | Object-oriented (everything inside classes) |
| Pointers | Yes | Yes | **No explicit pointers** (references only) |
| Multiple inheritance | – | Yes | Classes no; interfaces yes |
| Operator overloading | No | Yes | **No** (except built-in `+` for String) |
| Memory management | Manual (`malloc`/`free`) | Manual (`new`/`delete`), RAII | **Automatic garbage collection** |
| Platform | Compiled to native code (platform-dependent) | Native code | **Bytecode on the JVM (platform-independent)** |
| Global variables | Yes | Yes | No |
| `goto` | Yes | Yes | Reserved, **not usable** |
| Header files / preprocessor | Yes | Yes | No (packages and imports) |
| Strings | `char` arrays | `std::string` + C strings | `String` class (immutable) |

---

## 🔴 12. Java essentials

### 12.1 JDK, JRE and JVM

```
 +-------------------------------- JDK (Java Development Kit) ---------------------------------+
 |  Development tools: javac (compiler), java (launcher), javadoc, jar, jdb (debugger)          |
 |  +------------------------------ JRE (Java Runtime Environment) --------------------------+  |
 |  |  Class libraries (java.lang, java.util, ...)                                           |  |
 |  |  +-------------------------- JVM (Java Virtual Machine) ---------------------------+   |  |
 |  |  |  Class loader -> Bytecode verifier -> Interpreter + JIT compiler -> Garbage coll.|   |  |
 |  |  +----------------------------------------------------------------------------------+   |  |
 |  +----------------------------------------------------------------------------------------+  |
 +-----------------------------------------------------------------------------------------------+

   Account.java --javac--> Account.class (bytecode) --JVM--> runs on Windows / Linux / macOS
```

- **JDK ⊃ JRE ⊃ JVM.** Developers need the JDK; running a program needs only a JRE (modern JDKs bundle everything).
- **Bytecode** is platform-independent; the **JVM is platform-dependent** (a different JVM for each OS). Hence "**write once, run anywhere**".
- **JIT (Just-In-Time) compiler** converts frequently run bytecode into native code for speed.
- **JVM memory areas:** **heap** (objects, garbage-collected), **stack** (one per thread: local variables, method frames), method area/metaspace (class data, static variables), PC register, native method stack.

**Java features ("buzzwords"):** simple, **object-oriented**, **platform-independent**, **secure** (no pointers, bytecode verifier, sandbox), robust (strong typing, exceptions, GC), multithreaded, architecture-neutral, portable, high performance (JIT), distributed.

### 12.2 Program structure and data types

```java
public class Main {
    public static void main(String[] args) {     // exact signature required
        System.out.println("Hello, Bangladesh Bank");
    }
}
```

- A file may contain many classes but **only one `public` class**, and the file name must match it (`Main.java`).
- `main` is `public` (callable by the JVM), `static` (no object needed), `void` (returns nothing), `String[] args` (command-line arguments).

| Primitive type | Size | Default value |
|---|---|---|
| `byte` | 1 byte (−128 to 127) | 0 |
| `short` | 2 bytes | 0 |
| `int` | 4 bytes | 0 |
| `long` | 8 bytes (`10L`) | 0L |
| `float` | 4 bytes (`3.5f`) | 0.0f |
| `double` | 8 bytes | 0.0 |
| **`char`** | **2 bytes (Unicode, UTF-16)** | `'\u0000'` |
| `boolean` | JVM-dependent (true/false only; not 0/1) | false |

📝 Java has **8 primitive types**; sizes are **fixed on every platform** (unlike C). A `char` is 2 bytes because Java uses Unicode. Reference types (objects, arrays) default to **null**. Local variables get **no default**: using one before assignment is a compile error.

- **Widening** (automatic): byte → short → int → long → float → double. **Narrowing** needs a cast: `(byte) 130` = **−126** (wraps around).
- **Wrapper classes** (`Integer`, `Double`, `Character`, …) wrap primitives as objects. **Autoboxing:** `Integer i = 5;` · **unboxing:** `int x = i;`.

### 12.3 Java output traps (all verified)

| Code | Output | Why |
|---|---|---|
| `1 + 2 + "3"` | `33` | Left to right: 1 + 2 = 3, then "3" + "3" |
| `"1" + 2 + 3` | `123` | Once a String appears, `+` concatenates |
| `'a' + 1` | `98` | char + int = int |
| `"" + 'a' + 1` | `a1` | String first |
| `(char)('a' + 1)` | `b` | |
| `"Java".charAt(2) + "Java".length() + "Java".substring(1, 3)` | `122av` | 'v' (118) + 4 = 122, then String "av" |
| `5 / 2` · `5 / 2.0` · `5 % -3` · `-5 % 3` | `2` · `2.5` · `2` · `-2` | `%` takes the sign of the left operand |
| `5 / 0` | `ArithmeticException` | Integer division by zero |
| `5.0 / 0` · `0.0 / 0` | `Infinity` · `NaN` | Floating point does not throw |
| `Integer.MAX_VALUE + 1` | `-2147483648` | Overflow wraps (defined in Java) |
| `char c = 'A'; c += 1;` | `B` | Compound assignment casts automatically (`c = c + 1` would not compile) |
| `Math.round(-2.5)` · `Math.round(2.5)` | `-2` · `3` | Rounds half **up** (toward +∞) |
| `int i = 5; i = i++;` → i | `5` | Old value is saved, i incremented, then old value assigned back |
| `int k = 5; int j = k++ + ++k;` → j, k | `12 7` | 5 + 7; Java evaluates left to right (well-defined) |
| `10 == 10.0` | `true` | Numeric promotion |
| `0.1 + 0.2 == 0.3` | `false` | Floating-point rounding |
| `7 >> 1` · `-8 >> 1` · `-8 >>> 28` | `3` · `-4` · `15` | `>>` keeps the sign; `>>>` fills with 0 (unsigned shift) |
| First element of `new int[3]` · `new boolean[2]` · `new String[2]` | `0` · `false` · `null` | Array elements get default values |

### 12.4 Strings

```java
String s1 = "hi";              // stored in the String constant pool
String s2 = "hi";              // reuses the same pool object
String s3 = new String("hi");  // new object on the heap
s1 == s2          // true  (same object)
s1 == s3          // false (different objects)
s1.equals(s3)     // true  (same content)
s1 == s3.intern() // true  (intern returns the pool object)
```

- **`==` compares references** (same object?); **`.equals()` compares content**. Always use `equals` for strings.
- `String` is **immutable**: `s.concat("BD")` or `s.toUpperCase()` return **new** strings; `s` itself is unchanged unless reassigned. Benefits: thread safety, security (class names, URLs), caching of hash codes, safe sharing in the pool.

| Basis | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable | ❌ No | ✅ Yes | ✅ Yes |
| Thread-safe | ✅ (immutable) | ❌ No | ✅ Yes (synchronised) |
| Speed for many changes | Slow (new object each time) | **Fastest** | Slower than StringBuilder |
| Introduced | Java 1.0 | Java 5 | Java 1.0 |

`new StringBuilder("bank").append("BD").reverse()` → **`DBknab`**.

📝 **Integer caching:** `Integer a = 127, b = 127; a == b` → **true**, but `Integer c = 128, d = 128; c == d` → **false**. Autoboxing caches values from **−128 to 127**; outside that range `==` compares two different objects. Use `equals`.

### 12.5 Initialisation order

```java
class Parent { static { print("static Parent"); }  Parent() { print("Parent()"); } }
class Child extends Parent {
    static { print("static Child"); }
    { print("init Child"); }                 // instance initialiser block
    Child() { print("Child()"); }
}
new Child();
```
Output: `static Parent` → `static Child` → `Parent()` → `init Child` → `Child()`.

📝 Static blocks run **once**, when the class is loaded (parent first). For each object: parent constructor → child's instance initialisers → child constructor body.

### 12.6 final, finally, finalize

| Keyword | What it is |
|---|---|
| `final` | Modifier: constant variable / method cannot be overridden / class cannot be extended |
| `finally` | Block after `try`/`catch` that **always runs** (cleanup) |
| `finalize()` | Old `Object` method the GC might call before reclaiming an object (**deprecated** since Java 9) |

### 12.7 Packages

- A **package** groups related classes and avoids name clashes: `package bd.bank.core;`, used with `import`.
- **`java.lang` is imported automatically** (String, Math, System, Object, wrapper classes, Thread).
- Other key packages: `java.util` (collections, Scanner), `java.io` (files, streams), `java.sql` (JDBC), `java.net` (networking).
- **`Object`** is the root of every class; its methods include `equals`, `hashCode`, `toString`, `getClass`, `clone`, `wait`, `notify`. If you override `equals`, override `hashCode` too.

---

## 🟠 13. Java exceptions, collections and threads

### 13.1 Exception hierarchy

```
                         Object
                           |
                       Throwable
                 /                   \
             Error                 Exception
   (OutOfMemoryError,          /               \
    StackOverflowError)   Checked exceptions    RuntimeException (unchecked)
   not meant to be       (IOException,          (NullPointerException,
   caught                 SQLException,          ArithmeticException,
                          ClassNotFoundException, ArrayIndexOutOfBoundsException,
                          FileNotFoundException,  NumberFormatException,
                          InterruptedException)   ClassCastException,
                                                  IllegalArgumentException)
```

| Basis | Checked exception | Unchecked exception |
|---|---|---|
| Checked at | **Compile time**: must be caught or declared with `throws` | Run time only |
| Parent | `Exception` (not RuntimeException) | `RuntimeException` |
| Cause | External conditions (file missing, DB down) | Programming bugs |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `ArithmeticException` |

| Keyword | Use |
|---|---|
| `try` | Code that may throw |
| `catch` | Handles a specific exception (more specific catches **first**, or it will not compile) |
| `finally` | Always runs (closing files, DB connections); skipped only by `System.exit()` or a JVM crash |
| `throw` | Throws **one** exception object: `throw new IllegalArgumentException("negative amount");` |
| `throws` | In the method **signature**: declares exceptions the method may throw |
| try-with-resources | `try (FileReader f = new FileReader("a.txt")) { … }` closes the resource automatically (Java 7) |

**finally traps (verified):**

```java
static int f() { try { return 1; } finally { System.out.println("finally runs"); } }
// f() prints "finally runs", then returns 1

static int g() { try { return 1; } finally { return 2; } }
// g() returns 2: a return in finally overrides the try's return

static int h() { try { int x = 5 / 0; return 1; }
                 catch (ArithmeticException e) { return 2; }
                 finally { System.out.println("F"); } }
// h() prints "F", returns 2
```

**Custom exception:** `class InsufficientBalanceException extends Exception { … }` (checked) or extend `RuntimeException` (unchecked).

### 13.2 Collections framework

```
          Iterable
             |
         Collection                              Map (separate hierarchy)
      /      |       \                         /        |          \
   List     Set      Queue                 HashMap   TreeMap   LinkedHashMap
   |        |          |                    (Hashtable: legacy, synchronised)
 ArrayList HashSet   PriorityQueue
 LinkedList LinkedHashSet  ArrayDeque
 Vector    TreeSet
```

| Interface | Ordered? | Duplicates? | Main classes |
|---|---|---|---|
| **List** | Yes (index) | ✅ Allowed | ArrayList, LinkedList, Vector |
| **Set** | HashSet: no · LinkedHashSet: insertion · TreeSet: **sorted** | ❌ Not allowed | HashSet, LinkedHashSet, TreeSet |
| **Queue/Deque** | FIFO / priority | ✅ | PriorityQueue, ArrayDeque, LinkedList |
| **Map** | HashMap: no · LinkedHashMap: insertion · TreeMap: sorted keys | Keys unique, values may repeat | HashMap, TreeMap, Hashtable |

`new HashSet<>(Arrays.asList(1, 2, 2, 3, 3, 3)).size()` → **3**.

| ArrayList | LinkedList |
|---|---|
| Dynamic array | Doubly linked list |
| **Fast random access** O(1) | Access O(n) |
| Slow insert/delete in the middle (shifting) | Fast insert/delete once at the node |
| Less memory | More memory (node pointers) |

| HashMap | Hashtable |
|---|---|
| Not synchronised (faster) | Synchronised (legacy, slower) |
| **One null key** and many null values allowed | **No null** key or value |
| Java 1.2 | Java 1.0 |

📝 `Collection` is an interface; `Collections` is a utility class (`sort`, `reverse`, `max`). `Iterator` traverses one way; `ListIterator` both ways. **Generics** (`List<String>`) give compile-time type safety.

### 13.3 Multithreading

- **Thread:** a lightweight unit of execution inside a process (see `05_OS_Notes`).
- **Two ways to create one:** extend `Thread` and override `run()`, or implement **`Runnable`** (preferred: the class can still extend another). Start it with **`start()`**; calling `run()` directly runs it in the current thread, not a new one.
- **Thread states:** NEW → RUNNABLE → (BLOCKED / WAITING / TIMED_WAITING) → TERMINATED.
- **`synchronized`** method/block: only one thread at a time holds the object's lock → prevents race conditions (e.g. two withdrawals from one account).
- `wait()`, `notify()`, `notifyAll()` (in `Object`) coordinate threads; must be called inside synchronized code. `sleep()` (in `Thread`) pauses **without** releasing locks; `wait()` **releases** the lock. `join()` waits for another thread to finish.
- **Deadlock** can occur when threads lock resources in different orders. `volatile` makes a variable's latest value visible to all threads.
- Modern code uses `ExecutorService` thread pools and `java.util.concurrent` classes (`ConcurrentHashMap`, `AtomicInteger`).

---

## 🟢 14. Python quick facts

Python is **interpreted**, **dynamically typed** (types belong to values, not variables), uses **indentation** for blocks, and supports procedural, OOP and functional styles.

| Expression | Output | Note |
|---|---|---|
| `7 // 2`, `-7 // 2` | `3`, `-4` | Floor division rounds **down** (toward −∞), unlike C |
| `7 % -2`, `-7 % 2` | `-1`, `1` | `%` takes the sign of the **right** operand |
| `7 / 2` | `3.5` | `/` always gives a float in Python 3 |
| `2 ** 3 ** 2` | `512` | `**` is right-associative: 2⁹ |
| `[1, 2] * 2`, `"ab" * 3` | `[1, 2, 1, 2]`, `ababab` | Repetition |
| `bool([])`, `bool("0")` | `False`, `True` | Empty containers are false; a non-empty string is true |
| `"BANK"[::-1]`, `"BANK"[1:3]` | `KNAB`, `AN` | Slicing `[start:stop:step]`, stop excluded |
| `list(range(1, 10, 3))` | `[1, 4, 7]` | |
| `a = [1, 2]; b = a; b.append(3); a` | `[1, 2, 3]` | Assignment shares the object; `a[:]` or `copy()` makes a copy |
| `type((1,))`, `type((1))` | tuple, int | A one-element tuple needs a comma |
| `{1: 'a', 1: 'b'}` | `{1: 'b'}` | Later key overwrites |
| `def f(x, l=[]): l.append(x); return l` → `f(1); f(2)` | `[1, 2]` | **Mutable default argument** is created once and shared |

- **Mutable:** list, dict, set. **Immutable:** int, float, str, tuple, frozenset.
- **List vs tuple:** list `[ ]` mutable, slower; tuple `( )` immutable, faster, can be a dictionary key.
- `is` compares identity (same object); `==` compares value.
- OOP: `class Account:` with `__init__(self, …)` as the constructor; `self` = current object; a leading `__` name-mangles ("private"); Python supports **multiple inheritance** (resolved by the MRO).

---

## ⚠️ 15. Exam traps and quick revision

### Exam traps

1. `sizeof` is an **operator** evaluated at compile time; `sizeof(char)` is always 1; `sizeof('A')` is 4 in C but 1 in C++.
2. Integer division truncates: `5 / 2 = 2`, and `-7 / 2 = -3` in C (but `-7 // 2 = -4` in Python).
3. `%` takes the sign of the **left** operand in C and Java, the **right** operand in Python.
4. `i = i++ + ++i` is **undefined** in C, but defined in Java.
5. `if (x = 0)` is an assignment → false; `if (x = 5)` → true.
6. An `else` pairs with the **nearest** unmatched `if`. Missing `break` in `switch` causes fall-through.
7. `for (…);` with a semicolon has an **empty body**.
8. `static` locals keep their value and are initialised once; globals and statics default to 0, autos to garbage.
9. `sizeof` of an array parameter inside a function gives the **pointer** size.
10. `char s[] = "hello"` → sizeof 6, strlen 5.
11. `#define SQ(x) x*x` → `SQ(2+3)` = 11.
12. Struct size includes **padding**; union size = largest member.
13. Overloading by **return type alone** is not allowed. Static, private and final methods cannot be overridden.
14. Constructors have **no return type**, are **not inherited**, and run parent → child.
15. Java: no pointers, no multiple class inheritance, no operator overloading (except `+` for String), no destructors, `goto` reserved but unused.
16. `==` on strings compares references; `equals` compares content. Integer cache: 127 == 127 true, 128 == 128 false.
17. `String` is immutable; `StringBuilder` is fast but not thread-safe; `StringBuffer` is thread-safe.
18. Checked exceptions (`IOException`, `SQLException`) are checked at **compile time**; `NullPointerException` and `ArithmeticException` are unchecked.
19. `finally` always runs; a `return` inside `finally` overrides the earlier return.
20. Calling `run()` instead of `start()` does **not** create a new thread.

### Quick revision table

| Topic | Remember |
|---|---|
| Creators | C: Dennis Ritchie 1972 · C++: Bjarne Stroustrup · Java: James Gosling 1995 · Python: Guido van Rossum 1991 |
| C build | Preprocessor → compiler → assembler → linker → loader |
| C keywords | 32 (C89) |
| Precedence | Unary > `* / %` > `+ -` > shifts > relational > equality > `&` > `^` > `\|` > `&&` > `\|\|` > `?:` > `=` > `,` |
| Right-to-left | Unary, ternary, assignment |
| Pointers | `*p++` moves pointer · `(*p)++` and `++*p` change value · `a[i] = *(a + i)` |
| Memory | malloc (garbage) · calloc (zeroed) · realloc · free |
| Row-major | B + (i × C + j) × w |
| OOP pillars | Encapsulation · Abstraction · Inheritance · Polymorphism |
| Binding | Overloading = compile time · Overriding = run time |
| Java sizes | byte 1 · short 2 · int 4 · long 8 · float 4 · double 8 · char 2 |
| Java platform | JDK ⊃ JRE ⊃ JVM; source → bytecode (.class) → JVM (+ JIT) |
| Access (Java) | private < default < protected < public |
| Relationships | Aggregation (has-a, independent) · Composition (part-of, dependent) · Inheritance (is-a) |
