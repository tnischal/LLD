# Composite Design Pattern

> "A folder can contain files and other folders. A file is a file. Whether you copy one file or a folder of 10,000 files, you press the same Ctrl+C."

**Type:** Structural
**Difficulty:** Easy to Medium

---

## 1. Definition

**Composite** lets you arrange objects into **tree structures** and then treat **individual objects** and **groups of objects** in the **same way**.

In short: **a group is also an object — so a group and a single item share the same interface.**

## 2. Real-World Example (Funny but true)

**The Family Tree of Money (and the Office Salary).**

Think of a company:
- A **developer** gets a salary of ₹50,000.
- A **team** of developers gets the team's total salary.
- A **department** of teams gets the department's total salary.
- The **whole company** gets the total of all departments.

When the CEO asks, "How much does this part of the company cost?", they do not care if it is one person or 10,000 people. They just call `getCost()`. Each level adds up its children.

| Real life | Code |
|---|---|
| Single developer | Leaf (`Developer`) |
| Team / department / company | Composite (`Team`) that holds children |
| "How much does it cost?" | `getCost()` on any node |
| Each team adds its members' costs | Composite loops over its children |

## 3. When to Use It

- Your data is naturally a **tree**: file systems, menus, org charts, UI widgets, shopping-cart bundles.
- You want client code to **ignore** the difference between one item and a group.
- You need to apply the same operation to a whole hierarchy (print, calculate, render, delete).

## 4. When NOT to Use It

- When the structure is flat (a simple list). Use a normal list.
- When leaves and composites have very different behaviours. Forcing them into one interface makes the code confusing.

## 5. Structure

```
              Component (interface)
              + operation()
              + add/remove/getChild (optional)
                   ^                  ^
                   |                  |
                 Leaf              Composite
                 operation()       children: List<Component>
                                   operation() -> loops children
```

## 6. Java Code

```java
import java.util.ArrayList;
import java.util.List;

// Component: common interface for leaves and groups
interface Employee {
    String name();
    int salary();
    void printDetails(String indent);
}

// Leaf: a single person
class Developer implements Employee {
    private final String name;
    private final int salary;

    public Developer(String name, int salary) {
        this.name = name;
        this.salary = salary;
    }

    public String name() { return name; }
    public int salary()  { return salary; }

    public void printDetails(String indent) {
        System.out.println(indent + "Developer: " + name + " (₹" + salary + ")");
    }
}

// Composite: a team that contains other employees or teams
class Team implements Employee {
    private final String name;
    private final List<Employee> members = new ArrayList<>();

    public Team(String name) { this.name = name; }

    public void add(Employee e) { members.add(e); }

    public String name() { return name; }

    public int salary() {
        int total = 0;
        for (Employee e : members) {
            total += e.salary();       // works for leaves AND teams
        }
        return total;
    }

    public void printDetails(String indent) {
        System.out.println(indent + "Team: " + name + " (total ₹" + salary() + ")");
        for (Employee e : members) {
            e.printDetails(indent + "  ");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Team backend = new Team("Backend");
        backend.add(new Developer("Asha", 50000));
        backend.add(new Developer("Ravi", 60000));

        Team frontend = new Team("Frontend");
        frontend.add(new Developer("Meera", 55000));

        Team engineering = new Team("Engineering");
        engineering.add(backend);
        engineering.add(frontend);
        engineering.add(new Developer("CTO Kiran", 150000));

        engineering.printDetails("");
        System.out.println("Total cost: ₹" + engineering.salary());
    }
}
```

**Output:**
```
Team: Engineering (total ₹315000)
  Team: Backend (total ₹110000)
    Developer: Asha (₹50000)
    Developer: Ravi (₹60000)
  Team: Frontend (total ₹55000)
    Developer: Meera (₹55000)
  Developer: CTO Kiran (₹150000)
Total cost: ₹315000
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Employee { ... }` | The **Component**. Every node, whether one person or a whole team, must follow this contract. |
| `class Developer implements Employee` | The **Leaf**. A single person with no children. |
| `public int salary() { return salary; }` | A leaf simply returns its own value. |
| `class Team implements Employee` | The **Composite**. It is an `Employee` too, so teams can be put inside teams. |
| `private final List<Employee> members = new ArrayList<>();` | A team stores **any** `Employee` — developers or other teams. |
| `public void add(Employee e) { members.add(e); }` | Adds a child node. |
| `for (Employee e : members) { total += e.salary(); }` | Loops over each child and asks for its salary. We do not check whether the child is a leaf or a team. |
| `printDetails(String indent)` | Prints the tree. The `indent` makes children appear under their parent. |
| `e.printDetails(indent + "  ");` | Each child prints itself, one level deeper. Recursion does the work. |
| `Team backend = new Team("Backend");` | Creates a group node. |
| `backend.add(new Developer("Asha", 50000));` | Adds a leaf to the group. |
| `engineering.add(backend);` | Adds a **group** into a bigger group. This is the composite magic. |
| `engineering.add(new Developer("CTO Kiran", 150000));` | Leaves and groups sit side-by-side in the same list. |
| `engineering.printDetails("");` | Starts the recursive print from the top of the tree. |
| `engineering.salary()` | Adds up the whole tree in one call. |

## 8. Real-World Scenarios

1. **File system** — A `Folder` contains files and folders. Size of a folder = sum of everything inside it.
2. **Shopping cart with bundles** — A "Gaming Combo" contains a mouse, keyboard and headset. Price is calculated the same way for a single item or a bundle.
3. **UI layouts** — A `Panel` contains buttons, text boxes and other panels. Calling `render()` on the top panel renders everything.
4. **Restaurant menus** — A `Menu` contains dishes and sub-menus (Starters, Mains, Desserts). Printing the menu follows the tree.
5. **Organisation charts** — Employees and managers with teams under them; total headcount is one recursive call.
6. **HTML DOM** — A `<div>` contains `<p>` tags and other `<div>`s. `innerText` works on any node.
7. **Expression trees** — `(2 + 3) * 4` is a tree of operations and numbers; calling `evaluate()` on the root solves it.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Client code treats single and group objects the same way | Can make the design too general |
| Easy to add new kinds of components | Hard to restrict what a leaf can hold |
| Works naturally with recursion | Recursion can be deep for huge trees |
| Models real tree-shaped data | Leaves may have useless `add()` methods (trade-off) |

## 10. Key Notes (Book Style)

- **Transparent vs Safe Composite:**
  - *Transparent* — `add()` is in the common interface (the example style). Leaves have to implement it, usually by throwing an error.
  - *Safe* — `add()` is only in the `Composite` class. Safer, but the client must check types.
- **Recursion** is the natural way to walk a composite tree.
- **Composite + Iterator / Visitor** — Often combined: iterator walks the tree, visitor does work on each node.
- **Java examples:** `java.awt.Container` holds `Component`s; `javax.swing.JComponent`; `java.io.File.listFiles()` returns files and folders.
- **Remember:** The key is that the **same interface** is used for leaves and composites.

## 11. Common Interview Questions

1. *What problem does Composite solve?* — Treating individual objects and groups uniformly in a tree.
2. *Transparent or safe Composite?* — Explain the trade-off between a uniform interface and type safety.
3. *Give a real example.* — File system folders, DOM, menus, org charts.
4. *How do you calculate the total cost of a composite?* — Loop over children, call the same method, add up the results (recursion).

## 12. Quick Summary

> **Leaf or group? Same interface. Same method call. The group does the adding for you.**
> Think: *"Ctrl+C on a folder copies everything inside it."*
