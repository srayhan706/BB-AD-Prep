# 🧩 Object-Oriented Programming: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 2):** Class, Object, Constructor, Destructor · Inheritance, Polymorphism, Encapsulation · Abstraction, Method Overloading · Method Overriding, Abstract Class · Interface, Exception Handling · Access Modifiers
> (Reference texts: Herbert Schildt *Java: The Complete Reference*; Balagurusamy *Object-Oriented Programming with C++*; Bjarne Stroustrup *The C++ Programming Language*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written bank with full model answers and code. Part C is a cheat sheet for the night before.
> Examples are in **Java** unless marked **C++** (destructors, multiple inheritance and `virtual` are C++-specific topics).
>
> ⭐ = very frequently asked  |  🖥️ = output-prediction / code question

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Class, Object, Constructor, Destructor](#a1-class-object-constructor-destructor)
  - [A2. Inheritance, Polymorphism, Encapsulation](#a2-inheritance-polymorphism-encapsulation)
  - [A3. Abstraction, Overloading, Overriding, Abstract Class](#a3-abstraction-overloading-overriding-abstract-class)
  - [A4. Interface & Exception Handling](#a4-interface--exception-handling)
  - [A5. Access Modifiers & Keywords](#a5-access-modifiers--keywords)
- [Part B: Written Questions](#part-b-written-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. Class, Object, Constructor, Destructor

**1.** ⭐ Which of the following is **not** one of the four pillars of OOP?
- (a) Encapsulation
- (b) Inheritance
- (c) Compilation
- (d) Polymorphism

<details><summary>Answer</summary>

**(c) Compilation.** The four pillars: **Encapsulation, Abstraction, Inheritance, Polymorphism** (mnemonic **"A PIE"**).
</details>

**2.** ⭐ A **class** is best described as:
- (a) An instance of an object
- (b) A blueprint/template that defines attributes and methods
- (c) A memory location
- (d) A function

<details><summary>Answer</summary>

**(b) A blueprint.** An **object** is an instance of a class: it has **state** (fields), **behavior** (methods) and **identity**.
</details>

**3.** Memory for an object's instance variables is allocated when:
- (a) The class is declared
- (b) The object is created (instantiated)
- (c) The program is compiled
- (d) A method is called

<details><summary>Answer</summary>

**(b) When the object is created** (e.g. `new` in Java; objects live on the heap). A class declaration itself allocates no instance memory.
</details>

**4.** ⭐ A constructor:
- (a) Has a return type `void`
- (b) Has the same name as the class and no return type
- (c) Must be called explicitly
- (d) Can be declared `abstract`

<details><summary>Answer</summary>

**(b)** Same name as the class, **no return type** (not even void), called **automatically** at object creation. Cannot be `abstract`, `static` or `final` in Java.
</details>

**5.** If a class defines **no constructor**, the compiler provides:
- (a) A copy constructor only
- (b) A default (no-argument) constructor
- (c) A parameterized constructor
- (d) Nothing; it is a compile error

<details><summary>Answer</summary>

**(b) A default no-argument constructor.** Once you define **any** constructor, the default one is **no longer** generated.
</details>

**6.** ⭐ Which constructor is called in C++ for `Box b2 = b1;`?
- (a) Default constructor
- (b) Parameterized constructor
- (c) Copy constructor
- (d) Destructor

<details><summary>Answer</summary>

**(c) Copy constructor:** `Box(const Box &other)`. Also invoked when passing/returning objects by value.
</details>

**7.** Why must a C++ copy constructor take its argument **by reference**?
- (a) For speed only
- (b) Passing by value would call the copy constructor recursively (infinitely)
- (c) References are mandatory for all parameters
- (d) To allow modification of the source

<details><summary>Answer</summary>

**(b)** Pass-by-value would itself need a copy → infinite recursion.
</details>

**8.** ⭐ A **destructor** in C++:
- (a) Can be overloaded
- (b) Takes parameters
- (c) Has the name `~ClassName()`, no parameters, no return type
- (d) Is called when the object is created

<details><summary>Answer</summary>

**(c)** Exactly **one** destructor per class; cannot be overloaded; called automatically when the object goes out of scope or is `delete`d. Used to release resources.
</details>

**9.** 🖥️ (C++) What is the output?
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

**10.** Java has no destructor. Which mechanism handles memory release?
- (a) `delete` operator
- (b) Garbage Collector
- (c) `free()` function
- (d) `~` method

<details><summary>Answer</summary>

**(b) Garbage Collector** reclaims unreachable objects. `finalize()` is deprecated; use **try-with-resources** / `close()` for resources.
</details>

**11.** ⭐ The `this` keyword refers to:
- (a) The parent class
- (b) The current object
- (c) A static variable
- (d) The main method

<details><summary>Answer</summary>

**(b) The current object.** Used to resolve name conflicts (`this.name = name`), call another constructor (`this(...)`), or pass the current object.
</details>

**12.** A `static` variable in a class is:
- (a) Separate for each object
- (b) Shared by all objects of the class
- (c) Allocated only inside methods
- (d) Always constant

<details><summary>Answer</summary>

**(b) Shared:** one copy per class (class variable). Static methods can be called without an object and **cannot use `this`** or access instance members directly.
</details>

**13.** Constructor chaining in Java within the same class uses:
- (a) `super()`
- (b) `this()`
- (c) `extends`
- (d) `chain()`

<details><summary>Answer</summary>

**(b) `this()`.** `super()` calls the parent constructor. Either must be the **first statement**; you cannot use both in one constructor.
</details>

## A2. Inheritance, Polymorphism, Encapsulation

**14.** ⭐ Inheritance represents which relationship?
- (a) HAS-A
- (b) IS-A
- (c) USES-A
- (d) PART-OF

<details><summary>Answer</summary>

**(b) IS-A** (Car IS-A Vehicle). **HAS-A** = composition/aggregation (Car HAS-A Engine).
</details>

**15.** ⭐ Java does **not** support multiple inheritance through classes mainly to avoid:
- (a) Memory leaks
- (b) The Diamond problem (ambiguity)
- (c) Slow compilation
- (d) Polymorphism

<details><summary>Answer</summary>

**(b) Diamond problem.** Java achieves multiple inheritance of type via **interfaces**. C++ allows it and resolves the diamond with **virtual base classes**.
</details>

**16.** Class C extends B, and B extends A. This is:
- (a) Multiple inheritance
- (b) Hierarchical inheritance
- (c) Multilevel inheritance
- (d) Hybrid inheritance

<details><summary>Answer</summary>

**(c) Multilevel.** Hierarchical = many children of one parent. Multiple = one child, many parents. Hybrid = combination.
</details>

**17.** The keyword used to inherit a class in Java is:
- (a) `implements`
- (b) `inherits`
- (c) `extends`
- (d) `super`

<details><summary>Answer</summary>

**(c) `extends`.** A class `implements` interfaces; an interface `extends` other interfaces.
</details>

**18.** ⭐ Which members of a superclass are **not inherited** (not accessible) in a subclass?
- (a) public
- (b) protected
- (c) private
- (d) default (same package)

<details><summary>Answer</summary>

**(c) private** members are not accessible in the subclass (accessible only via public/protected getters). **Constructors are also not inherited.**
</details>

**19.** ⭐ Polymorphism means:
- (a) One name, many forms
- (b) Data hiding
- (c) Many classes, one object
- (d) Code reuse only

<details><summary>Answer</summary>

**(a) One name, many forms.** Compile-time (static) = **overloading**; Run-time (dynamic) = **overriding**.
</details>

**20.** ⭐ Run-time polymorphism is achieved through:
- (a) Method overloading
- (b) Method overriding (dynamic method dispatch)
- (c) Constructor overloading
- (d) Operator overloading

<details><summary>Answer</summary>

**(b) Method overriding:** the call is resolved at run time based on the **actual object type**, not the reference type (late/dynamic binding).
</details>

**21.** 🖥️ What is printed?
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

**22.** In C++, to achieve run-time polymorphism, the base class function must be declared:
- (a) `static`
- (b) `virtual`
- (c) `inline`
- (d) `friend`

<details><summary>Answer</summary>

**(b) `virtual`.** Implemented with a **vtable** (virtual table) and **vptr**. In Java, all non-static, non-final, non-private methods are virtual by default.
</details>

**23.** ⭐ Encapsulation is achieved by:
- (a) Making all fields public
- (b) Making fields private and exposing public getters/setters
- (c) Using only static methods
- (d) Using inheritance

<details><summary>Answer</summary>

**(b)** Bundling data + methods in one unit and restricting direct access (**data hiding**). Example: Java Bean / POJO with private fields.
</details>

**24.** Data hiding is mainly provided by:
- (a) Inheritance
- (b) Access modifiers (`private`)
- (c) Polymorphism
- (d) Constructors

<details><summary>Answer</summary>

**(b) Access modifiers.**
</details>

**25.** Which is an example of **composition** (strong HAS-A)?
- (a) Department and Teacher (teacher can exist without department)
- (b) House and Room (room cannot exist without house)
- (c) Dog extends Animal
- (d) Interface implementation

<details><summary>Answer</summary>

**(b) House–Room.** Composition: part's lifetime depends on the whole. **Aggregation** (weak HAS-A): part can exist independently (Department–Teacher).
</details>

## A3. Abstraction, Overloading, Overriding, Abstract Class

**26.** ⭐ Abstraction means:
- (a) Showing all implementation details
- (b) Hiding implementation details and showing only essential features
- (c) Making variables private
- (d) Creating multiple objects

<details><summary>Answer</summary>

**(b)** "What it does" not "how." Achieved with **abstract classes** and **interfaces**. (Encapsulation = hiding *data*; abstraction = hiding *complexity*.)
</details>

**27.** ⭐ Method **overloading** requires methods with the same name but different:
- (a) Return types only
- (b) Parameter lists (number, type or order)
- (c) Access modifiers
- (d) Class names

<details><summary>Answer</summary>

**(b) Parameter lists.** Changing **only the return type** is **not** overloading → compile error.
</details>

**28.** 🖥️ Which call is made?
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

**29.** ⭐ Method **overriding** rules in Java. Which is **false**?
- (a) Same name and same parameter list
- (b) Overriding method cannot have a weaker access modifier
- (c) `static` methods can be overridden
- (d) `final` methods cannot be overridden

<details><summary>Answer</summary>

**(c) is false.** Static methods are **hidden**, not overridden (method hiding, resolved at compile time). Private methods are not inherited, so not overridden either. Return type must be the same or a **covariant** (subclass) type.
</details>

**30.** ⭐ An **abstract class** in Java:
- (a) Can be instantiated
- (b) Cannot be instantiated, may have both abstract and concrete methods, and may have constructors
- (c) Cannot have constructors
- (d) Must have only abstract methods

<details><summary>Answer</summary>

**(b).** Its constructor runs when a subclass object is created. A class with even one abstract method must be declared abstract.
</details>

**31.** A subclass of an abstract class that does **not** implement all abstract methods must be:
- (a) final
- (b) static
- (c) declared abstract itself
- (d) private

<details><summary>Answer</summary>

**(c) Declared abstract.**
</details>

**32.** In C++, a class becomes abstract when it has at least one:
- (a) Static function
- (b) Pure virtual function (`virtual void f() = 0;`)
- (c) Friend function
- (d) Inline function

<details><summary>Answer</summary>

**(b) Pure virtual function.** C++ has no `abstract` keyword.
</details>

**33.** Which combination is **illegal** in Java?
- (a) `abstract` + `public`
- (b) `abstract` + `final`
- (c) `final` + `static`
- (d) `public` + `static`

<details><summary>Answer</summary>

**(b) abstract + final:** abstract must be overridden/extended, final forbids it. Also illegal: `abstract` + `private`, `abstract` + `static`.
</details>

**34.** Operator overloading is supported in:
- (a) Java
- (b) C++
- (c) Both
- (d) Neither

<details><summary>Answer</summary>

**(b) C++** (e.g. `operator+`). Java does not support user-defined operator overloading (only built-in `+` for String concatenation). Operators that **cannot** be overloaded in C++: `::`, `.`, `.*`, `?:`, `sizeof`.
</details>

## A4. Interface & Exception Handling

**35.** ⭐ By default, variables in a Java interface are:
- (a) private
- (b) protected
- (c) `public static final`
- (d) instance variables

<details><summary>Answer</summary>

**(c) `public static final`** (constants). Abstract methods are implicitly `public abstract`.
</details>

**36.** Since Java 8, an interface can contain:
- (a) Only abstract methods
- (b) `default` and `static` methods with bodies
- (c) Constructors
- (d) Instance variables

<details><summary>Answer</summary>

**(b) `default` and `static` methods** (Java 9 also allows `private` methods). Interfaces still cannot have constructors or instance state.
</details>

**37.** ⭐ A class can implement:
- (a) Only one interface
- (b) Multiple interfaces
- (c) No interface if it extends a class
- (d) Interfaces only if it is abstract

<details><summary>Answer</summary>

**(b) Multiple interfaces:** `class A extends B implements I1, I2 { }`.
</details>

**38.** An interface with **exactly one abstract method** is called a:
- (a) Marker interface
- (b) Functional interface
- (c) Abstract interface
- (d) Static interface

<details><summary>Answer</summary>

**(b) Functional interface** (e.g. `Runnable`, `Comparator`); usable with lambdas. A **marker interface** has no methods (e.g. `Serializable`, `Cloneable`).
</details>

**39.** ⭐ Which block **always executes** whether or not an exception occurs?
- (a) try
- (b) catch
- (c) finally
- (d) throw

<details><summary>Answer</summary>

**(c) finally** (except if `System.exit()` is called or the JVM crashes). Used for cleanup (closing files, connections).
</details>

**40.** ⭐ Difference between `throw` and `throws`:
- (a) Both are the same
- (b) `throw` explicitly throws an exception object; `throws` declares exceptions a method may throw
- (c) `throws` throws an object; `throw` declares
- (d) `throw` is used only for checked exceptions

<details><summary>Answer</summary>

**(b).** `throw new IllegalArgumentException("x");` vs `void read() throws IOException`.
</details>

**41.** ⭐ Which is a **checked** exception in Java?
- (a) `NullPointerException`
- (b) `ArithmeticException`
- (c) `IOException`
- (d) `ArrayIndexOutOfBoundsException`

<details><summary>Answer</summary>

**(c) `IOException`.** Checked exceptions (checked at compile time): IOException, SQLException, ClassNotFoundException, FileNotFoundException. Unchecked = `RuntimeException` and its subclasses.
</details>

**42.** The root class of all exceptions and errors in Java is:
- (a) `Exception`
- (b) `Error`
- (c) `Throwable`
- (d) `Object`

<details><summary>Answer</summary>

**(c) `Throwable`** → subclasses `Exception` and `Error`. (`Object` is the root of all classes.) `Error` (e.g. `OutOfMemoryError`, `StackOverflowError`) should normally not be caught.
</details>

**43.** 🖥️ What is the output?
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

**44.** When multiple `catch` blocks are used, they should be ordered:
- (a) From most general to most specific
- (b) From most specific (subclass) to most general (superclass)
- (c) Any order
- (d) Alphabetically

<details><summary>Answer</summary>

**(b) Specific → general.** Putting `catch (Exception e)` first makes later catches unreachable → compile error.
</details>

**45.** 🖥️ What does this method return?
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

## A5. Access Modifiers & Keywords

**46.** ⭐ Which Java access modifier gives the **most restricted** access?
- (a) public
- (b) protected
- (c) default (package-private)
- (d) private

<details><summary>Answer</summary>

**(d) private:** class only. Order (most → least restrictive): **private < default < protected < public**.
</details>

**47.** ⭐ A `protected` member in Java is accessible in:
- (a) Same class only
- (b) Same package only
- (c) Same package and subclasses in other packages
- (d) Everywhere

<details><summary>Answer</summary>

**(c) Same package + subclasses (even in other packages).**
</details>

**48.** If no access modifier is specified for a Java class member, it is:
- (a) private
- (b) public
- (c) package-private (default)
- (d) protected

<details><summary>Answer</summary>

**(c) Default (package-private):** accessible only within the same package. In C++, class members default to **private**, struct members to **public**.
</details>

**49.** A top-level Java class can be declared:
- (a) private
- (b) protected
- (c) public or default only
- (d) Any modifier

<details><summary>Answer</summary>

**(c) public or default.** (It can also be `abstract` or `final`.) Nested classes may be private/protected.
</details>

**50.** ⭐ The `final` keyword applied to a **class** means:
- (a) It cannot be instantiated
- (b) It cannot be inherited
- (c) All methods are static
- (d) It must be abstract

<details><summary>Answer</summary>

**(b) Cannot be inherited** (e.g. `String`). `final` variable = constant; `final` method = cannot be overridden.
</details>

**51.** In C++, a `friend` function:
- (a) Is a member of the class
- (b) Is not a member but can access private and protected members
- (c) Can only access public members
- (d) Is inherited

<details><summary>Answer</summary>

**(b).** Friendship is not inherited, not mutual and not transitive. It weakens encapsulation.
</details>

**52.** Which keyword refers to the **immediate parent class** object in Java?
- (a) this
- (b) super
- (c) parent
- (d) base

<details><summary>Answer</summary>

**(b) super:** `super.method()`, `super.field`, `super(args)`. (C# uses `base`.)
</details>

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
