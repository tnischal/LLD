# Method Overloading

> "A coffee shop 'order' button works with 'one coffee', 'coffee with milk', or 'coffee with milk and sugar'. Same name, different number of details, and the shop figures out which one you meant."

**Concept:** Compile-time polymorphism
**Difficulty:** Easy

---

## 1. Definition

**Method overloading** means writing **two or more methods in the same class with the same name**, but with **different parameters** (different number, type or order of parameters).

Java decides which version to call **at compile time**, by looking at the arguments you pass.

In short: **same name, different parameter list.**

Note: changing only the **return type** is NOT overloading. It is a compile error.

## 2. Real-World Example (Funny but true)

**The Chai Order at a Tapri.**

You can order chai at a roadside tapri in many ways:
- `order()` — "One chai" (default: normal milk, normal sugar).
- `order("ginger")` — "Ginger chai".
- `order("ginger", 2)` — "Ginger chai, 2 cups".
- `order(2, "extra sugar")` — "2 cups, extra sugar" (the order of details matters here too).

The shopkeeper hears the words and the numbers and knows which order you mean. He does not need four different names like `orderPlainChai()`, `orderGingerChai()`, etc.

| Real life | Code |
|---|---|
| "One chai" | `order()` |
| "Ginger chai" | `order(String)` |
| "2 ginger chai" | `order(String, int)` |
| Shopkeeper matches your words | Compiler matches the arguments |

## 3. When to Use It

- Several ways of doing the same thing, with different inputs.
- Convenience: giving defaults so callers do not need to fill every parameter.
- Familiar names: `println(int)`, `println(String)`, `println(double)`.

## 4. When NOT to Use It

- When the overloads do completely different things. Give them different names instead.
- When there are so many overloads that the call is confusing. Use a builder (see [Builder](DesignPatterns/CreationalDesignPattern/Builder.md)).
- When overloads with `null` or numeric conversions cause ambiguity.

## 5. Java Code

```java
class ChaiTapri {

    // Overload 1: no details, default chai
    void order() {
        System.out.println("One normal chai");
    }

    // Overload 2: one detail (String)
    void order(String flavour) {
        System.out.println("One " + flavour + " chai");
    }

    // Overload 3: two details (String, int)
    void order(String flavour, int cups) {
        System.out.println(cups + " " + flavour + " chai");
    }

    // Overload 4: same types as 3 but in different order
    void order(int cups, String flavour) {
        System.out.println(cups + " cups, " + flavour + " chai (order swapped)");
    }
}

public class Main {
    public static void main(String[] args) {
        ChaiTapri tapri = new ChaiTapri();

        tapri.order();
        tapri.order("ginger");
        tapri.order("ginger", 2);
        tapri.order(3, "masala");
    }
}
```

**Output:**
```
One normal chai
One ginger chai
2 ginger chai
3 cups, masala chai (order swapped)
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class ChaiTapri {` | One class holds all four versions. |
| `void order() { ... }` | First version: no parameters. |
| `void order(String flavour) { ... }` | Second version: one parameter. Same name, different parameter list. |
| `void order(String flavour, int cups) { ... }` | Third version: two parameters, of types String then int. |
| `void order(int cups, String flavour) { ... }` | Fourth version: same two types, but in reverse order. Java treats it as different because the order differs. |
| `tapri.order();` | No arguments, so Java picks version 1. |
| `tapri.order("ginger");` | One String argument, so version 2. |
| `tapri.order("ginger", 2);` | String then int, so version 3. |
| `tapri.order(3, "masala");` | int then String, so version 4. |

## 7. Real-World Scenarios

1. **`System.out.println`** — has overloads for `int`, `double`, `String`, `char[]` and others.
2. **Calculator** — `add(int, int)`, `add(double, double)`, `add(int, int, int)`.
3. **Search API** — `search(query)`, `search(query, page)`, `search(query, page, pageSize)`.
4. **Logger** — `log(message)` and `log(message, exception)`.
5. **Date creation** — `LocalDate.of(year, month, day)` and other overloads with different inputs.
6. **Drawing a shape** — `draw(x, y)` and `draw(x, y, colour)`.
7. **Money transfer** — `transfer(amount)` and `transfer(amount, note)`.

## 8. Key Notes (Book Style)

- **Rules for overloading:**
  - Must differ in number of parameters, or types of parameters, or their order.
  - Return type alone is NOT enough.
  - Parameter names alone are NOT enough.
- **Compile-time decision:** Java selects the method based on the **declared** type of the arguments, not the value. Example: `Object o = "hi"; print(o);` calls the `print(Object)` version even if the object is a String.
- **Widening:** If no exact match exists, Java widens types: `int` → `long` → `float` → `double`.
- **Varargs:** `order(String... flavours)` is one method that takes any number of Strings.
- **Overloading vs overriding:** Overloading is same class, different parameters. Overriding is subclass, same signature (see [MethodOverriding](MethodOverriding.md)).

## 9. Common Interview Questions

1. *What is method overloading?* — Same method name in one class with different parameter lists.
2. *Can you overload by return type?* — No, that causes a compile error.
3. *Is overloading compile-time or runtime?* — Compile-time (static) polymorphism.
4. *Can a static method be overloaded?* — Yes.

## 10. Quick Summary

> **Same name, different inputs. Java matches your inputs to the right version at compile time.**
> Think: *"Chai, ginger chai, 2 ginger chai — the same order button, different details."*
