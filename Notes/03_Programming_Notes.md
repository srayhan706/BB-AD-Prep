# 💻 Structured and Object-Oriented Programming: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **3 of 12** · 🔴 **P1** · about **6–8 of 70** Preliminary MCQs (C output questions and OOP/Java concepts).\
> **Practice:** `Preliminary/ICT/04 - Structured and Object-Oriented Programming/Programming_MCQ` · **Written:** `Written/ICT/10 - Programming Fundamentals/PF_Written`, `Written/ICT/02 - Object-Oriented Programming/OOP_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read. All outputs below were checked by compiling and running them.

---

## 🔴 1. C operators and output traps

**Precedence (high → low):** `() [] -> .` · unary `! ~ ++ -- sizeof (type)` · `* / %` · `+ -` · `<< >>` · `< <= > >=` · `== !=` · `&` · `^` · `|` · `&&` · `||` · `?:` · `= += …` · `,`\
**Associativity:** unary, `?:` and assignment are **right to left**; the rest left to right.

| Code | Output | Why |
|---|---|---|
| `printf("%d", 5 > 3 > 1);` | `0` | (5 > 3) = 1, then 1 > 1 = 0 |
| `int x = 10; printf("%d %d", x / 3, x % 3);` | `3 1` | Integer division truncates |
| `printf("%d %d", -7 / 2, -7 % 2);` | `-3 -1` | Truncates toward zero; `%` takes the sign of the left operand |
| `int a = 5, b = 0; if (a \|\| b++); printf("%d", b);` | `0` | Short-circuit: `b++` never runs |
| `printf("%s", (-1 < 1u) ? "T" : "F");` | `F` | −1 is converted to a huge unsigned value |
| `printf("%d", printf("hi"));` | `hi2` | `printf` returns the number of characters printed |
| `printf("%d %d", 3 << 2, 7 & 3 \| 8);` | `12 11` | `<<` multiplies by 2ⁿ; `&` binds tighter than `\|` |

- `i = i++ + ++i;` is **undefined behaviour**: no fixed answer.
- `if (x = 0)` assigns 0 → condition false. Use `==` for comparison.
- Float literal `3.5` is a `double`; `5 / 2 * 2.0` = `4.0` (the integer division happens first).

## 🔴 2. Pointers, arrays and strings

| Code | Output |
|---|---|
| `char s[] = "hello"; printf("%zu %zu", sizeof(s), strlen(s));` | `6 5` (sizeof counts `'\0'`) |
| `int arr[] = {10,20,30}; int *p = arr; printf("%d ", *p++); printf("%d", *p);` | `10 20` |
| `printf("%d", 2[arr]);` | `30` (`a[i]` = `*(a + i)` = `i[a]`) |

- `*p++` = `*(p++)`: use value, then move pointer. `(*p)++` increments the value. `++*p` increments the value first.
- An array passed to a function **decays to a pointer**, so `sizeof` inside the function gives the pointer size.
- **Pointer types:** NULL (points nowhere) · dangling (memory already freed) · wild (uninitialised) · void (generic, must cast before dereferencing).
- C passes arguments **by value only**; pass a pointer to simulate call by reference (e.g. `swap(&a, &b)`).

## 🔴 3. OOP concepts

| Pillar | Meaning | Example |
|---|---|---|
| **Encapsulation** | Bundle data + methods; hide data with `private` + getters/setters | `BankAccount` with private `balance` |
| **Abstraction** | Show what, hide how | Abstract class, interface |
| **Inheritance** | Child reuses parent ("is-a") | `SavingsAccount extends Account` |
| **Polymorphism** | One interface, many forms | Overloading, overriding |

| | Overloading | Overriding |
|---|---|---|
| Where | Same class | Parent and child class |
| Signature | Same name, **different parameters** | **Same** name and parameters |
| Binding | Compile time (static) | Run time (dynamic) |
| Return type | Can differ | Same (or covariant) |

**Inheritance types:** single, multilevel, hierarchical, multiple, hybrid. **Java does not allow multiple inheritance of classes** (diamond problem) but allows multiple interfaces.\
**Association:** aggregation (has-a, weak: department–teacher) vs composition (strong, part dies with whole: house–room).

| | Abstract class | Interface (Java 8+) |
|---|---|---|
| Methods | Abstract + concrete | Abstract, `default`, `static` |
| Variables | Any | `public static final` only |
| Constructor | Yes | No |
| Inheritance | `extends` one | `implements` many |

## 🔴 4. Java essentials

- **JDK ⊃ JRE ⊃ JVM.** `javac` compiles `.java` → **bytecode** (`.class`); the JVM runs it → "write once, run anywhere". JIT compiles hot bytecode to native code.
- `String` is **immutable**. `StringBuilder` = mutable, not synchronised (fast); `StringBuffer` = mutable, synchronised (thread-safe).
- `==` compares references; `.equals()` compares content: `"hi" == new String("hi")` → `false`; `.equals` → `true`.
- `1 + 2 + "3"` → `"33"`; `"1" + 2 + 3` → `"123"` (left to right; once a String appears, `+` concatenates).
- **Exceptions:** **checked** (compile-time: `IOException`, `SQLException`, `ClassNotFoundException`) vs **unchecked** (`RuntimeException`: `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException`). `Error` (e.g. `OutOfMemoryError`) is not meant to be caught.
- `finally` always runs (except `System.exit()`). `final` = constant/no override/no subclass; `finalize()` = old GC hook.
- **Access:** `private` (class) < default (package) < `protected` (package + subclasses) < `public`.
- `static` belongs to the class; `this` = current object; `super` = parent. Constructors are not inherited and have no return type.

## 🟠 5. Control flow, storage and memory (C)

- `for (i = 0; i < 5; i++);` (note the `;`) has an empty body → afterwards `i` = **5**.
- **switch fall-through:** with `x = 2`, `case 1: A; case 2: B; case 3: C; break;` prints **BC**.
- `while` checks first (may run 0 times); `do-while` runs **at least once**.

| Storage class | Scope | Lifetime | Default value |
|---|---|---|---|
| `auto` | Block | Block | Garbage |
| `register` | Block | Block | Garbage (no `&` allowed) |
| `static` | Block / file | Whole program | 0 |
| `extern` | Global | Whole program | 0 |

- A `static` local keeps its value between calls: a counter called 3 times returns **3**.
- `malloc(size)` → uninitialised · `calloc(n, size)` → zeroed · `realloc` resizes · `free` releases. Forgetting `free` = memory leak.
- **Macro trap:** `#define SQ(x) x*x` → `SQ(2+3)` = `2+3*2+3` = **11**. Fix: `#define SQ(x) ((x)*(x))`.

## 🟢 6. C++ specifics and paradigms

- `class` members are `private` by default; `struct` members are `public`.
- **Virtual function** → runtime polymorphism (vtable). **Pure virtual** `= 0` → abstract class. Constructors cannot be virtual; destructors of base classes **should** be virtual.
- `friend` functions access private members. **Object slicing:** copying a derived object into a base object loses derived parts.

| Structured (C) | Object-oriented (Java, C++) |
|---|---|
| Top-down, functions first | Bottom-up, objects first |
| Data and functions separate | Data + methods bundled |
| Little data hiding | Access modifiers |
| Reuse via functions | Reuse via inheritance |

## ⚠️ Exam traps

- `sizeof` is an **operator**, evaluated at compile time; `sizeof(char)` is always 1.
- `char` constants: `'A'` = 65, `'a'` = 97, `'0'` = 48.
- Java has no pointers, no operator overloading (except `+` for String) and no `goto` in use.
- Overloading on return type alone is **not** allowed.
- `main` in Java must be `public static void main(String[] args)`.
