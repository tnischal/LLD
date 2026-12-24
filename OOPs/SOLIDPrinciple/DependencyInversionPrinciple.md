# Dependency Inversion Principle (DIP)

> "A lamp does not have a power station built into it. It has a plug. Any power source that fits the standard socket can light the lamp. The lamp depends on the socket standard, not on one specific power plant."

**Principle:** D in SOLID
**Difficulty:** Medium

---

## 1. Definition

Two rules:
1. **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
2. **Abstractions should not depend on details. Details should depend on abstractions.**

In short: **depend on interfaces, not on concrete classes; and let the outside world give you the concrete class.**

Related technique: **Dependency Injection (DI)** — passing dependencies in through the constructor, instead of creating them inside the class.

## 2. Real-World Example (Funny but true)

**The Lamp, the Socket and the Power Plant.**

Imagine a lamp that is welded to one specific power plant. If that plant closes, the lamp is useless. Now imagine a lamp with a standard plug. It works with the wall socket, and the wall gets power from solar, diesel or the grid. The lamp does not care.

In code:
- The **high-level** module is the business logic (`OrderService`): it decides *what* to do.
- The **low-level** module is the detail (`EmailSender`, `SmsSender`): it decides *how* to send.
- The **abstraction** is the socket: `MessageSender`.

| Real life | Code |
|---|---|
| Lamp | `OrderService` (high-level, business logic) |
| Wall socket standard | Interface `MessageSender` (abstraction) |
| Solar, diesel, grid | `EmailSender`, `SmsSender` (low-level details) |
| Plugging in the lamp | Injecting the dependency through the constructor |

## 3. When to Use It

- A class creates its own dependencies with `new` (for example, `new MySqlDatabase()` inside a service).
- You want to test a class without a real database, email server or network.
- You want to swap implementations (email to SMS, MySQL to MongoDB) without editing the business logic.

## 4. When NOT to Use It

- For tiny scripts or classes that will never change or be tested. A direct `new` is fine.
- Do not create an interface for every class "just in case". Introduce it when a second implementation or a test double is needed.

## 5. Bad Example (what breaks)

```
class OrderService {
    private EmailSender email = new EmailSender();   // tied to one low-level detail
    void placeOrder(String user) {
        email.send(user, "Order placed");
    }
}
// Want SMS instead? Edit OrderService. Want a test without sending emails? Impossible.
```

## 6. Java Code (Good Example)

```java
// Abstraction: the socket standard
interface MessageSender {
    void send(String to, String message);
}

// Low-level details: each one knows HOW
class EmailSender implements MessageSender {
    public void send(String to, String message) {
        System.out.println("Email to " + to + ": " + message);
    }
}

class SmsSender implements MessageSender {
    public void send(String to, String message) {
        System.out.println("SMS to " + to + ": " + message);
    }
}

// High-level module: knows WHAT to do, not HOW to send
class OrderService {
    private final MessageSender sender;   // depends on the abstraction

    // Dependency injection: the dependency is handed in from outside
    OrderService(MessageSender sender) {
        this.sender = sender;
    }

    void placeOrder(String customer, int orderId) {
        System.out.println("Order " + orderId + " placed for " + customer);
        sender.send(customer, "Your order " + orderId + " is confirmed");
    }
}

public class Main {
    public static void main(String[] args) {
        // Wire the lamp to the email socket
        OrderService withEmail = new OrderService(new EmailSender());
        withEmail.placeOrder("Aarav", 101);

        // Same business logic, plugged into a different socket
        OrderService withSms = new OrderService(new SmsSender());
        withSms.placeOrder("Diya", 102);
    }
}
```

**Output:**
```
Order 101 placed for Aarav
Email to Aarav: Your order 101 is confirmed
Order 102 placed for Diya
SMS to Diya: Your order 102 is confirmed
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface MessageSender { void send(String to, String message); }` | The abstraction. Both the high-level and low-level code depend on this. |
| `class EmailSender implements MessageSender` | A low-level detail. It knows how to send an email. |
| `class SmsSender implements MessageSender` | Another detail, with the same socket shape. |
| `class OrderService` | The high-level business module. It does not mention email or SMS anywhere. |
| `private final MessageSender sender;` | The field type is the abstraction, not `EmailSender`. |
| `OrderService(MessageSender sender) { this.sender = sender; }` | **Dependency injection.** The sender is given from outside. The service never calls `new` on it. |
| `System.out.println("Order " + orderId + " placed...")` | The business logic: the order is placed. |
| `sender.send(customer, "...")` | Uses the abstraction. Whichever sender was injected does the work. |
| `new OrderService(new EmailSender());` | In `main` (the composition root), we choose the concrete detail. |
| `new OrderService(new SmsSender());` | The same `OrderService` code, plugged into a different detail, with no edits. |

## 8. Real-World Scenarios

1. **Testing** — Inject a `FakeEmailSender` that records messages, so tests send nothing real.
2. **Database switch** — `OrderRepository` interface; `MySqlOrderRepository` and `MongoOrderRepository` both fit.
3. **Logging** — Services depend on `Logger` (SLF4J); the actual backend (Logback, Log4j) is chosen at startup.
4. **Payment** — Checkout depends on `PaymentGateway`; Razorpay or Stripe is injected per country.
5. **Clock** — Services depend on a `Clock` abstraction, so tests can freeze time.
6. **Spring Framework** — `@Autowired` is dependency injection; the container gives your class its dependencies.
7. **File storage** — A `ReportService` depends on `Storage`; local disk in development, S3 in production.

## 9. Key Notes (Book Style)

- **Two parts:** (1) depend on abstractions, (2) dependency injection (how the abstraction gets in).
- **Dependency injection is not the same as dependency inversion.** DI is one technique to achieve DIP.
- **Constructor injection** is preferred: dependencies are visible, required and easy to test.
- **Composition root:** the one place (usually `main` or a framework config) where concrete classes are chosen and wired together.
- **Direction of the arrow:** Without DIP, `OrderService → EmailSender` (high depends on low). With DIP, `OrderService → MessageSender ← EmailSender` (both point to the abstraction, and the detail points up to it).
- **Link to Dependency Injection and Factory:** [FactoryMethod](../DesignPatterns/CreationalDesignPattern/FactoryMethod.md) and [AbstractFactory](../DesignPatterns/CreationalDesignPattern/AbstractFactory.md) help create the right concrete object without the high-level code knowing it. [Proxy](../DesignPatterns/StructuralDesignPattern/Proxy.md) and [Adapter](../DesignPatterns/StructuralDesignPattern/Adapter.md) also fit behind the same abstraction.
- **Link to Coupling:** DIP is the main tool for low coupling (see [CouplingAndCohesion](../CouplingAndCohesion.md)).

## 10. Common Interview Questions

1. *What is DIP?* — High-level modules and low-level modules should both depend on abstractions.
2. *How is DIP different from Dependency Injection?* — DIP is the principle; DI is one technique to follow it.
3. *Why use constructor injection?* — It makes dependencies explicit, required and easy to replace in tests.
4. *What is the benefit?* — Easy testing, swappable implementations, and business logic that does not change when technical details change.

## 11. Quick Summary

> **Depend on the socket, not the power plant. Let someone else plug in the details.**
> Think: *"The order service says 'send a message'; it does not care whether it's email or SMS."*
