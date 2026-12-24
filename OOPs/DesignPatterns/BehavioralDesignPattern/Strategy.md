# Strategy Design Pattern

> "Google Maps asks: Car, bike, walk, or public transport? Same destination, four different routes. You pick the strategy, Maps does the rest."

**Type:** Behavioral
**Difficulty:** Easy

---

## 1. Definition

**Strategy** defines a **family of algorithms**, puts each one in its own class, and makes them **interchangeable**. The client picks which algorithm to use at runtime, without changing the code that uses it.

In short: **same job, many ways to do it, swap the way without touching the job.**

## 2. Real-World Example (Funny but true)

**Going to College: Choose Your Transport.**

Your goal is always the same: reach college. Your options:
- **Cycle** — free, slow, your legs hurt, but you feel very healthy.
- **Bus** — cheap, crowded, someone always steps on your foot.
- **Auto** — medium price, medium drama, the driver sings Bollywood songs.
- **Uber** — expensive, comfortable, and the driver cancels twice.

You can change the **strategy** each day based on mood, money or rain. The reason for going to college stays the same. Only the transport changes.

| Real life | Code |
|---|---|
| Goal: reach college | The context (`Commute`) |
| Cycle, bus, auto, Uber | Concrete strategies |
| Choosing today's transport | Passing a strategy to the context |
| "It's raining, take Uber!" | Changing strategy at runtime |

## 3. When to Use It

- You have several ways to do the same task, and the choice depends on input, time, or user preference.
- You want to avoid long `if/else` or `switch` blocks that choose an algorithm.
- You want to test each algorithm separately.
- Examples: sorting, discount calculation, payment methods, compression, route planning.

## 4. When NOT to Use It

- When there is only one algorithm and it never changes.
- When the choice is fixed at compile time and you never need to swap.
- When the strategies are so tiny that a lambda or a single `if` is clearer.

## 5. Structure

```
   Context (Commute)                   Strategy (interface)
   - strategy: Strategy                + travel(from, to)
   + setStrategy(s)                          ^
   + go(from, to)                            |
         |                 +---------+-------+--------+
         +--- uses ------> | Cycle   | Bus   | Auto   | Uber
                           (each implements travel differently)
```

## 6. Java Code

```java
// Strategy: the common interface for all ways to travel
interface TravelStrategy {
    void travel(String from, String to);
}

// Concrete strategies
class CycleStrategy implements TravelStrategy {
    public void travel(String from, String to) {
        System.out.println("Cycling from " + from + " to " + to + ". Legs hurting, healthy vibes.");
    }
}

class BusStrategy implements TravelStrategy {
    public void travel(String from, String to) {
        System.out.println("Bus from " + from + " to " + to + ". Someone stepped on my foot.");
    }
}

class UberStrategy implements TravelStrategy {
    public void travel(String from, String to) {
        System.out.println("Uber from " + from + " to " + to + ". Driver cancelled twice, but we arrived!");
    }
}

// Context: uses whichever strategy is currently set
class Commute {
    private TravelStrategy strategy;

    Commute(TravelStrategy strategy) {
        this.strategy = strategy;
    }

    void setStrategy(TravelStrategy strategy) {
        this.strategy = strategy;
    }

    void goToCollege(String home) {
        strategy.travel(home, "College");
    }
}

public class Main {
    public static void main(String[] args) {
        Commute commute = new Commute(new CycleStrategy());
        commute.goToCollege("Home");          // sunny day

        commute.setStrategy(new BusStrategy());
        commute.goToCollege("Home");          // money is tight

        commute.setStrategy(new UberStrategy());
        commute.goToCollege("Home");          // exam day, must be on time
    }
}
```

**Output:**
```
Cycling from Home to College. Legs hurting, healthy vibes.
Bus from Home to College. Someone stepped on my foot.
Uber from Home to College. Driver cancelled twice, but we arrived!
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface TravelStrategy { void travel(String from, String to); }` | The **strategy interface**: every way of travelling must offer `travel()`. |
| `class CycleStrategy implements TravelStrategy` | One concrete algorithm. |
| `public void travel(String from, String to)` | The specific steps for this algorithm. Different strategies print different things. |
| `class BusStrategy`, `class UberStrategy` | More algorithms, each with its own logic. |
| `class Commute` | The **context**: the object that needs to travel. It does not know how travelling works. |
| `private TravelStrategy strategy;` | The context holds *a* strategy, typed by the interface. |
| `Commute(TravelStrategy strategy)` | You choose the initial strategy when creating the context. |
| `void setStrategy(TravelStrategy strategy)` | Swap the strategy at any time. This is the runtime flexibility. |
| `void goToCollege(String home) { strategy.travel(home, "College"); }` | The context delegates the work to whichever strategy is set. |
| `Commute commute = new Commute(new CycleStrategy());` | Starts with cycling. |
| `commute.goToCollege("Home");` | Calls `CycleStrategy.travel`. |
| `commute.setStrategy(new BusStrategy());` | Swaps in the bus. The `goToCollege` code is exactly the same. |
| `commute.setStrategy(new UberStrategy());` | Swaps again for an important exam day. |

## 8. Real-World Scenarios

1. **Payment checkout** — Pay by UPI, card, net banking, or wallet. Each is a `PaymentStrategy`.
2. **Discounts in an e-commerce site** — Festival discount, loyalty points, first-order coupon, or no discount.
3. **Sorting** — `Collections.sort(list, comparator)` takes a comparator, which is a strategy: sort by name, price, or date.
4. **Compression** — Zip, gzip, or none, chosen per file type.
5. **Route planning** — Google Maps: fastest, shortest, avoid tolls, walking-only.
6. **Shipping cost** — Standard, express, or same-day delivery calculated differently.
7. **Authentication** — Password login, Google sign-in, or OTP; each is a strategy.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Removes `if/else` for choosing algorithms | Clients must know which strategy to pick |
| Each algorithm is isolated and testable | More classes to manage |
| Strategies can be swapped at runtime | Strategies do not share state easily |
| Follows Open/Closed Principle | Overkill when only one algorithm exists |

## 10. Key Notes (Book Style)

- **Strategy vs State:** Both look alike in code. In Strategy, the **client** chooses the algorithm and strategies do not usually switch each other. In State, the **object** moves between states by itself.
- **Strategy vs Template Method:** Strategy swaps the **whole** algorithm (composition). Template Method keeps the skeleton and changes **steps** (inheritance).
- **Lambdas:** Modern Java often uses lambdas for simple strategies: `Comparator<Person> byAge = (a, b) -> a.age - b.age;`.
- **Default strategy:** Give the context a default strategy so it works even if the client forgets to set one.
- **Java examples:** `Comparator`, `java.util.concurrent.RejectedExecutionHandler`, `LayoutManager` in Swing.

## 11. Common Interview Questions

1. *What is the Strategy pattern?* — A family of interchangeable algorithms chosen by the client at runtime.
2. *How is it different from State?* — In Strategy, the client swaps behaviour; in State, the object changes its behaviour as its state changes.
3. *How does Strategy follow Open/Closed?* — Add a new strategy class; the context stays unchanged.
4. *Give a Java example.* — `Comparator` passed to `Collections.sort()`.

## 12. Quick Summary

> **Same goal, many methods. Pick a method, swap it any time.**
> Think: *"Cycle on sunny days, Uber on exam days, the destination never changes."*
