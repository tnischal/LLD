# Coupling and Cohesion

> "A good kitchen has a stove that does one job (cooking) and a fridge that does one job (cooling). If the stove is glued to the fridge, changing one breaks the other. That glue is coupling. Doing one job well is cohesion."

**Concept:** Quality measures of class design
**Difficulty:** Easy to Medium

---

## 1. Definition

- **Cohesion** — how well the **things inside one class belong together**. High cohesion means the class does **one clear job**.
- **Coupling** — how much one class **depends on the internals of another**. Low coupling means classes can change independently.

The goal: **High cohesion, low coupling.**

In short: **each class does one thing well (cohesion), and knows as little as possible about others (coupling).**

## 2. Real-World Example (Funny but true)

**The Tiffin Service vs the One-Man Army.**

**Low cohesion (bad):** One person in your house does everything: cooks, washes clothes, fixes the wifi, teaches your maths, and walks the dog. When the wifi breaks, the cooking stops too (they are mixed together). Hard to replace one job without disturbing the others.

**High cohesion (good):** A cook cooks, a washerman washes, a technician fixes wifi, a tutor teaches. Each does one job.

**High coupling (bad):** The tutor only teaches if the cook has finished the exact same dish, and uses the same pan. Change the pan and the tutor stops.

**Low coupling (good):** The tutor only needs to know "there is a lunch box on the table". The pan can change completely and nothing else breaks.

| Real life | Code concept |
|---|---|
| One person doing everything | Low cohesion (God class) |
| Each person has one job | High cohesion |
| Tutor needs the exact pan | High coupling |
| Tutor only needs a lunch box | Low coupling (depends on a simple contract) |

## 3. When to Use It (Goal to Aim For)

- Every time you design a class: ask, "Does everything in this class belong to one purpose?" (cohesion).
- Every time you connect two classes: ask, "Does B need to know A's internal details?" (coupling).

## 4. Warning Signs

- **Low cohesion:** a class name ends with `Manager`, `Helper` or `Util` and has 40 unrelated methods.
- **High coupling:** you change one class and five others break.
- **Tight coupling through getters:** `order.getCustomer().getAddress().getCity()` (the "train wreck").
- **Concrete dependencies:** a class does `new MySqlDatabase()` inside, so it can never use anything else.

## 5. Java Code

```java
// BAD: low cohesion and high coupling
class BadReportManager {
    // does too many jobs: data, formatting, saving and emailing
    void generateAndEmail(String data) {
        String formatted = "REPORT: " + data.toUpperCase();   // formatting
        System.out.println("Saving to MySQL: " + formatted);   // database
        System.out.println("Emailing via Gmail SMTP: " + formatted); // email
    }
}

// GOOD: each class has one job (high cohesion)
class ReportFormatter {
    String format(String data) {
        return "REPORT: " + data.toUpperCase();
    }
}

// Depends on an interface, not a concrete database (low coupling)
interface ReportStorage {
    void save(String content);
}

class ConsoleStorage implements ReportStorage {
    public void save(String content) {
        System.out.println("Saved: " + content);
    }
}

class ReportService {
    private final ReportFormatter formatter;
    private final ReportStorage storage;      // any storage will do

    ReportService(ReportFormatter formatter, ReportStorage storage) {
        this.formatter = formatter;
        this.storage = storage;
    }

    void publish(String data) {
        storage.save(formatter.format(data));
    }
}

public class Main {
    public static void main(String[] args) {
        // Good design: swap the storage without touching ReportService
        ReportService service = new ReportService(new ReportFormatter(), new ConsoleStorage());
        service.publish("sales are up");

        // Another storage, same service code
        ReportStorage fake = content -> System.out.println("Fake storage got: " + content);
        new ReportService(new ReportFormatter(), fake).publish("test run");
    }
}
```

**Output:**
```
Saved: REPORT: SALES ARE UP
Fake storage got: REPORT: TEST RUN
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class BadReportManager` | One class does formatting, saving and emailing. Low cohesion. |
| `Saving to MySQL` / `Emailing via Gmail SMTP` | Its database and email details are hard-wired inside. A change to either forces changes here. High coupling. |
| `class ReportFormatter` | Does one job: formats text. High cohesion. |
| `interface ReportStorage { void save(String content); }` | A contract. Other classes depend on this, not on a database. |
| `class ConsoleStorage implements ReportStorage` | One way to store. Can be swapped. |
| `class ReportService` | Coordinates the work but does not contain formatting or storage details. |
| `private final ReportStorage storage;` | Depends on the interface. Low coupling. |
| `ReportService(ReportFormatter formatter, ReportStorage storage)` | The dependencies are **passed in** (dependency injection). The class does not create them. |
| `storage.save(formatter.format(data));` | Uses the two helpers through their simple methods only. |
| `new ReportService(new ReportFormatter(), new ConsoleStorage());` | Wires the pieces together in `main`. |
| `ReportStorage fake = content -> ...;` | A lambda acting as a fake storage. Possible because the interface has one method. Great for testing. |

## 7. Real-World Scenarios

1. **Database switch** — Moving from MySQL to MongoDB only changes the repository class if the service depends on an interface.
2. **Email provider change** — From SMTP to SendGrid, with the same `EmailSender` interface.
3. **Payment gateways** — Checkout depends on `PaymentGateway`; adding Razorpay does not touch checkout.
4. **Testing** — A fake database or fake clock injected through the constructor makes tests fast and reliable.
5. **Microservices** — Services communicate through stable APIs (low coupling) instead of sharing internal databases.
6. **UI and business logic** — Business rules do not know about screens; the same logic serves web and mobile.
7. **Logging** — Code calls `logger.info()`, not a specific file writer; the output can change without touching the code.

## 8. Key Notes (Book Style)

- **Cohesion levels (best to worst):** functional (one job) > sequential > communicational > procedural > temporal > logical > coincidental (random methods together).
- **Coupling levels (best to worst):** message/data (passing simple values) > stamp (passing whole objects) > control (passing flags that change behaviour) > common (shared global data) > content (one class touches another's internals).
- **Dependency Inversion (SOLID):** depend on abstractions (interfaces), not concrete classes.
- **Law of Demeter ("talk only to friends"):** avoid chains like `a.getB().getC().doThing()`.
- **Trade-off:** Some coupling is unavoidable and healthy. The goal is to control it, not remove it completely.
- **Relation to other notes:** [Encapsulation](Encapsulation.md) and [Interfaces](Interfaces.md) are the main tools for low coupling. Many design patterns, such as [Strategy](DesignPatterns/BehavioralDesignPattern/Strategy.md), [Adapter](DesignPatterns/StructuralDesignPattern/Adapter.md) and [Facade](DesignPatterns/StructuralDesignPattern/Facade.md), exist to reduce coupling.

## 9. Common Interview Questions

1. *What is coupling?* — How strongly one class depends on another's internals.
2. *What is cohesion?* — How closely the responsibilities inside one class are related.
3. *What is the ideal?* — High cohesion, low coupling.
4. *How do you reduce coupling?* — Depend on interfaces, inject dependencies through constructors, and hide internals.

## 10. Quick Summary

> **Each class does one job (high cohesion). Each class needs as little about others as possible (low coupling).**
> Think: *"A cook cooks, a tutor teaches, and neither needs the other's pan."*
