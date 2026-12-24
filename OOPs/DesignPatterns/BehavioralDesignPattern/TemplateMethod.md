# Template Method Design Pattern

> "Making Maggi: boil water, add Maggi, add masala, serve. Every cook follows the same recipe, but Mom adds extra veggies and your hostel friend adds ketchup and regret."

**Type:** Behavioral
**Difficulty:** Easy to Medium

---

## 1. Definition

**Template Method** defines the **skeleton of an algorithm** in a base class, as a fixed sequence of steps. Some steps are implemented in the base class, and some are left as **abstract steps** that subclasses fill in. The overall order never changes.

In short: **the recipe is fixed, the ingredients for some steps are customisable.**

## 2. Real-World Example (Funny but true)

**Making Maggi at Hostel vs Home.**

Every Maggi recipe has the same order:
1. Boil water.
2. Add noodles and cook for 2 minutes.
3. Add the tastemaker masala.
4. Serve in a bowl (or the packet, if you are in hostel).

Now different cooks fill in the steps differently:
- **Mom** adds carrots, peas, and cooks it properly.
- **Hostel Rahul** adds extra chilli and ketchup, serves it in the packet.

Nobody changes the order of the steps. Only the **custom steps** change. That is Template Method.

| Real life | Code |
|---|---|
| Fixed order: boil → noodles → masala → serve | `makeMaggi()` template method (final) |
| Mom's veggies, Rahul's ketchup | Abstract `addExtras()` implemented by subclasses |
| Hostel packet-serving | Overridden `serve()` |
| The recipe card | The base class |

## 3. When to Use It

- Several classes share the **same overall process**, but differ in some steps.
- You want to avoid **code duplication** in similar algorithms.
- You want to control **which parts subclasses can change** (the rest stays fixed).
- Examples: data import, report generation, game turns, build pipelines, unit test lifecycle.

## 4. When NOT to Use It

- When the steps are completely different. Forcing a shared skeleton makes no sense.
- When too many steps are overridable, the base class loses control.
- When you need to swap the whole algorithm at runtime. Use [Strategy](Strategy.md).

## 5. Structure

```
   AbstractClass
   + templateMethod()  [final]   --> step1(); step2(); step3(); step4();
   # step1()          [concrete]  (same for all)
   # step2()          [abstract]  (subclass must implement)
   # step3()          [hook]      (optional override)
           ^
           |
   ConcreteClassA / ConcreteClassB  (implement step2, optionally step3)
```

## 6. Java Code

```java
// Abstract class: the recipe with a fixed order of steps
abstract class Maggi {

    // Template method: final so subclasses cannot change the order
    public final void makeMaggi() {
        boilWater();
        addNoodles();
        addMasala();
        addExtras();          // customisable step
        serve();              // hook with default behaviour
    }

    // Steps that are the same for everyone
    private void boilWater() {
        System.out.println("1. Boiling water");
    }

    private void addNoodles() {
        System.out.println("2. Adding noodles, cooking for 2 minutes");
    }

    private void addMasala() {
        System.out.println("3. Adding tastemaker masala");
    }

    // Steps that subclasses must implement
    protected abstract void addExtras();

    // Hook: subclasses MAY override, but do not have to
    protected void serve() {
        System.out.println("5. Serving in a bowl");
    }
}

class MomsMaggi extends Maggi {
    protected void addExtras() {
        System.out.println("4. Adding carrots and peas, Mom's special touch");
    }
}

class HostelMaggi extends Maggi {
    protected void addExtras() {
        System.out.println("4. Adding extra chilli and ketchup");
    }

    @Override
    protected void serve() {
        System.out.println("5. Serving in the packet, no bowl was harmed");
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println("--- Mom's kitchen ---");
        new MomsMaggi().makeMaggi();

        System.out.println("\n--- Hostel room ---");
        new HostelMaggi().makeMaggi();
    }
}
```

