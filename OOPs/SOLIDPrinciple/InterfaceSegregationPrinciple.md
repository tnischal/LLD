# Interface Segregation Principle (ISP)

> "A restaurant menu card that forces you to read 200 items, including 'Dental floss' and 'Car wash', just to order a dosa. Give each customer a short menu with only what they need."

**Principle:** I in SOLID
**Difficulty:** Easy to Medium

---

## 1. Definition

**Clients should not be forced to depend on methods they do not use.**

Instead of one big "fat" interface with many methods, split it into several small interfaces. Each client implements (or depends on) only the ones it actually needs.

In short: **many small interfaces are better than one fat interface.**

## 2. Real-World Example (Funny but true)

**The Office Printer and the Office Worker.**

A modern office multi-function machine prints, scans, faxes and staples. A **basic printer** can only print. If the software forces every device to promise all four functions, the basic printer must write fake methods:

- `scan()` → "Sorry, I cannot scan."
- `fax()` → "Sorry, I cannot fax."
- `staple()` → "Sorry, I have no stapler."

That is a lie in the contract. A better design: separate small roles — `Printable`, `Scannable`, `Faxable`. The basic printer promises only `Printable`. The multi-function machine promises all of them.

| Real life | Code |
|---|---|
| Basic printer | Class implementing only `Printable` |
| Multi-function machine | Class implementing all roles |
| Fake "I cannot scan" | Forced empty or error methods (what ISP prevents) |

## 3. When to Use It

- An interface has grown over time with many unrelated methods.
- Some implementing classes throw "not supported" or leave methods empty.
- Different clients use different subsets of the same interface.

## 4. When NOT to Use It

- When an interface has a small, cohesive set of methods that are always used together. Splitting it into single-method interfaces for no reason creates clutter.

## 5. Bad Example (what breaks)

```
interface Machine {
    void print();
    void scan();
    void fax();
    void staple();
}
class BasicPrinter implements Machine {
    void print() { ... }
    void scan()  { throw new UnsupportedOperationException(); }
    void fax()   { throw new UnsupportedOperationException(); }
    void staple(){ throw new UnsupportedOperationException(); }
}
```

## 6. Java Code (Good Example)

```java
// Small, focused roles
interface Printable {
    void print(String document);
}

interface Scannable {
    void scan(String document);
}

interface Faxable {
    void fax(String document, String number);
}

// Basic printer: promises only what it can do
class BasicPrinter implements Printable {
    public void print(String document) {
        System.out.println("BasicPrinter prints: " + document);
    }
}

// Full machine: promises every role it supports
class OfficeMachine implements Printable, Scannable, Faxable {
    public void print(String document) {
        System.out.println("OfficeMachine prints: " + document);
    }
    public void scan(String document) {
        System.out.println("OfficeMachine scans: " + document);
    }
    public void fax(String document, String number) {
        System.out.println("OfficeMachine faxes " + document + " to " + number);
    }
}

public class Main {
    // Depends only on the role it needs
    static void printReport(Printable printer) {
        printer.print("Monthly report");
    }

    static void digitise(Scannable scanner) {
        scanner.scan("Passport copy");
    }

    public static void main(String[] args) {
        printReport(new BasicPrinter());
        printReport(new OfficeMachine());
        digitise(new OfficeMachine());
    }
}
```

**Output:**
```
BasicPrinter prints: Monthly report
OfficeMachine prints: Monthly report
OfficeMachine scans: Passport copy
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Printable { void print(String document); }` | A small role with one job: printing. |
| `interface Scannable { ... }` / `interface Faxable { ... }` | Separate roles for other jobs. Each stays small. |
| `class BasicPrinter implements Printable` | Signs only the printing contract. It has no fake scanning or faxing methods. |
| `class OfficeMachine implements Printable, Scannable, Faxable` | A class can implement several small interfaces. |
| `static void printReport(Printable printer)` | Asks only for the printing role. A basic printer works here. |
| `static void digitise(Scannable scanner)` | Asks only for the scanning role. A basic printer cannot be passed by mistake, because the compiler stops it. |
| `printReport(new BasicPrinter());` | Works, because the basic printer really is printable. |
| `printReport(new OfficeMachine());` | Works, because the machine also implements `Printable`. |
| `digitise(new OfficeMachine());` | Works, because the machine implements `Scannable`. |

## 8. Real-World Scenarios

1. **Java `Iterable` vs `Collection`** — A read-only collection needs only iteration, not `add()` and `remove()`.
2. **Worker roles** — `Workable`, `Eatable`, `Sleepable`: a robot implements `Workable` only.
3. **Media players** — `Playable`, `Recordable`: a play-only music app implements only `Playable`.
4. **Payment** — `Refundable` and `Chargeable` are separate; a cash-only terminal implements just `Chargeable`.
5. **REST repositories** — `ReadRepository` and `WriteRepository`; a reporting service needs only reads.
6. **Game entities** — `Damageable`, `Movable`, `Tradeable`: a wall is `Damageable` only.
7. **Plugins** — A plugin that only formats code implements `Formatter`, not the full `Editor` interface.

## 9. Key Notes (Book Style)

- **"Fat interface" is the smell.** Look for methods with `throw new UnsupportedOperationException()` or empty bodies.
- **Role interfaces:** name them after what a client can do (`Printable`, `Readable`), not after a concrete class.
- **Clients depend on what they use.** A method that needs printing should take a `Printable`, not an `OfficeMachine`.
- **Java examples:** `Iterable` (one method) is separate from `Collection` (many methods); `Comparable` is separate from `Serializable`.
- **Relation to LSP:** Splitting fat interfaces is how you fix many LSP violations (see [LiskovSubstitutionPrinciple](LiskovSubstitutionPrinciple.md)).
- **Relation to cohesion:** Small interfaces have high cohesion (see [CouplingAndCohesion](../CouplingAndCohesion.md)).

## 10. Common Interview Questions

1. *What is ISP?* — Clients should not be forced to depend on methods they do not use.
2. *How do you spot an ISP violation?* — Implementing methods that throw "not supported" or do nothing.
3. *How do you fix it?* — Split the big interface into smaller role interfaces.
4. *Is it fine for one class to implement many interfaces?* — Yes. Java allows it; that is how ISP is applied.

## 11. Quick Summary

> **Small menus, not a 200-item menu.**
> Think: *"A basic printer should not promise to fax."*
