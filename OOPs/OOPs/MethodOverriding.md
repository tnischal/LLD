# Method Overriding

> "Your grandfather's recipe says 'add salt'. Your version says 'add salt, but also a little lemon'. Same recipe step, your own version replaces his when you cook."

**Concept:** Runtime polymorphism
**Difficulty:** Easy to Medium

---

## 1. Definition

**Method overriding** happens when a **subclass provides its own version** of a method that is already defined in its parent class, with the **same name and same parameters**.

When you call that method on an object, Java runs the version from the **real object's class**, not from the variable's declared type. This is decided **at runtime**.

In short: **child rewrites the parent's method; the real object's version runs.**

## 2. Real-World Example (Funny but true)

**The Family Chai Recipe.**

Your grandfather's chai recipe (the parent) says: "Boil water, add tea, add milk, add sugar, serve."

- **Dad** follows it exactly.
- **You** override the step "add sugar" with "add ginger instead". Everything else stays the same.
- **Your little brother** overrides "serve" with "serve in a steel glass and say it is 'special'".

When someone asks each of them "make chai", the version from their own kitchen runs. Nobody checks the recipe card to decide; the cook decides.

| Real life | Code |
|---|---|
| Grandfather's recipe | Parent method `makeChai()` |
| Your version: ginger instead of sugar | Child overrides `addSugar()` |
| Brother's steel glass | Child overrides `serve()` |
| Cook decides | Runtime dispatch on the real object |

## 3. When to Use It

- A subclass needs a different behaviour for the same action.
- You want a common interface but different results (see [Polymorphism](Polymorphism.md)).
- You want to customise a step while keeping the same method name.

## 4. Rules for Overriding

- Same method name and same parameter list.
- Return type must be the same or a subtype (**covariant return**).
- Access level cannot be more restrictive. `public` in parent → must be `public` in child.
- Cannot override `private`, `static` (that is hiding), or `final` methods.
- Use `@Override` so the compiler checks you are actually overriding.

## 5. Java Code

```java
class Chai {
    void addSugar() {
        System.out.println("Adding 2 spoons of sugar");
    }

    void serve() {
        System.out.println("Serving in a cup");
    }

    void makeChai() {
        System.out.println("Boil water, add tea, add milk");
        addSugar();
        serve();
    }
}

class GingerChai extends Chai {
    @Override
    void addSugar() {
        System.out.println("Adding fresh ginger instead of sugar");
    }
}

class StreetChai extends Chai {
    @Override
    void serve() {
        System.out.println("Serving in a steel glass, very special");
    }
}

public class Main {
    public static void main(String[] args) {
        Chai family = new Chai();
        Chai ginger = new GingerChai();
        Chai street = new StreetChai();

        System.out.println("-- Family chai --");
        family.makeChai();

        System.out.println("-- Ginger chai --");
        ginger.makeChai();     // makeChai is inherited, but addSugar is overridden

        System.out.println("-- Street chai --");
        street.makeChai();     // serve is overridden
    }
}
```

**Output:**
```
-- Family chai --
Boil water, add tea, add milk
Adding 2 spoons of sugar
Serving in a cup
-- Ginger chai --
Boil water, add tea, add milk
Adding fresh ginger instead of sugar
Serving in a cup
-- Street chai --
Boil water, add tea, add milk
Adding 2 spoons of sugar
Serving in a steel glass, very special
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Chai { void addSugar() { ... } }` | The parent's version of the step. |
| `void makeChai() { ... addSugar(); serve(); }` | A fixed recipe that calls the steps by name. It does not know which version will run. |
| `class GingerChai extends Chai` | A child that changes the recipe. |
| `@Override void addSugar()` | Replaces the parent's `addSugar()`. The compiler checks the signature matches. |
| `class StreetChai extends Chai` | Another child; it changes only `serve()`. |
| `Chai ginger = new GingerChai();` | The variable type is `Chai`, but the real object is `GingerChai`. |
| `ginger.makeChai();` | `makeChai()` is not overridden, so the parent's version runs. |
| Inside `makeChai()`, `addSugar();` | Java checks the **real object** (GingerChai) and calls its `addSugar()`. This is the heart of overriding. |
| `street.makeChai();` | `serve()` inside it resolves to StreetChai's version. |

## 7. Real-World Scenarios

1. **Payment processing** — A base `PaymentProcessor.processRefund()` is overridden by `CardRefund` and `WalletRefund`.
2. **Animals** — `Animal.makeSound()` overridden by `Dog`, `Cat`.
3. **Shapes** — `Shape.area()` overridden by `Circle`, `Rectangle`.
4. **Java `toString()`** — Every class inherits `Object.toString()`; you override it to print your own format.
5. **Java `equals()` and `hashCode()`** — Overridden so two different objects can be considered equal by content.
6. **Game AI** — `Enemy.attack()` overridden by `Zombie` (slow bite) and `Archer` (ranged shot).
7. **Android `onCreate()`** — Activities override it to set up their own screen.

## 8. Key Notes (Book Style)

- **Dynamic dispatch:** The JVM looks up the method in the real object's class at runtime.
- **`super.method()`** calls the parent's version from inside the child. Useful for "do what the parent does, plus a bit more".
- **Overriding vs overloading:**
  - *Overriding* — subclass, same signature, runtime.
  - *Overloading* — same class, different parameters, compile-time (see [MethodOverloading](MethodOverloading.md)).
- **Covariant return types:** A subclass may return a more specific type, e.g., `Animal create()` overridden as `Dog create()`.
- **`@Override` is optional** but strongly recommended. It catches typos like `void addSugr()`.
- **Static methods are hidden, not overridden.** The version used depends on the variable's type.

## 9. Common Interview Questions

1. *What is method overriding?* — A subclass redefines a parent method with the same signature.
2. *Can you override a private or static method?* — No. Private methods are not inherited; static methods are hidden, not overridden.
3. *What is `@Override` for?* — Asks the compiler to verify the method really overrides a parent method.
4. *Overloading vs overriding?* — Overloading is compile-time, same class, different parameters. Overriding is runtime, subclass, same signature.

## 10. Quick Summary

> **Child writes its own version. The real object's version runs.**
> Think: *"Grandpa's chai recipe, but my version uses ginger instead of sugar."*
