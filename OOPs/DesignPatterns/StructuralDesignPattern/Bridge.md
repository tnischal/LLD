# Bridge Design Pattern

> "A TV remote and a TV. Remotes come in 50 designs, TVs come in 20 brands. You do NOT need 1000 'Remote-for-Samsung-Pro-Max' products. You need a remote and a TV that can talk through a standard signal."

**Type:** Structural
**Difficulty:** Medium

---

## 1. Definition

**Bridge** splits a big class into **two separate hierarchies** — an **abstraction** (what it does) and an **implementation** (how it does it) — and connects them with a **bridge** (a reference). You can change or extend each side on its own.

In short: **separate the "what" from the "how", and connect them with a reference instead of inheritance.**

## 2. Real-World Example (Funny but true)

**The Remote Control and the TV.**

Suppose you make remotes by inheriting from TVs:
- `SamsungBasicRemote`, `SamsungSmartRemote`, `SonyBasicRemote`, `SonySmartRemote`, `LgBasicRemote`, `LgSmartRemote`...

With 3 remote types and 3 TV brands, you already need 6 classes. Add a 4th brand and you need 2 more. This is called a **class explosion**.

The Bridge solution: the remote has a **reference** to a TV (through a `TV` interface). The remote type (basic or smart) and the TV brand (Samsung, Sony, LG) vary **independently**. You need 3 remotes + 3 TVs = 6 small pieces that can mix freely.

| Real life | Code |
|---|---|
| Remote type (basic, smart) | Abstraction hierarchy (`Remote`) |
| TV brand (Samsung, Sony) | Implementation hierarchy (`Device`) |
| The IR/Wi-Fi signal | The bridge (the reference inside `Remote`) |
| Buying a new brand | Add one class, no remote changes |

## 3. When to Use It

- A class has **two or more reasons to change** and each reason has its own variants.
- You want to avoid a **class explosion** from combining two independent dimensions with inheritance.
- You want to switch the implementation **at runtime**.

## 4. When NOT to Use It

- When there is only one dimension of variation. A normal interface is enough.
- When the design is simple and will never grow. Bridge adds two hierarchies to manage.

## 5. Structure

```
   Abstraction                       Implementor (interface)
   - implementor  ------------------>  + operationImpl()
   + operation()                          ^               ^
        ^                                 |               |
   RefinedAbstraction           ConcreteImplementorA  ConcreteImplementorB
```

## 6. Java Code

```java
// Implementation side: the TV brands
interface Device {
    void powerOn();
    void powerOff();
    void setChannel(int channel);
}

class Samsung implements Device {
    private int channel = 1;
    public void powerOn()  { System.out.println("Samsung TV: ON"); }
    public void powerOff() { System.out.println("Samsung TV: OFF"); }
    public void setChannel(int c) { channel = c; System.out.println("Samsung channel " + channel); }
}

class Sony implements Device {
    private int channel = 1;
    public void powerOn()  { System.out.println("Sony Bravia: ON"); }
    public void powerOff() { System.out.println("Sony Bravia: OFF"); }
    public void setChannel(int c) { channel = c; System.out.println("Sony channel " + channel); }
}

// Abstraction side: the remote types
abstract class Remote {
    protected final Device device;          // the bridge

    protected Remote(Device device) {
        this.device = device;
    }

    public void togglePower() {
        device.powerOn();
    }

    public void channelUp(int current) {
        device.setChannel(current + 1);
    }
}

class BasicRemote extends Remote {
    public BasicRemote(Device device) { super(device); }
}

class SmartRemote extends Remote {
    public SmartRemote(Device device) { super(device); }

    public void mute() {
        System.out.println("Smart remote: muting whatever device is connected");
    }
}

public class Main {
    public static void main(String[] args) {
        Remote r1 = new BasicRemote(new Samsung());
        Remote r2 = new SmartRemote(new Sony());

        r1.togglePower();
        r1.channelUp(5);

        r2.togglePower();
        ((SmartRemote) r2).mute();
    }
}
```

