# State Design Pattern

> "A traffic light doesn't have a giant if-else of 'if red, do this; if yellow, do that'. It IS red, then it becomes green, then yellow. Each colour knows what comes next. Also, Mumbai drivers ignore all of them, but that's another pattern."

**Type:** Behavioral
**Difficulty:** Medium

---

## 1. Definition

**State** lets an object **change its behaviour when its internal state changes**. Instead of big `if/else` or `switch` blocks checking the state everywhere, each **state** is its own class that knows how to behave and which state comes next.

In short: **the object behaves according to its current state, and each state is a class.**

## 2. Real-World Example (Funny but true)

**The Vending Machine.**

A vending machine has states:
- **No coin inserted** — pressing a button does nothing ("Insert coin first").
- **Coin inserted** — pressing a button dispenses the item and returns to "No coin".
- **Out of stock** — inserting a coin gives it back ("Sorry, sold out").

The same action (`insertCoin()` or `pressButton()`) does **different things** depending on the state. The machine does not need a messy list of if-else checks; each state class handles its own rules.

| Real life | Code |
|---|---|
| "No coin" mode | `NoCoinState` |
| "Coin inserted" mode | `HasCoinState` |
| "Sold out" mode | `SoldOutState` |
| The machine itself | `VendingMachine` (context) |
| Pressing a button in each mode | `state.pressButton()` |

## 3. When to Use It

- An object's behaviour depends heavily on its **state**, with many `if (state == X)` checks.
- State transitions follow clear **rules** (e.g., order: placed → paid → shipped → delivered).
- You want to add a new state without changing old code.
- Examples: order lifecycle, traffic lights, game characters, network connections, document workflow.

## 4. When NOT to Use It

- When there are only two states and simple logic. A boolean is enough.
- When states do not change behaviour, only data. A plain enum with a field may be better.
- When the number of state classes becomes a burden for a small system.

## 5. Structure

```
   Context (VendingMachine)              State (interface)
   - state: State                        + insertCoin(ctx)
   + insertCoin()  --> state.insertCoin(this)  + pressButton(ctx)
   + pressButton() --> state.pressButton(this)        ^
   + setState(s)                                      |
                                    +-----------+-----+------+
                                    |           |            |
                               NoCoinState  HasCoinState  SoldOutState
                               (each decides its behaviour and next state)
```

## 6. Java Code

```java
// State interface: what every state must support
interface VendingState {
    void insertCoin(VendingMachine machine);
    void pressButton(VendingMachine machine);
}

// Context: the vending machine itself
class VendingMachine {
    private VendingState state;
    private int itemsLeft;

    VendingMachine(int itemsLeft) {
        this.itemsLeft = itemsLeft;
        this.state = itemsLeft > 0 ? new NoCoinState() : new SoldOutState();
    }

    void setState(VendingState state) { this.state = state; }
    int getItemsLeft()                { return itemsLeft; }
    void reduceStock()                { itemsLeft--; }

    void insertCoin()   { state.insertCoin(this); }
    void pressButton()  { state.pressButton(this); }
}

// Concrete state 1: no coin yet
class NoCoinState implements VendingState {
    public void insertCoin(VendingMachine m) {
        System.out.println("Coin accepted.");
        m.setState(new HasCoinState());
    }
    public void pressButton(VendingMachine m) {
        System.out.println("Insert a coin first!");
    }
}

// Concrete state 2: coin inserted, ready to dispense
class HasCoinState implements VendingState {
    public void insertCoin(VendingMachine m) {
        System.out.println("Coin already inserted. Press the button.");
    }
    public void pressButton(VendingMachine m) {
        System.out.println("Dispensing item...");
        m.reduceStock();
        if (m.getItemsLeft() > 0) {
            m.setState(new NoCoinState());
        } else {
            System.out.println("That was the last item!");
            m.setState(new SoldOutState());
        }
    }
}

// Concrete state 3: no items left
class SoldOutState implements VendingState {
    public void insertCoin(VendingMachine m) {
        System.out.println("Sorry, sold out. Coin returned.");
    }
    public void pressButton(VendingMachine m) {
        System.out.println("Sold out! Nothing to dispense.");
    }
}

public class Main {
    public static void main(String[] args) {
        VendingMachine machine = new VendingMachine(1);

        machine.pressButton();   // no coin yet
        machine.insertCoin();    // coin accepted
        machine.pressButton();   // dispenses the last item
        machine.insertCoin();    // now sold out
    }
}
```

