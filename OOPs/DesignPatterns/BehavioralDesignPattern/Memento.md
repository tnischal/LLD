# Memento Design Pattern

> "Playing a game and saving before the boss fight. If you die, you load the save and try again. The game doesn't need to know WHY you died, it just restores the snapshot."

**Type:** Behavioral
**Difficulty:** Medium

---

## 1. Definition

**Memento** lets you **capture and save an object's internal state** into a separate object (the **memento**), so you can **restore** the object to that state later — without breaking the object's encapsulation (outsiders still cannot read its private data).

In short: **take a snapshot, store it safely, and roll back when needed.**

## 2. Real-World Example (Funny but true)

**The Video Game Save Point.**

You are playing a game. Before the dragon fight, you visit the save point:
- The game takes a **snapshot** of your health, coins, sword and position.
- It stores this snapshot in a **save file** (the memento).
- You fight the dragon and lose badly.
- You load the save. Your health, coins, sword and position return to exactly what they were.

The save file is just a box. You cannot open it and edit the coins. Only the game (the **originator**) knows how to read and restore it. The **caretaker** (the save-file manager) stores the boxes but never looks inside.

| Real life | Code |
|---|---|
| The game world (you, your sword) | `Originator` (the object whose state is saved) |
| Save file | `Memento` (immutable snapshot) |
| Save-slot manager | `Caretaker` (stores mementos, never opens them) |
| "Save" / "Load" | `save()` / `restore()` |

## 3. When to Use It

- You need **undo / rollback / checkpoints**.
- You want to save state but must **keep the object's internals private**.
- You need to restore a previous version of an object (drafts, transactions, games).

## 4. When NOT to Use It

- When the state is huge and saved very often: memory usage grows fast.
- When the object's state is simple and can be undone with a single `Command` (see [Command](Command.md)).
- When saving state would expose secrets that should not be stored.

## 5. Structure

```
   Originator                     Memento                    Caretaker
   - state                        - state (immutable)        - list of mementos
   + save()  ----creates---->     (only Originator          + undo() -> asks
   + restore(memento) <----------  can read it)                 originator to restore
```

## 6. Java Code

```java
import java.util.ArrayDeque;
import java.util.Deque;

// Memento: an immutable snapshot of the game's state
class SaveState {
    private final int health;
    private final int coins;
    private final String level;

    SaveState(int health, int coins, String level) {
        this.health = health;
        this.coins = coins;
        this.level = level;
    }

    // Package-private getters: only the Game class (same package) reads these
    int getHealth() { return health; }
    int getCoins()  { return coins; }
    String getLevel() { return level; }
}

// Originator: the game whose state we want to save
class Game {
    private int health;
    private int coins;
    private String level;

    Game(int health, int coins, String level) {
        this.health = health;
        this.coins = coins;
        this.level = level;
    }

    void play(int damage, int coinsFound, String newLevel) {
        health -= damage;
        coins += coinsFound;
        level = newLevel;
        System.out.println("Playing: health=" + health + ", coins=" + coins + ", level=" + level);
    }

    SaveState save() {
        System.out.println("  [Game saved]");
        return new SaveState(health, coins, level);
    }

    void restore(SaveState s) {
        health = s.getHealth();
        coins = s.getCoins();
        level = s.getLevel();
        System.out.println("  [Game restored]");
    }
}

// Caretaker: keeps the save slots, never reads inside them
class SaveManager {
    private final Deque<SaveState> slots = new ArrayDeque<>();

    void push(SaveState state) { slots.push(state); }

    SaveState pop() { return slots.isEmpty() ? null : slots.pop(); }
}

public class Main {
    public static void main(String[] args) {
        Game game = new Game(100, 0, "Forest");
        SaveManager saves = new SaveManager();

        game.play(10, 5, "Forest");
        saves.push(game.save());               // checkpoint before the boss

        game.play(90, 20, "Dragon Cave");      // the boss fight goes badly

        SaveState last = saves.pop();
        if (last != null) {
            game.restore(last);                // back to the checkpoint
        }
        game.play(15, 2, "Dragon Cave");       // try again
    }
}
```

