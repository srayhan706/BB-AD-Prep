# 🧩 Object-Oriented Programming: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 2):** Class, Object, Constructor, Destructor · Inheritance, Polymorphism, Encapsulation · Abstraction, Method Overloading · Method Overriding, Abstract Class · Interface, Exception Handling · Access Modifiers
> (Reference texts: Herbert Schildt *Java: The Complete Reference*; Balagurusamy *Object-Oriented Programming with C++*; Bjarne Stroustrup *The C++ Programming Language*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/04 - Structured and Object-Oriented Programming/Programming_MCQ.md`.
> Examples are in **Java** unless marked **C++** (destructors, multiple inheritance and `virtual` are C++-specific topics).
>
> ⭐ = very frequently asked  |  🖥️ = output-prediction / code question  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written Questions](#part-b-written-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written Questions

### Q1. ⭐⭐⭐ What is Object-Oriented Programming? Explain its features. How does it differ from procedural programming?

**OOP** is a programming paradigm that organizes software as a collection of **objects** that combine **data (attributes)** and **behavior (methods)**, modelling real-world entities.

**Main features:**
1. **Class & Object:** class = blueprint; object = instance.
2. **Encapsulation:** wrapping data and methods together, hiding internal state.
3. **Abstraction:** exposing only essential features, hiding complexity.
4. **Inheritance:** a class acquires properties of another → code reuse.
5. **Polymorphism:** same interface, different behaviors.
6. **Message passing / dynamic binding:** objects communicate by calling methods; calls bound at run time.

| Procedural (POP) | Object-Oriented (OOP) |
|---|---|
| Program divided into **functions** | Program divided into **objects** |
| Top-down approach | Bottom-up approach |
| Data moves freely between functions (global data) | Data hidden, accessed via methods |
| Little or no data security | Data hiding with access modifiers |
| Hard to reuse and extend | Reuse via inheritance, extension via polymorphism |
| No overloading | Overloading & overriding |
| Examples: C, Pascal, FORTRAN | C++, Java, C#, Python |

**Advantages of OOP:** modularity, reusability, maintainability, scalability, security, real-world modelling.

---

### Q2. ⭐⭐⭐ Differentiate Class and Object with an example.

| Class | Object |
|---|---|
| Blueprint / template | Instance of a class |
| Logical entity | Physical (runtime) entity |
| Declared once | Many objects can be created |
| No memory for instance data when declared | Memory allocated on creation |
| Declared with `class` keyword | Created with `new` (Java) or declaration (C++) |

```java
class BankAccount {                 // class
    private String accNo;
    private double balance;

    BankAccount(String accNo, double balance) {
        this.accNo = accNo;
        this.balance = balance;
    }
    void deposit(double amt) { balance += amt; }
    double getBalance() { return balance; }
}

BankAccount a1 = new BankAccount("BB-001", 5000);   // object 1
BankAccount a2 = new BankAccount("BB-002", 9000);   // object 2
```

---

### Q3. ⭐⭐⭐ What is a constructor? Explain its types with examples. How is it different from a method?

A **constructor** is a special member that initializes a new object. It has the **same name as the class**, **no return type**, and is called **automatically** when the object is created.

**Types:**
1. **Default constructor:** no arguments (compiler-provided if none is written).
2. **Parameterized constructor:** takes arguments to initialize with given values.
3. **Copy constructor:** creates an object as a copy of another (built into C++; written manually in Java).
4. **Constructor overloading:** multiple constructors with different parameter lists.

```java
class Student {
    String name; int roll;

    Student() { this("Unknown", 0); }                // default → chains via this()
    Student(String n, int r) { name = n; roll = r; } // parameterized
    Student(Student s) { name = s.name; roll = s.roll; } // copy
}
```
```cpp
// C++
class Point {
    int x, y;
public:
    Point() : x(0), y(0) {}                       // default
    Point(int a, int b) : x(a), y(b) {}           // parameterized
    Point(const Point &p) : x(p.x), y(p.y) {}     // copy
};
```

| Constructor | Method |
|---|---|
| Same name as class | Any name |
| No return type | Must have a return type (or void) |
| Called automatically at creation | Called explicitly |
| Not inherited | Inherited (if accessible) |
| Cannot be abstract/static/final (Java) | Can be |

**Shallow vs deep copy:** shallow copy copies pointer/reference values (both objects share the same memory); deep copy duplicates the pointed-to data. Default C++ copy constructor is shallow, so classes holding raw pointers need a user-defined deep copy.

---

### Q4. ⭐⭐ What is a destructor? Write its characteristics. How does Java handle object destruction?

A **destructor** (C++) is a special member function called automatically when an object is destroyed (goes out of scope or is `delete`d). It releases resources (memory, files, locks).

**Characteristics:**
- Name = `~ClassName`; no return type, **no parameters** → **cannot be overloaded** (only one per class).
- Called in **reverse order** of construction.
- Should be **virtual** in a base class used polymorphically, so that `delete basePtr;` calls the derived destructor too (otherwise memory leak / undefined behavior).

```cpp
class File {
    FILE *fp;
public:
    File(const char *name) { fp = fopen(name, "r"); }
    ~File() { if (fp) fclose(fp); cout << "File closed\n"; }
};
```

**Java:** no destructor. The **Garbage Collector** frees unreachable objects automatically. `finalize()` was deprecated (Java 9) because its timing is unpredictable. Resource cleanup uses **try-with-resources** (`AutoCloseable.close()`) or `finally`.

---

### Q5. ⭐⭐⭐ What is inheritance? Explain types of inheritance with diagrams. Why doesn't Java support multiple inheritance with classes?

**Inheritance** is the mechanism by which a **child (derived/sub) class** acquires the fields and methods of a **parent (base/super) class**. It models an **IS-A** relationship and enables code reuse and method overriding.

```
Single        Multilevel      Hierarchical       Multiple (C++ / Java via interfaces)    Hybrid
  A              A                 A                 A     B                            A
  |              |               / | \                \   /                           /   \
  B              B              B  C  D                 C                            B     C
                 |                                                                    \   /
                 C                                                                      D
```

| Type | Java class | Java interface | C++ |
|---|---|---|---|
| Single | ✔ | ✔ | ✔ |
| Multilevel | ✔ | ✔ | ✔ |
| Hierarchical | ✔ | ✔ | ✔ |
| Multiple | ✘ | ✔ | ✔ |
| Hybrid | ✘ | ✔ | ✔ |

```java
class Vehicle { void start() { System.out.println("Vehicle starts"); } }
class Car extends Vehicle { void honk() { System.out.println("Beep"); } }
// Car c = new Car(); c.start(); c.honk();
```

**Diamond problem:** If B and C both inherit from A and override `show()`, and D inherits from both B and C, then `d.show()` is ambiguous. Java avoids this by allowing only one superclass. With interfaces, if two default methods clash, the class **must override** the method and choose explicitly (`B.super.show()`). C++ solves it using **virtual inheritance** (`class B : virtual public A`).

**Advantages:** reusability, extensibility, polymorphism. **Disadvantages:** tight coupling between parent and child; deep hierarchies are hard to maintain ("favor composition over inheritance").

---

### Q6. ⭐⭐⭐ What is polymorphism? Differentiate compile-time and run-time polymorphism with examples.

**Polymorphism** ("many forms") lets one interface represent different underlying forms/behaviors.

```java
// Compile-time: method overloading
class Calc {
    int add(int a, int b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
    double add(double a, double b) { return a + b; }
}

// Run-time: method overriding
class Shape { double area() { return 0; } }
class Circle extends Shape {
    double r; Circle(double r) { this.r = r; }
    @Override double area() { return Math.PI * r * r; }
}
class Square extends Shape {
    double s; Square(double s) { this.s = s; }
    @Override double area() { return s * s; }
}

Shape[] shapes = { new Circle(1), new Square(2) };
for (Shape sh : shapes) System.out.println(sh.area()); // 3.14..., 4.0
```

| Compile-time (Static) | Run-time (Dynamic) |
|---|---|
| Method overloading, operator overloading (C++) | Method overriding |
| Resolved by compiler (early/static binding) | Resolved by JVM/vtable at run time (late/dynamic binding) |
| Same class (usually) | Requires inheritance (IS-A) |
| Different signatures | Same signature |
| Faster | Slightly slower (indirect call), more flexible |

---

### Q7. ⭐⭐⭐ Differentiate method overloading and method overriding.

| Basis | Overloading | Overriding |
|---|---|---|
| Definition | Same name, **different parameters** | Same name **and** same parameters in subclass |
| Where | Same class (or subclass) | Parent–child classes |
| Polymorphism | Compile-time | Run-time |
| Return type | Can differ (but not alone) | Same or covariant |
| Access modifier | Any | Cannot be more restrictive |
| static/final/private methods | Can be overloaded | Cannot be overridden |
| Exceptions | Any | Cannot throw broader **checked** exceptions |
| Purpose | Increase readability | Provide specific implementation |

```java
class Printer {
    void print(int x) { }          // overloading
    void print(String s) { }
}
class Parent { void show() { System.out.println("Parent"); } }
class Child extends Parent {
    @Override void show() { System.out.println("Child"); }   // overriding
}
```

---

### Q8. ⭐⭐⭐ What is encapsulation? How is it implemented? Differentiate encapsulation and abstraction.

**Encapsulation** = binding data and the methods that operate on it into a single unit (class) and **restricting direct access** to the data. Implemented by:
1. Declaring fields `private`.
2. Providing `public` getter/setter methods with validation.

```java
public class Account {
    private double balance;                    // hidden

    public double getBalance() { return balance; }

    public void withdraw(double amt) {
        if (amt <= 0 || amt > balance)
            throw new IllegalArgumentException("Invalid amount");
        balance -= amt;                        // controlled access
    }
}
```
**Benefits:** data integrity (validation), security, flexibility to change internals without affecting users, easier testing.

| Encapsulation | Abstraction |
|---|---|
| Hides **data** (internal state) | Hides **implementation complexity** |
| "How data is protected" | "What an object does" |
| Implementation level | Design level |
| Achieved by access modifiers, getters/setters | Achieved by abstract classes and interfaces |
| Example: private `balance` with `withdraw()` | Example: `Payment` interface with `pay()`; caller doesn't know whether it's card or mobile banking |

---

### Q9. ⭐⭐⭐ Differentiate abstract class and interface (Java). When would you use each?

| Basis | Abstract Class | Interface |
|---|---|---|
| Keyword | `abstract class` / `extends` | `interface` / `implements` |
| Methods | Abstract + concrete | Abstract; `default`, `static` (Java 8+), `private` (Java 9+) |
| Variables | Any (instance, static, final, non-final) | Only `public static final` constants |
| Constructors | Yes | No |
| Multiple inheritance | A class extends only **one** | A class implements **many** |
| Access modifiers of members | Any | Methods implicitly `public` |
| State | Can hold state | Cannot hold instance state |
| Relationship | IS-A (closely related classes) | CAN-DO capability (unrelated classes) |
| Speed (historically) | Slightly faster | Slightly slower (extra lookup) |

```java
abstract class Employee {
    protected String name;
    Employee(String name) { this.name = name; }
    abstract double salary();                    // must be implemented
    void show() { System.out.println(name + ": " + salary()); }
}
class Officer extends Employee {
    Officer(String n) { super(n); }
    double salary() { return 80000; }
}

interface Payable { double pay(); }
interface Taxable { double TAX_RATE = 0.10; double tax(); }
class Contractor implements Payable, Taxable {
    public double pay() { return 50000; }
    public double tax() { return pay() * TAX_RATE; }
}
```

**Use an abstract class** when related classes share code/state and a common base (Employee → Officer, Manager).
**Use an interface** to define a contract/capability that unrelated classes can implement, or for multiple inheritance of type (Comparable, Runnable, Serializable).

---

### Q10. ⭐⭐⭐ What is exception handling? Explain try, catch, finally, throw, throws with an example.

An **exception** is an abnormal event during execution that disrupts normal flow (divide by zero, file not found, null reference). **Exception handling** lets the program detect and recover gracefully instead of crashing.

| Keyword | Purpose |
|---|---|
| `try` | Encloses code that may throw an exception |
| `catch` | Handles a specific exception type |
| `finally` | Always executes (cleanup) |
| `throw` | Explicitly throws an exception object |
| `throws` | Declares exceptions a method may propagate |

```java
class InsufficientBalanceException extends Exception {   // custom checked exception
    InsufficientBalanceException(String msg) { super(msg); }
}

class Account {
    private double balance = 1000;

    void withdraw(double amt) throws InsufficientBalanceException {
        if (amt > balance)
            throw new InsufficientBalanceException("Balance too low");
        balance -= amt;
    }
}

public class Main {
    public static void main(String[] args) {
        Account acc = new Account();
        try {
            acc.withdraw(5000);
        } catch (InsufficientBalanceException e) {
            System.out.println("Error: " + e.getMessage());
        } finally {
            System.out.println("Transaction ended");
        }
    }
}
// Output: Error: Balance too low
//         Transaction ended
```

**Java exception hierarchy:**
```
Object
 └── Throwable
      ├── Error  (OutOfMemoryError, StackOverflowError): unrecoverable
      └── Exception
           ├── Checked: IOException, SQLException, ClassNotFoundException
           └── RuntimeException (Unchecked): NullPointerException,
               ArithmeticException, ArrayIndexOutOfBoundsException,
               NumberFormatException, ClassCastException
```

---

### Q11. ⭐⭐ Differentiate checked and unchecked exceptions. Also Error vs Exception.

| Checked | Unchecked |
|---|---|
| Checked at **compile time** | Occur at **run time** |
| Must be caught or declared with `throws` | Handling is optional |
| Subclasses of `Exception` (except RuntimeException) | `RuntimeException` and its subclasses |
| Usually external conditions (file, network, DB) | Usually programming bugs |
| IOException, SQLException | NullPointerException, ArithmeticException |

| Error | Exception |
|---|---|
| Serious problems from the JVM/system | Conditions the application can handle |
| Generally not recoverable; should not be caught | Recoverable with try-catch |
| OutOfMemoryError, StackOverflowError | IOException, NullPointerException |

---

### Q12. ⭐⭐⭐ Explain access modifiers in Java and C++.

**Java:**

| Modifier | Same class | Same package | Subclass (other package) | Other package |
|---|---|---|---|---|
| `private` | ✔ | ✘ | ✘ | ✘ |
| default (none) | ✔ | ✔ | ✘ | ✘ |
| `protected` | ✔ | ✔ | ✔ | ✘ |
| `public` | ✔ | ✔ | ✔ | ✔ |

**C++:** `private` (class + friends), `protected` (class + derived classes + friends), `public` (everyone). Default for `class` = private; for `struct` = public.

**C++ inheritance mode** changes inherited member visibility:

| Base member | `public` inheritance | `protected` inheritance | `private` inheritance |
|---|---|---|---|
| public | public | protected | private |
| protected | protected | protected | private |
| private | not accessible | not accessible | not accessible |

**Rule when overriding (Java):** you can keep or widen access, never narrow it (protected → public ✔, public → protected ✘).

---

### Q13. ⭐⭐ Explain `static`, `final`, `this` and `super` keywords in Java.

- **`static`:** belongs to the class, not objects. Static variables are shared; static methods are called via class name and cannot use `this`/`super` or access instance members directly; static blocks run once when the class is loaded. `main` is static so the JVM can call it without an object.
- **`final`:** variable → constant (assigned once); method → cannot be overridden; class → cannot be extended (`String`, `Math`).
- **`this`:** reference to the current object: `this.x = x`, `this(...)` constructor chaining, passing current object as argument, returning the current object.
- **`super`:** reference to the immediate parent: `super.method()` calls the overridden parent version, `super.field` accesses hidden parent field, `super(...)` calls parent constructor (must be the first statement; inserted implicitly as `super()` if omitted).

```java
class Parent {
    String name = "Parent";
    Parent() { System.out.println("Parent constructor"); }
    void show() { System.out.println("Parent show"); }
}
class Child extends Parent {
    String name = "Child";
    Child() { super(); System.out.println("Child constructor"); }
    void show() {
        super.show();
        System.out.println(super.name + " / " + this.name);
    }
}
// new Child().show();
// Parent constructor
// Child constructor
// Parent show
// Parent / Child
```

---

### Q14. ⭐⭐ What is a virtual function in C++? Explain pure virtual function and virtual destructor.

A **virtual function** is a base-class member function declared with `virtual`, which is overridden in a derived class and resolved at **run time** based on the actual object type when called through a base pointer/reference.

```cpp
class Shape {
public:
    virtual double area() = 0;          // pure virtual → Shape is abstract
    virtual ~Shape() { }                // virtual destructor
};
class Rect : public Shape {
    double w, h;
public:
    Rect(double w, double h) : w(w), h(h) {}
    double area() override { return w * h; }
};

Shape *s = new Rect(3, 4);
cout << s->area();   // 12 (dynamic binding)
delete s;            // calls ~Rect() then ~Shape() because destructor is virtual
```
- **Mechanism:** each class with virtual functions has a **vtable** (table of function pointers); each object holds a hidden **vptr** to its class's vtable.
- **Pure virtual function** (`= 0`): no implementation in base; makes the class **abstract** (cannot be instantiated); derived classes must override it.
- **Virtual destructor:** without it, `delete basePtr` calls only the base destructor → derived resources leak.
- Constructors **cannot** be virtual.

---

### Q15. ⭐⭐ 🖥️ Predict the output and explain.

```java
class A {
    A() { System.out.print("A "); }
    void m() { System.out.print("A.m "); }
    static void s() { System.out.print("A.s "); }
}
class B extends A {
    B() { System.out.print("B "); }
    @Override void m() { System.out.print("B.m "); }
    static void s() { System.out.print("B.s "); }
}
public class Main {
    public static void main(String[] args) {
        A obj = new B();
        obj.m();
        obj.s();
    }
}
```
**Output:** `A B B.m A.s`

**Explanation:**
1. `new B()` → B's constructor implicitly calls `super()` first → prints `A `, then `B `.
2. `obj.m()` → instance method overridden; dynamic dispatch on actual type **B** → `B.m `.
3. `obj.s()` → static methods are **hidden**, not overridden; resolved at compile time using the reference type **A** → `A.s `.

---

### Q16. ⭐⭐ Explain association, aggregation and composition with examples.

All three are **HAS-A / USES-A** relationships (as opposed to IS-A inheritance).

| | Association | Aggregation | Composition |
|---|---|---|---|
| Meaning | General "uses" link between objects | Weak "has-a" (whole–part) | Strong "has-a" (whole owns part) |
| Lifetime | Independent | Part can exist without whole | Part destroyed with whole |
| UML symbol | Plain line | Hollow diamond ◇ at whole | Filled diamond ◆ at whole |
| Example | Customer ↔ Bank | Department ◇— Teacher | House ◆— Room, Car ◆— Engine (built inside) |

```java
class Engine { }
class Car {
    private final Engine engine = new Engine();  // composition: created & owned by Car
}
class Teacher { }
class Department {
    private List<Teacher> teachers;              // aggregation: teachers passed in, live independently
    Department(List<Teacher> t) { teachers = t; }
}
```
**Design principle:** "Favor composition over inheritance": it gives looser coupling and lets behavior change at run time.

---

### Q17. ⭐⭐ Write a Java program demonstrating all four OOP pillars (bank example).

```java
// Abstraction: interface hides how interest is computed
interface InterestBearing { double interest(); }

// Abstraction + Encapsulation
abstract class Account implements InterestBearing {
    private final String accNo;        // encapsulated
    protected double balance;

    Account(String accNo, double balance) {
        this.accNo = accNo;
        this.balance = balance;
    }
    public String getAccNo() { return accNo; }
    public double getBalance() { return balance; }

    public void deposit(double amt) {
        if (amt <= 0) throw new IllegalArgumentException("Amount must be positive");
        balance += amt;
    }
}

// Inheritance
class SavingsAccount extends Account {
    SavingsAccount(String no, double bal) { super(no, bal); }
    @Override public double interest() { return balance * 0.06; }   // Polymorphism (overriding)
}

class CurrentAccount extends Account {
    CurrentAccount(String no, double bal) { super(no, bal); }
    @Override public double interest() { return 0; }
}

public class Bank {
    public static void main(String[] args) {
        Account[] list = { new SavingsAccount("S-1", 10000), new CurrentAccount("C-1", 20000) };
        for (Account a : list)                                       // run-time polymorphism
            System.out.println(a.getAccNo() + " interest = " + a.interest());
    }
}
// S-1 interest = 600.0
// C-1 interest = 0.0
```

---

### Q18. ⭐ Short notes: (a) Object class (b) Upcasting/Downcasting (c) Immutable class

**(a) `Object` class:** root of every Java class. Key methods: `toString()`, `equals()`, `hashCode()`, `getClass()`, `clone()`, `wait()/notify()`. If you override `equals()`, also override `hashCode()` (equal objects must have equal hash codes).

**(b) Upcasting/Downcasting:**
- **Upcasting:** child reference → parent type (`Animal a = new Dog();`). Implicit and safe; enables polymorphism.
- **Downcasting:** parent reference → child type (`Dog d = (Dog) a;`). Explicit; throws `ClassCastException` if the object isn't actually a Dog. Check first with `instanceof`.

**(c) Immutable class** (e.g. `String`): state cannot change after creation. Steps: declare class `final`; all fields `private final`; no setters; initialize via constructor; return defensive copies of mutable fields. Benefits: thread-safe, safe as HashMap keys, cacheable.

---

### Q19. ⭐⭐⭐ 📜 In the code below, which methods overload, override or hide superclass methods? *(BB Assistant Programmer 2023 written)*

```java
class A {
    public void m1() { System.out.println("A.m1()"); }
    public void m2(int i) { System.out.println("A.m2(int)"); }
    public void m3(int i) { System.out.println("A.m3(int)"); }
    public static void m4(int i) { System.out.println("A.m4(int)"); }
}

class B extends A {
    public static void m1(int i) { System.out.println("B.m1(int)"); }   // overloads m1
    @Override
    public void m2(int i) { System.out.println("B.m2(int)"); }          // overrides m2
    public void m3(String s) { System.out.println("B.m3(String)"); }    // overloads m3
    public static void m4(int i) { System.out.println("B.m4(int)"); }   // hides A.m4
}
```

| Method in B | Relationship to A | Reason |
|---|---|---|
| `static m1(int)` | **Overloads** `m1()` | Same name, different parameter list. It is static, but that does not matter for overloading |
| `m2(int)` | **Overrides** `m2(int)` | Instance method, same signature and return type; chosen at **run time** |
| `m3(String)` | **Overloads** `m3(int)` | Same name, different parameter type; B now has both `m3(int)` (inherited) and `m3(String)` |
| `static m4(int)` | **Hides** `A.m4(int)` | Static method with the same signature; chosen at **compile time** by the reference type |

**Demonstration (output verified):**

```java
A ref = new B();
ref.m1();     // A.m1()      inherited, not overridden
ref.m2(5);    // B.m2(int)   overriding: actual object decides
ref.m3(5);    // A.m3(int)   B.m3(String) does not match an int argument
ref.m4(5);    // A.m4(int)   hiding: reference type A decides
B.m4(5);      // B.m4(int)
B.m1(5);      // B.m1(int)
```

| Basis | Overloading | Overriding | Hiding |
|---|---|---|---|
| Methods | Same name, **different parameters** | Instance method, **same signature** | **Static** method, same signature |
| Where | Same class or subclass | Subclass | Subclass |
| Resolved | Compile time | **Run time** (dynamic dispatch) | Compile time (reference type) |
| Polymorphism | Static | Dynamic | None |
| `@Override` allowed | No | Yes | No (compile error) |

**Rules to remember:** an instance method cannot override a static method and a static method cannot hide an instance method with the same signature (both are compile errors). Private and final methods cannot be overridden.

---

# Part C: Last-Minute Cheat Sheet

- **4 pillars (A PIE):** Abstraction, Polymorphism, Inheritance, Encapsulation.
- **Class** = blueprint (logical); **Object** = instance (physical, has state + behavior + identity).
- **Constructor:** same name as class, no return type, auto-called, not inherited, can be overloaded. Default constructor vanishes once you write any constructor. Order: **base → derived**.
- **Destructor (C++):** `~Name()`, no args, no return, **one per class (no overloading)**, order **derived → base**. Make it `virtual` in polymorphic base classes. Java → Garbage Collector.
- **Copy constructor (C++):** `X(const X&)`; must take reference; default is shallow copy.
- **Inheritance:** IS-A. Java: `extends` (one class), `implements` (many interfaces). Types: single, multilevel, hierarchical, multiple, hybrid. Java classes: no multiple (diamond problem).
- **Not inherited:** private members, constructors. **Not overridden:** static (hidden), final, private methods.
- **Overloading** = same name, different params, compile-time. Return type alone ✘.
- **Overriding** = same signature in subclass, run-time; access cannot be narrowed; covariant return OK; `@Override`.
- **Dynamic dispatch** uses **object type**; static methods/fields use **reference type**.
- **C++ run-time polymorphism** needs `virtual`; vtable + vptr. Pure virtual `= 0` → abstract class.
- **Abstract class:** can't instantiate; can have constructors, state, concrete + abstract methods; single inheritance.
- **Interface:** fields `public static final`; methods `public abstract` (+ `default`/`static` since Java 8, `private` since 9); no constructors; multiple implementation. Functional = 1 abstract method; Marker = 0 methods.
- **Illegal combos:** `abstract final`, `abstract static`, `abstract private`.
- **Encapsulation** = data hiding (private + getters/setters). **Abstraction** = complexity hiding (abstract class/interface).
- **Association / Aggregation (◇, weak) / Composition (◆, strong).**
- **Exceptions:** `Throwable` → `Error` | `Exception` → (checked) | `RuntimeException` (unchecked).
  - Checked: IOException, SQLException, FileNotFoundException, ClassNotFoundException.
  - Unchecked: NullPointer, Arithmetic, ArrayIndexOutOfBounds, NumberFormat, ClassCast.
  - `finally` always runs (except `System.exit`). `return` in finally overrides try's return.
  - Catch order: specific → general. `throw` = throws an object; `throws` = declares.
- **Access (Java):** private < default < protected < public. protected = package + subclasses. Top-level class: only public/default. C++ class default = private, struct default = public.
- **Keywords:** `this` (current object, `this()`), `super` (parent, `super()` first line), `static` (class-level, no `this`), `final` (constant / no override / no inherit).
- **C++ only:** destructor, operator overloading, friend function, multiple inheritance, virtual base class, pointers to objects. Non-overloadable operators: `:: . .* ?: sizeof`.
