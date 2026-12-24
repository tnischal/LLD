# Abstraction

> "When you drive a car, you press the accelerator. You do NOT think about fuel injection timing, spark plugs and piston strokes. The car hides the mess and shows you a simple pedal."

**Concept:** Core OOP principle
**Difficulty:** Easy to Medium

---

## 1. Definition

**Abstraction** means showing only the **essential features** of an object to the user and **hiding the complicated details** of how it works.

In short: **focus on WHAT something does, not HOW it does it.**

In Java, abstraction is achieved with **abstract classes** (see [AbstractClasses](AbstractClasses.md)) and **interfaces** (see [Interfaces](Interfaces.md)).

## 2. Real-World Example (Funny but true)

**The ATM Machine.**

When you withdraw money, the ATM shows you a simple menu: "Withdraw ₹2000". Behind the screen, a lot happens:
- It checks your card with the bank.
- It verifies your PIN.
- It counts notes from the cash cassette.
- It updates your balance on a server far away.
- It prints a receipt (or not, if you are in a hurry).

You never see any of this. You only see **Withdraw**. That is abstraction: the ATM shows the *what*, and hides the *how*.

| Real life | Code |
|---|---|
| "Withdraw" button | Public method `withdraw()` |
| Checking PIN, counting notes | Private methods, hidden from the user |
| Screen menu | The public interface of the class |

## 3. When to Use It

- When the user of your class should not care about internal steps.
- When the internal logic may change, but the way others use it must stay the same.
- When you want to hide complexity, such as networking, databases or payment gateways.

## 4. Common Mistakes

- Confusing abstraction with **encapsulation**. Abstraction hides *complexity* (design view). Encapsulation hides *data* and protects it (protection view). See [Encapsulation](Encapsulation.md).
- Making everything `public`, so the user sees all the complicated steps.
- Making an abstraction too detailed, so it is as complicated as the implementation.

## 5. Java Code

```java
// Abstract class: shows WHAT an ATM does, hides HOW
abstract class Atm {

    // Public, simple step for the user
    public final void withdraw(String pin, int amount) {
        if (!verifyPin(pin)) {
            System.out.println("Wrong PIN. Card returned.");
            return;
        }
        dispenseCash(amount);
        printReceipt(amount);
    }

    // Hidden details (only subclasses can use them)
    protected boolean verifyPin(String pin) {
        return "1234".equals(pin);     // in real life: call the bank
    }

    protected abstract void dispenseCash(int amount);   // each ATM brand does this differently

    protected void printReceipt(int amount) {
        System.out.println("Receipt: withdrew Rs " + amount);
    }
}

class SbiAtm extends Atm {
    @Override
    protected void dispenseCash(int amount) {
        System.out.println("SBI: counting " + (amount / 100) + " notes of Rs 100 ... done");
    }
}

public class Main {
    public static void main(String[] args) {
        Atm atm = new SbiAtm();
        atm.withdraw("1234", 2000);     // the user only knows withdraw()
        atm.withdraw("0000", 500);
    }
}
```

**Output:**
```
SBI: counting 20 notes of Rs 100 ... done
Receipt: withdrew Rs 2000
Wrong PIN. Card returned.
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `abstract class Atm {` | An abstract class: a partial blueprint. You cannot create `new Atm()` directly. |
| `public final void withdraw(String pin, int amount)` | The **simple, public face**. `final` means subclasses cannot change this sequence of steps. |
| `if (!verifyPin(pin)) { ... return; }` | Calls a hidden step. If the PIN is wrong, the method stops early. |
| `dispenseCash(amount); printReceipt(amount);` | Calls the next steps. The user never sees these lines of work. |
| `protected boolean verifyPin(String pin)` | A hidden detail. `protected` lets subclasses see it, but outside code cannot. |
| `protected abstract void dispenseCash(int amount);` | A required step with no body. Each ATM brand must write its own. |
| `protected void printReceipt(int amount)` | A default step that subclasses may use as is. |
| `class SbiAtm extends Atm` | A concrete ATM. It must fill in the abstract step. |
| `protected void dispenseCash(int amount)` | SBI's own way of counting notes. The user of `withdraw()` never sees this. |
| `Atm atm = new SbiAtm();` | The user stores the object as the simple `Atm` type. |
| `atm.withdraw("1234", 2000);` | One simple call. All the complicated steps run behind the scenes. |

## 7. Real-World Scenarios

1. **Payment gateway** — `pay(amount)` is all the checkout code sees; UPI, card or wallet details are hidden.
2. **Sending messages** — `send(message)` hides whether it goes by SMS, WhatsApp or email.
3. **Database access** — `repository.save(user)` hides SQL, connection pools and transactions.
4. **Car driving** — Steering, accelerator and brake are the abstraction; the engine is hidden.
5. **Printing a document** — `print()` hides printer drivers, fonts and paper trays.
6. **Logging** — `logger.info("...")` hides the file, console or cloud storage used.
7. **Media player** — `play()` hides codecs (MP3, MP4, FLAC decoding).

## 8. Key Notes (Book Style)

- **Two ways to get abstraction in Java:** abstract classes (partly built, can have data and code) and interfaces (pure contracts).
- **Abstraction is a design decision.** Ask: "What does the user need to know?" Show only that.
- **Abstraction vs Encapsulation:**
  - *Abstraction* — hides **complexity** ("how does it work?").
  - *Encapsulation* — hides **data** and guards it ("can you change my balance?").
- **Good abstraction is stable.** Public methods should rarely change, even if the internals change a lot.
- **Leaky abstraction** — when hidden details still affect the user (for example, a slow network call behind a simple method). Good design minimises leaks.

## 9. Common Interview Questions

1. *What is abstraction?* — Hiding internal details and showing only essential features.
2. *How is abstraction achieved in Java?* — Abstract classes and interfaces.
3. *Abstraction vs encapsulation?* — Abstraction hides complexity; encapsulation hides and protects data.
4. *Give a real-life example.* — ATM, car, TV remote.

## 10. Quick Summary

> **Show WHAT. Hide HOW.**
> Think: *"The ATM shows 'Withdraw', not the 20 notes counting in the machine."*