**Output:**
```
Playing: health=90, coins=5, level=Forest
  [Game saved]
Playing: health=0, coins=25, level=Dragon Cave
  [Game restored]
Playing: health=75, coins=7, level=Dragon Cave
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class SaveState` | The **memento**: a snapshot of the important data. |
| `private final int health;` (and coins, level) | `final` makes the snapshot **immutable** — once saved, it cannot be changed. |
| `int getHealth() { ... }` | Package-private: visible only to classes in the same package (the `Game`). Outside code cannot read the save data. |
| `class Game` | The **originator**: the object whose state we save and restore. |
| `void play(int damage, int coinsFound, String newLevel)` | Changes the game's state, like a real game turn. |
| `SaveState save()` | Creates a new memento holding the current values. The game does not hand out its internals, only the snapshot. |
| `return new SaveState(health, coins, level);` | Copies the values into a fresh, immutable snapshot. |
| `void restore(SaveState s)` | Reads the snapshot and writes its values back into the game. |
| `class SaveManager` | The **caretaker**. It keeps the snapshots in a stack (last saved, first loaded). |
| `void push(SaveState state)` / `SaveState pop()` | Store and take out snapshots. The manager never looks at health or coins. |
| `game.play(10, 5, "Forest");` | Health becomes 90, coins 5. |
| `saves.push(game.save());` | Checkpoint saved before the boss. |
| `game.play(90, 20, "Dragon Cave");` | Health becomes 0 (a disaster). |
| `SaveState last = saves.pop();` | Retrieve the latest checkpoint. |
| `game.restore(last);` | Health 90, coins 5, level Forest return. |
| `game.play(15, 2, "Dragon Cave");` | Try the boss again with the restored state. |

## 8. Real-World Scenarios

1. **Text editor undo** — Each document version is a snapshot (or diff) that can be restored.
2. **Video games** — Save points, checkpoints, and "restart from last level".
3. **Database transactions** — Savepoints in SQL let you roll back to a point without rolling back the whole transaction.
4. **Graphics editors** — Photoshop's "History" panel lets you jump back to any previous state.
5. **Form drafts** — A long job application autosaves a draft; "Restore draft" loads it.
6. **Git** — Each commit is a snapshot; `git reset` restores an earlier one.
7. **Java serialization** — Saving object state to a file and loading it later (similar idea, different purpose).

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Restores state without exposing internals | Memory cost of storing many snapshots |
| Simplifies the originator (it does not manage history) | Caretaker can be heavy if mementos are large |
| Clean rollback and checkpoint support | Copying complex state can be tricky (deep copy) |
| Keeps encapsulation intact | Frequent saving can slow down the app |

## 10. Key Notes (Book Style)

- **Three roles:**
  - *Originator* — creates a memento from its state and restores from one.
  - *Memento* — stores the state; should be immutable and hide details from others.
  - *Caretaker* — keeps mementos and decides when to save or restore, but never looks inside.
- **Encapsulation is the main goal.** The caretaker must not read or change state.
- **Narrow vs wide interface:** The caretaker sees a *narrow* interface (no methods). The originator sees the *wide* one (can read everything). Java often uses a private inner class for this.
- **Memento + Command:** Commands can store mementos to support undo of complex actions.
- **Memory tip:** Store only what is needed, or store *differences* (deltas) instead of full copies.
- **Java examples:** `java.io.Serializable` used for snapshots; `javax.swing.undo.UndoManager` (undo history in editors).

## 11. Common Interview Questions

1. *What is the Memento pattern?* — Saving and restoring an object's state without breaking its encapsulation.
2. *Who is responsible for storing snapshots?* — The caretaker.
3. *Why is the memento immutable?* — So nothing can change the saved state after it is taken.
4. *Memento vs Command for undo?* — Command reverses an action; Memento restores a whole saved state.

## 12. Quick Summary

> **Snapshot the state. Keep it sealed. Restore it when you lose.**
> Think: *"Save before the boss, load when you die."*
