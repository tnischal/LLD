# Decorator Design Pattern

> "Plain dosa → add cheese → add extra butter → add chilli chutney. The dosa is still a dosa, it just costs a bit more and tastes a lot better."

**Type:** Structural
**Difficulty:** Easy to Medium

---

## 1. Definition

**Decorator** adds new behaviour to an object **dynamically** by wrapping it in another object that has the **same interface**. You can stack many wrappers, and each one adds its own feature.

In short: **wrap an object to add features, without changing its class.**

## 2. Real-World Example (Funny but true)

**The Dosa Stall.**

Ramu sells a plain dosa for ₹40. Customers can customise it:
- Add cheese (+₹20)
- Add extra butter (+₹10)
- Add chilli chutney (+₹5)

Ramu does not create a separate recipe class for "Plain Dosa with cheese and butter and chutney" — that would be `2^3 = 8` classes for just 3 toppings, and 20 toppings would need over a million classes!

Instead, every topping is a **wrapper** around the dosa. Each wrapper says: "I am a dosa too (same interface), *plus* my extra thing."

| Real life | Code |
|---|---|
| The plain dosa | `Dosa` (base component) |
| Cheese / butter / chutney | Decorators (`CheeseDecorator`, ...) |
| Stacking toppings | Wrapping one decorator inside another |
| Total price and description | Each wrapper adds its part and calls the one inside |

## 3. When to Use It

- You need to add features to objects **at runtime**.
- Subclassing would cause a **combinatorial explosion** of classes.
- You want to add or remove responsibilities **independently** of each other.
- Features can be combined in any order.

## 4. When NOT to Use It

- When you only need one or two fixed variations — plain inheritance is simpler.
- When the order of wrapping matters in confusing ways and no one can follow the result.
- When you need to remove a specific wrapper from the middle of the stack. It is hard.

## 5. Structure

```
   Component (interface)  <---------------------------+
   + operation()                                      |
        ^                                             |
        |                                             |
  ConcreteComponent          Decorator (abstract) ----+  has a Component
  operation()                 - wrapped: Component
                                   ^
                                   |
                       ConcreteDecoratorA / B
                       operation() { do extra; wrapped.operation(); }
```

## 6. Java Code

```java
// Component: the base item
interface Dosa {
    String description();
    int price();
}

// Concrete component: plain dosa
class PlainDosa implements Dosa {
    public String description() { return "Plain dosa"; }
    public int price() { return 40; }
}

// Base decorator: wraps any Dosa and forwards calls by default
abstract class DosaDecorator implements Dosa {
    protected final Dosa wrapped;

    protected DosaDecorator(Dosa wrapped) {
        this.wrapped = wrapped;
    }
}

// Concrete decorators: each adds one topping
class Cheese extends DosaDecorator {
    public Cheese(Dosa d) { super(d); }
    public String description() { return wrapped.description() + " + cheese"; }
    public int price() { return wrapped.price() + 20; }
}

class ExtraButter extends DosaDecorator {
    public ExtraButter(Dosa d) { super(d); }
    public String description() { return wrapped.description() + " + extra butter"; }
    public int price() { return wrapped.price() + 10; }
}

class ChilliChutney extends DosaDecorator {
    public ChilliChutney(Dosa d) { super(d); }
    public String description() { return wrapped.description() + " + chilli chutney"; }
    public int price() { return wrapped.price() + 5; }
}

public class Main {
    public static void main(String[] args) {
        Dosa order1 = new PlainDosa();
        System.out.println(order1.description() + " = ₹" + order1.price());

        Dosa order2 = new ChilliChutney(new ExtraButter(new Cheese(new PlainDosa())));
        System.out.println(order2.description() + " = ₹" + order2.price());
    }
}
```

**Output:**
```
Plain dosa = ₹40
Plain dosa + cheese + extra butter + chilli chutney = ₹75
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Dosa { description(); price(); }` | The **Component** interface. Both the plain dosa and every decorated dosa follow it. |
| `class PlainDosa implements Dosa` | The **concrete component** — the base object being decorated. |
| `abstract class DosaDecorator implements Dosa` | The **base decorator**. It also implements `Dosa`, so it can be used anywhere a dosa is expected. |
| `protected final Dosa wrapped;` | The decorator holds the dosa it wraps. This is the "wrapping". |
| `class Cheese extends DosaDecorator` | A concrete decorator that adds cheese. |
| `return wrapped.description() + " + cheese";` | First asks the inner dosa for its description, then adds its own text. |
| `return wrapped.price() + 20;` | Gets the inner price, then adds the cost of cheese. |
| `new ChilliChutney(new ExtraButter(new Cheese(new PlainDosa())))` | Builds the order from the inside out: plain → cheese → butter → chutney. |
| `order2.price()` | Calls the outermost wrapper. It asks the one inside it, which asks the one inside that, and so on, then adds up the prices on the way back. |
| `order1.description()` | Plain dosa has no wrapper, so it just returns its own text. |

## 8. Real-World Scenarios

1. **Java I/O streams** — `new BufferedReader(new InputStreamReader(new FileInputStream("a.txt")))`. Each stream adds a feature: reading, buffering, decoding.
2. **Coffee shop** — Espresso + milk + sugar + caramel. Each add-on wraps the drink and adds its price.
3. **Notification** — A plain `Notification` wrapped in `EncryptedNotification`, then `RetryingNotification`, then `LoggingNotification`.
4. **Pizza toppings in an online order app** — Base pizza + cheese burst + olives + extra sauce.
5. **Car customisation** — Base car + sunroof + alloy wheels + music system.
6. **Text formatting** — A `PlainText` wrapped in `BoldText`, then `ItalicText`, then `UnderlinedText`. Renders as bold, italic and underlined.
7. **Security layers** — A basic `DataService` wrapped in `LoggingService`, then `CachingService`, then `AuthCheckService`.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Add features at runtime, without changing existing classes | Many small wrapper classes can appear |
| Combine features in any order | Hard to debug — the object is a stack of wrappers |
| Avoids subclass explosion | Identity checks (`instanceof`) can fail on wrapped objects |
| Follows Open/Closed Principle and Single Responsibility | Order of wrapping can matter |

## 10. Key Notes (Book Style)

- **Decorator vs Inheritance:** Inheritance adds behaviour at **compile time** and for **all** objects of a class. Decorator adds it at **runtime**, to **one** object.
- **Decorator vs Adapter:** Adapter changes the interface; decorator keeps the same interface.
- **Decorator vs Proxy:** Proxy controls access to an object (often creates or hides it). Decorator adds features to it. Structurally they look similar.
- **Decorator vs Composite:** Composite is a tree of many children. Decorator has exactly **one** wrapped object.
- **The base decorator** is a good habit: it forwards all calls by default, so concrete decorators only override what they change.
- **Java I/O is the classic example** — `FilterInputStream` is the abstract base decorator.

## 11. Common Interview Questions

1. *What is Decorator?* — Adding behaviour to an object by wrapping it with an object of the same interface.
2. *Why not use inheritance?* — It causes a class explosion and cannot combine features at runtime.
3. *Decorator vs Proxy?* — Decorator adds features; Proxy controls access.
4. *Give an example from the JDK.* — `BufferedInputStream`, `DataInputStream` wrapping `FileInputStream`, `Collections.unmodifiableList()`.

## 12. Quick Summary

> **Same interface. One more layer. Each layer adds a little extra.**
> Think: *"Plain dosa, plus cheese, plus butter, plus chutney — still a dosa, just tastier."*
