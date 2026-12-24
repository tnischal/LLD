# Observer Design Pattern

> "You subscribe to your favourite YouTuber's channel. You don't refresh their page every 5 minutes. When they upload, the bell rings and you get notified. They don't even know your name."

**Type:** Behavioral
**Difficulty:** Easy to Medium

---

## 1. Definition

**Observer** defines a **one-to-many relationship**: when one object (the **subject**) changes state, all the objects that depend on it (the **observers**) are **notified automatically**. The subject does not need to know what the observers do.

In short: **subscribe to a publisher; when something happens, everybody subscribed gets a call.**

## 2. Real-World Example (Funny but true)

**The YouTube Channel and the Subscribers.**

Carry Minati (imagine a fictional creator, "Techie Tanu") uploads a video. Thousands of subscribers want to know:
- Subscribers click **Subscribe** (they register as observers).
- When Tanu uploads, YouTube sends a notification to all of them (the subject notifies).
- Each subscriber decides what to do: watch, ignore, or comment "first!" (each observer reacts in its own way).
- Tanu does not keep a personal list of "what each fan will do." She only uploads.
- A fan can **unsubscribe** at any time (removing the observer).

| Real life | Code |
|---|---|
| The YouTube channel | `Subject` (e.g., `YouTubeChannel`) |
| Subscribers | `Observer` objects |
| Clicking "Subscribe" | `subscribe(observer)` |
| Clicking "Unsubscribe" | `unsubscribe(observer)` |
| Bell notification | `notifyObservers()` |

## 3. When to Use It

- A change in one object must update **several other objects**, and you do not know how many in advance.
- You want to keep classes **loosely coupled**: the subject should not know the details of observers.
- Examples: event handling, pub/sub messaging, live price updates, UI data binding.

## 4. When NOT to Use It

- When there is only one dependent object. A direct call is simpler.
- When notification chains cause unexpected cascades of updates (hard to debug).
- When the order of notification matters a lot, and the observers depend on each other.
- Memory leaks happen if observers never unsubscribe.

## 5. Structure

```
   Subject (interface)               Observer (interface)
   + subscribe(o)                    + update(data)
   + unsubscribe(o)                        ^
   + notifyObservers()                     |
        ^                         +--------+---------+
        |                         |                  |
   ConcreteSubject           ConcreteObserverA   ConcreteObserverB
   (state changes)           (reacts)            (reacts)
        |                         ^                  ^
        +--- for each observer: observer.update() ---+
```

## 6. Java Code

```java
import java.util.ArrayList;
import java.util.List;

// Observer: anyone who wants to be notified
interface Subscriber {
    void onNewVideo(String title);
}

// Subject: the channel that publishes new videos
class YouTubeChannel {
    private final String channelName;
    private final List<Subscriber> subscribers = new ArrayList<>();

    YouTubeChannel(String channelName) {
        this.channelName = channelName;
    }

    void subscribe(Subscriber s)   { subscribers.add(s); }
    void unsubscribe(Subscriber s) { subscribers.remove(s); }

    void uploadVideo(String title) {
        System.out.println("\n[" + channelName + " uploaded: \"" + title + "\"]");
        notifySubscribers(title);
    }

    private void notifySubscribers(String title) {
        for (Subscriber s : subscribers) {
            s.onNewVideo(title);
        }
    }
}

// Concrete observers
class Fan implements Subscriber {
    private final String name;

    Fan(String name) { this.name = name; }

    public void onNewVideo(String title) {
        System.out.println("  " + name + ": Bell rang! Watching \"" + title + "\" now.");
    }
}

class Student implements Subscriber {
    public void onNewVideo(String title) {
        System.out.println("  Student: Will watch after the exam... maybe.");
    }
}

public class Main {
    public static void main(String[] args) {
        YouTubeChannel tanu = new YouTubeChannel("Techie Tanu");

        Fan ravi = new Fan("Ravi");
        Fan meera = new Fan("Meera");
        Student kabir = new Student();

        tanu.subscribe(ravi);
        tanu.subscribe(meera);
        tanu.subscribe(kabir);

        tanu.uploadVideo("Java in 10 minutes");

        tanu.unsubscribe(meera);            // Meera leaves the channel
        tanu.uploadVideo("Design Patterns Explained");
    }
}
```

