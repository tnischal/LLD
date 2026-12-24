# Abstract Factory Design Pattern

> "A Ferrari showroom doesn't sell you a Ferrari engine with a Maruti steering wheel. Every part in the showroom matches."

**Type:** Creational
**Difficulty:** Medium

---

## 1. Definition

**Abstract Factory** provides an interface for creating **families of related objects** without naming their exact classes. Every object you get from one factory belongs to the **same family** (the same theme or brand), so the parts always match.

In short: **a factory of factories' products — one factory per family, and all products in a family fit together.**

## 2. Real-World Example (Funny but true)

**The Furniture Showroom: "Modern" vs "Victorian" theme.**

You are buying furniture for a house. The showroom has two themes:

- **Modern theme:** modern chair, modern sofa, modern coffee table.
- **Victorian theme:** Victorian chair, Victorian sofa, Victorian coffee table.

You choose "Modern" once. After that, the salesperson gives you only modern items. You will never end up with a Victorian sofa and a modern chair in the same living room — that would look like a crime scene.

- The **theme** you pick = the **concrete factory** (`ModernFurnitureFactory`).
- Each item = a **product** (`Chair`, `Sofa`, `CoffeeTable`).
- All products from one factory = a **family**.

## 3. When to Use It

- Your system has **several related objects** that must be used **together** (UI widgets for one OS, database objects for one vendor, themes).
- You want to **switch an entire family** in one place (for example, Windows to Mac, or light theme to dark theme).
- You want to hide concrete classes from the client.

## 4. When NOT to Use It

- When you only have one product type. Use [Factory Method](FactoryMethod.md) instead.
- When adding a new *product type* to every family is frequent. Each new product means changing every factory interface and class — painful.

## 5. Structure

```
  AbstractFactory (interface)             AbstractProduct A      AbstractProduct B
  + createA() : ProductA                  (Chair)                (Sofa)
  + createB() : ProductB                       ^                      ^
        ^                                      |                      |
   +----+----------------+              +------+-------+       +------+-------+
   |                     |              |              |       |              |
ModernFactory        VictorianFactory  ModernChair  VictorianChair  ModernSofa  VictorianSofa
(creates Modern*)    (creates Victorian*)
```

## 6. Java Code

```java
interface Chair { void sit(); }
interface Sofa  { void relax(); }

class ModernChair implements Chair {
    public void sit() { System.out.println("Sitting on a sleek steel-and-leather chair"); }
}
class VictorianChair implements Chair {
    public void sit() { System.out.println("Sitting on a carved wooden chair with velvet cushion"); }
}
class ModernSofa implements Sofa {
    public void relax() { System.out.println("Relaxing on a minimal grey sofa"); }
}
class VictorianSofa implements Sofa {
    public void relax() { System.out.println("Relaxing on a tufted, golden-trim sofa"); }
}

interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}

class ModernFurnitureFactory implements FurnitureFactory {
    public Chair createChair() { return new ModernChair(); }
    public Sofa createSofa()   { return new ModernSofa(); }
}

class VictorianFurnitureFactory implements FurnitureFactory {
    public Chair createChair() { return new VictorianChair(); }
    public Sofa createSofa()   { return new VictorianSofa(); }
}

public class Main {
    static void decorateRoom(FurnitureFactory factory) {
        Chair chair = factory.createChair();
        Sofa sofa = factory.createSofa();
        chair.sit();
        sofa.relax();
    }

    public static void main(String[] args) {
        String theme = "modern";

        FurnitureFactory factory = theme.equals("modern")
                ? new ModernFurnitureFactory()
                : new VictorianFurnitureFactory();

        decorateRoom(factory);
    }
}
```

