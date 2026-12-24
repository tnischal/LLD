# Immutability

> "A printed exam question paper. Once printed, nobody can change question 3. If a teacher wants a changed version, they print a NEW paper. The old one stays exactly the same."

**Concept:** Objects whose state never changes after creation
**Difficulty:** Easy to Medium

---

## 1. Definition

An **immutable object** is an object whose **state cannot change** after it is created. Any "change" returns a **new object** instead of modifying the old one.

In Java, you make a class immutable by:
1. Making the class `final` (so no subclass can change behaviour).
2. Making all fields `private` and `final`.
3. Not providing setters.
4. Copying any mutable input and output (lists, dates, arrays).

In short: **create once, never change. Want something different? Make a new one.**

## 2. Real-World Example (Funny but true)

**The Printed Exam Paper and the Photocopy.**

When the exam paper is printed, it is fixed. Students can read it, but no one can scribble a new answer on the printed copy. If the teacher wants to fix a typo, she prints a **new** paper and throws away the old one (or keeps it as a record).

Java's `String` is immutable. When you write `s = s.toUpperCase()`, you do not change the old text. You get a new String, and `s` now points to it. The old String, if no one uses it, is cleaned up by the garbage collector.

| Real life | Code |
|---|---|
| Printed question paper | Immutable object |
| Fixing a typo: print a new paper | Method returns a new object |
| Old paper kept as a record | Old object still valid, safe to share |
| No one can scribble on it | No setters, `final` fields |

## 3. When to Use It

- Values that represent facts: money amounts, dates, coordinates, IDs.
- Objects shared across threads (no locks needed because nothing changes).
- Objects used as **keys** in a `HashMap` (their hash must not change).
- Safe caching and sharing (the [Flyweight](DesignPatterns/StructuralDesignPattern/Flyweight.md) pattern relies on immutable data).

## 4. When NOT to Use It

- Objects that change often and are large: copying each time is slow (use a `StringBuilder` for building strings).
- Entities with identity that must change over time, such as a `BankAccount` balance or a `ShoppingCart`.

## 5. Java Code

```java
import java.util.ArrayList;
import java.util.List;

// final class: no subclass can break the rules
final class Money {
    private final int rupees;           // private + final
    private final List<String> notes;   // mutable type, so we protect it

    Money(int rupees, List<String> notes) {
        this.rupees = rupees;
        this.notes = new ArrayList<>(notes);   // defensive copy on the way in
    }

    int getRupees() { return rupees; }

    List<String> getNotes() {
        return List.copyOf(notes);             // defensive copy on the way out
    }

    // "Changing" the value returns a NEW object; the old one is untouched
    Money add(int amount) {
        return new Money(rupees + amount, notes);
    }

    @Override
    public String toString() {
        return "Rs " + rupees + " " + notes;
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("first deposit"));
        Money original = new Money(100, list);

        list.add("sneaky change");              // changing the source list...
        System.out.println("Original: " + original);   // ...does NOT affect original

        Money bigger = original.add(50);        // a NEW object
        System.out.println("Original after add: " + original);
        System.out.println("New object: " + bigger);

        // original.getNotes().add("hack");     // would throw UnsupportedOperationException
    }
}
```

**Output:**
```
Original: Rs 100 [first deposit]
Original after add: Rs 100 [first deposit]
New object: Rs 150 [first deposit]
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `final class Money` | `final` stops subclasses from adding mutable behaviour. |
| `private final int rupees;` | Cannot be reassigned after the constructor. |
| `private final List<String> notes;` | The reference is final, but the list itself is mutable, so we must protect it. |
| `this.notes = new ArrayList<>(notes);` | **Defensive copy in.** The caller's list is copied, so later changes to their list cannot affect us. |
| `List<String> getNotes() { return List.copyOf(notes); }` | **Defensive copy out.** Returns an unmodifiable copy, so callers cannot change our list. |
| `Money add(int amount) { return new Money(rupees + amount, notes); }` | "Changing" the amount creates and returns a new Money. The original is untouched. |
| `List<String> list = new ArrayList<>(List.of("first deposit"));` | A mutable list, so we can prove the protection works. |
| `list.add("sneaky change");` | Changes the caller's list... |
| `System.out.println("Original: " + original);` | ...but `original` still shows only "first deposit", thanks to the copy in the constructor. |
| `Money bigger = original.add(50);` | Returns a new object with 150. |
| `// original.getNotes().add("hack");` | Would throw `UnsupportedOperationException` because `List.copyOf` is unmodifiable. |

## 7. Real-World Scenarios

1. **Strings** — `"hello".toUpperCase()` returns a new String; the original is unchanged.
2. **Money values** — Use `BigDecimal` (immutable) for prices, not mutable objects.
3. **Dates** — `LocalDate.plusDays(5)` returns a new date.
4. **Configuration** — Settings are loaded once and shared safely across threads.
5. **Coordinates in a map app** — `Point(lat, lng)` never changes; it can be shared freely.
6. **API responses (DTOs)** — Java `record` types are immutable by default.
7. **Keys in a HashMap** — A `UserId` key must not change after insertion, or the map breaks.

## 8. Key Notes (Book Style)

- **Three rules for immutable classes:** no setters, `final` fields, defensive copies of mutable inputs and outputs.
- **`final` field vs immutable object:** `final` only stops reassigning the reference. `final List` can still have items added. Immutability needs the list itself protected.
- **Benefits:** thread-safe without locks, safe to share, easy to reason about, reliable as map keys.
- **Records (Java 16+):** `record Point(int x, int y) {}` is immutable automatically.
- **Unmodifiable collections:** `List.of(...)` and `List.copyOf(...)` throw on modification.
- **Trade-off:** more objects get created. Java's garbage collector handles this well for short-lived objects.
- **Pattern link:** [Builder](DesignPatterns/CreationalDesignPattern/Builder.md) is often used to create immutable objects step by step.

## 9. Common Interview Questions

1. *What is an immutable object?* — An object whose state cannot change after creation.
2. *How do you make a class immutable?* — `final` class, `private final` fields, no setters, defensive copies.
3. *Is `final` the same as immutable?* — No. `final` fixes the reference; the object it points to may still change.
4. *Why is String immutable in Java?* — Security (passwords, file paths), thread safety, and safe use as HashMap keys.

## 10. Quick Summary

> **Create it once. Never change it. Want something new? Make a new one.**
> Think: *"A printed exam paper: to fix a typo, print a new copy."*