**Output:**
```
Insert a coin first!
Coin accepted.
Dispensing item...
That was the last item!
Sorry, sold out. Coin returned.
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface VendingState { insertCoin(...); pressButton(...); }` | The **State** interface. Every state must answer both actions. |
| `class VendingMachine` | The **context**. It holds the current state and forwards the user's actions to it. |
| `private VendingState state;` | The current state object. Changing this object changes the behaviour. |
| `this.state = itemsLeft > 0 ? new NoCoinState() : new SoldOutState();` | Chooses the starting state based on stock. |
| `void setState(VendingState state)` | Lets state objects switch the machine to a new state. |
| `void insertCoin() { state.insertCoin(this); }` | The machine does not decide anything itself. It delegates to the current state. |
| `class NoCoinState implements VendingState` | Concrete state: no coin yet. |
| `m.setState(new HasCoinState());` | On a coin, this state moves the machine to "has coin". |
| `System.out.println("Insert a coin first!");` | In this state, pressing the button is not allowed. |
| `class HasCoinState implements VendingState` | Concrete state: ready to dispense. |
| `m.reduceStock();` | Removes one item from stock. |
| `if (m.getItemsLeft() > 0) { m.setState(new NoCoinState()); } else { ... SoldOutState ... }` | **The transition:** after dispensing, go back to "no coin" or to "sold out". |
| `class SoldOutState implements VendingState` | Concrete state: nothing left. |
| `machine.pressButton();` | Calls `NoCoinState.pressButton` → "Insert a coin first!". |
| `machine.insertCoin();` | Moves to `HasCoinState`. |
| `machine.pressButton();` | `HasCoinState` dispenses; stock becomes 0; moves to `SoldOutState`. |
| `machine.insertCoin();` | `SoldOutState` refuses. |

## 8. Real-World Scenarios

1. **Order lifecycle** — Placed → Paid → Shipped → Delivered (or Cancelled). Each step allows different actions.
2. **Media player** — Playing, Paused, Stopped. Pressing "play" behaves differently in each.
3. **Traffic light** — Red, Green, Yellow each define the next state.
4. **TCP connection** — Listen, SYN-Received, Established, Closed; the same packet means different things per state.
5. **Document workflow** — Draft → Under review → Approved → Published. Only reviewers can move from "Under review".
6. **Game character** — Idle, Running, Jumping, Attacking; pressing "attack" behaves differently while jumping.
7. **ATM** — Card inserted, PIN entered, transaction in progress, out of service.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Removes long `if/else` and `switch` blocks on state | More classes for a small number of states |
| Each state is easy to read and test | Transitions are spread across state classes |
| New states can be added without changing old ones | Context and states depend on each other |
| Makes state transitions explicit | Can be overkill for simple flags |

## 10. Key Notes (Book Style)

- **State vs Strategy:** Both look the same in code. Difference:
  - *State* — the object changes its **own** behaviour as it moves between states, and states often choose the **next** state.
  - *Strategy* — the **client** chooses the algorithm, and strategies usually do not change each other.
- **Who decides transitions?** Either the context, or the state objects themselves (as in the example). Letting states decide keeps rules local.
- **State objects can be shared** if they have no data (they are stateless) — like a singleton per state.
- **Real design tip:** Draw a state diagram first (boxes and arrows). Each box becomes a class.
- **Java examples:** `java.net.Socket`/`ServerSocket` lifecycle style, `javax.swing` button model states, and workflow engines.

## 11. Common Interview Questions

1. *What is the State pattern?* — Changing an object's behaviour by swapping its state object.
2. *State vs Strategy?* — State changes behaviour automatically as states transition; Strategy is picked by the client and stays put.
3. *Who controls state transitions?* — Either the context or the states; both designs are valid.
4. *What is the benefit?* — It removes large `if (state == ...)` blocks and makes new states easy to add.

## 12. Quick Summary

> **The machine has a mood. Each mood is a class. Moods decide what happens next.**
> Think: *"A vending machine that says 'insert coin first' until someone pays."*
