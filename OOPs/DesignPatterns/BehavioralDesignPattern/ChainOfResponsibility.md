# Chain of Responsibility Design Pattern

> "Your school complaint goes: Class Teacher → Vice Principal → Principal → 'Sorry, the school is closed for a holiday.' Each person either solves it or passes it on."

**Type:** Behavioral
**Difficulty:** Easy to Medium

---

## 1. Definition

**Chain of Responsibility** passes a request along a **chain of handlers**. Each handler decides either to **handle the request** or to **pass it to the next handler**. The sender does not need to know which handler will finally deal with it.

In short: **a line of helpers; the first one who can help, helps.**

## 2. Real-World Example (Funny but true)

**The Bank Loan Approval / The School Complaint.**

A student asks for a **leave of 5 days**:
- The **Class Teacher** can approve leaves up to 2 days. For 5 days, she passes it up.
- The **Vice Principal** can approve up to 7 days. He approves it.

A student asks for **leave of 1 day**: the class teacher approves it immediately. The vice principal never sees it.

A student asks for **leave of 30 days**: nobody in the chain can approve it, so the request ends at the principal, who says, "Bring your parents."

| Real life | Code |
|---|---|
| Class teacher, vice principal, principal | Handlers in the chain |
| "I can approve up to 2 days" | Each handler checks its own limit |
| "Not mine, passing it up" | `next.handle(request)` |
| Leave request | The request object |

## 3. When to Use It

- More than one object may handle a request, and the right one is **not known in advance**.
- You want to send a request to one of several handlers **without coupling** the sender to them.
- You want to **add or reorder** handlers easily.
- Examples: approvals, validation, logging levels, event bubbling.

## 4. When NOT to Use It

- When every request **must** be handled by exactly one known handler. A direct call is simpler.
- When the chain is very long, and debugging "who handled this?" becomes hard.
- When a request can get lost if no handler is set up to take it, and you have no default.

## 5. Structure

```
   Client --> Handler1 --> Handler2 --> Handler3 --> (end)
              handle()     handle()     handle()
              if can: do it
              else:   next.handle()
```

## 6. Java Code

```java
// Request object
class LeaveRequest {
    final String student;
    final int days;

    LeaveRequest(String student, int days) {
        this.student = student;
        this.days = days;
    }
}

// Handler: the base type with a link to the next handler
abstract class Approver {
    protected Approver next;

    public Approver setNext(Approver next) {
        this.next = next;
        return next;             // lets us chain setNext calls
    }

    public void handle(LeaveRequest request) {
        if (canApprove(request)) {
            System.out.println(getClass().getSimpleName() + " approved " + request.days
                    + " day(s) for " + request.student);
        } else if (next != null) {
            System.out.println(getClass().getSimpleName() + ": too big for me, passing up...");
            next.handle(request);
        } else {
            System.out.println("Nobody approved " + request.days + " day(s) for "
                    + request.student + ". Bring your parents!");
        }
    }

    protected abstract boolean canApprove(LeaveRequest request);
}

class ClassTeacher extends Approver {
    protected boolean canApprove(LeaveRequest r) { return r.days <= 2; }
}

class VicePrincipal extends Approver {
    protected boolean canApprove(LeaveRequest r) { return r.days <= 7; }
}

class Principal extends Approver {
    protected boolean canApprove(LeaveRequest r) { return r.days <= 15; }
}

public class Main {
    public static void main(String[] args) {
        Approver teacher = new ClassTeacher();
        Approver vicePrincipal = new VicePrincipal();
        Approver principal = new Principal();

        teacher.setNext(vicePrincipal).setNext(principal);

        teacher.handle(new LeaveRequest("Aarav", 1));
        teacher.handle(new LeaveRequest("Diya", 5));
        teacher.handle(new LeaveRequest("Kabir", 30));
    }
}
```