**Output:**
```

[Techie Tanu uploaded: "Java in 10 minutes"]
  Ravi: Bell rang! Watching "Java in 10 minutes" now.
  Meera: Bell rang! Watching "Java in 10 minutes" now.
  Student: Will watch after the exam... maybe.

[Techie Tanu uploaded: "Design Patterns Explained"]
  Ravi: Bell rang! Watching "Design Patterns Explained" now.
  Student: Will watch after the exam... maybe.
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Subscriber { void onNewVideo(String title); }` | The **observer interface**. Anything that wants updates must have this method. |
| `class YouTubeChannel` | The **subject**. It publishes events. |
| `private final List<Subscriber> subscribers = new ArrayList<>();` | The subject keeps a list of observers. It only knows they implement `Subscriber`. |
| `void subscribe(Subscriber s) { subscribers.add(s); }` | Adds an observer to the list. |
| `void unsubscribe(Subscriber s) { subscribers.remove(s); }` | Removes an observer. Important to prevent memory leaks. |
| `void uploadVideo(String title)` | The state change: a new video appears. |
| `notifySubscribers(title);` | Right after the change, the subject notifies everyone. |
| `private void notifySubscribers(String title)` | Loops through the list and calls each observer. |
| `s.onNewVideo(title);` | The subject calls the same method on every observer. Each reacts differently. |
| `class Fan implements Subscriber` | A concrete observer with a name. |
| `class Student implements Subscriber` | Another observer with its own reaction. The channel does not care. |
| `tanu.subscribe(ravi);` | Ravi, Meera and Kabir sign up for updates. |
| `tanu.uploadVideo("Java in 10 minutes");` | All three are notified at once. |
| `tanu.unsubscribe(meera);` | Meera leaves; she is not notified next time. |
| `tanu.uploadVideo("Design Patterns Explained");` | Only Ravi and Kabir receive it. |

## 8. Real-World Scenarios

1. **Stock price app** — When a stock price changes, every open screen, alert and chart updates.
2. **Weather app** — A weather station publishes temperature; phone widgets, notifications and charts subscribe.
3. **Food delivery tracking** — When the order status changes to "Out for delivery", the app, the SMS service and the email service are all notified.
4. **GUI buttons** — `button.addActionListener(...)`: clicking notifies all listeners.
5. **Model-View architecture** — When the data model changes, all views showing it are refreshed.
6. **Chat app notifications** — When a new message arrives, the chat window, the badge counter and the sound player react.
7. **Java built-ins** — `PropertyChangeListener` in JavaBeans, and `java.util.Observer`/`Observable` (old, now deprecated in favour of `Flow` and reactive libraries).

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Loose coupling between subject and observers | Observers are notified in an unpredictable order |
| Easy to add new observers without changing the subject | Memory leaks if observers are not removed |
| Supports broadcast communication | Chains of updates can be hard to debug |
| Follows Open/Closed Principle | Can cause performance issues with many observers |

## 10. Key Notes (Book Style)

- **Push vs Pull model:**
  - *Push* — the subject sends the data to observers (`onNewVideo(title)`).
  - *Pull* — the subject only says "something changed", and observers ask for details (`subject.getTitle()`).
- **Observer vs Mediator:** Observer = one-way broadcast from subject to observers. Mediator = two-way coordination through a central object.
- **Observer vs Pub/Sub:** Observer usually means the subject knows its observers directly. In pub/sub, a message broker sits in the middle and the publisher does not know subscribers at all.
- **Thread safety:** Use `CopyOnWriteArrayList` if subscribers are added or removed while notifications run.
- **Java examples:** `ActionListener` in Swing, `PropertyChangeSupport`, `java.util.concurrent.Flow` (Reactive Streams in Java 9+).

## 11. Common Interview Questions

1. *What is the Observer pattern?* — A one-to-many dependency where observers are updated when the subject changes.
2. *Push or pull?* — Push sends data; pull sends only a notification and observers fetch what they need.
3. *What is a common bug with Observer?* — Forgetting to unsubscribe, which leaks memory.
4. *Observer vs Mediator?* — Observer broadcasts one-way; Mediator coordinates two-way.

## 12. Quick Summary

> **Subscribe once. Get notified every time. Unsubscribe when you're done.**
> Think: *"Hit the bell icon, and the channel tells you when a new video drops."*
