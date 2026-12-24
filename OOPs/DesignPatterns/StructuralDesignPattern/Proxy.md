# Proxy Design Pattern

> "Your friend's older sister is the 'proxy' for your crush: she checks if the person is worth it, and only then passes the message through. The crush never sees the messy first draft."

**Type:** Structural
**Difficulty:** Easy to Medium

---

## 1. Definition

**Proxy** provides a **stand-in object** that has the **same interface** as the real object. The proxy **controls access** to the real object — it can delay creating it, check permissions, cache results, or log calls — before forwarding the request.

In short: **a stand-in that looks like the real thing and decides whether, when and how to pass the request along.**

## 2. Real-World Example (Funny but true)

**The Bouncer at the Club / The Receptionist at a Doctor's Clinic.**

A famous doctor (`RealDoctor`) is very busy. You cannot walk into their room directly. Instead, you meet the **receptionist** (the proxy):
- She checks if you have an appointment (access control).
- She writes your name in the register (logging).
- If you are just a salesman, she sends you away (protection).
- If you are a patient, she brings you in (lazy creation: the doctor only "appears" when needed).

You feel like you are talking to the doctor, but the receptionist decides everything first.

| Real life | Code |
|---|---|
| The receptionist | `DoctorProxy` |
| The busy doctor | `RealDoctor` (the real subject) |
| "Do you have an appointment?" | Access check in the proxy |
| "Write your name in the register" | Logging in the proxy |

## 3. When to Use It

- You want **lazy loading**: create an expensive object only when it is really needed.
- You want **access control**: only some users may call certain methods.
- You want to **cache** results or **log** calls without touching the real object.
- You want to access a **remote** object as if it were local (remote proxy).

## 4. When NOT to Use It

- When direct access is simple and no control is needed.
- When the proxy adds delay or complexity that isn't justified.
- When the proxy starts doing business logic. It should only control access, not replace the real object's job.

## 5. Structure

```
   Client -----> Subject (interface)  <-------- RealSubject
                 + request()                     + request()
                      ^
                      |
                    Proxy
                    - realSubject: RealSubject (created lazily)
                    + request() { check; log; realSubject.request(); }
```

## 6. Java Code

```java
// Subject: the common interface
interface Doctor {
    void treat(String patient);
}

// Real subject: expensive to create (imagine it loads a huge medical database)
class RealDoctor implements Doctor {
    public RealDoctor() {
        System.out.println("  [Doctor enters the room - loading 10 years of medical records...]");
    }

    public void treat(String patient) {
        System.out.println("Doctor treats " + patient);
    }
}

// Proxy: controls access and creates the real doctor only when needed
class ReceptionistProxy implements Doctor {
    private RealDoctor realDoctor;          // created lazily
    private final boolean hasAppointment;

    public ReceptionistProxy(boolean hasAppointment) {
        this.hasAppointment = hasAppointment;
    }

    @Override
    public void treat(String patient) {
        if (!hasAppointment) {
            System.out.println("Receptionist: Sorry " + patient + ", no appointment. Please come back.");
            return;
        }
        System.out.println("Receptionist: Logging visit for " + patient);
        if (realDoctor == null) {
            realDoctor = new RealDoctor();   // lazy creation
        }
        realDoctor.treat(patient);
    }
}

public class Main {
    public static void main(String[] args) {
        Doctor reception = new ReceptionistProxy(true);
        System.out.println("Patient Riya arrives");
        reception.treat("Riya");
        reception.treat("Riya (again, for a follow-up)");

        System.out.println();
        Doctor noAppointment = new ReceptionistProxy(false);
        noAppointment.treat("Salesman Bob");
    }
}
```

