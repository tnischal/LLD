# Access Modifiers

> "Your house has four doors: the front door for guests, the family room for relatives, the bedroom for you only, and the bank locker for your passport. Access modifiers decide who can open which door."

**Concept:** Information hiding and visibility
**Difficulty:** Easy

---

## 1. Definition

**Access modifiers** are keywords that control **who can see and use** a class, field, constructor or method. Java has four levels:

| Modifier | Visible to |
|---|---|
| `public` | Everyone, from anywhere |
| `protected` | Same package, plus subclasses (even in other packages) |
| *(no keyword — "package-private")* | Same package only |
| `private` | Only inside the same class |

In short: **the more restricted, the safer. Open only what others truly need.**

## 2. Real-World Example (Funny but true)

**The Four Doors of a House.**

- **Front door (`public`)** — Anyone can walk up and ring the bell. Like a shop's counter.
- **Family room (`protected`)** — Only family members (subclasses) and people in your street (same package) can enter.
- **Neighbourhood gate (default / package-private)** — Only the people in your colony can come in.
- **Bank locker (`private`)** — Only you have the key. Not even your parents.

If you put your bank locker code on the front door, anyone can steal it. Keep it private.

| Real life | Code |
|---|---|
| Front door | `public` |
| Family room | `protected` |
| Colony gate | package-private (no keyword) |
| Bank locker | `private` |

## 3. When to Use It

- **private** — Default for fields. Keep the data safe (see [Encapsulation](Encapsulation.md)).
- **public** — For the methods that form the class's public API.
- **protected** — For helper methods or fields that subclasses need to extend the class.
- **package-private** — For classes and methods that only cooperate inside one package.

## 4. When NOT to Use It

- Making fields `public` "to make things easy". This breaks encapsulation and makes changes dangerous.
- Using `protected` for everything. It exposes more than needed to subclasses and to the package.

## 5. Java Code

```java
// File: Bank.java (same package)
class BankAccount {
    private double balance;             // only this class sees it
    protected String bankCode = "IND01"; // subclasses and same package
    String branch = "Main";             // same package only
    public String accountType = "Savings"; // everyone

    public BankAccount(double opening) {
        this.balance = opening;
    }

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }

    private void printSecretAudit() {    // only inside this class
        System.out.println("Audit: balance " + balance);
    }

    public void runAudit() {
        printSecretAudit();              // allowed: same class
    }
}

class SavingsAccount extends BankAccount {
    public SavingsAccount(double opening) {
        super(opening);
    }

    public void showInfo() {
        System.out.println("Bank code (protected): " + bankCode);     // allowed
        // System.out.println(balance);      // compile error: private
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount acc = new BankAccount(1000);
        acc.deposit(500);

        System.out.println("Balance: " + acc.getBalance());   // public getter
        System.out.println("Type: " + acc.accountType);        // public field
        System.out.println("Branch: " + acc.branch);           // same package: allowed
        // acc.balance = 1000000;                              // compile error: private
        acc.runAudit();

        new SavingsAccount(200).showInfo();
    }
}
```

**Output:**
```
Balance: 1500.0
Type: Savings
Branch: Main
Audit: balance 1500.0
Bank code (protected): IND01
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `private double balance;` | Only `BankAccount`'s own code can read or change it. |
| `protected String bankCode = "IND01";` | Visible to subclasses and the same package. |
| `String branch = "Main";` | No keyword: visible only inside the same package. |
| `public String accountType = "Savings";` | Visible everywhere. Use sparingly for fields. |
| `public double getBalance()` | A public getter: the safe, read-only way to see private data. |
| `private void printSecretAudit()` | A helper hidden from outside code. |
| `public void runAudit()` | Public method that uses the private helper internally: allowed. |
| `class SavingsAccount extends BankAccount` | A subclass; it can access `protected` members. |
| `System.out.println("..." + bankCode);` | Allowed: `bankCode` is protected. |
| `// System.out.println(balance);` | Would not compile: `balance` is private even for subclasses. |
| `acc.balance = 1000000;` (commented) | Would not compile from `Main`: private. |
| `acc.branch` in `Main` | Allowed, because `Main` is in the same package. |
| `acc.runAudit();` | Public method, so allowed. |

## 7. Real-World Scenarios

1. **Login password** — `private String passwordHash`; only a `checkPassword()` method is public.
2. **Public API of a library** — Only `public` classes and methods are documented; internal helpers are `private` or package-private.
3. **Frameworks** — Spring's `protected` hooks let subclasses change behaviour safely.
4. **Team codebase** — A `package-private` helper class is used only inside one module, so other teams cannot depend on it.
5. **Salary data** — `private double salary` with a public `getSalaryForDisplay()` that hides the exact value from unauthorised callers.
6. **Java's `String`** — The internal `char[]` storage is private, so no one can change a String's content.
7. **Config objects** — Public getters, private setters or none, so configuration is read-only after loading.

## 8. Key Notes (Book Style)

- **Default (no keyword) is package-private.** Beginners often forget this; it is not "public".
- **Top-level classes** can be only `public` or package-private. `private` and `protected` are allowed only for **nested** classes.
- **Protected is wider than package-private:** it adds subclasses outside the package.
- **Override access can only widen:** a method `public` in the parent cannot become `protected` in the child (see [MethodOverriding](MethodOverriding.md)).
- **Principle of least privilege:** start with `private`, widen only when needed.
- **Packages** group related classes; they are the unit that package-private and protected rely on.

## 9. Common Interview Questions

1. *What are the four access modifiers?* — `public`, `protected`, package-private (default), `private`.
2. *What does the default (no modifier) mean?* — Visible only within the same package.
3. *Can a subclass access private fields of its parent?* — No. It must use `protected` or public getters.
4. *Why keep fields private?* — To protect the object's rules (encapsulation) and allow internal changes safely.

## 10. Quick Summary

> **Private for data. Public for the API. Protected for subclasses. Default for the package.**
> Think: *"Front door for guests, bank locker for you only."*
