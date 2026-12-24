# Factory Method Design Pattern

> "Tell me what you want to eat, and I'll let the right kitchen cook it. You don't need to know where the pizza dough is made."

**Type:** Creational
**Difficulty:** Easy to Medium

---

## 1. Definition

**Factory Method** defines a method for **creating objects**, but lets **subclasses decide which exact class** to create. The code that *uses* the object only talks to a common interface, so it never has to write `new SomeSpecificClass()`.

In short: **the creator says "I need a product" — the subclass says "here is which one".**

## 2. Real-World Example (Funny but true)

**The Pizza Shop Counter.**

You walk into a pizza shop and say, "One pizza, please." You do not walk into the kitchen and shout, "Roll the dough, add mozzarella, put it in the oven!" The counter (the factory) knows how to make pizzas. You get a pizza, and you don't care whether it was a Margherita or a Farmhouse.

- Customer = the code that **uses** the product.
- Counter = the **factory method**.
- Margherita / Farmhouse = the **concrete products**.
- Everything you eat is a `Pizza`, so you can just say "eat it".

If tomorrow the shop adds a Paneer Tikka pizza, the customer's behaviour doesn't change at all.

## 3. When to Use It

- You know **that** you need an object, but **which kind** depends on input, configuration or the situation.
- You want to add new product types **without changing** the code that uses them (Open/Closed Principle).
- A class cannot predict the type of objects it must create.

## 4. When NOT to Use It

- When there is only one product type and it will never change. A plain `new` is simpler.
- When a simple `switch` or static factory method does the job. Do not write five classes just to avoid one `if`.

## 5. Structure

```
   <<interface>>                       <<abstract>>
      Product   <----------------------  Creator
        ^                                 | factoryMethod() : Product
        |                                 | someOperation()  -> calls factoryMethod()
  +-----+-----+                           ^
  |           |                           |
ConcreteA   ConcreteB   <-----------  ConcreteCreatorA / ConcreteCreatorB
                                      (each returns its own product)
```

## 6. Java Code

```java
interface Pizza {
    void prepare();
    String name();
}

class Margherita implements Pizza {
    public void prepare() { System.out.println("Spreading tomato, adding mozzarella and basil"); }
    public String name() { return "Margherita"; }
}

class Farmhouse implements Pizza {
    public void prepare() { System.out.println("Adding capsicum, onion, corn and mushrooms"); }
    public String name() { return "Farmhouse"; }
}

abstract class PizzaShop {
    protected abstract Pizza createPizza(String type);

    public void orderPizza(String type) {
        Pizza pizza = createPizza(type);
        System.out.println("Preparing " + pizza.name() + "...");
        pizza.prepare();
        System.out.println(pizza.name() + " is ready. Enjoy!\n");
    }
}

class DelhiPizzaShop extends PizzaShop {
    protected Pizza createPizza(String type) {
        if (type.equals("margherita")) return new Margherita();
        if (type.equals("farmhouse")) return new Farmhouse();
        throw new IllegalArgumentException("Delhi shop does not make " + type);
    }
}

public class Main {
    public static void main(String[] args) {
        PizzaShop shop = new DelhiPizzaShop();
        shop.orderPizza("margherita");
        shop.orderPizza("farmhouse");
    }
}
```

