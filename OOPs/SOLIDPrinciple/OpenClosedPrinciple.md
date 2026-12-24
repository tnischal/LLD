# Open/Closed Principle (OCP)

> "A power strip. You don't rewire the wall every time you buy a new gadget. You plug the new gadget into a free socket. The wall stays closed; the system stays open for new gadgets."

**Principle:** O in SOLID
**Difficulty:** Easy to Medium

---

## 1. Definition

**Software entities (classes, modules, methods) should be open for extension, but closed for modification.**

- **Open for extension:** you can add new behaviour.
- **Closed for modification:** you do not have to edit existing, tested code to add it.

In short: **add new code, don't change old code.**

## 2. Real-World Example (Funny but true)

**The Festival Sale at a Shop.**

A shop owner has a billing counter. Every festival he writes a new rule on the counter: "Diwali: 10% off", "Holi: 15% off", "New Year: 20% off". Soon the counter is a mess of if-else rules, and every new festival means cutting open the counter and risking a broken cash drawer.

Smart fix: the counter accepts any **discount card**. Each festival prints a new card with its own rule. The counter never changes; new cards are added.

| Real life | Code |
|---|---|
| Billing counter | Class that calculates the bill (closed) |
| Discount card | Interface `Discount` |
| Diwali card, Holi card | New classes implementing `Discount` (open) |
| Rewriting the counter each festival | Editing existing tested code (what OCP prevents) |

## 3. When to Use It

- You expect new variations often: payment methods, discount types, file formats, notification channels.
- The same `if/else` or `switch` on a "type" keeps growing.
- You want to add features without re-testing old features.

## 4. When NOT to Use It

- For things that never change. Abstraction for no reason adds complexity.
- Do not guess every future change. Start simple, and refactor to OCP when the second or third variation really appears.

## 5. Bad Example (what breaks)

```
double price(double amount, String festival) {
    if (festival.equals("DIWALI")) return amount * 0.90;
    if (festival.equals("HOLI"))   return amount * 0.85;
    // every new festival: edit this method again
}
```

## 6. Java Code (Good Example)

```java
// Closed for modification: this calculator never changes
interface Discount {
    double apply(double amount);
}

class PriceCalculator {
    double finalPrice(double amount, Discount discount) {
        return discount.apply(amount);
    }
}

// Open for extension: each new rule is a new class
class NoDiscount implements Discount {
    public double apply(double amount) { return amount; }
}

class DiwaliDiscount implements Discount {
    public double apply(double amount) { return amount * 0.90; }   // 10% off
}

class HoliDiscount implements Discount {
    public double apply(double amount) { return amount * 0.85; }   // 15% off
}

// Added LATER, without touching any class above
class NewYearDiscount implements Discount {
    public double apply(double amount) { return amount * 0.80; }   // 20% off
}

public class Main {
    public static void main(String[] args) {
        PriceCalculator calculator = new PriceCalculator();
        double bill = 1000;

        System.out.printf("No discount:   %.2f%n", calculator.finalPrice(bill, new NoDiscount()));
        System.out.printf("Diwali:        %.2f%n", calculator.finalPrice(bill, new DiwaliDiscount()));
        System.out.printf("Holi:          %.2f%n", calculator.finalPrice(bill, new HoliDiscount()));
        System.out.printf("New Year:      %.2f%n", calculator.finalPrice(bill, new NewYearDiscount()));
    }
}
```

**Output:**
```
No discount:   1000.00
Diwali:        900.00
Holi:          850.00
New Year:      800.00
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Discount { double apply(double amount); }` | The stable contract. Every discount promises to turn an amount into a new amount. |
| `class PriceCalculator` | Closed for modification. It only knows the `Discount` contract. |
| `double finalPrice(double amount, Discount discount)` | Asks the discount to do its work. It does not check which festival it is. |
| `class NoDiscount implements Discount` | Extension: returns the amount unchanged. |
| `return amount * 0.90;` (in `DiwaliDiscount`) | Extension: 10% off. |
| `class NewYearDiscount implements Discount` | Added later as a brand-new class. No existing class was edited. |
| `System.out.printf("...%.2f%n", ...)` | Prints the number with two decimal places. |
| `calculator.finalPrice(bill, new NewYearDiscount())` | Works immediately, because the calculator already accepts any `Discount`. |

## 8. Real-World Scenarios

1. **Payment methods** — Add `CryptoPayment` by writing one class; checkout code is unchanged.
2. **Export formats** — `Exporter` interface; add `ParquetExporter` later without editing the report code.
3. **Notifications** — Add `WhatsAppNotifier` next to `EmailNotifier` and `SmsNotifier`.
4. **Tax rules** — New country tax class instead of a growing `if (country == ...)` block.
5. **Plugins in an IDE** — New language support is a new plugin, not an edit to the editor.
6. **Shape area** — Add `Hexagon` by implementing `Shape.area()`; the total-area code stays the same.
7. **Authentication** — Add "login with passkey" as a new `AuthMethod` class.

## 9. Key Notes (Book Style)

- **Main tools for OCP:** abstraction (interfaces and abstract classes), polymorphism (see [Polymorphism](../Polymorphism.md)), and the [Strategy](../DesignPatterns/BehavioralDesignPattern/Strategy.md) pattern.
- **Smell:** a `switch` or `if-else` on a type name, repeated in several places, is a sign that OCP is needed.
- **Why it matters:** modifying old code risks breaking tested behaviour. Extending is safer.
- **Not 100% closed:** you cannot be closed to every change. Pick the axis that changes most often and protect that.
- **Templates:** [Template Method](../DesignPatterns/BehavioralDesignPattern/TemplateMethod.md) also lets you extend behaviour without editing the base algorithm.
- **Bertrand Meyer** first defined OCP (1988) using inheritance. Modern Java usually uses interfaces instead.

## 10. Common Interview Questions

1. *What is OCP?* — Classes should be open for extension and closed for modification.
2. *How do you achieve it in Java?* — Interfaces, abstract classes and polymorphism.
3. *What is the sign that OCP is missing?* — Adding a feature means editing an existing `if-else` or `switch` chain.
4. *Does OCP mean never edit code?* — No. It means you should not need to edit stable code to add new behaviour.

## 11. Quick Summary

> **Add new classes, don't rewrite old ones.**
> Think: *"A power strip: plug in a new gadget, don't rewire the wall."*