**Output:**
```
Sitting on a sleek steel-and-leather chair
Relaxing on a minimal grey sofa
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Chair { void sit(); }` | The first **product family member** contract. Every chair must be able to `sit()`. |
| `interface Sofa { void relax(); }` | The second product contract. Every sofa must be able to `relax()`. |
| `class ModernChair implements Chair` | One concrete product in the Modern family. |
| `class VictorianChair implements Chair` | The matching product in the Victorian family. Same contract, different look. |
| `interface FurnitureFactory { ... }` | **The abstract factory.** It lists *everything* a family must provide: a chair and a sofa. |
| `class ModernFurnitureFactory implements FurnitureFactory` | One concrete factory. It promises to make *only* Modern items. |
| `public Chair createChair() { return new ModernChair(); }` | Creates a Modern chair. The return type is the interface, so the caller never sees `ModernChair`. |
| `static void decorateRoom(FurnitureFactory factory)` | The client code. It only knows the factory interface, not any theme. |
| `Chair chair = factory.createChair();` | Asks the factory for a chair. The factory guarantees it matches the sofa it will also make. |
| `chair.sit(); sofa.relax();` | Uses the products through their interfaces (polymorphism). |
| `String theme = "modern";` | The one decision point — the user's choice. |
| `theme.equals("modern") ? new ModernFurnitureFactory() : new VictorianFurnitureFactory();` | A ternary operator picks the whole family in one line. After this, everything is consistent. |
| `decorateRoom(factory);` | The same client code works for **any** theme. Changing the theme needs zero changes here. |

## 8. Real-World Scenarios

1. **Cross-platform UI toolkit** — A `WidgetFactory` creates `WindowsButton` + `WindowsCheckbox` on Windows, or `MacButton` + `MacCheckbox` on a Mac. A button never shows up with a Mac look inside a Windows window.
2. **Light and Dark theme** — `ThemeFactory` gives `LightButton`, `LightText`, `LightBackground`, or the dark versions.
3. **Database vendor family** — One factory creates `MySqlConnection`, `MySqlCommand`, `MySqlTransaction`. Switching to PostgreSQL swaps the whole family.
4. **Game level themes** — `ForestThemeFactory` creates trees, enemies and music for a forest; `DesertThemeFactory` creates cacti, scorpions and desert music.
5. **Car manufacturer parts** — A `ToyotaPartsFactory` makes engine, brakes and tyres that are certified to work together.
6. **Cloud providers** — An `AwsFactory` creates `S3Storage`, `SqsQueue`, `LambdaRunner`; `AzureFactory` creates the Azure equivalents.
7. **Restaurant combos** — A `VegThaliFactory` gives veg curry, veg rice and veg roti; a `NonVegFactory` gives the non-veg versions. You never mix chicken curry with a veg thali by accident.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Guarantees products in a family match | Adding a *new product type* means changing every factory |
| Client code is independent of concrete classes | Many interfaces and classes to write |
| Swapping a whole family is one line | Can feel heavy for small projects |
| Follows Single Responsibility and Open/Closed | |

## 10. Key Notes (Book Style)

- **Abstract Factory vs Factory Method:**
  - *Factory Method* creates **one** product and uses inheritance.
  - *Abstract Factory* creates a **family** of products and uses **composition** (an object that holds factories).
- **Each factory is usually a Singleton or created once** at startup, because one theme is used for the whole app.
- **Each family's products are created with the same factory**, which is what keeps them compatible.
- **Dependency Inversion:** The client depends on `FurnitureFactory` and `Chair`, never on `ModernChair`.
- **Real Java examples:** `javax.xml.parsers.DocumentBuilderFactory`, JDBC's `Connection` → `Statement` family, and Swing's `UIManager` look-and-feel system.
- **Tip:** Think of "families" as a rule — "if I pick one, I get the matching pieces."

## 11. Common Interview Questions

1. *Difference between Factory Method and Abstract Factory?* — Factory Method = one product via inheritance. Abstract Factory = a family of products via composition.
2. *What is the main problem it solves?* — Mismatched products (for example, a Windows button inside a Mac window).
3. *What is the downside?* — Adding a new product type forces changes in all factories (violates Open/Closed for that dimension).
4. *Can Abstract Factory use Factory Method internally?* — Yes. Each concrete factory's `createX()` methods are often factory methods.

## 12. Quick Summary

> **One factory = one family. Every product from that factory matches.**
> Think: *"Pick the theme once, and the whole room matches."*
