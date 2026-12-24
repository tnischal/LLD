# Classes and Objects

> "A class is the cookie cutter. An object is the actual cookie. You can make a hundred cookies from one cutter, and each one can have a different chocolate chip count."

**Concept:** Core building block of OOP
**Difficulty:** Easy

---

## 1. Definition

A **class** is a blueprint that describes what data (**fields** or **attributes**) and what actions (**methods**) something will have.

An **object** is a real, separate thing created from that blueprint using `new`. Each object has its own copy of the fields.

In short: **class = plan, object = the built house.**

## 2. Real-World Example (Funny but true)

**Dosa-making machine at a dosa stall.**

The stall owner has one design for a "Masala Dosa" (the blueprint): it has a size, a filling and can be served hot. Every dosa made from that design is an **object**:
- Dosa #1 is 20 cm, has potato filling, and is already eaten by a hungry student.
- Dosa #2 is 25 cm, has paneer filling, and is still waiting for chutney.

They all came from the same blueprint, but each has its own state.

| Real life | Code |
|---|---|
| Masala Dosa recipe card | `class MasalaDosa` |
| A specific dosa on a plate | `new MasalaDosa(...)` (an object) |
| Size and filling | Fields |
| Serve, eat | Methods |

## 3. When to Use It

- Almost always. Every program models things with classes and objects.
- When several things share the same structure but hold different values (students, bank accounts, cars).

## 4. Common Mistakes

- Thinking a class *is* an object. A class is only a description; nothing exists until you call `new`.
- Forgetting that each object has its own fields. Two students do not share the same `name`.

## 5. Java Code

```java
class MasalaDosa {
    // Fields: the state of each object
    private final int sizeCm;
    private String filling;
    private boolean eaten = false;

    // Constructor: runs when an object is created
    MasalaDosa(int sizeCm, String filling) {
        this.sizeCm = sizeCm;
        this.filling = filling;
    }

    // Methods: the behaviour of each object
    void eat() {
        eaten = true;
        System.out.println("Ate a " + sizeCm + " cm dosa with " + filling);
    }

    boolean isEaten() {
        return eaten;
    }
}

public class Main {
    public static void main(String[] args) {
        MasalaDosa dosa1 = new MasalaDosa(20, "potato");
        MasalaDosa dosa2 = new MasalaDosa(25, "paneer");

        dosa1.eat();

        System.out.println("dosa1 eaten? " + dosa1.isEaten());
        System.out.println("dosa2 eaten? " + dosa2.isEaten());
    }
}
```

**Output:**
```
Ate a 20 cm dosa with potato
dosa1 eaten? true
dosa2 eaten? false
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class MasalaDosa {` | Declares the blueprint. Nothing is created yet. |
| `private final int sizeCm;` | A field that every dosa has. `final` means it is set once and never changes. |
| `private String filling;` | Each dosa stores its own filling. |
| `private boolean eaten = false;` | Each dosa starts as not eaten. |
| `MasalaDosa(int sizeCm, String filling) {` | The constructor: a special method with the class name, no return type. It runs on `new`. |
| `this.sizeCm = sizeCm;` | `this` refers to the current object. The left side is the field, the right side is the parameter. |
| `void eat() {` | A method (behaviour) that acts on this particular object. |
| `eaten = true;` | Changes only this dosa's `eaten` field. |
| `boolean isEaten()` | Reads this object's state and returns it. |
| `MasalaDosa dosa1 = new MasalaDosa(20, "potato");` | Creates object #1 from the blueprint, with its own fields. |
| `MasalaDosa dosa2 = new MasalaDosa(25, "paneer");` | Creates a separate object #2. It does not share fields with #1. |
| `dosa1.eat();` | Calls the method on dosa1 only. |
| `dosa2.isEaten()` | Still `false`, because dosa2 is a different object. |

## 7. Real-World Scenarios

1. **Bank accounts** — `Account` is the blueprint; each customer's account has its own balance.
2. **Students in a school** — `Student` class; each student has their own roll number and marks.
3. **Cars in a showroom** — `Car` class; each car has its own colour, mileage and VIN number.
4. **Players in a game** — `Player` class; each player has their own health and score.
5. **Orders in an e-commerce site** — `Order` class; each order has its own items and status.
6. **Songs in a playlist** — `Song` class; each song object has its own title and duration.
7. **Tickets at a cinema** — `Ticket` class; each ticket has its own seat number.

## 8. Key Notes (Book Style)

- **Class** is a type; **object** is an instance of that type.
- **Instance fields** belong to each object. (Fields shared by all objects are `static`, see [StaticMembers](StaticMembers.md).)
- **Constructors** initialise the object. If you write none, Java gives a default one with no arguments.
- **Reference vs object:** `MasalaDosa d = new MasalaDosa(...)` — `d` is a reference (a pointer) to the object. Two references can point to the same object.
- **Memory:** The class code is loaded once; each object takes memory for its own fields.
- **Naming:** Classes are nouns with capital letters (`MasalaDosa`), objects use lowercase (`dosa1`).

## 9. Common Interview Questions

1. *What is the difference between a class and an object?* — A class is a blueprint; an object is an instance created from it.
2. *What happens when you write `new`?* — Memory is allocated for the object's fields, the constructor runs, and a reference is returned.
3. *Do objects of the same class share fields?* — Only `static` fields are shared; instance fields are separate for each object.
4. *Can a class exist without objects?* — Yes. Its `static` members and methods can be used without creating any object.

## 10. Quick Summary

> **Class = blueprint. Object = the real thing made from it. Each object has its own state.**
> Think: *"One dosa recipe, many dosas, each with its own filling."*