**Output:**
```
ClassTeacher approved 1 day(s) for Aarav
ClassTeacher: too big for me, passing up...
VicePrincipal approved 5 day(s) for Diya
ClassTeacher: too big for me, passing up...
VicePrincipal: too big for me, passing up...
Nobody approved 30 day(s) for Kabir. Bring your parents!
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class LeaveRequest { final String student; final int days; }` | The **request**. It carries all the information the handlers need. |
| `abstract class Approver` | The **base handler**. Defines the chain behaviour once for everyone. |
| `protected Approver next;` | Each handler knows only **the next one** in the line. |
| `public Approver setNext(Approver next)` | Links a handler to the next. Returning `next` allows `a.setNext(b).setNext(c)`. |
| `if (canApprove(request)) { ... }` | The handler checks: "Can I handle this?" |
| `else if (next != null) { ... next.handle(request); }` | If not, it passes the request forward. |
| `else { System.out.println("Nobody approved..."); }` | Safety net: the end of the chain was reached. Without this, the request would silently vanish. |
| `protected abstract boolean canApprove(LeaveRequest request);` | Each subclass defines its own limit. |
| `class ClassTeacher extends Approver` | First handler. Approves up to 2 days. |
| `class VicePrincipal extends Approver` | Second handler. Approves up to 7 days. |
| `class Principal extends Approver` | Last handler. Approves up to 15 days. |
| `teacher.setNext(vicePrincipal).setNext(principal);` | Builds the chain: teacher → vice principal → principal. |
| `teacher.handle(new LeaveRequest("Aarav", 1));` | The request always starts at the **first** handler. The client does not choose who approves. |
| `teacher.handle(new LeaveRequest("Kabir", 30));` | No one can approve, so the final message appears. |

## 8. Real-World Scenarios

1. **Expense approvals** — Under ₹5,000 the manager approves; up to ₹50,000 the director; above that the CFO.
2. **Servlet filters / middleware** — A web request passes through `AuthFilter` → `LoggingFilter` → `CompressionFilter` → the controller. Express.js middleware is the same idea.
3. **Logging frameworks** — A log message goes to a `ConsoleHandler`, then `FileHandler`, depending on its level (DEBUG, INFO, ERROR).
4. **Customer support** — Chatbot answers FAQ → human agent L1 → L2 → engineer.
5. **ATM cash dispenser** — The machine tries the ₹2000 slot first, then ₹500, then ₹100 to dispense the amount.
6. **Event bubbling in GUIs** — A click on a button is handled by the button; if not handled, it bubbles to the panel, then the window.
7. **Input validation pipelines** — Check not empty → check email format → check it is not already registered.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Decouples sender from receivers | A request may go unhandled if the chain is wrong |
| Easy to add, remove or reorder handlers | Harder to debug (long chains) |
| Each handler has one responsibility | Performance cost if the chain is long |
| Follows Open/Closed Principle | |

## 10. Key Notes (Book Style)

- **Handlers can be:**
  - *Stop-at-first* — one handler handles it and the chain stops (the example).
  - *Pass-through* — every handler does its part, like a filter chain (servlet filters).
- **Always have a default** at the end of the chain, so nothing gets lost silently.
- **The chain is built once** and then reused. Often built by a configuration or a factory.
- **Chain of Responsibility vs Command:** Command is a *request as an object*. Chain of Responsibility is about *who handles it*.
- **Chain of Responsibility vs Decorator:** Both chain objects. Decorator adds behaviour and always calls the inner object. Chain can stop anywhere.
- **Java examples:** `javax.servlet.Filter` with `FilterChain.doFilter()`, `java.util.logging` handlers.

## 11. Common Interview Questions

1. *What is Chain of Responsibility?* — A chain of handlers where each either handles the request or passes it on.
2. *What happens if no handler takes the request?* — Depends on the design; always add a default or throw an error.
3. *Give a real example.* — Servlet filters, expense approval, logging levels.
4. *How is it different from Decorator?* — Chain can stop; Decorator always forwards and adds features.

## 12. Quick Summary

> **Ask the first person. If they can't help, they pass it on.**
> Think: *"Class teacher says no → Vice Principal says yes → done."*
