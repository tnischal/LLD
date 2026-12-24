# Static Members (static fields and methods)

> "The school's name and its total student count are written on the main gate board. Every student shares that one board. Each student's own name and roll number are on their own ID card."

**Concept:** Belongs to the class, not to any object
**Difficulty:** Easy

---

## 1. Definition

The keyword **`static`** means a field or method **belongs to the class itself**, not to any individual object.

- A **static field** is stored **once**, and all objects of that class share it.
- A **static method** can be called **without creating an object**, using the class name: `ClassName.method()`.
- A static method **cannot** directly use non-static (instance) fields, because there is no particular object to read them from.

In short: **static = shared by the whole class, no object needed.**

## 2. Real-World Example (Funny but true)

**The School Gate Board.**

Every student in a school has their own **ID card** (instance fields: name, roll number). But the school also has one **gate board** outside saying "Sunrise School — Total Students: 1200". This board is shared by everyone.

When a new student joins, the office updates the **one board** (a static field), not every student's card. The board can be read by anyone walking past, even if they have not joined yet (static method, no object needed).

| Real life | Code |
|---|---|
| Gate board: school name, total students | `static` fields |
| Student ID card: name, roll number | Instance fields |
| Reading the board from the road | `ClassName.method()` |
| Board update when a student joins | Static field changed in the constructor |

## 3. When to Use It

- Data that is common to all objects: a counter, a constant, a configuration.
- Utility methods that do not need object data: `Math.max()`, `Integer.parseInt()`.
- Constants: `static final double PI = 3.14159;`.
- Factory methods: `LocalDate.now()`.

## 4. When NOT to Use It

- For data that should differ per object. Static fields are shared, so one student's change affects all.
- Too many static methods makes code hard to test and reuse (global state).
- When you need polymorphism. Static methods cannot be overridden (only hidden).

## 5. Java Code

```java
class Student {
    // Static field: shared by ALL students
    private static int totalStudents = 0;
    static final String SCHOOL_NAME = "Sunrise School";

    // Instance fields: different for each student
    private final String name;
    private final int rollNumber;

    Student(String name) {
        this.name = name;
        totalStudents++;                  // updates the shared counter
        this.rollNumber = totalStudents;  // roll number = admission order
    }

    // Static method: no object needed
    static int getTotalStudents() {
        return totalStudents;
    }

    void showIdCard() {
        System.out.println(SCHOOL_NAME + " | " + name + " | roll " + rollNumber);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("Before admission: " + Student.getTotalStudents());

        Student aarav = new Student("Aarav");
        Student diya = new Student("Diya");

        aarav.showIdCard();
        diya.showIdCard();

        System.out.println("Total students: " + Student.getTotalStudents());
        System.out.println("School: " + Student.SCHOOL_NAME);
    }
}
```

**Output:**
```
Before admission: 0
Sunrise School | Aarav | roll 1
Sunrise School | Diya | roll 2
Total students: 2
School: Sunrise School
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `private static int totalStudents = 0;` | One counter for the whole class. It exists even before any student is created. |
| `static final String SCHOOL_NAME = "Sunrise School";` | A static **constant**. `final` means it never changes. Convention: UPPER_CASE names. |
| `private final String name;` | Instance field: each student has their own. |
| `Student(String name) {` | Constructor runs once per student. |
| `totalStudents++;` | Increases the shared counter. Every object sees the new value. |
| `this.rollNumber = totalStudents;` | Each student's roll number is the counter value at admission. |
| `static int getTotalStudents()` | Static method. Can read the static counter, but cannot read `name` (no object). |
| `System.out.println("Before admission: " + Student.getTotalStudents());` | Called on the class, no `new` needed. Prints 0. |
| `Student aarav = new Student("Aarav");` | Counter becomes 1; Aarav gets roll 1. |
| `Student diya = new Student("Diya");` | Counter becomes 2; Diya gets roll 2. |
| `aarav.showIdCard();` | Uses the shared constant and the object's own fields. |
| `Student.SCHOOL_NAME` | Accessed through the class name. |

## 7. Real-World Scenarios

1. **Math utilities** — `Math.sqrt()`, `Math.max()` need no object.
2. **Counting objects** — Number of active user sessions across the server.
3. **App configuration** — A static `Config.APP_NAME` constant used everywhere.
4. **Logger factory** — `LoggerFactory.getLogger(...)` is a static method.
5. **Unique ID generator** — A static counter for order numbers or ticket numbers.
6. **Mathematical constants** — `Math.PI`, `Integer.MAX_VALUE`.
7. **Main method** — `public static void main` is static so the JVM can run it without creating an object.

## 8. Key Notes (Book Style)

- **Static is loaded once** when the class is loaded by the JVM, before any object is created.
- **Static method cannot use `this`** or instance fields, because there is no current object.
- **Static is not polymorphic:** if a child class defines a static method with the same name, it **hides** the parent's version. The version used depends on the variable's declared type.
- **Static nested classes** are a way to group classes without needing an outer object (used in [Builder](DesignPatterns/CreationalDesignPattern/Builder.md)).
- **Thread safety:** A shared static counter must be protected (`AtomicInteger`, `synchronized`) when many threads update it.
- **Overuse warning:** Static data is global state. It makes testing harder. Use it for constants and true shared data only.

## 9. Common Interview Questions

1. *What does static mean?* — The member belongs to the class, not to an object.
2. *Can a static method access an instance variable?* — No, there is no object to read it from.
3. *Can static methods be overridden?* — No. They can be hidden, but polymorphism does not apply.
4. *Why is `main` static?* — So the JVM can call it before any object exists.

## 10. Quick Summary

> **Static = one copy, shared by the whole class. No object needed to use it.**
> Think: *"The school gate board is one board for all students."*