**Output:**
```
Patient Riya arrives
Receptionist: Logging visit for Riya
  [Doctor enters the room - loading 10 years of medical records...]
Doctor treats Riya
Receptionist: Logging visit for Riya (again, for a follow-up)
Doctor treats Riya (again, for a follow-up)

Receptionist: Sorry Salesman Bob, no appointment. Please come back.
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Doctor { void treat(String patient); }` | The **subject** interface. Both the real doctor and the receptionist promise to offer `treat()`. |
| `class RealDoctor implements Doctor` | The **real subject**. Its constructor is "expensive" — it prints a loading message to represent heavy work. |
| `public void treat(String patient)` | The real work: treating the patient. |
| `class ReceptionistProxy implements Doctor` | The **proxy**. It looks like a doctor from outside, so the client can use it the same way. |
| `private RealDoctor realDoctor;` | Starts as `null`. The real doctor does not exist yet. |
| `private final boolean hasAppointment;` | Data the proxy uses to decide access. |
| `if (!hasAppointment) { ... return; }` | **Access control.** Without an appointment, the proxy stops here. The real doctor is never touched. |
| `System.out.println("Receptionist: Logging visit...")` | **Logging.** The proxy adds a record of the call before forwarding it. |
| `if (realDoctor == null) { realDoctor = new RealDoctor(); }` | **Lazy initialisation.** The expensive object is created only on the first real visit. |
| `realDoctor.treat(patient);` | Forwards the request to the real object. |
| `Doctor reception = new ReceptionistProxy(true);` | The client sees only the `Doctor` type. It does not know about the proxy. |
| `reception.treat("Riya");` | First call: proxy checks, logs, creates the doctor (the loading message appears), then treats. |
| `reception.treat("Riya (again...)");` | Second call: the doctor already exists, so no loading message. This is the saving. |
| `new ReceptionistProxy(false)` | A visitor without appointment. |
| `noAppointment.treat("Salesman Bob");` | The proxy blocks the call. The real doctor never loads. |

## 8. Real-World Scenarios

1. **Lazy loading of images** — A web page shows placeholder boxes; the `ImageProxy` downloads the real picture only when it scrolls into view.
2. **Hibernate / JPA lazy loading** — A `Customer` object loads its `orders` list from the database only when you call `getOrders()`.
3. **Remote proxy (RPC / gRPC stubs)** — A local `PaymentService` object is actually a stub that sends the request over the network.
4. **Access control in an admin panel** — `AdminProxy` checks the user's role before calling `deleteUser()`.
5. **Caching proxy** — `WeatherProxy` returns cached weather for 10 minutes and calls the real weather API only after expiry.
6. **Logging proxy** — A `BankAccountProxy` writes every withdrawal to an audit log before calling the real account.
7. **Java `java.lang.reflect.Proxy`** and **Spring AOP** — Spring wraps your `@Transactional` service in a proxy that opens and commits a database transaction around each method call.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Controls access without changing the real object | Adds an extra layer, which can slow things down |
| Lazy creation saves resources | Can make debugging harder (who handled the call?) |
| Logging, caching and security added cleanly | Code can grow if the proxy does too much |
| Client code stays the same | Proxy must be kept in sync with the real interface |

## 10. Key Notes (Book Style)

- **Types of proxy:**
  - *Virtual proxy* — lazy creation (the example).
  - *Protection proxy* — access control (the bouncer).
  - *Remote proxy* — represents an object in another process or machine.
  - *Caching proxy* — stores results.
  - *Logging / smart proxy* — counts calls, logs, or manages references.
- **Proxy vs Decorator:** Both have the same interface and wrap an object. Proxy **controls access** (may create or hide the object). Decorator **adds features** and is usually created by the client.
- **Proxy vs Adapter:** Adapter changes the interface. Proxy keeps the same interface.
- **Proxy vs Facade:** Facade offers a **new, simpler** interface to many objects. Proxy keeps the **same** interface for one object.
- **Dynamic proxy** — Java can create proxies at runtime using `java.lang.reflect.Proxy` and an `InvocationHandler`. This is how many frameworks work.

## 11. Common Interview Questions

1. *What is a Proxy?* — A stand-in object with the same interface that controls access to the real object.
2. *Name three types of proxy.* — Virtual (lazy), protection (access), remote, caching, logging.
3. *Proxy vs Decorator?* — Proxy controls access; Decorator adds behaviour.
4. *How does Spring's `@Transactional` work?* — Spring creates a proxy around your bean that starts and commits transactions around each method.

## 12. Quick Summary

> **Same face as the real object. The proxy decides who gets in, when, and what gets logged.**
> Think: *"The receptionist checks your appointment before the doctor appears."*
