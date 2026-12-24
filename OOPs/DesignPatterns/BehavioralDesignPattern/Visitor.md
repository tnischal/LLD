# Visitor Design Pattern

> "A tax officer visits a shop, a house and a car. Same visitor, three different checks. The shop, house and car don't need to know tax rules, they just let the officer in."

**Type:** Behavioral
**Difficulty:** Hard (but very rewarding once it clicks)

---

## 1. Definition

**Visitor** lets you add **new operations** to a group of classes **without changing those classes**. You create a **visitor** object that has one method per element type. Each element has an `accept(visitor)` method that calls the right visitor method for itself (this is called **double dispatch**).

In short: **keep the objects stable, and move the new operations into visitor classes.**

## 2. Real-World Example (Funny but true)

**The Mall Security Guard and the Shops.**

A mall has many shop types: a **Restaurant**, a **Clothing Store**, and a **Mobile Shop**. The government wants to run three different checks:
- **Fire-safety inspection** — checks each shop differently (kitchen for restaurants, exits for clothes shops, battery storage for phone shops).
- **Tax audit** — counts money differently for each shop.
- **Customer-satisfaction survey** — asks different questions for each.

If every shop class had methods for `fireCheck()`, `taxAudit()`, `survey()`, adding a new check (say, "hygiene check") means editing every shop class. Bad idea.

Instead, the mall creates a **visitor** for each check: `FireInspector`, `TaxOfficer`, `SurveyTeam`. Each visitor walks through the shops and asks each shop: "Let me in!" (`accept`). The shop says: "Oh, a fire inspector? Then I'll show you my kitchen." The shop code does not change when new inspectors arrive.

| Real life | Code |
|---|---|
| Shops (restaurant, clothes, mobile) | Elements (`accept` method) |
| Inspectors (fire, tax, survey) | Visitors (one method per shop type) |
| "Let me in!" | `shop.accept(visitor)` |
| The shop says which of its methods to call | Double dispatch |
| New inspector added | New visitor class; shop classes unchanged |

## 3. When to Use It

- You have a **stable** set of classes (element types rarely change) but often need **new operations** on them.
- The operations are **unrelated** to the classes' main job (e.g., export, tax calculation, printing).
- You need to perform different actions depending on the **exact type** of each object in a collection.
- Examples: compilers (AST printing, type checking, code generation), reports on object trees, file system scans.

## 4. When NOT to Use It

- When the element types change often. Every new element type needs a change in every visitor interface.
- When the operations belong naturally inside the element class.
- When the code becomes harder to follow than adding a few methods directly.

## 5. Structure

```
   Visitor (interface)                  Element (interface)
   + visitRestaurant(r)                 + accept(visitor)
   + visitClothing(c)                          ^
   + visitMobile(m)                            |
        ^                        +-------------+-------------+
        |                        |             |             |
   FireInspector           Restaurant       Clothing      Mobile
   TaxOfficer              accept(v) {      accept(v) {   accept(v) {
   SurveyTeam              v.visitRest(this) ...}           ...}
                           }

   Double dispatch:  element.accept(visitor)  -->  visitor.visitX(element)
```

## 6. Java Code

```java
// Visitor interface: one method for each element type
interface ShopVisitor {
    void visit(Restaurant r);
    void visit(ClothingStore c);
    void visit(MobileShop m);
}

// Element interface: every shop can accept a visitor
interface Shop {
    void accept(ShopVisitor visitor);
}

class Restaurant implements Shop {
    public void accept(ShopVisitor visitor) { visitor.visit(this); }
    void cook() { System.out.println("  Kitchen: Cooking chole bhature"); }
}

class ClothingStore implements Shop {
    public void accept(ShopVisitor visitor) { visitor.visit(this); }
    void countStock() { System.out.println("  Clothing: 240 kurtas on the racks"); }
}

class MobileShop implements Shop {
    public void accept(ShopVisitor visitor) { visitor.visit(this); }
    void checkBatteries() { System.out.println("  Mobile: 35 phone batteries stored"); }
}

// New operation #1: fire inspection (added WITHOUT touching the shop classes)
class FireInspector implements ShopVisitor {
    public void visit(Restaurant r) {
        System.out.println("Fire check - Restaurant:");
        r.cook();
        System.out.println("  Gas cylinder: SAFE");
    }
    public void visit(ClothingStore c) {
        System.out.println("Fire check - Clothing store:");
        System.out.println("  Exits are clear: YES");
    }
    public void visit(MobileShop m) {
        System.out.println("Fire check - Mobile shop:");
        m.checkBatteries();
        System.out.println("  Batteries stored in a fireproof box: YES");
    }
}

// New operation #2: tax audit (also added without changing the shops)
class TaxOfficer implements ShopVisitor {
    public void visit(Restaurant r)    { System.out.println("Tax - Restaurant: 18% GST on food"); }
    public void visit(ClothingStore c) { System.out.println("Tax - Clothing: 5% GST on clothes"); }
    public void visit(MobileShop m)    { System.out.println("Tax - Mobile: 18% GST on phones"); }
}

public class Main {
    public static void main(String[] args) {
        Shop[] mall = { new Restaurant(), new ClothingStore(), new MobileShop() };

        ShopVisitor fireInspector = new FireInspector();
        ShopVisitor taxOfficer = new TaxOfficer();

        System.out.println("=== Fire inspection day ===");
        for (Shop shop : mall) {
            shop.accept(fireInspector);
        }

        System.out.println("\n=== Tax audit day ===");
        for (Shop shop : mall) {
            shop.accept(taxOfficer);
        }
    }
}
```

