# Command Design Pattern

> "A restaurant waiter writes your order on a slip of paper. The slip goes to the kitchen. The slip can be cancelled, copied, or put back in a queue. The waiter never cooks anything."

**Type:** Behavioral
**Difficulty:** Medium

---

## 1. Definition

**Command** turns a **request into a separate object**. That object holds everything needed to carry out the action (what to do and on what). Because the request is now an object, you can **store it, queue it, log it, undo it, or run it later**.

In short: **wrap an action in an object so you can pass it around like any other data.**

## 2. Real-World Example (Funny but true)

**The Restaurant Order Slip.**

1. You tell the waiter: "One paneer butter masala, extra naan."
2. The waiter writes it on a **slip** (the command object).
3. The slip goes to the kitchen queue (a queue of commands).
4. The chef cooks it. The waiter does not need to know how paneer is made.
5. If you change your mind, the waiter can **cancel** the slip before cooking (undo).
6. The manager can check the day's slips for billing (logging).

The waiter is the **invoker**, the slip is the **command**, and the chef is the **receiver** who actually does the work.

| Real life | Code |
|---|---|
| Order slip | `Command` object |
| Waiter | `Invoker` (does not know how to cook) |
| Chef | `Receiver` (knows how to cook) |
| Cancelling the slip | `undo()` |
| Queue of slips | Queue of commands |

## 3. When to Use It

- You need to **queue**, **schedule** or **log** operations.
- You need **undo / redo** functionality.
- You want to **decouple** the object that asks for an action from the object that performs it.
- You want to build **macros** — a list of commands executed together.

## 4. When NOT to Use It

- When the action is simple and never needs undo, queueing or logging. A plain method call is better.
- When creating one class per action makes the code a mess of tiny classes.
- In a small app with 2–3 actions where a lambda or a `switch` is enough.

## 5. Structure

```
  Client ---> Invoker ---> Command (interface)  execute() / undo()
              (holds)              ^
                                   |
                           ConcreteCommand --> Receiver
                           execute() { receiver.action(); }
```

## 6. Java Code

```java
import java.util.ArrayDeque;
import java.util.Deque;

// Receiver: the chef who really cooks
class Kitchen {
    void cook(String dish)   { System.out.println("Chef cooks: " + dish); }
    void cancel(String dish) { System.out.println("Chef stops cooking: " + dish); }
}

// Command interface
interface Order {
    void execute();
    void undo();
}

// Concrete command: knows the receiver and the details
class CookOrder implements Order {
    private final Kitchen kitchen;
    private final String dish;

    CookOrder(Kitchen kitchen, String dish) {
        this.kitchen = kitchen;
        this.dish = dish;
    }

    public void execute() { kitchen.cook(dish); }
    public void undo()    { kitchen.cancel(dish); }
}

// Invoker: the waiter who collects and runs orders
class Waiter {
    private final Deque<Order> history = new ArrayDeque<>();

    void takeOrder(Order order) {
        System.out.println("Waiter writes slip...");
        order.execute();
        history.push(order);          // remember it so we can undo
    }

    void cancelLastOrder() {
        if (history.isEmpty()) {
            System.out.println("No orders to cancel.");
            return;
        }
        Order last = history.pop();
        last.undo();
    }
}

public class Main {
    public static void main(String[] args) {
        Kitchen kitchen = new Kitchen();
        Waiter waiter = new Waiter();

        waiter.takeOrder(new CookOrder(kitchen, "Paneer butter masala"));
        waiter.takeOrder(new CookOrder(kitchen, "Extra naan"));

        System.out.println("Customer changes mind!");
        waiter.cancelLastOrder();
    }
}
```

**Output:**
```
Waiter writes slip...
Chef cooks: Paneer butter masala
Waiter writes slip...
Chef cooks: Extra naan
Customer changes mind!
Chef stops cooking: Extra naan
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Kitchen` | The **receiver**. It knows *how* to cook and cancel. |
| `interface Order { execute(); undo(); }` | The **command** interface. Every order can be run and reversed. |
| `class CookOrder implements Order` | A concrete command. It packages "cook this dish in this kitchen". |
| `private final Kitchen kitchen; private final String dish;` | The command remembers everything it needs, so it can run later. |
| `public void execute() { kitchen.cook(dish); }` | Running the command means asking the kitchen to cook. |
| `public void undo() { kitchen.cancel(dish); }` | Undo asks the kitchen to cancel. |
| `class Waiter` | The **invoker**. It does not know about dishes; it just runs commands. |
| `Deque<Order> history = new ArrayDeque<>();` | A stack that remembers every order in sequence. |
| `void takeOrder(Order order)` | Accepts *any* command. The waiter's code never changes for new dish types. |
| `order.execute();` | Runs the command. |
| `history.push(order);` | Saves it on top of the stack, for a later undo. |
| `void cancelLastOrder()` | Takes the most recent command off the stack. |
| `Order last = history.pop(); last.undo();` | Last in, first out: the newest order is cancelled first. |
| `waiter.takeOrder(new CookOrder(kitchen, "..."));` | Creates a command object and hands it over. The waiter just says "take this". |
| `waiter.cancelLastOrder();` | Undo the naan order. |

## 8. Real-World Scenarios

1. **Text editor undo/redo** — Typing, deleting, bolding are each commands on a history stack.
2. **Remote control with programmable buttons** — A button is bound to a `TurnOnTvCommand` or `PlayMusicCommand`.
3. **Task queues / job schedulers** — Email sending, report generation, and image resizing are queued as command objects and run by workers.
4. **Transactions and database rollback logs** — Each change is recorded so it can be rolled back.
5. **Smart-home** — A "Good Night" macro runs `LightsOffCommand`, `ACOffCommand`, `LockDoorCommand` in order.
6. **Game input** — The "Jump" key is bound to a `JumpCommand`; players can rebind keys because the key is just mapped to a command.
7. **Runnable / Callable in Java** — `Runnable` is a command object passed to `ExecutorService.submit()`.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Undo, redo and logging become easy | One class per action may create many small classes |
| Decouples invoker from receiver | Indirection makes flow harder to follow |
| Commands can be queued, scheduled, or sent over a network | Memory use when storing long histories |
| Easy to combine commands into macros | |

## 10. Key Notes (Book Style)

- **Four roles:** Command (interface), ConcreteCommand, Invoker (waiter), Receiver (chef). The client creates the command and connects it to the receiver.
- **Command as an object** is the key idea. You can store a method call as data.
- **Undo needs state:** The command must remember the old value if it cannot be reversed by itself (for example, the old text before a delete).
- **Command vs Strategy:** Strategy chooses *how* to do one thing. Command packages a *request* to do something.
- **Command vs Chain of Responsibility:** Command is the request object; the chain decides who handles it.
- **Modern Java:** Lambdas can replace simple commands. `Runnable r = () -> kitchen.cook("Dal");`. Use a full class when you need undo.
- **Java examples:** `Runnable`, `Callable`, `javax.swing.Action`, `java.util.concurrent` tasks.

## 11. Common Interview Questions

1. *What is the Command pattern?* — Turning a request into an object with `execute()` (and often `undo()`).
2. *What are the four roles?* — Command, ConcreteCommand, Invoker, Receiver.
3. *How do you implement undo?* — Store the command in a history stack and call `undo()` on the last one.
4. *Command vs Strategy?* — Command = a request as an object; Strategy = interchangeable algorithms.

## 12. Quick Summary

> **Turn the action into a paper slip. Slips can be queued, logged, and cancelled.**
> Think: *"The waiter writes the order; the chef cooks; the slip can be torn up."*
