# Flyweight Design Pattern

> "A college library has 1 copy of 'Harry Potter' and 500 students 'reading' it. Nobody buys 500 copies, the library just shares the book and tracks who has it right now."

**Type:** Structural
**Difficulty:** Medium

---

## 1. Definition

**Flyweight** saves **memory** by sharing as much data as possible between many similar objects. The **shared part** (called *intrinsic state*) is stored once. The **unique part** (called *extrinsic state*) is passed in from outside each time it is needed.

In short: **share the common stuff, pass in the unique stuff.**

## 2. Real-World Example (Funny but true)

**The Chess Game (or a Forest of Trees).**

Imagine a game with 1 million trees in a forest. Each tree has:
- A **texture** (the bark image, a few MB of data) — same for all oak trees.
- A **colour** and **model** — same for all oak trees.
- A **position** (x, y) — **different** for every tree.

If each tree stores its own copy of the texture, the game needs gigabytes of RAM. With Flyweight, there is **one** `OakTexture` object shared by all oak trees. Each tree stores only its position and points to the shared texture.

Another funny example: **Chess pieces.** A game has 32 pieces but only 12 kinds (6 white, 6 black). Making 32 full copies is wasteful; the rules for "Knight" are the same for every knight.

| Real life | Code |
|---|---|
| The one shared library book | Flyweight object (shared, intrinsic state) |
| Each student's "currently reading" | Extrinsic state (passed in, not stored) |
| Library catalogue / desk | `FlyweightFactory` that gives out shared copies |
| 500 students, 1 book | 1000 trees, 1 texture |

## 3. When to Use It

- Your application creates **a huge number** of similar objects.
- Memory is a real problem (games, text editors, maps, particle systems).
- Most of the object's data can be **shared** or moved outside.

## 4. When NOT to Use It

- When the number of objects is small. The added complexity is not worth it.
- When almost every object has unique data. Nothing can be shared.
- When the code becomes hard to read because external state must be passed everywhere.

## 5. Structure

```
  Client ----> FlyweightFactory ----> returns shared Flyweight
  (passes           (cache/pool)          (intrinsic state only)
  extrinsic state)                         operation(extrinsicState)
                    Flyweight pool:
                    { "oak" -> OakTexture, "pine" -> PineTexture }
```

## 6. Java Code

```java
import java.util.HashMap;
import java.util.Map;

// Flyweight: shared intrinsic state (the tree type's texture and model)
class TreeType {
    private final String name;      // shared
    private final String color;     // shared
    private final String texture;   // shared, imagine this is 5 MB of data

    public TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }

    // extrinsic state (x, y) is passed in, not stored
    public void draw(int x, int y) {
        System.out.println("Drawing " + name + " (" + color + ", " + texture + ") at (" + x + "," + y + ")");
    }
}

// Factory: makes sure each tree type exists only once
class TreeFactory {
    private static final Map<String, TreeType> cache = new HashMap<>();

    public static TreeType getTreeType(String name, String color, String texture) {
        String key = name + "|" + color + "|" + texture;
        if (!cache.containsKey(key)) {
            System.out.println("  [creating new TreeType: " + name + "]");
            cache.put(key, new TreeType(name, color, texture));
        }
        return cache.get(key);
    }

    public static int countTypes() {
        return cache.size();
    }
}

// Context: each tree stores only its own unique data
class Tree {
    private final int x;
    private final int y;
    private final TreeType type;   // reference to the shared flyweight

    public Tree(int x, int y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }

    public void draw() {
        type.draw(x, y);
    }
}

public class Main {
    public static void main(String[] args) {
        Tree[] forest = new Tree[6];
        for (int i = 0; i < forest.length; i++) {
            TreeType oak = TreeFactory.getTreeType("Oak", "Green", "oak_bark.png");
            TreeType pine = TreeFactory.getTreeType("Pine", "Dark green", "pine_bark.png");
            forest[i] = new Tree(i * 10, i * 5, i % 2 == 0 ? oak : pine);
        }

        for (Tree t : forest) {
            t.draw();
        }
        System.out.println("Trees in forest: " + forest.length);
        System.out.println("Tree types stored in memory: " + TreeFactory.countTypes());
    }
}
```

