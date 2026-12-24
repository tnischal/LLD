# Adapter Design Pattern

> "Your iPhone charger is round-pin, the Indian wall socket is square-pin. The 3-in-1 adapter is not magic — it just translates."

**Type:** Structural
**Difficulty:** Easy

---

## 1. Definition

**Adapter** lets two classes with **incompatible interfaces** work together. It sits between them and **translates** calls from one interface into the other.

In short: **a translator object that makes an old or foreign thing speak the language your code expects.**

## 2. Real-World Example (Funny but true)

**The Foreign Chef and the Indian Kitchen Translator.**

A famous Italian chef (`ItalianChef`) only understands the command `cucina()` ("cook"), but your restaurant's kitchen system only calls `cook(dish)`. Nobody wants to rewrite the chef or the kitchen. So you hire a **translator** (the adapter). When the kitchen says `cook(dish)`, the translator says `cucina()` to the chef. The kitchen is happy, the chef is happy, and the translator gets all the credit (and none of the pasta).

| Real life | Code |
|---|---|
| Kitchen speaks `cook(dish)` | Client interface (`Cook`) |
| Chef speaks `cucina()` | Existing incompatible class (`ItalianChef`) |
| The translator | `ChefAdapter` |
| Chef cannot be changed | Adaptee cannot be modified |

## 3. When to Use It

- You want to use an **existing class** whose interface does not match what your code expects.
- You are integrating a **third-party library** or a **legacy system** that you cannot modify.
- You want to **reuse** old code in a new system.

## 4. When NOT to Use It

- When you control both sides. Just change one interface to match the other.
- When the mismatch is huge. An adapter that needs to rewrite everything is a sign that you need a bigger redesign.
- To hide bad design. Adapters are a patch, not a cure.

## 5. Structure

```
   Client  ----->  Target (interface)  <-------  Adapter  ------>  Adaptee
   (uses          request()                       request()          specificRequest()
    Target)                                       calls adaptee      (old, incompatible)
```

## 6. Java Code

```java
// The interface our kitchen expects (Target)
interface Cook {
    void cook(String dish);
}

// The old, incompatible class we cannot change (Adaptee)
class ItalianChef {
    public void cucina(String piatto) {
        System.out.println("Chef Marco says: Cucinando " + piatto + " con amore!");
    }
}

// The translator (Adapter)
class ChefAdapter implements Cook {
    private final ItalianChef chef;

    public ChefAdapter(ItalianChef chef) {
        this.chef = chef;
    }

    @Override
    public void cook(String dish) {
        chef.cucina(dish);
    }
}

public class Main {
    public static void main(String[] args) {
        Cook kitchen = new ChefAdapter(new ItalianChef());
        kitchen.cook("Margherita Pizza");
        kitchen.cook("Spaghetti");
    }
}
```

**Output:**
```
Chef Marco says: Cucinando Margherita Pizza con amore!
Chef Marco says: Cucinando Spaghetti con amore!
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Cook { void cook(String dish); }` | **Target.** This is the interface our kitchen code wants to use. |
| `class ItalianChef { public void cucina(String piatto) { ... } }` | **Adaptee.** It works, but its method name and style do not match `Cook`. We are not allowed to change it. |
| `class ChefAdapter implements Cook` | **Adapter.** It *implements* the interface the client expects, so the kitchen can use it. |
| `private final ItalianChef chef;` | The adapter **wraps** (holds) the real chef. This is called *composition*. |
| `public ChefAdapter(ItalianChef chef) { this.chef = chef; }` | We pass the real chef in through the constructor. |
| `@Override public void cook(String dish)` | Implements the expected method name and signature. |
| `chef.cucina(dish);` | **The translation.** We take `cook(dish)` and call the chef's `cucina(dish)`. |
| `Cook kitchen = new ChefAdapter(new ItalianChef());` | We create the chef, wrap it in the adapter, and store it as `Cook`. The kitchen only sees `Cook`. |
| `kitchen.cook("Margherita Pizza");` | The kitchen calls the standard method. The adapter quietly converts it. |
| `kitchen.cook("Spaghetti");` | Same flow, another dish. |

## 8. Real-World Scenarios

1. **Payment gateways** — Your checkout expects `pay(amount)`, but Razorpay's SDK uses `createOrder(...)` and `capture(...)`. A `RazorpayAdapter` translates.
2. **Old XML service + new JSON app** — An `XmlToJsonAdapter` lets the new front end read data from a 15-year-old SOAP service.
3. **Java `Arrays.asList()`** — Converts an array (an old-style structure) into a `List` interface that collections code can use.
4. **InputStreamReader** — Converts a byte stream into a character stream. Java's `InputStreamReader` is literally an adapter.
5. **Power adapter for travel** — Your laptop needs 12V DC, the wall gives 230V AC; the adapter converts it.
6. **Logging libraries** — SLF4J is an adapter-style API that lets your code call one logging method while Log4j or Logback does the real work.
7. **Media player** — A player that only plays MP3 gets an adapter so it can play `.mp4` files too.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Reuse existing code without changing it | Adds an extra class and an extra layer of indirection |
| Follows Single Responsibility (translation in one place) | Too many adapters make the system harder to follow |
| Follows Open/Closed (new adapters, no old code changed) | Sometimes simpler to just fix the interface |
| Works with third-party or legacy code | |

## 10. Key Notes (Book Style)

- **Two types of adapter:**
  - *Object adapter* (the example) — wraps the adaptee using **composition**. Preferred in Java.
  - *Class adapter* — extends the adaptee and implements the target. Java does not support multiple class inheritance, so this is rare.
- **Adapter vs Facade:** An adapter changes an interface to match **one** expected interface. A facade simplifies a **whole subsystem** into a new, easier interface.
- **Adapter vs Decorator:** An adapter changes the interface. A decorator keeps the same interface and adds behaviour.
- **Adapter vs Proxy:** An adapter translates. A proxy has the **same** interface and controls access.
- **Two-way adapter** — An adapter that works in both directions, useful for two systems that both expect the other to talk.

## 11. Common Interview Questions

1. *What is the Adapter pattern?* — It converts one interface into another that the client expects.
2. *Object adapter or class adapter — which is better in Java?* — Object adapter, because of composition and single inheritance limits.
3. *How is Adapter different from Facade?* — Adapter = one interface translated. Facade = many classes hidden behind a simple API.
4. *Where have you used it in the JDK?* — `InputStreamReader`, `Arrays.asList()`, `Collections.list()`.

## 12. Quick Summary

> **Wrap the old thing, expose the new interface, translate the calls.**
> Think: *"The translator who speaks Italian to the chef and English to you."*
