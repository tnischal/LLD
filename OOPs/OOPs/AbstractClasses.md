# Abstract Classes

> "A half-built house. The walls and the roof plan are fixed, but the kitchen and the paint colour are left for each family to decide. You cannot live in the 'half-built house' itself; you must finish it first."

**Concept:** Core OOP principle (partial blueprint)
**Difficulty:** Easy to Medium

---

## 1. Definition

An **abstract class** is a class that is **declared with `abstract`** and **cannot be instantiated** directly. It can have:
- **Abstract methods** — declared without a body; subclasses must implement them.
- **Concrete methods** — with a full body, shared by all subclasses.
- **Fields and constructors** — which subclasses inherit.

In short: **an abstract class is a template with some steps done and some left for the child to finish.**

## 2. Real-World Example (Funny but true)

**The Half-Built Cricket Academy Template.**

A cricket academy has a standard training day:
1. Warm-up (same for everyone, done by the base class).
2. Main training (different for batsmen and bowlers).
3. Cool-down stretch (same for everyone).

The academy creates an abstract `TrainingSession` class. You cannot just "attend a TrainingSession"; you must be a `BatsmanSession` or a `BowlerSession`. The warm-up and cool-down are written once. The main training is `abstract`, so each specialist must provide it.

| Real life | Code |
|---|---|
| Standard warm-up and cool-down | Concrete methods in the abstract class |
| "Main training differs" | `abstract` method |
| You must pick batsman or bowler | You cannot instantiate the abstract class |
| Batsman session | Concrete subclass |

## 3. When to Use It

- Several related classes share code and state, but each has one or more steps that differ.
- You want to enforce that subclasses implement certain methods.
- You want a common base with some default behaviour (the Template Method pattern uses this, see [TemplateMethod](DesignPatterns/BehavioralDesignPattern/TemplateMethod.md)).

## 4. When NOT to Use It

- When you only need a contract with no shared code. Use an [interface](Interfaces.md).
- When subclasses share nothing except a method name.
- When you need multiple inheritance of behaviour. A class can extend only one abstract class.

## 5. Java Code

```java
// Abstract class: a partial blueprint
abstract class TrainingSession {
    protected final String playerName;

    TrainingSession(String playerName) {
        this.playerName = playerName;
    }

    // Concrete method: same for everyone
    public final void attend() {
        warmUp();
        mainTraining();          // abstract: each specialist decides
        coolDown();
    }

    private void warmUp() {
        System.out.println(playerName + ": 10 minutes of warm-up jogging");
    }

    private void coolDown() {
        System.out.println(playerName + ": stretching and water break");
    }

    // Abstract method: no body, subclasses must write it
    protected abstract void mainTraining();
}

class BatsmanSession extends TrainingSession {
    BatsmanSession(String name) { super(name); }

    @Override
    protected void mainTraining() {
        System.out.println(playerName + ": facing 50 balls in the nets");
    }
}

class BowlerSession extends TrainingSession {
    BowlerSession(String name) { super(name); }

    @Override
    protected void mainTraining() {
        System.out.println(playerName + ": bowling 30 overs of yorkers");
    }
}

public class Main {
    public static void main(String[] args) {
        // TrainingSession t = new TrainingSession("X");  // compile error: abstract

        TrainingSession rohit = new BatsmanSession("Rohit");
        TrainingSession bumrah = new BowlerSession("Bumrah");

        rohit.attend();
        System.out.println();
        bumrah.attend();
    }
}
```

**Output:**
```
Rohit: 10 minutes of warm-up jogging
Rohit: facing 50 balls in the nets
Rohit: stretching and water break

Bumrah: 10 minutes of warm-up jogging
Bumrah: bowling 30 overs of yorkers
Bumrah: stretching and water break
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `abstract class TrainingSession {` | Declares an abstract class. Java refuses `new TrainingSession(...)`. |
| `protected final String playerName;` | A field inherited by every subclass. |
| `TrainingSession(String playerName)` | Constructor. Subclasses call it with `super(name)`. |
| `public final void attend()` | A concrete template method. `final` prevents subclasses from changing the order. |
| `warmUp(); mainTraining(); coolDown();` | The fixed sequence. `mainTraining()` is decided by the subclass. |
| `private void warmUp()` | Shared code, written once. |
| `protected abstract void mainTraining();` | Abstract: no body. This forces every subclass to provide it. |
| `class BatsmanSession extends TrainingSession` | A concrete subclass. It must implement `mainTraining()` or it will not compile. |
| `protected void mainTraining()` (in batsman) | Batsman's version of the main step. |
| `TrainingSession t = new TrainingSession("X");` (commented) | Would fail to compile: you cannot instantiate an abstract class. |
| `TrainingSession rohit = new BatsmanSession("Rohit");` | Stored as the abstract type; the real object is a batsman session. |
| `rohit.attend();` | Runs the shared steps plus the batsman's own main training. |

## 7. Real-World Scenarios

1. **Report generation** — `Report` abstract class with `header()` and `footer()` concrete, `body()` abstract; `PdfReport` and `ExcelReport` fill the body.
2. **Data import** — `DataImporter` handles open, validate and close; `CsvImporter` and `JsonImporter` read the data.
3. **Game characters** — `Character` abstract class holds health and name; `Knight` and `Mage` implement `attack()`.
4. **Notification base** — `Notification` with shared retry logic; `EmailNotification` implements `send()`.
5. **Java `AbstractList`** — gives most list methods for free; you implement `get()` and `size()`.
6. **HTTP servlets** — `HttpServlet` is abstract-like; you override `doGet()` or `doPost()`.
7. **Vehicles** — `Vehicle` abstract with `startEngine()` concrete and `fuelType()` abstract.

## 8. Key Notes (Book Style)

- **Abstract class:** can have constructors, fields, concrete methods and abstract methods. Can be extended by only **one** class.
- **Interface:** mostly a contract; a class can implement many.
- **A class with even one abstract method must be abstract.**
- **An abstract class can implement an interface** without implementing its methods; the concrete subclass must.
- **Constructors in abstract classes** are not called directly, but run when a subclass is created (via `super(...)`).
- **Use abstract class when:** you share state or code between related classes ("is-a" family).
- **Use interface when:** you need a capability that unrelated classes share ("can-do").

## 9. Common Interview Questions

1. *Can an abstract class have a constructor?* — Yes, subclasses call it through `super()`.
2. *Can you create an object of an abstract class?* — No. You can create an object of a concrete subclass.
3. *Abstract class vs interface?* — Abstract class: state, code, single inheritance. Interface: contract, many implementations, no state (mostly).
4. *Can an abstract class be `final`?* — No. Those two keywords contradict each other.

## 10. Quick Summary

> **Half-built template: some steps done, some left for the child.**
> Think: *"You can't just 'attend training'. You must be a batsman or a bowler."*
