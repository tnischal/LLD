# Iterator Design Pattern

> "A school bell rings, and the class walks out one student at a time, in the order of the attendance register. The teacher doesn't need to know if the class has 30 kids or 60."

**Type:** Behavioral
**Difficulty:** Easy

---

## 1. Definition

**Iterator** provides a way to **go through the elements of a collection one by one**, without exposing how the collection is stored internally (array, linked list, tree, database cursor).

In short: **a pointer that knows how to move forward through a collection, and tells you when it reached the end.**

## 2. Real-World Example (Funny but true)

**The Attendance Register and the Class Monitor.**

The class teacher wants to mark everyone present. She does not care whether the class list is:
- written in a notebook,
- stored in a computer,
- or split across three registers (A–F, G–M, N–Z).

She just says: "Give me the next student." The **class monitor** (the iterator) knows where the list is kept and whether there are more names. When there are no names left, the monitor says "That's all, Ma'am."

| Real life | Code |
|---|---|
| The class register | The collection (`Classroom`) |
| The class monitor | The iterator |
| "Next student, please" | `next()` |
| "Any more students?" | `hasNext()` |
| Three registers A–F, G–M, N–Z | Different internal structures, same iterator interface |

## 3. When to Use It

- You want to **traverse** a collection without knowing its internal structure.
- You want **multiple traversals** at the same time (two iterators on the same list).
- You want to **hide** the internal data structure.
- You want a single, uniform way to walk through different collections.

## 4. When NOT to Use It

- For very simple loops over a plain array where a for-each loop is enough.
- When you need random access by index; an iterator is only forward (usually).
- When the collection is tiny and performance is irrelevant.

## 5. Structure

```
   Client ---> Iterator (interface)         Aggregate (interface)
               + hasNext()                  + createIterator()
               + next()                             ^
                    ^                               |
                    |                        ConcreteAggregate
           ConcreteIterator  <----------     (creates iterator for its storage)
           (tracks position)
```

## 6. Java Code

```java
import java.util.ArrayList;
import java.util.List;

// Our own iterator interface (Java already has one; this shows the idea)
interface StudentIterator {
    boolean hasNext();
    String next();
}

// The collection: a class with students
class Classroom {
    private final List<String> students = new ArrayList<>();

    public void addStudent(String name) {
        students.add(name);
    }

    // Hands out an iterator without exposing the list
    public StudentIterator iterator() {
        return new RegisterIterator();
    }

    // Inner class: knows the list and the current position
    private class RegisterIterator implements StudentIterator {
        private int position = 0;

        public boolean hasNext() {
            return position < students.size();
        }

        public String next() {
            String name = students.get(position);
            position++;
            return name;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Classroom class10A = new Classroom();
        class10A.addStudent("Aarav");
        class10A.addStudent("Diya");
        class10A.addStudent("Kabir");

        System.out.println("Marking attendance:");
        StudentIterator monitor = class10A.iterator();
        while (monitor.hasNext()) {
            System.out.println("  Present: " + monitor.next());
        }
        System.out.println("All students marked.");
    }
}
```

**Output:**
```
Marking attendance:
  Present: Aarav
  Present: Diya
  Present: Kabir
All students marked.
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface StudentIterator { boolean hasNext(); String next(); }` | The iterator contract: "Is there another one?" and "Give me the next one." |
| `class Classroom` | The **collection** (aggregate). It stores students in a list. |
| `private final List<String> students = new ArrayList<>();` | The internal structure is **hidden**. Clients never touch this list directly. |
| `public void addStudent(String name)` | Adds a student to the register. |
| `public StudentIterator iterator()` | Returns an iterator object. This is the **factory** for iterators. |
| `return new RegisterIterator();` | Creates a new iterator. Each call gives a fresh one that starts at the beginning. |
| `private class RegisterIterator implements StudentIterator` | An **inner class** — it can see `students` directly, which is why it works without exposing it. |
| `private int position = 0;` | The iterator's own bookmark: which student comes next. |
| `public boolean hasNext() { return position < students.size(); }` | Checks if the bookmark has not passed the end. |
| `String name = students.get(position);` | Reads the current student. |
| `position++;` | Moves the bookmark forward. |
| `return name;` | Gives the student to the caller. |
| `Classroom class10A = new Classroom();` | Creates the collection and fills it. |
| `StudentIterator monitor = class10A.iterator();` | Gets an iterator to walk through it. |
| `while (monitor.hasNext()) { ... monitor.next() ... }` | The standard loop. `main` does not know the list is an `ArrayList`. |

## 8. Real-World Scenarios

1. **Database result sets** — `ResultSet.next()` walks rows one by one without loading the whole table into memory.
2. **Paginated APIs** — A `PageIterator` fetches page 1, then page 2, as the user keeps asking for more.
3. **File reading** — `BufferedReader.readLine()` returns one line at a time from a huge log file.
4. **Social media feed** — An infinite scroll is an iterator that fetches the next batch of posts when you reach the end.
5. **Tree traversal** — An iterator walks a folder tree (in-order, pre-order) without the client knowing the tree shape.
6. **Playlist** — "Next song" and "previous song" on a music player are iterator operations.
7. **Java for-each loop** — `for (String s : list)` works because `List` returns an `Iterator`.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Hides internal structure of the collection | Slightly more code than a plain loop |
| One uniform way to traverse different collections | Usually one-way (forward only) |
| Supports multiple simultaneous traversals | Modifying the collection while iterating can cause errors |
| Follows Single Responsibility (traversal is separate) | Can be slower than direct index access |

## 10. Key Notes (Book Style)

- **Iterator separates two jobs:** the collection stores data; the iterator walks it.
- **Each traversal needs its own iterator**, because each iterator remembers its own position.
- **Concurrent modification:** Java's `ArrayList` iterator throws `ConcurrentModificationException` if the list changes during the loop. Use `iterator.remove()` or a concurrent collection instead.
- **Internal vs External iterator:** External (the example) — the client calls `next()`. Internal — the collection runs a lambda for each item: `list.forEach(...)`.
- **Java built-in:** `java.util.Iterator` has `hasNext()`, `next()`, and an optional `remove()`. `Iterable` allows the for-each loop.
- **Iterator vs Enumeration:** `Enumeration` is the old Java version; `Iterator` is the modern one.

## 11. Common Interview Questions

1. *What is the Iterator pattern?* — A way to access items of a collection in sequence without exposing its structure.
2. *Why is the iterator a separate object?* — To keep each traversal's position separate and hide the collection's internals.
3. *What is `ConcurrentModificationException`?* — Thrown when a collection is changed while being iterated by a normal iterator.
4. *How does the for-each loop work?* — It calls `iterator()`, `hasNext()` and `next()` behind the scenes.

## 12. Quick Summary

> **The collection stores. The iterator walks. Ask "next?" until there are none.**
> Think: *"The class monitor calls out names from the register, one at a time."*