**Output:**
```
  [creating new TreeType: Oak]
  [creating new TreeType: Pine]
Drawing Oak (Green, oak_bark.png) at (0,0)
Drawing Pine (Dark green, pine_bark.png) at (10,5)
Drawing Oak (Green, oak_bark.png) at (20,10)
Drawing Pine (Dark green, pine_bark.png) at (30,15)
Drawing Oak (Green, oak_bark.png) at (40,20)
Drawing Pine (Dark green, pine_bark.png) at (50,25)
Trees in forest: 6
Tree types stored in memory: 2
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class TreeType` | The **flyweight**. It holds data that many trees can share. |
| `private final String texture;` | Big shared data. Imagine this is megabytes of image data. |
| `public void draw(int x, int y)` | The position comes **from outside** (extrinsic state). The flyweight never stores it. |
| `class TreeFactory` | Manages the shared objects. It is the only place where a `TreeType` is created. |
| `private static final Map<String, TreeType> cache` | The pool: a map from a unique key to the shared object. `static` so there is one pool for the whole program. |
| `String key = name + "|" + color + "|" + texture;` | Builds a unique key so the same type is always found. |
| `if (!cache.containsKey(key))` | Checks if this tree type was already created. |
| `cache.put(key, new TreeType(...));` | Creates the type **only once** and stores it. |
| `return cache.get(key);` | Gives back the shared object — same object every time for the same key. |
| `class Tree` | The **context**. Each tree is small: just position plus a pointer to its type. |
| `private final TreeType type;` | Stores a reference, not a copy of the texture. This is the saving. |
| `type.draw(x, y);` | The tree passes its position to the shared flyweight. |
| `Tree[] forest = new Tree[6];` | Creates an array for 6 trees. |
| `TreeFactory.getTreeType("Oak", ...)` | Oak is requested six times, but created only once; later calls reuse it. |
| `i % 2 == 0 ? oak : pine` | Alternates oak and pine. |
| `new Tree(i * 10, i * 5, ...)` | Each tree gets its own unique position. |
| `TreeFactory.countTypes()` | Shows only **2** type objects exist, even for 6 trees. |

## 8. Real-World Scenarios

1. **Games** — Thousands of bullets, trees or soldiers share one model and texture each; only positions and health are per object.
2. **Text editors** — Each character `'a'` in a 1 MB document shares the same glyph and font data; only the position and colour are unique.
3. **Map applications** — Thousands of map markers with the same icon share one icon object.
4. **Java `String` pool** — `"hello"` used 1000 times in code is stored once in the string pool. This is flyweight-like sharing.
5. **Integer cache** — `Integer.valueOf(5)` returns a cached object for values from -128 to 127.
6. **Particle systems** — 100,000 snowflakes share one sprite and one physics rule, each with its own position.
7. **Ride-hailing app** — Thousands of cars of the same model share one `CarModelSpec` object; only location is per car.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Huge memory savings with many similar objects | More code: factories, separated state |
| Fewer objects to create and garbage collect | Harder to read; external state must be passed around |
| Improves performance for heavy objects | Shared objects must be **immutable** (or carefully handled) |
| | Pays off only when there are *many* objects |

## 10. Key Notes (Book Style)

- **Intrinsic state** = shared, stored in the flyweight, must be **immutable**. Example: tree texture, chess piece rules.
- **Extrinsic state** = unique, **not stored**, passed in as a parameter. Example: x, y position, the chess square.
- **Flyweight factory** — makes sure the same key always returns the same object. Often a `HashMap`.
- **Thread safety:** Shared immutable objects are safe. Mutable shared objects need synchronisation.
- **Flyweight vs Singleton:** Singleton allows one object total. Flyweight allows **many distinct** shared objects, one per unique intrinsic state.
- **Flyweight vs Prototype:** Prototype copies objects. Flyweight shares them.
- **Java examples:** `String` intern pool, `Integer.valueOf()`, `Boolean.valueOf()`.

## 11. Common Interview Questions

1. *What is the difference between intrinsic and extrinsic state?* — Intrinsic is shared and stored; extrinsic is unique and passed in.
2. *Why must flyweights be immutable?* — Because one change would affect every object that shares it.
3. *When do you use Flyweight?* — When there are huge numbers of similar objects and memory matters.
4. *Give a Java example.* — `Integer.valueOf` cache and the `String` intern pool.

## 12. Quick Summary

> **Share what is the same. Pass in what is different.**
> Think: *"One library copy of Harry Potter, 500 students reading it."*