**Output:**
```
=== Fire inspection day ===
Fire check - Restaurant:
  Kitchen: Cooking chole bhature
  Gas cylinder: SAFE
Fire check - Clothing store:
  Exits are clear: YES
Fire check - Mobile shop:
  Mobile: 35 phone batteries stored
  Batteries stored in a fireproof box: YES

=== Tax audit day ===
Tax - Restaurant: 18% GST on food
Tax - Clothing: 5% GST on clothes
Tax - Mobile: 18% GST on phones
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface ShopVisitor { visit(Restaurant); visit(ClothingStore); visit(MobileShop); }` | The **visitor interface**. Overloaded methods: one for each element type. |
| `interface Shop { void accept(ShopVisitor visitor); }` | The **element interface**. Every shop must accept a visitor. |
| `class Restaurant implements Shop` | A concrete element. |
| `public void accept(ShopVisitor visitor) { visitor.visit(this); }` | **The key line.** The shop passes *itself* (`this`, whose type is `Restaurant`) to the visitor. Java now picks the `visit(Restaurant)` overload. This is double dispatch. |
| `void cook()` | The restaurant's own method, used by the fire inspector. |
| `class FireInspector implements ShopVisitor` | A new operation, written in its own class. |
| `public void visit(Restaurant r) { ... r.cook(); ... }` | The fire check logic for restaurants. |
| `public void visit(MobileShop m) { m.checkBatteries(); ... }` | Logic for mobile shops. |
| `class TaxOfficer implements ShopVisitor` | Another new operation. No shop class was edited. |
| `Shop[] mall = { new Restaurant(), ... };` | The mall is a collection of different shop types. |
| `ShopVisitor fireInspector = new FireInspector();` | Creates the visitor for one operation. |
| `for (Shop shop : mall) { shop.accept(fireInspector); }` | Visits every shop. The loop does not care about the type. |
| `shop.accept(taxOfficer);` | Same shops, a completely different operation. |

## 8. Real-World Scenarios

1. **Compiler / interpreter** — An Abstract Syntax Tree has nodes like `IfNode`, `WhileNode`, `AssignNode`. You add "type checker", "optimiser" and "code generator" as visitors.
2. **Document export** — A document has paragraphs, images, tables. `PdfExporter`, `HtmlExporter`, `MarkdownExporter` are visitors.
3. **Shopping cart pricing** — Items are `Book`, `Electronics`, `Food`. `TaxCalculator`, `ShippingCalculator`, `DiscountCalculator` are visitors.
4. **File system scanners** — `File` and `Directory` elements; visitors compute size, search for viruses, or count lines.
5. **Insurance claims** — Claim types (car, home, health) each accept an `Assessor` visitor that calculates payout.
6. **Game engine** — Game objects (Tree, Rock, Enemy) accept a `RenderVisitor` or `CollisionVisitor`.
7. **Java `javax.lang.model`** — Annotation processors walk a program's elements using visitors (`ElementVisitor`, `TypeVisitor`).

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Add new operations without changing element classes | Adding a new element type forces changes in every visitor |
| Related logic for one operation stays together | Elements must expose enough data for visitors |
| Works well for complex object trees | Hard to understand at first (double dispatch) |
| Follows Single Responsibility (each visitor = one job) | Can break encapsulation if visitors need private data |

## 10. Key Notes (Book Style)

- **Double dispatch** is the heart of Visitor. Java normally picks a method by **one** type (the object). Visitor makes Java pick by **two** types: the element (via `accept`) and the visitor (via `visit`).
- **Trade-off:** Visitor makes it **easy to add operations** and **hard to add element types**. Use it when the element types are stable.
- **Visitor vs Strategy:** Strategy swaps one algorithm for one object. Visitor applies different algorithms to **many different types** of objects.
- **Visitor vs Iterator:** Iterator walks a collection; Visitor performs an operation on each element's type. They are often combined.
- **Visitor vs Interpreter:** Interpreter puts evaluation inside each expression. Visitor puts it outside, which is cleaner when you need many operations.
- **Java examples:** `javax.lang.model.element.ElementVisitor`, `java.nio.file.FileVisitor`, and the `SimpleFileVisitor` used with `Files.walkFileTree()`.

## 11. Common Interview Questions

1. *What is the Visitor pattern?* — Adding new operations to a stable set of classes by moving the operations into visitor objects.
2. *What is double dispatch?* — The method called depends on two types: the element's type (via `accept`) and the visitor's type (via `visit`).
3. *What is the main trade-off?* — Easy to add operations; hard to add new element types.
4. *Visitor vs Strategy?* — Strategy changes the algorithm for one object; Visitor applies operations across many types.

## 12. Quick Summary

> **Objects let the visitor in. The visitor knows what to check for each type.**
> Think: *"The fire inspector visits every shop, and each shop shows its own kitchen or exits."*
