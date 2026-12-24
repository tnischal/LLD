# Interfaces

> "A USB-C port is a promise: 'Any device with a USB-C plug can connect here.' The port doesn't care if it's a phone, a hard disk or a fan. It only cares about the plug shape."

**Concept:** Core OOP principle (contract)
**Difficulty:** Easy to Medium

---

## 1. Definition

An **interface** is a **contract**: a list of methods that a class **promises** to implement. An interface says **what** must be done, not **how**.

A class uses the keyword `implements` to sign the contract, and it must write every method in the interface. A class can implement **many** interfaces, but can extend only **one** class.

In short: **an interface is a promise; any class that signs it must keep it.**

## 2. Real-World Example (Funny but true)

**The USB Port and the Charger.**

Your laptop has a USB-C port. Any device with a USB-C plug works:
- A phone charger
- A flash drive
- A mouse

The port does not know what the device is. It only knows the **contract**: "I will send power and data through these pins." Each device promises to follow that contract in its own way. Your phone charges, the flash drive stores files, the mouse moves your cursor.

| Real life | Code |
|---|---|
| USB-C standard | `interface UsbDevice` |
| Phone, flash drive, mouse | Classes that `implements UsbDevice` |
| Laptop port | Code that accepts `UsbDevice` |
| Works with any plug that fits | Polymorphism through the interface |

## 3. When to Use It

- You want different, unrelated classes to offer the same ability (a `Flyable` for a plane and a bird).
- You want to depend on a contract, so the implementation can be swapped (testing, switching databases).
- You want to achieve abstraction without forcing an inheritance family.
- You want multiple "roles" for one class (a `Player` can be `Drawable` and `Saveable`).

## 4. When NOT to Use It

- When all classes share real code and data. An abstract class or inheritance fits better.
- When you add methods to an interface that every implementer must then change. Keep interfaces small.
- When there is only one implementation forever, and you gain nothing from the contract.

## 5. Java Code

```java
// The contract: anything that wants to be "chargeable" must promise these
interface UsbDevice {
    void connect();
    void transferPower();
    default void disconnect() {                 // default method: has a body
        System.out.println("Device safely removed");
    }
}

class Phone implements UsbDevice {
    @Override
    public void connect() { System.out.println("Phone connected"); }

    @Override
    public void transferPower() { System.out.println("Phone is charging at 25W"); }
}

class FlashDrive implements UsbDevice {
    @Override
    public void connect() { System.out.println("Flash drive connected"); }

    @Override
    public void transferPower() { System.out.println("Flash drive needs no power, just data"); }

    @Override
    public void disconnect() {                  // override the default
        System.out.println("Flash drive ejected, files saved");
    }
}

public class Main {
    // The port only knows the contract, not the device
    static void plugIn(UsbDevice device) {
        device.connect();
        device.transferPower();
        device.disconnect();
    }

    public static void main(String[] args) {
        plugIn(new Phone());
        System.out.println();
        plugIn(new FlashDrive());
    }
}
```

**Output:**
```
Phone connected
Phone is charging at 25W
Device safely removed

Flash drive connected
Flash drive needs no power, just data
Flash drive ejected, files saved
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface UsbDevice {` | Declares the contract. You cannot create an interface object directly. |
| `void connect();` | An abstract method: no body, every implementer must write it. |
| `default void disconnect() { ... }` | A **default method**: it has a body, so implementers get it for free and may override it. |
| `class Phone implements UsbDevice` | The phone signs the contract. |
| `@Override public void connect()` | Provides the required method. `public` is required because interface methods are public. |
| `class FlashDrive implements UsbDevice` | Another class signing the same contract, but in a different way. |
| `@Override public void disconnect()` (in FlashDrive) | Replaces the default version with its own. |
| `static void plugIn(UsbDevice device)` | The port accepts **any** UsbDevice. It depends only on the interface. |
| `device.connect(); device.transferPower(); device.disconnect();` | Calls the contract methods. Java runs each object's own version. |
| `plugIn(new Phone());` | The phone fits the port because it implements the contract. |
| `plugIn(new FlashDrive());` | The same port code works with a completely different class. |

## 7. Real-World Scenarios

1. **Payment methods** — `PaymentMethod` interface; `UpiPayment`, `CardPayment`, `WalletPayment` implement it. Checkout code depends on the interface.
2. **Database access** — `UserRepository` interface; `MySqlUserRepository` for production, `InMemoryUserRepository` for tests.
3. **Sorting** — `Comparable<T>` and `Comparator<T>` are interfaces; any class can implement them to be sorted.
4. **Notifications** — `Notifier` interface implemented by `EmailNotifier`, `SmsNotifier`, `PushNotifier`.
5. **Game abilities** — `Flyable`, `Swimmable`: a duck implements both, a fish implements only `Swimmable`.
6. **Java `Runnable`** — any class implementing `run()` can be executed by a thread.
7. **Plugins** — A text editor defines a `SpellChecker` interface; third-party plugins implement it.

## 8. Key Notes (Book Style)

- **Interface methods are `public abstract` by default**; fields are `public static final` (constants).
- **Default methods** (Java 8+) allow adding new methods to an interface without breaking old implementers.
- **Static methods** (Java 8+) in interfaces are called on the interface name: `UsbDevice.someHelper()`.
- **Private methods** (Java 9+) in interfaces help share code between default methods.
- **Multiple interfaces:** A class can `implements A, B, C`. This is Java's way to get "multiple inheritance of type".
- **Interface vs abstract class:** Interface = pure contract, class can implement many. Abstract class = partial implementation with state, only one parent. See [AbstractClasses](AbstractClasses.md).
- **Diamond problem with defaults:** If two interfaces give the same default method, the implementing class must override it and choose.

## 9. Common Interview Questions

1. *What is an interface?* — A contract listing methods a class must implement.
2. *Interface vs abstract class?* — Interface is a contract with no state (mostly); abstract class can hold state and partial code. A class can implement many interfaces but extend one class.
3. *What are default methods for?* — To add behaviour to an interface without breaking existing implementers.
4. *Can an interface have a constructor?* — No. It cannot be instantiated.

## 10. Quick Summary

> **An interface is a promise. Sign it, and you must keep it.**
> Think: *"Any device with the right plug fits the port, no matter what it is."*
