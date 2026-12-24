# Liskov Substitution Principle (LSP)

> "A substitute teacher should be able to take any class on the timetable. If the 'substitute' for the PE class suddenly refuses to run the sports period, the timetable is broken."

**Principle:** L in SOLID
**Difficulty:** Medium

---

## 1. Definition

**If S is a subtype of T, then objects of type T can be replaced by objects of type S without breaking the program.**

A child class must keep the promises (the behaviour) of its parent. It may add things, but it must not remove or break what the parent guaranteed.

In short: **a child must be a safe stand-in for its parent.**

## 2. Real-World Example (Funny but true)

**The Duck and the Penguin.**

Suppose your zoo program has a `Bird` class with a `fly()` method. Every bird in the zoo is used in the "bird show", where each bird is asked to fly.

- A `Sparrow` extends `Bird`. It flies. Fine.
- A `Penguin` extends `Bird`. When asked to fly, it throws an error: "Penguins can't fly!"

The show crashes. The penguin is a bird, but it is not a safe substitute for the flying bird the show expects. The fix is to split the promise: only birds that really fly promise `fly()`.

| Real life | Code |
|---|---|
| Bird show expects every bird to fly | Code expects `Bird.fly()` to work |
| Penguin refuses to fly | Subclass throws an exception |
| Split into "flyers" and "non-flyers" | Separate interface for flying |

## 3. When to Use It

- You design inheritance hierarchies. Always check: "Can every child do everything the parent promises?"
- You are about to write `throw new UnsupportedOperationException()` inside an overridden method. That is a warning sign.
- You see `instanceof` checks around a parent type, to avoid calling some subclasses' methods.

## 4. When NOT to Use It

- When there is no inheritance. LSP only applies to subtyping.
- You do not need an elaborate hierarchy for a simple, flat design. Composition or interfaces may be better.

## 5. Bad Example (what breaks)

```
class Bird { void fly() { ... } }
class Penguin extends Bird {
    @Override void fly() { throw new UnsupportedOperationException("Penguins can't fly"); }
}
// Works for Sparrow, crashes for Penguin: the child is NOT a safe substitute.
```

## 6. Java Code (Good Example)

```java
import java.util.List;

// Base type: only what EVERY bird can do
abstract class Bird {
    abstract String name();
    void eat() {
        System.out.println(name() + " is eating");
    }
}

// Promise made only by birds that really fly
interface Flyable {
    void fly();
}

class Sparrow extends Bird implements Flyable {
    String name() { return "Sparrow"; }
    public void fly() { System.out.println("Sparrow flaps and flies away"); }
}

class Eagle extends Bird implements Flyable {
    String name() { return "Eagle"; }
    public void fly() { System.out.println("Eagle soars high above the hills"); }
}

class Penguin extends Bird {
    String name() { return "Penguin"; }
    void swim() { System.out.println("Penguin swims very fast underwater"); }
}

public class Main {
    // Accepts only birds that promise to fly; no surprises
    static void flyShow(List<Flyable> flyers) {
        for (Flyable f : flyers) {
            f.fly();
        }
    }

    // Works for ANY bird, because every bird can eat
    static void feedAll(List<Bird> birds) {
        for (Bird b : birds) {
            b.eat();
        }
    }

    public static void main(String[] args) {
        flyShow(List.of(new Sparrow(), new Eagle()));

        Penguin penguin = new Penguin();
        feedAll(List.of(new Sparrow(), new Penguin()));
        penguin.swim();
    }
}
```

**Output:**
```
Sparrow flaps and flies away
Eagle soars high above the hills
Sparrow is eating
Penguin is eating
Penguin swims very fast underwater
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `abstract class Bird` | The base type. It promises only what every bird can do: have a name and eat. |
| `abstract String name();` | Each bird must say its name. |
| `void eat()` | Shared behaviour. Every subclass can safely use it. |
| `interface Flyable { void fly(); }` | A separate promise, only for birds that really fly. |
| `class Sparrow extends Bird implements Flyable` | Keeps the bird promises and also signs the flying promise. |
| `class Penguin extends Bird` | Does **not** implement `Flyable`, so no code can call `fly()` on it by mistake. |
| `static void flyShow(List<Flyable> flyers)` | Its parameter type promises that every item really flies. |
| `static void feedAll(List<Bird> birds)` | Works for every bird, including penguins, because all of them are safe substitutes for `Bird`. |
| `feedAll(List.of(new Sparrow(), new Penguin()));` | Substitution in action: both are used as `Bird` with no surprise. |
| `penguin.swim();` | Penguin's own extra ability, available without breaking the parent contract. |

## 8. Real-World Scenarios

1. **Rectangle and Square** — A `Square` that extends `Rectangle` breaks code that sets width and height separately. Classic LSP example.
2. **Storage** — Any `FileStorage` or `CloudStorage` must return the saved data the same way; a cloud version that silently drops data breaks callers.
3. **Payment** — A `RefundablePayment` must refund when asked; a child that always refuses breaks checkout.
4. **Collections** — `ReadOnlyList` extending `List` and throwing on `add()` breaks code that expects to add (this is why Java's `List.of` is a separate kind of list).
5. **Shapes** — `Shape.area()` must return a non-negative number for every subtype.
6. **Logger** — A `NullLogger` must still accept calls without crashing.
7. **Database repository** — An `InMemoryRepository` must return the same kind of results as the SQL one.

## 9. Key Notes (Book Style)

- **Preconditions cannot be strengthened:** a child cannot demand more inputs than the parent accepted.
- **Postconditions cannot be weakened:** a child must deliver at least what the parent promised.
- **Invariants must be kept:** rules that always hold in the parent must hold in the child.
- **Exceptions:** a child may throw only exceptions the parent already allows.
- **Smell:** overriding a method to throw `UnsupportedOperationException` or doing nothing.
- **Fix:** split the interface (see [InterfaceSegregationPrinciple](InterfaceSegregationPrinciple.md)), or use composition instead of inheritance.
- **Link to Inheritance:** [Inheritance](../Inheritance.md) should model true "is-a" relationships; LSP is how you check that.

## 10. Common Interview Questions

1. *What is LSP?* — Subtypes must be substitutable for their base types without breaking behaviour.
2. *Give the classic example.* — Square extending Rectangle.
3. *How do you know if LSP is broken?* — A child overrides a method and throws an exception, or ignores the parent's promise.
4. *How do you fix a broken hierarchy?* — Split the base type, or use interfaces and composition.

## 11. Quick Summary

> **A child must be a safe stand-in for its parent.**
> Think: *"A substitute teacher must run the same class the timetable promised."*