**Output:**
```
--- Mom's kitchen ---
1. Boiling water
2. Adding noodles, cooking for 2 minutes
3. Adding tastemaker masala
4. Adding carrots and peas, Mom's special touch
5. Serving in a bowl

--- Hostel room ---
1. Boiling water
2. Adding noodles, cooking for 2 minutes
3. Adding tastemaker masala
4. Adding extra chilli and ketchup
5. Serving in the packet, no bowl was harmed
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `abstract class Maggi` | The **abstract class** holds the recipe. You cannot make "a Maggi" directly — you must make a specific kind. |
| `public final void makeMaggi()` | **The template method.** `final` means subclasses cannot change the order of steps. |
| `boilWater(); addNoodles(); addMasala(); addExtras(); serve();` | The fixed sequence. This is the skeleton. |
| `private void boilWater()` | A step that is the same for all cooks. Private, because subclasses should not change it. |
| `protected abstract void addExtras();` | A **required custom step**. Any subclass must provide it, or Java will not compile. |
| `protected void serve()` | A **hook**: it has a default version. Subclasses can override it if they want, but are not forced to. |
| `class MomsMaggi extends Maggi` | Implements the required step with Mom's veggies. |
| `protected void addExtras() { ... }` | Mom's custom version of the step. |
| `class HostelMaggi extends Maggi` | Hostel version. It also overrides the optional hook. |
| `@Override protected void serve()` | Replaces the default serving step with the packet version. |
| `new MomsMaggi().makeMaggi();` | Creates Mom's Maggi object and runs the template. The steps run in the fixed order. |
| `new HostelMaggi().makeMaggi();` | Same template, different custom steps. The order is still identical. |

## 8. Real-World Scenarios

1. **Data import** — `CsvImporter` and `ExcelImporter` both do: open file → read rows → validate → save. Only "read rows" differs.
2. **Report generation** — `PdfReport` and `HtmlReport` share header, body, footer order; only the rendering step changes.
3. **Unit tests (JUnit)** — `@BeforeEach`, test, `@AfterEach` is a template; you fill in the test step.
4. **Game turn** — Every player's turn is: start turn → choose action (custom) → end turn. Robot and human players override only the action.
5. **Build tools** — Maven/Gradle lifecycle: compile → test → package → deploy. Plugins plug into the steps.
6. **Coffee and tea making** — Boil water, brew (custom), pour, add condiments (custom).
7. **Java `HttpServlet`** — `service()` is a template method that calls `doGet()` or `doPost()`, which you override.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Removes duplicated code across similar algorithms | Uses inheritance, which is less flexible than composition |
| Controls the order of steps | Subclasses may break the flow if hooks are misused |
| Easy to add new variants by subclassing | Hard to understand when there are many overridable steps |
| Common steps are maintained in one place | Limited to one level of inheritance in Java |

## 10. Key Notes (Book Style)

- **Three kinds of steps:**
  - *Concrete (fixed)* — same for everyone, usually `private` or `final`.
  - *Abstract (required)* — subclasses must implement.
  - *Hook (optional)* — default behaviour, subclasses may override.
- **Mark the template method `final`** so the order cannot be broken.
- **Hollywood Principle:** "Don't call us, we'll call you." The base class calls the subclass methods, not the other way round.
- **Template Method vs Strategy:** Template Method uses inheritance and changes some steps. Strategy uses composition and swaps the whole algorithm.
- **Template Method vs Factory Method:** Factory Method is a special case of Template Method where the step being customised is object creation.
- **Java examples:** `HttpServlet.service()`, `AbstractList`, `java.io.InputStream.read(byte[])` built on `read()`.

## 11. Common Interview Questions

1. *What is Template Method?* — A base class defines the fixed steps of an algorithm; subclasses customise some steps.
2. *Why make the template method final?* — To stop subclasses from changing the algorithm's order.
3. *What is a hook method?* — An optional step with a default implementation that subclasses may override.
4. *Template Method vs Strategy?* — Template uses inheritance for some steps; Strategy swaps the whole algorithm using composition.

## 12. Quick Summary

> **Fixed recipe. Custom ingredients. The order never changes.**
> Think: *"Mom's Maggi and hostel Maggi follow the same recipe, with different masala."*
