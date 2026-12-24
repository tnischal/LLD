# Mediator Design Pattern

> "A group chat for a school trip. Everyone sends messages to the group, not privately to 30 people. The group is the mediator, and nobody has to know everyone's phone number."

**Type:** Behavioral
**Difficulty:** Medium

---

## 1. Definition

**Mediator** defines an object that **controls how a set of objects communicate**. Objects no longer talk to each other directly. Each object talks only to the **mediator**, and the mediator decides who gets the message.

In short: **one middle person instead of everyone calling everyone.**

## 2. Real-World Example (Funny but true)

**The Air Traffic Control Tower.**

Imagine 50 airplanes near an airport. If every plane talked directly to every other plane ("Hey Flight 201, I'm landing on runway 2, are you clear?"), you would have 50 × 49 conversations, and crashes would happen.

Instead, every plane talks only to the **control tower**. The tower decides: "Flight 201, land now. Flight 305, wait in the air." The planes do not need to know each other exists.

| Real life | Code |
|---|---|
| Control tower | `Mediator` (e.g., `ChatRoom`, `ControlTower`) |
| Each airplane | `Colleague` (talks only to the mediator) |
| "Land on runway 2" | A message routed by the mediator |
| No direct plane-to-plane talk | Colleagues never reference each other |

## 3. When to Use It

- Many objects interact with each other in **complicated, tangled ways** (the "spaghetti" problem).
- Changing one object forces changes in many others.
- You want to reuse components in other contexts without their dependencies.
- Examples: chat rooms, UI forms where fields affect each other, air traffic control, workflow coordinators.

## 4. When NOT to Use It

- With only two or three objects that talk simply. A direct link is fine.
- When the mediator becomes a **God object** that knows all business logic.
- When the communication is a simple one-to-many notification. [Observer](Observer.md) may fit better.

## 5. Structure

```
   ColleagueA ---+                    +--- ColleagueC
                 |                    |
                 v                    v
              +-----------------------------+
              |   Mediator (ChatRoom)       |
              +-----------------------------+
                 ^                    ^
                 |                    |
   ColleagueB ---+                    +--- ColleagueD

   Colleagues NEVER talk directly. Everything goes through the Mediator.
```

## 6. Java Code

```java
import java.util.ArrayList;
import java.util.List;

// Mediator interface
interface ChatMediator {
    void send(String message, User from);
    void join(User user);
}

// Colleague: a user who only knows the mediator
class User {
    private final String name;
    private final ChatMediator chat;

    User(String name, ChatMediator chat) {
        this.name = name;
        this.chat = chat;
        chat.join(this);
    }

    String getName() { return name; }

    void send(String message) {
        System.out.println(name + " sends: " + message);
        chat.send(message, this);
    }

    void receive(String message, String fromName) {
        System.out.println("  -> " + name + " received from " + fromName + ": " + message);
    }
}

// Concrete mediator: decides who gets each message
class ClassGroupChat implements ChatMediator {
    private final List<User> members = new ArrayList<>();

    public void join(User user) {
        members.add(user);
        System.out.println(user.getName() + " joined the group.");
    }

    public void send(String message, User from) {
        for (User member : members) {
            if (member != from) {               // don't send to yourself
                member.receive(message, from.getName());
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ChatMediator group = new ClassGroupChat();

        User aarav = new User("Aarav", group);
        User diya = new User("Diya", group);
        User kabir = new User("Kabir", group);

        aarav.send("Bus leaves at 7 AM tomorrow!");
        kabir.send("Can someone bring the snacks?");
    }
}
```

**Output:**
```
Aarav joined the group.
Diya joined the group.
Kabir joined the group.
Aarav sends: Bus leaves at 7 AM tomorrow!
  -> Diya received from Aarav: Bus leaves at 7 AM tomorrow!
  -> Kabir received from Aarav: Bus leaves at 7 AM tomorrow!
Kabir sends: Can someone bring the snacks?
  -> Aarav received from Kabir: Can someone bring the snacks?
  -> Diya received from Kabir: Can someone bring the snacks?
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface ChatMediator { send(...); join(...); }` | The **mediator interface**: the rules for talking through the middle person. |
| `class User` | The **colleague**. It knows its own name and the mediator, but not the other users. |
| `private final ChatMediator chat;` | Each user holds only one reference: the mediator. |
| `chat.join(this);` (in constructor) | When a user is created, it registers itself with the mediator. |
| `void send(String message) { ... chat.send(message, this); }` | To talk, a user hands the message to the mediator, passing itself so the mediator knows the sender. |
| `void receive(String message, String fromName)` | The method the mediator calls to deliver a message. |
| `class ClassGroupChat implements ChatMediator` | The **concrete mediator**. It keeps the list of members and controls delivery. |
| `private final List<User> members` | The mediator knows everyone. Users do not. |
| `public void join(User user)` | Adds the user to the group and announces it. |
| `for (User member : members) { if (member != from) ... }` | The **routing logic**: send to everyone except the sender. The rule lives in one place. |
| `member.receive(message, from.getName());` | Delivers the message through the colleague's public method. |
| `ChatMediator group = new ClassGroupChat();` | Creates the middle person. |
| `new User("Aarav", group);` | Creates each user and connects them to the same group. |
| `aarav.send("Bus leaves...");` | Aarav's message is routed to Diya and Kabir by the mediator. |

## 8. Real-World Scenarios

1. **Chat rooms** — WhatsApp groups and Slack channels: users post to the room, the room delivers.
2. **Air traffic control** — Planes talk to the tower only.
3. **UI form dialogs** — Checking "Ship to same address" disables the billing address fields. The dialog (mediator) handles the rules, so the checkbox and the text fields do not know each other.
4. **Smart home hub** — The motion sensor tells the hub; the hub turns on the lights and the camera. Devices don't talk to each other.
5. **Chatbot/route controllers in an MVC app** — A controller coordinates the model and view so they do not depend on each other.
6. **Trading system** — Orders from many traders go to an exchange that matches buyers and sellers.
7. **Multiplayer game lobby** — Players send join/leave to the lobby server, which tells the other players.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Removes many-to-many dependencies | The mediator can become a huge, complex class |
| Each colleague is simpler and reusable | Central point of failure |
| Changing interactions happens in one place | Harder to see the whole flow if logic is spread out |
| Easier to test colleagues separately | |

## 10. Key Notes (Book Style)

- **Mediator vs Observer:** In Observer, the subject notifies many observers and they do not talk to each other. In Mediator, colleagues send messages through the mediator, and the mediator decides who receives them. Mediator can have two-way logic; Observer is usually one-way.
- **Mediator vs Facade:** Facade simplifies a subsystem for an outside client. Mediator coordinates objects that are **peers** of each other.
- **Keep the mediator focused:** It should coordinate, not hold the business logic itself.
- **Memory leaks:** Users must unregister (`leave()`) so the mediator does not keep them forever.
- **Java examples:** `java.util.concurrent.Exchanger`, the `Timer` class coordinating tasks, and Swing's `ActionListener` wiring in some designs.

## 11. Common Interview Questions

1. *What is a Mediator?* — An object that centralises communication between objects so they do not refer to each other.
2. *What problem does it solve?* — Tangled many-to-many dependencies.
3. *Mediator vs Observer?* — Mediator routes two-way communication; Observer broadcasts one-way notifications.
4. *What is the downside?* — The mediator can grow into a God object.

## 12. Quick Summary

> **Everyone talks to the middle person. The middle person decides who hears what.**
> Think: *"The air traffic control tower, not planes shouting at each other."*
