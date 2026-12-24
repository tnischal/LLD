# Constructors

> "When a new student joins a school, the admission office does not hand over an empty student. It fills in name, roll number and class before the student walks into the classroom. That admission step is the constructor."

**Concept:** Object creation and setup
**Difficulty:** Easy

---

## 1. Definition

A **constructor** is a special method that runs **automatically when an object is created** with `new`. Its job is to **set up the object's starting state**.

Rules:
- Its name is **exactly the class name**.
- It has **no return type** (not even `void`).
- It can take parameters.
- If you write none, Java provides a **default constructor** with no parameters.

In short: **the constructor is the setup step that makes a new object ready to use.**

## 2. Real-World Example (Funny but true)

**The School Admission Form.**

When a student is admitted:
- The office asks for name, class and roll number (the **parameters**).
- The office fills them in before the student can attend.
- You cannot have a student record with no name at all; the form won't let you submit it.

If you only provide a name, the office may fill in the default class "Unassigned" (a **default value**). If you give everything, the record is complete.

| Real life | Code |
|---|---|
| Admission form | Constructor parameters |
| Office fills details | Constructor body sets fields |
| Can't submit without name | Validation in the constructor |
| Default class "Unassigned" | Overloaded constructor with default value |

## 3. When to Use It

- Always. Every object should start in a valid state.
- Use it to enforce required fields (a bank account must have an owner).
- Use it to link objects together when they are created.

## 4. Common Mistakes

- Giving a constructor a return type (then it becomes a normal method and Java silently creates a default constructor).
- Calling overridable methods inside a constructor (the subclass may not be set up yet).
- Leaving required fields unset, so objects exist in half-finished states.
- Writing many constructors with different parameter orders (use a [Builder](DesignPatterns/CreationalDesignPattern/Builder.md) instead).

## 5. Java Code

```java
class Student {
    private final String name;
    private final int rollNumber;
    private String className;

    // Constructor 1: all details known
    Student(String name, int rollNumber, String className) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        this.name = name;
        this.rollNumber = rollNumber;
        this.className = className;
        System.out.println("Admitted: " + name + " (roll " + rollNumber + ")");
    }

    // Constructor 2: default class, delegates to constructor 1
    Student(String name, int rollNumber) {
        this(name, rollNumber, "Unassigned");
    }

    void describe() {
        System.out.println(name + ", roll " + rollNumber + ", class " + className);
    }
}

public class Main {
    public static void main(String[] args) {
        Student a = new Student("Aarav", 7, "10-A");
        Student b = new Student("Diya", 12);

        a.describe();
        b.describe();

        try {
            new Student("", 3);
        } catch (IllegalArgumentException e) {
            System.out.println("Admission failed: " + e.getMessage());
        }
    }
}
```

**Output:**
```
Admitted: Aarav (roll 7)
Admitted: Diya (roll 12)
Aarav, roll 7, class 10-A
Diya, roll 12, class Unassigned
Admission failed: Name is required
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `private final String name;` | Required, and set once. |
| `Student(String name, int rollNumber, String className) {` | A constructor: same name as the class, no return type. |
| `if (name == null \|\| name.isBlank()) { throw ... }` | **Validation.** Stops the object from being created in an invalid state. |
| `this.name = name;` | `this.name` is the field; `name` is the parameter. Copies the value. |
| `System.out.println("Admitted: ...")` | Runs every time an object is created through this constructor. |
| `Student(String name, int rollNumber) {` | A second constructor, overloaded by parameter list. |
| `this(name, rollNumber, "Unassigned");` | Calls another constructor of the same class. Must be the first line. Avoids repeating the code. |
| `Student a = new Student("Aarav", 7, "10-A");` | Java picks the 3-parameter constructor. |
| `Student b = new Student("Diya", 12);` | Java picks the 2-parameter constructor, which fills in the default class. |
| `new Student("", 3);` | The validation throws an exception. The object is never created. |
| `catch (IllegalArgumentException e)` | Catches the error and prints the message. |

## 7. Real-World Scenarios

1. **Bank account** — Constructor requires an account holder and an opening balance can't be negative.
2. **Database connection** — Constructor takes a URL and credentials, then opens the connection.
3. **Order object** — Constructor requires a customer id and at least one item.
4. **Game player** — Constructor sets default health 100 and score 0.
5. **Date object** — `new Date(year, month, day)` validates and stores the date.
6. **Logger** — Constructor takes the class name to label each log line.
7. **HTTP client** — Constructor sets a default timeout and headers.

## 8. Key Notes (Book Style)

- **Constructor chaining:** `this(...)` calls another constructor in the same class; `super(...)` calls the parent's constructor. Only one of them, and always the first line.
- **Default constructor:** If you write **no** constructor, Java creates one with no arguments. If you write **any** constructor, the default one disappears.
- **Private constructors** prevent outside `new` (used in [Singleton](DesignPatterns/CreationalDesignPattern/Singleton.md)).
- **Constructors are not inherited.** Each class must write its own.
- **Order of execution:** When a child is created, the parent constructor runs first, then the child's.
- **Copy constructor:** `Student(Student other)` creates a copy (see [Prototype](DesignPatterns/CreationalDesignPattern/Prototype.md)).

## 9. Common Interview Questions

1. *What is a constructor?* — A special method called on `new` to initialise an object.
2. *Can a constructor return a value?* — No. Writing a return type makes it a normal method.
3. *What is constructor chaining?* — One constructor calling another with `this(...)` or `super(...)`.
4. *What happens if you write no constructor?* — Java adds a default no-argument constructor.

## 10. Quick Summary

> **Constructor = admission form. Fill in the required details, or the object is never created.**
> Think: *"No name, no admission."*