**Output:**
```
Samsung TV: ON
Samsung channel 6
Sony Bravia: ON
Smart remote: muting whatever device is connected
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Device { ... }` | **Implementor interface.** Defines what every TV brand must do. |
| `class Samsung implements Device` | One implementation. It knows *how* to do the work for Samsung. |
| `private int channel = 1;` | The TV keeps its own state. |
| `public void setChannel(int c) { channel = c; ... }` | Sets the channel and prints it. |
| `abstract class Remote` | **Abstraction.** It knows *what* a remote can do, but not how the TV works. |
| `protected final Device device;` | **The bridge.** The remote *holds* a `Device`. This is the link between the two hierarchies. |
| `protected Remote(Device device)` | The remote receives any TV when it is created. |
| `public void togglePower() { device.powerOn(); }` | The remote does not know the brand; it delegates the work to the device. |
| `public void channelUp(int current) { device.setChannel(current + 1); }` | Calculates the next channel, then asks the TV to switch. |
| `class BasicRemote extends Remote` | A refined abstraction. Adds no new features. |
| `class SmartRemote extends Remote` | Another refined abstraction. It adds `mute()`. |
| `Remote r1 = new BasicRemote(new Samsung());` | Mixes one remote type with one TV brand. |
| `Remote r2 = new SmartRemote(new Sony());` | Mixes another combination. No new class was needed for this combo. |
| `r1.togglePower();` | Remote → Samsung. Prints `Samsung TV: ON`. |
| `r1.channelUp(5);` | Calculates 6 and tells the Samsung to switch. |
| `((SmartRemote) r2).mute();` | Only the smart remote has `mute()`, so we cast to call it. |

## 8. Real-World Scenarios

1. **Shapes and colours** — `Shape` (Circle, Square) × `Renderer` (Vector, Raster). Without Bridge you need `VectorCircle`, `RasterCircle`, `VectorSquare`, `RasterSquare`...
2. **Database drivers and query types** — `Report` (Summary, Detailed) × `Database` (MySQL, Oracle). Each side grows separately.
3. **Notification system** — `Notification` (Urgent, Normal) × `Channel` (Email, SMS, Push).
4. **Message sending** — `Message` (Text, Image) × `Platform` (WhatsApp, Telegram, Slack).
5. **Vehicle and engine** — `Vehicle` (Car, Truck) × `Engine` (Petrol, Electric).
6. **Cross-platform UI** — `Window` (Dialog, Panel) × `WindowingSystem` (Windows, Linux, Mac). This is what the JDK's AWT and Swing use.
7. **Payments** — `Payment` (Subscription, One-time) × `Gateway` (Stripe, Razorpay, PayPal).

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Avoids class explosion | Harder to understand at first |
| Abstraction and implementation evolve independently | Adds more classes and indirection |
| Switch implementation at runtime | Overkill for simple one-dimension problems |
| Follows Open/Closed for both dimensions | Requires careful design upfront |

## 10. Key Notes (Book Style)

- **The key word is "bridge"**: the link is a **reference (composition)**, not inheritance.
- **Bridge vs Adapter:** Adapter is applied *after* the code is written, to make unrelated classes work together. Bridge is designed *before* the code grows, to separate two dimensions.
- **Bridge vs Strategy:** Structurally they look alike. Strategy swaps an *algorithm* inside one object. Bridge separates a *whole abstraction* from its *implementation*, and both sides usually grow.
- **Rule of thumb:** If you see `SamsungBasicRemote`, `SonySmartRemote` style class names, it's time for Bridge.
- **Real Java example:** JDBC. `DriverManager` (abstraction) uses `java.sql.Driver` (implementation) that each vendor provides.

## 11. Common Interview Questions

1. *What problem does Bridge solve?* — Class explosion caused by combining two independent variations with inheritance.
2. *Where is the "bridge"?* — The reference from the abstraction to the implementor interface.
3. *Bridge vs Adapter?* — Bridge is designed up front to separate concerns; Adapter is a fix to make existing classes compatible.
4. *Give an example from real life.* — A remote control and a TV, or JDBC drivers.

## 12. Quick Summary

> **Two dimensions. Two hierarchies. One bridge between them.**
> Think: *"Any remote can control any TV, through one standard connection."*
