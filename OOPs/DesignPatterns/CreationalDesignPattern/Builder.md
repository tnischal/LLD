# Builder Design Pattern

> "Ordering a sandwich at Subway: bread, then sauce, then veggies, then 'no onions please'. You don't shout all 12 options in one breath."

**Type:** Creational
**Difficulty:** Easy to Medium

---

## 1. Definition

**Builder** separates the **construction** of a complex object from its **representation**, so the same building steps can produce different results. It builds the object **step by step**, and you call `build()` at the end to get the finished product.

In short: **when a constructor needs too many parameters, build the object piece by piece instead.**

## 2. Real-World Example (Funny but true)

**The Subway / Sandwich Counter.**

At Subway you say:
1. "Italian bread" (step 1)
2. "Add chicken" (step 2)
3. "Add cheese, no onions" (step 3)
4. "Sauce: chipotle" (step 4)
5. "Wrap it up!" (`build()`)

Each step adds one thing. You can skip the things you don't want. You get a sandwich that is exactly what you asked for. Imagine instead a machine that only takes one giant form with 15 fields, and you must fill all 15 in order — "Bread type? Meat? Cheese? Sauce? Veggies? ..." Most people would make a mistake. That is the problem Builder solves.

| Real life | Code |
|---|---|
| Sandwich order, one step at a time | Builder methods like `addCheese()` |
| "No onions" | Simply skip the `addOnion()` call |
| "Wrap it up!" | `build()` returns the final object |
| Counter staff | The `SandwichBuilder` |

## 3. When to Use It

- A class has **many optional parameters** (a "telescoping constructor" with 6+ arguments is the warning sign).
- Object creation needs **several steps** or validation.
- You want **readable code** — `.withCheese()` is clearer than `new Sandwich("wheat", true, false, null, 3, ...)`.
- You want an **immutable** object that is still easy to create.

## 4. When NOT to Use It

- When the object has only two or three required fields. A normal constructor is simpler.
- When you do not need optional parts or steps.

## 5. Structure

```
  Director (optional)          Builder (interface)
  construct()  ------------->  buildPartA()
                               buildPartB()
                               getResult()
                                    ^
                                    |
                            ConcreteBuilder
                            (keeps the product
                             being assembled)
                                    |
                                    v
                                 Product
```

## 6. Java Code

```java
class Sandwich {
    private final String bread;
    private final boolean cheese;
    private final boolean onion;
    private final String sauce;

    private Sandwich(SandwichBuilder b) {
        this.bread = b.bread;
        this.cheese = b.cheese;
        this.onion = b.onion;
        this.sauce = b.sauce;
    }

    @Override
    public String toString() {
        return "Sandwich[bread=" + bread + ", cheese=" + cheese
                + ", onion=" + onion + ", sauce=" + sauce + "]";
    }

    public static class SandwichBuilder {
        private final String bread;
        private boolean cheese = false;
        private boolean onion = false;
        private String sauce = "none";

        public SandwichBuilder(String bread) {
            if (bread == null || bread.isEmpty()) {
                throw new IllegalArgumentException("Bread is required!");
            }
            this.bread = bread;
        }

        public SandwichBuilder addCheese() {
            this.cheese = true;
            return this;
        }

        public SandwichBuilder addOnion() {
            this.onion = true;
            return this;
        }

        public SandwichBuilder sauce(String sauce) {
            this.sauce = sauce;
            return this;
        }

        public Sandwich build() {
            return new Sandwich(this);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Sandwich s1 = new Sandwich.SandwichBuilder("Italian")
                .addCheese()
                .sauce("chipotle")
                .build();

        Sandwich s2 = new Sandwich.SandwichBuilder("Wheat")
                .addOnion()
                .build();

        System.out.println(s1);
        System.out.println(s2);
    }
}
```