**Output:**
```
Preparing Margherita...
Spreading tomato, adding mozzarella and basil
Margherita is ready. Enjoy!

Preparing Farmhouse...
Adding capsicum, onion, corn and mushrooms
Farmhouse is ready. Enjoy!
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Pizza { ... }` | The common contract. Every pizza must be able to `prepare()` itself and tell its `name()`. |
| `class Margherita implements Pizza` | One concrete product. It promises to follow the `Pizza` rules. |
| `public void prepare() { ... }` | The actual cooking steps for this pizza. |
| `abstract class PizzaShop` | The **creator**. It is abstract because it does not know which pizza to make; that is decided later. |
| `protected abstract Pizza createPizza(String type);` | **The factory method.** It has no body. Subclasses must fill it in and decide which object to return. |
| `public void orderPizza(String type) {` | The business logic. It works for *any* kind of shop. |
| `Pizza pizza = createPizza(type);` | Asks the factory method for a pizza. The caller has no idea which class it got — it only sees `Pizza`. |
| `pizza.prepare();` | Polymorphism at work: Java calls the correct `prepare()` for whatever object came back. |
| `class DelhiPizzaShop extends PizzaShop` | A concrete creator. It decides what "Delhi style" means. |
| `if (type.equals("margherita")) return new Margherita();` | Chooses the product. Here is where the `new` happens — and only here. |
| `throw new IllegalArgumentException(...)` | If the shop does not sell that pizza, we say so clearly instead of returning `null`. |
| `PizzaShop shop = new DelhiPizzaShop();` | In `main`, we pick the shop. Everything after this just uses the `PizzaShop` type. |
| `shop.orderPizza("margherita");` | The whole flow runs: create → prepare → serve. |

## 8. Real-World Scenarios

1. **Notification sender** — `NotificationFactory` creates an `EmailNotification`, `SmsNotification` or `PushNotification`. The app just calls `send()`.
2. **Payment gateway** — Checkout asks for a `PaymentProcessor`; a factory returns `UpiProcessor`, `CardProcessor` or `WalletProcessor` depending on what the user selected.
3. **Document export** — A report can be exported as PDF, Excel or CSV. A factory creates the right `Exporter`.
4. **Game enemies** — A level spawner creates `Zombie`, `Skeleton` or `Dragon` objects based on the level number.
5. **Database drivers** — JDBC: `DriverManager.getConnection(url)` returns a MySQL or PostgreSQL connection object, but your code only deals with `Connection`.
6. **Logging frameworks** — `LoggerFactory.getLogger(MyClass.class)` returns a logger implementation (Logback, Log4j) that you never name directly.
7. **Vehicle booking app** — A ride request creates an `Auto`, `Bike` or `Cab` object depending on the rider's choice.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Client code is decoupled from concrete classes | Many small classes can appear (more files to manage) |
| Easy to add new products (Open/Closed Principle) | Can be overkill for simple cases |
| Single place to decide object creation | Needs subclassing, which can get deep |
| Makes testing easier — you can inject a fake product | |

## 10. Key Notes (Book Style)

- **Factory Method vs Simple Factory:** A *simple factory* is just a method with an `if/switch` that returns objects (it is not a GoF pattern). A *Factory Method* uses **inheritance**: each subclass overrides the method to create its own product.
- **Creator vs Product:** The *creator* contains the business logic that **uses** products. The *product* is the object being made.
- **Parameterized factory method** — The method takes a string or enum (as in the example). Easier to use, but the `if` chain grows.
- **Template method link** — `orderPizza()` is a template: the steps are fixed, only `createPizza()` changes. Factory Method is often a special case of Template Method.
- **Principle:** "Program to an interface, not an implementation" (Gang of Four).
- **Java example:** `Calendar.getInstance()`, `NumberFormat.getInstance()`, and `Collection.iterator()` are all factory methods.

## 11. Common Interview Questions

1. *What is the difference between Factory and Factory Method?* — Factory Method uses inheritance; a factory class/method simply returns objects.
2. *How does Factory Method follow Open/Closed?* — To add a new product, add a new class and a new subclass. No existing code changes.
3. *Can the factory method be static?* — A static method is a *static factory*, which is a different thing. A real Factory Method is an overridable instance method.
4. *Why return an interface type?* — So the caller depends only on the contract, not on the concrete product.

## 12. Quick Summary

> **The creator asks for a product. The subclass decides which one. The caller only sees the common interface.**
> Think: *"One pizza, please — I don't care which kitchen."*
