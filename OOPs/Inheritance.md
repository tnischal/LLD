# Inheritance

> "A kid inherits the eye colour and surname from parents, but adds their own taste in music. Code works the same way: a child class gets everything from the parent, and adds or changes what it needs."

**Concept:** Core OOP principle
**Difficulty:** Easy

---

## 1. Definition

**Inheritance** lets one class (the **child** or **subclass**) take over the fields and methods of another class (the **parent** or **superclass**). The child reuses the parent's code and can add new features or change some behaviour.

In short: **write common code once in the parent; children reuse it and specialise it.**

In Java, a class can extend **only one** class, using the keyword `extends`.

## 2. Real-World Example (Funny but true)

**Vehicles at the Traffic Signal.**

Every vehicle has wheels, a colour, a speed and a horn. These are **common** to all vehicles, so we put them in one parent class called `Vehicle`.

- A **Bike** inherits all of that, and adds a `wheelie()` move (and a noisy horn that scares pigeons).
- A **Car** inherits all of that, and adds an `airConditioner()`.
- An **Ambulance** inherits from `Car`, and adds a siren that makes everyone move aside.

The Ambulance is a Car, and a Car is a Vehicle. So an ambulance is also a vehicle, without writing the wheels code again.

| Real life | Code |
|---|---|
| Vehicle (wheels, colour, horn) | Parent class `Vehicle` |
| Bike, Car | Child classes that `extends Vehicle` |
| Ambulance is a Car | Multi-level inheritance |
| Adding a siren | New method in the child |

## 3. When to Use It

- Several classes share the same fields and behaviour (an "is-a" relationship: a Dog **is an** Animal).
- You want to reuse code and avoid copy-paste.
- You want to treat different objects in the same way through the parent type (see [Polymorphism](Polymorphism.md)).

## 4. When NOT to Use It

- When the relationship is "has-a", not "is-a". A `Car` **has an** `Engine`; it is not an engine. Use composition instead (see [AssociationAggregationComposition](AssociationAggregationComposition.md)).
- When you only want to reuse a few methods. Deep inheritance trees become fragile.
- When the child would have to refuse parts of the parent's behaviour (for example, a `Penguin` extending `Bird` that can `fly()`).

## 5. Java Code

```java
// Parent class (superclass)
class Vehicle {
    protected String colour;
    protected int wheels;

    Vehicle(String colour, int wheels) {
        this.colour = colour;
        this.wheels = wheels;
    }

    void honk() {
        System.out.println("Beep beep from a " + colour + " vehicle");
    }

    void describe() {
        System.out.println(colour + " vehicle with " + wheels + " wheels");
    }
}

// Child class (subclass): inherits colour, wheels, honk(), describe()
class Car extends Vehicle {
    private final int doors;

    Car(String colour, int doors) {
        super(colour, 4);           // call the parent's constructor
        this.doors = doors;
    }

    void openAirConditioner() {
        System.out.println("Car AC is ON, " + doors + " doors closed");
    }
}

// Grandchild class: inherits from Car, which inherits from Vehicle
class Ambulance extends Car {
    Ambulance() {
        super("white", 4);
    }

    void siren() {
        System.out.println("WEE-OOO! Move aside!");
    }
}

public class Main {
    public static void main(String[] args) {
        Car swift = new Car("red", 4);
        swift.describe();          // inherited from Vehicle
        swift.honk();              // inherited from Vehicle
        swift.openAirConditioner();

        Ambulance ambulance = new Ambulance();
        ambulance.describe();      // inherited from Vehicle, through Car
        ambulance.siren();         // defined in Ambulance
    }
}
```

**Output:**
```
red vehicle with 4 wheels
Beep beep from a red vehicle
Car AC is ON, 4 doors closed
white vehicle with 4 wheels
WEE-OOO! Move aside!
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Vehicle {` | The parent class. It holds the common code. |
| `protected String colour;` | `protected` means subclasses can use this field directly, but outside code cannot. |
| `Vehicle(String colour, int wheels) {` | The parent's constructor. Children must call it. |
| `void honk() { ... }` | A method every child inherits automatically. |
| `class Car extends Vehicle {` | `extends` creates the inheritance link. `Car` now has `colour`, `wheels`, `honk()` and `describe()` for free. |
| `private final int doors;` | A new field only cars have. |
| `super(colour, 4);` | Calls the parent's constructor first, to set up the inherited fields. Must be the first line of the constructor. |
| `this.doors = doors;` | Sets the car's own field. |
| `void openAirConditioner()` | A new behaviour that only cars have. |
| `class Ambulance extends Car` | Inheritance chain: Ambulance → Car → Vehicle. |
| `super("white", 4);` | Passes values up to Car, which passes them up to Vehicle. |
| `Car swift = new Car("red", 4);` | Creates a car object. |
| `swift.describe();` | Java looks in Car, does not find `describe()`, so it uses the one from Vehicle. |
| `ambulance.siren();` | Found in Ambulance itself. |

## 7. Real-World Scenarios

1. **Employees** — `Employee` (name, id); `Manager` extends it and adds `teamSize`; `Developer` extends it and adds `language`.
2. **Shapes in a drawing app** — `Shape` (colour, position); `Circle` and `Rectangle` extend it and add their own area formula.
3. **Users in a website** — `User` (email, password); `Admin` extends it with `deleteUser()`.
4. **Animals in a zoo app** — `Animal` (name, age, eat()); `Lion` and `Parrot` override `makeSound()`.
5. **UI components** — Java Swing's `JButton` extends `JComponent`, which inherits drawing and events.
6. **Exceptions** — `IOException` extends `Exception`; all exceptions share methods like `getMessage()`.
7. **Game characters** — `Character` (health, position); `Warrior`, `Wizard` extend it with special moves.

## 8. Key Notes (Book Style)

- **Types of inheritance:**
  - *Single* — one parent, one child (the example, Vehicle → Car).
  - *Multilevel* — a chain (Vehicle → Car → Ambulance).
  - *Hierarchical* — many children from one parent (Car, Bike from Vehicle).
  - *Multiple* — one child, many parents. **Not supported for classes in Java** (to avoid the "diamond problem"). Java allows multiple **interfaces** instead.
- **Constructors are not inherited**, but the child must call one of the parent's constructors using `super(...)`. If you do not write it, Java calls `super()` with no arguments automatically.
- **Access:** `private` members are not visible to children. Use `protected` if children need them.
- **`final` class** cannot be extended (for example, `String`).
- **Liskov Substitution Principle:** A child must be usable anywhere its parent is used, without breaking the program.
- **Prefer composition over inheritance** when the relationship is loose. Inheritance creates tight coupling (see [CouplingAndCohesion](CouplingAndCohesion.md)).

## 9. Common Interview Questions

1. *What is inheritance?* — A mechanism where a child class reuses and extends a parent class.
2. *Why doesn't Java support multiple class inheritance?* — To avoid ambiguity (the diamond problem) when two parents have the same method.
3. *What does `super` do?* — Refers to the parent: calls its constructor or its methods.
4. *Inheritance vs composition?* — Inheritance is "is-a"; composition is "has-a". Prefer composition when unsure.

## 10. Quick Summary

> **Parent writes the common code. Children reuse it and add their own.**
> Think: *"An ambulance is a car, a car is a vehicle, so it already has wheels."*
