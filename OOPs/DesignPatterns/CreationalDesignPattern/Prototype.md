# Prototype Design Pattern

> "Making a new dosa from scratch every time vs. photocopying your homework. Sometimes the photocopy is faster — and nobody in class will know the difference."

**Type:** Creational
**Difficulty:** Easy to Medium

---

## 1. Definition

**Prototype** creates new objects by **copying an existing object** (called the prototype) instead of building a new one from scratch with `new`. The copy is then changed as needed.

In short: **clone a ready-made object, then tweak the clone.**

## 2. Real-World Example (Funny but true)

**Your Homework Copy-Paste in Class.**

Your friend Rahul has already written a perfect Physics assignment. Now you need one too. You have two options:

1. **Write it from scratch** — read the chapter, solve every question, waste 3 hours.
2. **Photocopy Rahul's assignment**, then change your name on the top and fix two answers — done in 5 minutes.

Option 2 is the Prototype pattern. Rahul's assignment is the **prototype**. The photocopy is the **clone**. You then change only what must be different (your name, your roll number).

| Real life | Code |
|---|---|
| Rahul's finished assignment | The prototype object |
| Photocopy machine | The `clone()` method |
| Changing your name | Modifying the copied fields |
| Writing from scratch | Calling `new` and filling every field again |

## 3. When to Use It

- Creating an object is **expensive** (heavy database read, complicated setup, network call).
- You need many objects that are **similar** to one another.
- You do not want the code to depend on concrete classes — you just ask an object to copy itself.
- You need a **template** that users can customise (for example, saved presets).

## 4. When NOT to Use It

- When objects are simple and cheap to create with `new`.
- When objects contain **complex references** that are hard to copy correctly (circular references, open files, sockets).
- When you need objects to be completely independent and the copy would share internal state by mistake.

## 5. Structure

```
   <<interface>>
    Prototype
   + clone() : Prototype
        ^
        |
  ConcretePrototype
  - fields...
  + clone()  --> returns a new copy of itself
        |
        v
   new object (copy) --> change what you need
```

## 6. Java Code

```java
import java.util.ArrayList;
import java.util.List;

class Assignment implements Cloneable {
    private String subject;
    private String studentName;
    private List<String> answers;

    public Assignment(String subject, String studentName) {
        this.subject = subject;
        this.studentName = studentName;
        this.answers = new ArrayList<>();
    }

    public void addAnswer(String answer) {
        answers.add(answer);
    }

    public void setStudentName(String studentName) {
        this.studentName = studentName;
    }

    @Override
    public Assignment clone() {
        try {
            Assignment copy = (Assignment) super.clone();
            copy.answers = new ArrayList<>(this.answers);
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }

    @Override
    public String toString() {
        return "Assignment[" + subject + ", by " + studentName + ", answers=" + answers + "]";
    }
}

public class Main {
    public static void main(String[] args) {
        Assignment rahul = new Assignment("Physics", "Rahul");
        rahul.addAnswer("F = ma");
        rahul.addAnswer("E = mc^2");

        Assignment nischal = rahul.clone();
        nischal.setStudentName("Nischal");
        nischal.addAnswer("v = u + at");

        System.out.println(rahul);
        System.out.println(nischal);
    }
}
```

