# Polymorphism

> "Your phone's 'Play' button works on a song, a video and a podcast. You press the same button; each file plays in its own way."

**Concept:** Core OOP principle
**Difficulty:** Easy to Medium

---

## 1. Definition

**Polymorphism** means "many forms". It lets one name (a method call, an interface type) behave **differently depending on the actual object** it is attached to.

Two kinds exist in Java:
1. **Compile-time polymorphism** — method overloading (see [MethodOverloading](MethodOverloading.md)). Java picks the method when you compile.
2. **Runtime polymorphism** — method overriding (see [MethodOverriding](MethodOverriding.md)). Java picks the method while the program runs, based on the real object.

In short: **same call, different behaviour, decided by the object.**

## 2. Real-World Example (Funny but true)

**The Canteen Lunch Bell Feature / The Pet Show.**

At a pet show, the judge says, "Everyone, make your animal's sound!"
- The dog says "Woof!"
- The cat says "Meow!"
- The cow says "Moo!"
- The parrot says "Hello, you silly human!"

The judge uses **one instruction** (`makeSound()`). Each animal answers in its own way. The judge does not need to check what each animal is.

| Real life | Code |
|---|---|
| "Everyone, make your sound!" | `animal.makeSound()` on a list of `Animal` |
| Dog, cat, cow, parrot | Subclasses overriding `makeSound()` |
| Each one answers differently | Runtime polymorphism |

## 3. When to Use It

- You have many types that share an action, and you want to treat them the same way.
- You want to add new types later without changing the code that uses them.
- You want to write flexible code that depends on interfaces, not specific classes.

## 4. Common Mistakes

- Thinking overloading is runtime polymorphism. It is decided at compile time.
- Using `instanceof` checks everywhere instead of letting each object behave correctly. That defeats polymorphism.
- Making a method that does different things in different subclasses without a clear contract.

## 5. Java Code

```java
// Parent type
class Animal {
    void makeSound() {
        System.out.println("Some generic animal sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() { System.out.println("Woof!"); }
}

class Cat extends Animal {
    @Override
    void makeSound() { System.out.println("Meow!"); }
}

class Parrot extends Animal {
    @Override
    void makeSound() { System.out.println("Hello, you silly human!"); }
}

public class Main {
    public static void main(String[] args) {
        // All stored as the parent type Animal
        Animal[] petShow = { new Dog(), new Cat(), new Parrot(), new Animal() };

        // The same call, a different result for each object
        for (Animal a : petShow) {
            a.makeSound();
        }
    }
}
```

**Output:**
```
Woof!
Meow!
Hello, you silly human!
Some generic animal sound
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Animal { void makeSound() { ... } }` | The parent defines a default version of the action. |
| `class Dog extends Animal` | Dog is a kind of Animal. |
| `@Override void makeSound()` | The Dog replaces the parent's version with its own. `@Override` asks the compiler to check that this really overrides something. |
| `Animal[] petShow = { new Dog(), new Cat(), ... };` | The array is typed as `Animal`, but it holds different real objects. This is the "many forms". |
| `for (Animal a : petShow)` | Each item is handled through the common `Animal` type. |
| `a.makeSound();` | **The key line.** Java looks at the real object in `a` (Dog, Cat, Parrot...) and calls that object's version of `makeSound()`. This decision happens while running: runtime polymorphism. |
| `new Animal()` | A plain animal uses the default message. |

## 7. Real-World Scenarios

1. **Payments** — `PaymentMethod pay(amount)` works for UPI, card and wallet; checkout code does not change.
2. **Notifications** — `notifier.send(msg)` sends email, SMS or push depending on the object.
3. **Drawing app** — `shape.area()` gives the right formula for circle, square or triangle in one loop.
4. **Sorting with Comparator** — `compare()` behaves differently depending on the comparator object you pass.
5. **Printing** — `System.out.println(obj)` calls each object's own `toString()`.
6. **Vehicles in a game** — `vehicle.move()` moves a car on roads and a boat on water.
7. **Java collections** — `List` can be an `ArrayList` or a `LinkedList`; `list.add(x)` works the same way for both.

## 8. Key Notes (Book Style)

- **Two forms in Java:**
  - *Static (compile-time)* — overloading, `print(int)` vs `print(String)`.
  - *Dynamic (runtime)* — overriding, decided by the actual object.
- **Dynamic dispatch** is the mechanism behind runtime polymorphism: the JVM looks up the method in the real object's class.
- **Fields are NOT polymorphic.** If a `Parent` and a `Child` both have a field `name`, `parent.name` uses the parent's field even if the object is a Child. Only methods are overridden.
- **Program to an interface:** Use `Animal a = new Dog();` so you can swap types later.
- **Downcasting** (`(Dog) a`) is needed only to call Dog-only methods; overuse is a design smell.

## 9. Common Interview Questions

1. *What is polymorphism?* — One interface or method name with many behaviours depending on the object.
2. *Types of polymorphism in Java?* — Compile-time (overloading) and runtime (overriding).
3. *What is dynamic dispatch?* — The JVM choosing the overridden method based on the real object at runtime.
4. *Are fields polymorphic?* — No. Only methods are overridden.

## 10. Quick Summary

> **One call, many behaviours. The object decides what happens.**
> Think: *"Everyone make your sound: dog says woof, cat says meow."*
