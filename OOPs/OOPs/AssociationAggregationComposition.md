# Association, Aggregation and Composition

> "A teacher teaches students (association). A school has teachers, but teachers can move to another school (aggregation). A house has rooms, and when the house is demolished, the rooms go with it (composition)."

**Concept:** How objects are connected (relationships between classes)
**Difficulty:** Easy to Medium

---

## 1. Definition

These are three ways one class can be **linked** to another. They differ in how strong the link is and who owns the other object's lifetime.

| Relationship | Meaning | Lifetime | Phrase |
|---|---|---|---|
| **Association** | Objects know about each other | Independent | "uses a" |
| **Aggregation** | A whole has parts, parts can exist alone | Independent | "has a (weak)" |
| **Composition** | A whole owns its parts, parts die with it | Dependent | "owns a (strong)" |

In short: **association = knows, aggregation = has (can leave), composition = owns (cannot leave).**

## 2. Real-World Example (Funny but true)

**The Teacher, the School, and the Classroom.**

- **Association:** A student *talks to* a teacher. They know each other, but neither owns the other. Either can leave the conversation.
- **Aggregation:** A **school** has **teachers**. If the school closes, the teachers still exist; they just go find another school. Teachers are a *weak* part.
- **Composition:** A **house** has **rooms**. If the house is demolished, the rooms are gone too. A room cannot exist without its house. That is a *strong* part.

| Real life | Relationship | Code |
|---|---|---|
| Student asks teacher a question | Association | Object reference passed as a method argument |
| School has teachers | Aggregation | Object stored in a field, created outside |
| House has rooms | Composition | Object created inside the owner |

## 3. When to Use Each

- **Association** — two classes collaborate but neither owns the other (a `Driver` uses a `Car`).
- **Aggregation** — a group holds members that exist independently (a `Team` has `Player`s who may join another team).
- **Composition** — the part is meaningless without the whole (an `Order` owns its `OrderLine`s).

## 4. Common Mistakes

- Using inheritance for "has-a" relationships. A `Car` **has an** `Engine`; it is not an `Engine`. Use composition or aggregation (see [Inheritance](Inheritance.md)).
- Making everything composition, so parts that should be shareable cannot be reused.

## 5. Java Code

```java
import java.util.ArrayList;
import java.util.List;

// Independent class (exists on its own)
class Teacher {
    final String name;
    Teacher(String name) { this.name = name; }
}

// ---------- ASSOCIATION: a Student uses a Teacher only in a method ----------
class Student {
    final String name;
    Student(String name) { this.name = name; }

    void askQuestion(Teacher t, String question) {
        System.out.println(name + " asks " + t.name + ": " + question);
    }
}

// ---------- AGGREGATION: School HAS teachers, but they were created outside ----------
class School {
    final String name;
    private final List<Teacher> teachers = new ArrayList<>();

    School(String name) { this.name = name; }

    void hire(Teacher t) { teachers.add(t); }   // passed in, not created here

    int teacherCount() { return teachers.size(); }
}

// ---------- COMPOSITION: House OWNS rooms, creates them itself ----------
class House {
    private final List<Room> rooms = new ArrayList<>();

    House() {
        rooms.add(new Room("Kitchen"));      // created inside, lives and dies with the house
        rooms.add(new Room("Bedroom"));
    }

    void showRooms() {
        for (Room r : rooms) System.out.println("  Room: " + r.name);
    }
}

class Room {
    final String name;
    Room(String name) { this.name = name; }
}

public class Main {
    public static void main(String[] args) {
        // Association
        Teacher mrsSharma = new Teacher("Mrs. Sharma");
        Student aarav = new Student("Aarav");
        aarav.askQuestion(mrsSharma, "Is a Singleton really needed?");

        // Aggregation
        School school = new School("Sunrise School");
        school.hire(mrsSharma);
        System.out.println(school.name + " has " + school.teacherCount() + " teacher(s)");

        // Composition
        House house = new House();
        System.out.println("House rooms:");
        house.showRooms();
    }
}
```

**Output:**
```
Aarav asks Mrs. Sharma: Is a Singleton really needed?
Sunrise School has 1 teacher(s)
House rooms:
  Room: Kitchen
  Room: Bedroom
```

## 6. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Teacher { final String name; ... }` | An independent object. It can exist on its own. |
| `class Student` / `askQuestion(Teacher t, String question)` | **Association:** the teacher is only a parameter. The student does not keep a reference to it. |
| `t.name` inside `askQuestion` | The student reads the teacher's name while the method runs. |
| `class School { private final List<Teacher> teachers = ...; }` | **Aggregation:** the school stores teachers in a field. |
| `void hire(Teacher t) { teachers.add(t); }` | The teacher is created **outside** and passed in. The school does not own its creation. |
| `class House { private final List<Room> rooms; }` | **Composition:** the house stores rooms. |
| `House() { rooms.add(new Room("Kitchen")); ... }` | The house **creates** its rooms itself. Rooms are not shared with the outside. |
| `private final List<Room> rooms` (private) | Nobody outside can take a room away and keep it alive. This shows ownership. |
| `aarav.askQuestion(mrsSharma, "...")` | Association in action: the link exists only during the call. |
| `school.hire(mrsSharma);` | The school now has a teacher. The teacher still exists independently. |
| `new House();` | Creating the house also creates the rooms. Destroying the house makes the rooms unreachable. |

## 7. Real-World Scenarios

1. **Association:** A `Doctor` treats a `Patient`; `Driver` drives a `Car` (the car is passed in).
2. **Aggregation:** A `Playlist` contains `Song`s that also exist in the library; deleting the playlist keeps the songs.
3. **Aggregation:** A `Library` has `Book`s; books can be lent to other libraries.
4. **Composition:** An `Order` owns its `OrderItem`s; deleting the order deletes its items.
5. **Composition:** A `Car` owns its `Engine`, created with the car.
6. **Composition:** A `Document` owns its `Paragraph`s and `Image`s.
7. **Composition:** A `Game` owns its `Level`s and `Player` save data.

## 8. Key Notes (Book Style)

- **Association** is the general word; aggregation and composition are special kinds.
- **UML symbols:** Association = plain line; Aggregation = hollow diamond on the whole's side; Composition = filled diamond on the whole's side.
- **Multiplicity:** `1`, `0..1`, `1..*`, `*` describes how many objects are linked (one student, many teachers).
- **Ownership rule of thumb:** If the whole **creates** the part, it is composition. If the part is **passed in**, it is aggregation or association.
- **Direction:** Association can be one-way or two-way. Two-way links are harder to maintain.
- **Why it matters:** These choices decide who is responsible for cleanup and who may change the part.

## 9. Common Interview Questions

1. *Association vs aggregation vs composition?* — Association: knows. Aggregation: has (independent lifetime). Composition: owns (dependent lifetime).
2. *Give a composition example.* — House and rooms, Order and OrderItems.
3. *Why prefer composition over inheritance?* — It is more flexible; you can change parts at runtime and avoid tight coupling.
4. *What is the UML difference?* — Hollow diamond for aggregation, filled diamond for composition.

## 10. Quick Summary

> **Knows** (association) — **Has, can leave** (aggregation) — **Owns, dies together** (composition).
> Think: *"A teacher knows a student, a school has teachers, a house owns its rooms."*