**Output:**
```
Assignment[Physics, by Rahul, answers=[F = ma, E = mc^2]]
Assignment[Physics, by Nischal, answers=[F = ma, E = mc^2, v = u + at]]
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `import java.util.ArrayList; import java.util.List;` | Brings in the list classes we use for answers. |
| `class Assignment implements Cloneable` | `Cloneable` is a **marker interface**. It is a signal to Java that this class agrees to be copied with `clone()`. Without it, `clone()` throws an exception. |
| `private String subject; private String studentName;` | Simple data fields. Strings are **immutable** in Java, so copying the reference is safe. |
| `private List<String> answers;` | A **mutable** list. This is the tricky part: a shallow copy would share the same list. |
| `public Assignment(String subject, String studentName)` | The normal constructor. It is used only once, to create the prototype. |
| `this.answers = new ArrayList<>();` | Creates an empty list for this assignment. |
| `public void addAnswer(String answer)` | Adds to the answer list of **this** object. |
| `public Assignment clone() {` | Our own copy method. We override it to give a public, safe version. |
| `super.clone()` | Java's built-in copy. It copies **all fields bit-for-bit** (a *shallow copy*). |
| `(Assignment) super.clone()` | `super.clone()` returns `Object`, so we cast it to `Assignment`. |
| `copy.answers = new ArrayList<>(this.answers);` | **Deep copy fix.** We make a *new* list containing the same answers. Now changing the copy's list will not change the original's list. |
| `return copy;` | Gives the caller the new, independent object. |
| `catch (CloneNotSupportedException e)` | Java requires this check. It never happens here because we implement `Cloneable`. |
| `Assignment rahul = new Assignment("Physics", "Rahul");` | Creates the prototype the expensive way, once. |
| `rahul.addAnswer(...)` | Fills the prototype with its content. |
| `Assignment nischal = rahul.clone();` | **The pattern in action.** We copy the finished assignment instead of building one from scratch. |
| `nischal.setStudentName("Nischal");` | We change only what must be different. |
| `nischal.addAnswer("v = u + at");` | This answer is added only to the copy, because the list was copied too. |
| `System.out.println(rahul);` | Still shows Rahul's original — it was **not** affected by the copy's changes. |

## 8. Real-World Scenarios

1. **Game objects** — Spawning 1,000 identical `Bullet` or `Enemy` objects by cloning one configured prototype.
2. **Document templates** — Open "Invoice Template" and save it as "Invoice for Client X"; the template is the prototype.
3. **Spreadsheet or Google Docs "Duplicate"** — Copies a document with all its formatting.
4. **Config presets** — Copy the "Production" server config and tweak the port for "Staging".
5. **Shape drawing app** — Copy a configured red circle with a border, then move it.
6. **Object pooling-like setups** — Create one expensive `ReportGenerator` (loads 500 MB of templates) and clone it for each report.
7. **Caching fresh data** — Clone a cached product page template and fill in the item details.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Faster than creating an expensive object from scratch | Deep copying complex objects is hard and error-prone |
| Hides concrete classes from the client | `Cloneable` and `clone()` in Java are considered poorly designed |
| Adds or removes prototypes at runtime | Circular references need extra care |
| Less repeated setup code | Shallow vs deep copy bugs are easy to miss |

## 10. Key Notes (Book Style)

- **Shallow copy vs Deep copy:**
  - *Shallow copy* — copies the fields; object-type fields (like the `List`) still point to the same objects.
  - *Deep copy* — also copies those inner objects. The example fixes the list manually, which is a small deep copy.
- **Copy constructor** — A cleaner alternative to `Cloneable`: `public Assignment(Assignment other) { ... }`. Many Java developers prefer it.
- **Prototype registry** — A map of named prototypes, such as `registry.get("invoice").clone()`.
- **Immutable objects** don't need Prototype at all, because sharing them is safe.
- **Java note:** `Object.clone()` is `protected`, and `Cloneable` is a marker interface. Most modern code uses copy constructors or copy factory methods instead.

## 11. Common Interview Questions

1. *What is the difference between shallow and deep copy?* — Shallow copies references to inner objects; deep copies create new inner objects too.
2. *Why implement `Cloneable`?* — It is the marker that tells Java `clone()` is allowed.
3. *When is Prototype better than Factory?* — When creating from scratch is expensive, or when you need a copy of a *specific configured* object.
4. *Is Prototype always a deep copy?* — No, it depends on the implementation. You must design it.

## 12. Quick Summary

> **Don't build it again. Copy the good one and tweak it.**
> Think: *"Photocopy Rahul's assignment, change the name, done."*
