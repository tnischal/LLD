# Single Responsibility Principle (SRP)

> "The canteen has one cook, one cashier and one person who cleans tables. Imagine one person doing all three: when the cash drawer is short, the food burns too."

**Principle:** S in SOLID
**Difficulty:** Easy

---

## 1. Definition

**A class should have one, and only one, reason to change.**

"Reason to change" means: one *job*, or one *person/team* who would ask you to change this class. If a class serves two different masters, it has two reasons to change, and it should be split.

In short: **one class, one job.**

## 2. Real-World Example (Funny but true)

**The Canteen Staff.**

Picture a canteen where one man does everything: takes orders, cooks, handles money, and washes the plates.

- When the menu prices change, he has to edit his cooking routine.
- When the cooking method changes, he touches the cash register by mistake.
- When he is sick, the whole canteen stops.

A better canteen has a **cook**, a **cashier** and a **dishwasher**. Each has one job and one reason to be called in.

| Real life | Code |
|---|---|
| Cook | Class that handles cooking |
| Cashier | Class that handles money |
| Dishwasher | Class that handles cleaning |
| One man doing all three | A "God class" that breaks SRP |

## 3. When to Use It

- A class has many unrelated methods (saving, printing, calculating, emailing).
- You find yourself editing one class for different reasons.
- The class name needs the word "And" to describe it: "InvoiceAndPrinterAndSaver".

## 4. When NOT to Use It

- For very small programs, splitting every tiny thing creates more files than value.
- When two responsibilities always change together, keeping them together is fine.

## 5. Bad Example (what breaks)

```
class Invoice {
    double total;
    void addItem(double price)        // business rule
    String print()                    // presentation
    void saveToFile(String path)      // persistence
    void emailToCustomer(String mail) // communication
}
```

This class changes when the **accountant** changes tax rules, when the **designer** changes the bill layout, when the **IT team** changes storage, and when the **marketing team** changes emails. Four reasons to change.

## 6. Java Code (Good Example)

```java
import java.util.ArrayList;
import java.util.List;

// Responsibility 1: business data and rules about the invoice
class Invoice {
    private final List<Double> prices = new ArrayList<>();

    void addItem(double price) {
        prices.add(price);
    }

    double total() {
        double sum = 0;
        for (double p : prices) {
            sum += p;
        }
        return sum;
    }
}

// Responsibility 2: how the invoice looks on screen
class InvoicePrinter {
    String print(Invoice invoice) {
        return "Invoice total: Rs " + invoice.total();
    }
}

// Responsibility 3: how the invoice is stored
class InvoiceSaver {
    void save(Invoice invoice, String fileName) {
        System.out.println("Saved invoice (total " + invoice.total() + ") to " + fileName + " (simulated)");
    }
}

public class Main {
    public static void main(String[] args) {
        Invoice invoice = new Invoice();
        invoice.addItem(250.0);
        invoice.addItem(120.5);

        System.out.println(new InvoicePrinter().print(invoice));
        new InvoiceSaver().save(invoice, "invoice-101.txt");
    }
}
```

**Output:**
```
Invoice total: Rs 370.5
Saved invoice (total 370.5) to invoice-101.txt (simulated)
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Invoice {` | Holds only the invoice's data and its business rules. |
| `private final List<Double> prices = new ArrayList<>();` | Private list of item prices. Only `Invoice` changes it. |
| `void addItem(double price)` | The business action: add an item. |
| `double total()` | The business rule: add all prices. |
| `class InvoicePrinter {` | A separate class, only for display. |
| `String print(Invoice invoice)` | Reads the total from the invoice and formats it. It does not change invoice data. |
| `class InvoiceSaver {` | A separate class, only for storage. Changing the storage will not touch the invoice rules. |
| `void save(Invoice invoice, String fileName)` | Saves the invoice. In real life this would write a file or database row. |
| `Invoice invoice = new Invoice();` | Creates the business object. |
| `invoice.addItem(250.0); invoice.addItem(120.5);` | Uses only the business methods. |
| `new InvoicePrinter().print(invoice)` | Asks the printer class to display it. |
| `new InvoiceSaver().save(invoice, "invoice-101.txt")` | Asks the saver class to store it. |

## 8. Real-World Scenarios

1. **Report generation** — `ReportData` (numbers), `ReportFormatter` (layout), `ReportExporter` (PDF or Excel file).
2. **User registration** — `UserValidator`, `UserRepository` (database), `WelcomeEmailSender` are separate.
3. **Login** — `AuthService` checks credentials, `TokenGenerator` creates tokens, `AuditLogger` writes logs.
4. **Game** — `Player` (state), `Renderer` (drawing), `InputHandler` (keyboard) are separate.
5. **E-commerce order** — `Order` (rules), `PriceCalculator` (discounts and tax), `InvoiceMailer` (email).
6. **Logging** — The code that creates a log message is separate from the code that writes it to a file.
7. **Parsing a file** — `CsvReader` (reads lines), `RowMapper` (turns lines into objects), `RowValidator` (checks rules).

## 9. Key Notes (Book Style)

- **"Responsibility" means reason to change**, not "a single method". A class can have many methods if they serve one purpose.
- **Signs of SRP violation:** a class name with "And", "Manager", "Helper", or "Util"; a long list of imports from unrelated libraries; frequent merge conflicts in the same file.
- **Benefits:** easier to test (test one job at a time), easier to change safely, easier to reuse.
- **Cohesion link:** SRP is how you get high cohesion (see [CouplingAndCohesion](../CouplingAndCohesion.md)).
- **Pattern link:** [Facade](../DesignPatterns/StructuralDesignPattern/Facade.md) groups several classes behind one entry point without merging their jobs.

## 10. Common Interview Questions

1. *What is SRP?* — A class should have only one reason to change.
2. *Does SRP mean one method per class?* — No. It means one responsibility, which may need several methods.
3. *How do you spot an SRP violation?* — When a change for one stakeholder (for example, the tax rules) forces you to edit code that belongs to another (for example, the printing).
4. *Give an example.* — Separating an invoice's rules from its printing and saving.

## 11. Quick Summary

> **One class, one job, one reason to change.**
> Think: *"The cook cooks, the cashier takes money, and neither cleans the plates."*