**Output:**
```
Sandwich[bread=Italian, cheese=true, onion=false, sauce=chipotle]
Sandwich[bread=Wheat, cheese=false, onion=true, sauce=none]
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Sandwich { ... }` | The **product**: the finished object we want. |
| `private final String bread;` | Fields are `final`, so once built, the sandwich cannot change (**immutable**). |
| `private Sandwich(SandwichBuilder b)` | The constructor is `private`. Only the builder can create a sandwich. |
| `this.bread = b.bread;` | Copies the values from the builder into the new sandwich. |
| `public static class SandwichBuilder` | A **nested** class. It collects the choices. `static` lets us create it without a `Sandwich` object. |
| `private final String bread;` (builder) | Bread is **required**, so it is `final` and set in the builder's constructor. |
| `private boolean cheese = false;` | Optional fields get **default values**. Skipping them is safe. |
| `public SandwichBuilder(String bread) {` | The required ingredient is passed here. |
| `if (bread == null || bread.isEmpty()) { throw ... }` | **Validation.** A sandwich without bread is rejected early, before we build anything. |
| `public SandwichBuilder addCheese() {` | Each step method sets one option. |
| `this.cheese = true;` | Records the choice. |
| `return this;` | **The magic of fluent builders.** Returning the same builder lets us chain calls like `.addCheese().sauce(...)`. |
| `public Sandwich build() { return new Sandwich(this); }` | The final step. It hands the builder to the private constructor, which copies all the values. |
| `new Sandwich.SandwichBuilder("Italian")` | Starts the order with the required part. |
| `.addCheese().sauce("chipotle").build();` | Adds the optional parts (in any order) and creates the sandwich. |
| `.addOnion().build();` | The second sandwich skips cheese and sauce, so they keep their defaults. |
| `System.out.println(s1);` | Calls our `toString()` to print the sandwich nicely. |

## 8. Real-World Scenarios

1. **HTTP request builder** — `HttpRequest.newBuilder().uri(url).header("Auth", token).timeout(5s).build()` in Java's `java.net.http`.
2. **Pizza with toppings** — Size, crust, cheese, toppings are all optional except the base.
3. **Car configurator** — Choose engine, colour, sunroof, seats. Each choice is a step; `build()` gives the final car.
4. **SQL query builder** — `select("name").from("users").where("age > 18").orderBy("name").build()`.
5. **Email message** — `to`, `cc`, `subject`, `body`, `attachments` — only `to` is mandatory.
6. **Laptop order on an e-commerce site** — RAM, storage, processor, warranty; each is optional, and the final order is built at checkout.
7. **Test data factories** — `aUser().withName("Ravi").withAge(20).build()` makes readable test objects.
8. **Lombok's `@Builder`** — Generates all of the builder code above automatically.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Readable, self-explanatory creation code | More code to write (a second class) |
| Avoids telescoping constructors | Slightly more objects in memory |
| Easy to add optional fields later | Can be overkill for small objects |
| Can validate before creating the product | |
| Makes immutable objects easy | |

## 10. Key Notes (Book Style)

- **Telescoping constructor anti-pattern:** `new Pizza(a, b, c, null, null, true, 3)` — you cannot tell what each value means, and the order is easy to mix up.
- **Fluent interface:** Each setter returns `this` so calls can be chained.
- **Director (optional):** A class that knows the *recipe*, e.g., `SubwayDirector.makeVeggieDelight()`, which calls the builder in the right order. Useful when the same recipe is used often.
- **Builder vs Factory:**
  - *Factory* — creates the object in **one call**, usually with a few parameters.
  - *Builder* — creates the object in **many steps**, with many optional parameters.
- **Immutability:** The product has only `final` fields and no setters. The builder is the only "mutable" part, and it is thrown away after `build()`.
- **Real Java examples:** `StringBuilder` (a different idea but same name), `Stream.Builder`, `HttpRequest.Builder`, `ProcessBuilder`.

## 11. Common Interview Questions

1. *What problem does Builder solve?* — Too many constructor parameters, optional fields, and unreadable object creation.
2. *Why does `build()` often copy values from the builder?* — So the product is immutable and independent of the builder.
3. *Why return `this` from each step?* — To allow method chaining (fluent API).
4. *Builder vs Factory?* — Builder is for step-by-step, many-option creation; Factory is for choosing *which* class to create.

## 12. Quick Summary

> **Add one ingredient at a time. Call `build()` when done.**
> Think: *"Italian bread, cheese, no onions, chipotle — wrap it up!"*
