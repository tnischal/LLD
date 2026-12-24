# Singleton Design Pattern

> "There can be only one." — every college canteen manager ever, and this pattern.

**Type:** Creational
**Difficulty:** Easy (but the interviewers love asking about its traps)

---

## 1. Definition

**Singleton** is a pattern that makes sure a class has **only one object** in the whole program, and gives everyone a **single, global way to reach that object**.

Three rules:
1. The class stops anyone from calling `new` on it from outside.
2. The class creates its own one object.
3. The class hands that same object to everyone who asks.

## 2. Real-World Example (Funny but true)

**Your college canteen has ONE manager.**

Imagine the canteen has one manager, Mr. Sharma. If every student could "create" a new manager, you would get 400 managers arguing about who gives the samosas, 400 token books, and total chaos. So the college says: *"Nobody hires a manager. You go to the office and ask for THE manager."* Everyone gets the same Mr. Sharma, and he keeps one common token counter.

| Real life | Code |
|---|---|
| Only one Mr. Sharma exists | Only one object exists |
| "Nobody hires a manager" | `private` constructor |
| "Go to the office, ask for THE manager" | `getInstance()` method |
| Shared token counter | Shared field inside the object |

## 3. When to Use It

- You need exactly one instance of something: a **configuration**, a **logger**, a **connection pool**, a **thread pool**, a **cache**.
- That one instance must be shared by the whole application.

## 4. When NOT to Use It

- As a lazy way to create global variables. Singletons hide dependencies, which makes testing very hard.
- When objects hold per-user or per-request data. A singleton shared by all users will mix their data up.
- When you can simply pass the object in (dependency injection) — that is usually cleaner.

## 5. Structure

```
            +----------------------------+
            |        Singleton           |
            |----------------------------|
            | - instance : Singleton     |  <-- the one and only object
            |----------------------------|
            | - Singleton()              |  <-- private constructor
            | + getInstance() : Singleton|  <-- global access point
            +----------------------------+
```

## 6. Java Code

```java
public class CanteenManager {
    private static CanteenManager instance;
    private int tokensIssued = 0;

    private CanteenManager() {
        System.out.println("Canteen manager Mr. Sharma has arrived!");
    }

    public static synchronized CanteenManager getInstance() {
        if (instance == null) {
            instance = new CanteenManager();
        }
        return instance;
    }

    public synchronized int issueToken() {
        tokensIssued++;
        return tokensIssued;
    }

    public static void main(String[] args) {
        CanteenManager a = CanteenManager.getInstance();
        CanteenManager b = CanteenManager.getInstance();

        System.out.println("Student 1 gets token " + a.issueToken());
        System.out.println("Student 2 gets token " + b.issueToken());
        System.out.println("Are a and b the same manager? " + (a == b));
    }
}
```

**Output:**
```
Canteen manager Mr. Sharma has arrived!
Student 1 gets token 1
Student 2 gets token 2
Are a and b the same manager? true
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `public class CanteenManager {` | We create a normal class. Its job is to be the one manager. |
| `private static CanteenManager instance;` | A `static` variable that holds the one object. `static` means it belongs to the *class*, not to any single object. It starts as `null` (nobody has been hired yet). |
| `private int tokensIssued = 0;` | The shared state. Every student's token comes from this one counter. |
| `private CanteenManager() {` | The constructor is `private`. Outside code **cannot** write `new CanteenManager()`. This is the key rule. |
| `System.out.println("...has arrived!");` | Runs only once, when the object is first created. |
| `public static synchronized CanteenManager getInstance() {` | The only door to the object. `static` lets you call it without an object. `synchronized` means only one thread can run it at a time (protects against two threads creating two managers at the same moment). |
| `if (instance == null) {` | Checks: has anyone already hired the manager? |
| `instance = new CanteenManager();` | Only on the very first call, we create the object. This is called **lazy initialization**. |
| `return instance;` | Every call returns the same object. |
| `public synchronized int issueToken() {` | A normal method on the object. `synchronized` keeps the counter safe when many threads use it. |
| `tokensIssued++; return tokensIssued;` | Increase the counter and return the new token number. |
| `CanteenManager a = CanteenManager.getInstance();` | First student walks in and asks for the manager. The object is created now. |
| `CanteenManager b = CanteenManager.getInstance();` | Second student asks. `instance` is no longer `null`, so the same object is returned. |
| `(a == b)` | Compares the *references*. `true` proves both variables point to the same single object. |

## 8. Real-World Scenarios

1. **Application settings / config** — One `AppConfig` object loads `config.properties` once and every module reads from it.
2. **Logger** — One `Logger` writes to one log file. Two loggers writing to the same file would scramble lines.
3. **Database connection pool** — Opening a new pool for every query would crash the database. One shared pool serves everyone.
4. **Thread pool in a web server** — One `ExecutorService` handles all incoming requests, so you don't create 10,000 threads by accident.
5. **Cache** — An in-memory cache of country codes or currency rates that the whole app shares.
6. **Hardware access** — Only one printer driver object should talk to the printer at a time.
7. **Runtime object** — `Runtime.getRuntime()` in Java is a real-life singleton; there is one runtime per JVM.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Only one object, so memory is saved | Hard to unit test (you cannot easily swap in a fake) |
| Global, controlled access | Hides dependencies — anyone can grab it from anywhere |
| Lazy creation saves startup time | Thread-safety must be handled carefully |
| Easy to understand | Often becomes a disguised global variable ("God object") |

## 10. Key Notes (Book Style)

- **Private constructor + static getter + static field** — these three always go together.
- **Lazy vs Eager:**
  - *Eager* — create the object when the class loads: `private static final CanteenManager instance = new CanteenManager();`. Simple and thread-safe, but it is created even if nobody uses it.
  - *Lazy* — create it on the first request (the example above). Needs thread safety.
- **Thread-safe options in Java:**
  1. `synchronized` method (simple, a little slow).
  2. **Double-checked locking** with `volatile` (fast, a bit tricky).
  3. **Holder idiom** — `private static class Holder { static final X INSTANCE = new X(); }`. Java loads the holder only when `getInstance()` is called, and class loading is thread-safe. Usually the best choice.
  4. **Enum singleton** — `enum Canteen { INSTANCE; }`. Protects even against reflection and serialization tricks. Joshua Bloch recommends it.
- **Breaking a singleton:** reflection (`setAccessible(true)` to call the private constructor), serialization (a deserialized copy is a new object unless you add `readResolve()`), and cloning.
- **Singleton vs static class:** A static class has no object and cannot implement interfaces or be passed around. A singleton is a real object, so it can implement an interface and be swapped for a test double.

## 11. Common Interview Questions

1. *How do you make a Singleton thread-safe?* — Use the holder idiom or an enum; mention `synchronized` and double-checked locking.
2. *Why is the constructor private?* — So that outside code cannot create extra objects.
3. *Is a Singleton always a good idea?* — No. It creates hidden global state; prefer dependency injection when possible.
4. *Can a Singleton be inherited?* — Usually no; make the class `final` and the constructor `private`.

## 12. Quick Summary

> **One object. Private door. One public key (`getInstance()`).**
> Use it for things that really must be unique, and be careful not to use it as a lazy global variable.
