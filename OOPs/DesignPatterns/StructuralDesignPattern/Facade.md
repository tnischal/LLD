# Facade Design Pattern

> "Ordering food on Swiggy: you tap one button 'Place Order'. Behind it, 15 systems wake up, argue, and somehow your biryani arrives. You never see them."

**Type:** Structural
**Difficulty:** Easy

---

## 1. Definition

**Facade** provides **one simple interface** in front of a **complicated set of classes** (a subsystem). The client talks only to the facade, and the facade talks to all the complicated parts.

In short: **a simple front door to a messy building.**

## 2. Real-World Example (Funny but true)

**Ordering a Movie Night.**

To watch a movie at home, you must:
1. Turn on the TV.
2. Turn on the sound system and set it to surround mode.
3. Dim the lights to 20%.
4. Start the streaming box and log in.
5. Pick the movie and press play.
6. Close the curtains.

That is six separate remotes and buttons. Now imagine a single button labelled **"Movie Night"**. One press does all six steps in the right order. That button is the **facade**. You can still use the individual remotes if you want to, but most of the time you just press Movie Night.

| Real life | Code |
|---|---|
| "Movie Night" button | `MovieFacade.watchMovie()` |
| TV, lights, sound, streaming box | Subsystem classes |
| Right order of steps | Logic inside the facade |
| Remotes still exist | Subsystem classes remain public if needed |

## 3. When to Use It

- You have a **complicated subsystem** with many classes that must be used in a specific order.
- You want to give **beginners** or **other teams** an easy entry point.
- You want to **decouple** the client from the internals so you can change them later.
- You want to **layer** a system (for example, service layer over repositories).

## 4. When NOT to Use It

- When the subsystem is already simple. A facade would just be extra code.
- When the facade grows into a **God class** that does everything. Keep it focused.
- When clients genuinely need fine-grained control; hiding the subsystem then frustrates them.

## 5. Structure

```
     Client
       |
       v
   +--------+        +---------------+
   | Facade |------->| SubsystemA    |
   |        |------->| SubsystemB    |
   |        |------->| SubsystemC    |
   +--------+        +---------------+
  (simple API)       (many complex classes)
```

## 6. Java Code

```java
// Subsystem classes (complicated parts)
class Tv {
    void on()  { System.out.println("TV: ON"); }
    void off() { System.out.println("TV: OFF"); }
}

class SoundSystem {
    void on()  { System.out.println("Sound: ON"); }
    void setSurroundMode() { System.out.println("Sound: surround mode set"); }
    void off() { System.out.println("Sound: OFF"); }
}

class Lights {
    void dim(int percent) { System.out.println("Lights dimmed to " + percent + "%"); }
    void on() { System.out.println("Lights: ON"); }
}

class StreamingBox {
    void login(String user) { System.out.println("Streaming: logged in as " + user); }
    void play(String movie) { System.out.println("Streaming: playing '" + movie + "'"); }
}

// Facade: one simple method that coordinates everything
class MovieNightFacade {
    private final Tv tv = new Tv();
    private final SoundSystem sound = new SoundSystem();
    private final Lights lights = new Lights();
    private final StreamingBox box = new StreamingBox();

    public void watchMovie(String user, String movie) {
        System.out.println("--- Starting movie night ---");
        lights.dim(20);
        tv.on();
        sound.on();
        sound.setSurroundMode();
        box.login(user);
        box.play(movie);
        System.out.println("--- Enjoy the movie! ---");
    }

    public void endMovieNight() {
        box.play("(stopped)");
        sound.off();
        tv.off();
        lights.on();
        System.out.println("--- Movie night over ---");
    }
}

public class Main {
    public static void main(String[] args) {
        MovieNightFacade home = new MovieNightFacade();
        home.watchMovie("Nischal", "Interstellar");
        home.endMovieNight();
    }
}
```

**Output:**
```
--- Starting movie night ---
Lights dimmed to 20%
TV: ON
Sound: ON
Sound: surround mode set
Streaming: logged in as Nischal
Streaming: playing 'Interstellar'
--- Enjoy the movie! ---
Streaming: playing '(stopped)'
Sound: OFF
TV: OFF
Lights: ON
--- Movie night over ---
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `class Tv`, `class SoundSystem`, `class Lights`, `class StreamingBox` | The **subsystem**. Each class does one small, specific job. Client code could use them directly, but it would be messy. |
| `class MovieNightFacade {` | The **facade**. It is the only class the client needs to know. |
| `private final Tv tv = new Tv();` | The facade creates and owns the subsystem objects. Clients never see them. |
| `public void watchMovie(String user, String movie) {` | One simple method that represents the whole task. |
| `lights.dim(20);` | First step: dim the lights. The facade knows this order. |
| `tv.on(); sound.on(); sound.setSurroundMode();` | Turns on the TV and sound in the correct order. |
| `box.login(user); box.play(movie);` | Logs in and starts the film. |
| `public void endMovieNight()` | A second simple method for the reverse steps. Again, the client does not need to know the details. |
| `MovieNightFacade home = new MovieNightFacade();` | In `main`, the client creates only the facade. |
| `home.watchMovie("Nischal", "Interstellar");` | One call starts everything. The client does not touch the TV, sound or lights. |
| `home.endMovieNight();` | One call shuts everything down. |

## 8. Real-World Scenarios

1. **Swiggy / Zomato "Place Order"** — Behind one button: cart check, payment, restaurant notification, delivery partner assignment, SMS.
2. **Bank "Transfer Money"** — One call checks balance, fraud rules, updates two accounts, writes an audit log and sends a confirmation.
3. **Computer "Start"** — `computer.start()` hides BIOS check, memory test, loading the OS and starting services.
4. **Service layer in web apps** — `OrderService.placeOrder()` hides inventory, payment, shipping and email services from the controller.
5. **Compiler** — A `Compiler.compile(file)` facade hides lexer, parser, optimiser and code generator.
6. **Hotel check-in** — The receptionist's one action hides room allocation, key card creation, billing setup and breakfast booking.
7. **Java `java.util.logging`** and **`java.nio.file.Files`** — `Files.readAllLines(path)` hides channels, buffers and charset decoding.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Simple, easy-to-use API | Can become a God class if it grows too big |
| Reduces coupling between client and subsystem | Hides useful features from clients who need them |
| Makes the system easier to layer and test | One more class to maintain |
| Subsystem can change without breaking clients | |

## 10. Key Notes (Book Style)

- **Facade does not forbid direct access.** The subsystem stays public. The facade is a **convenience**, not a lock.
- **Facade vs Adapter:** Adapter makes *one* incompatible class match *one* expected interface. Facade makes a *whole subsystem* easier to use with a *new* interface.
- **Facade vs Mediator:** Facade is one-way (client → subsystem). Mediator lets colleague objects talk to each other through the mediator.
- **Facade vs Proxy:** Proxy has the same interface as the real object. Facade has a *different*, simpler interface.
- **Keep it thin:** A facade should delegate work, not contain all business logic.
- **Layered architecture** is built from facades: each layer exposes a facade to the layer above.

## 11. Common Interview Questions

1. *What problem does Facade solve?* — A complicated subsystem that is hard to use correctly.
2. *Does Facade hide the subsystem completely?* — No. It is a simplified entry point; the subsystem stays accessible.
3. *Facade vs Adapter?* — Facade simplifies many classes; Adapter converts one interface.
4. *Give a real example.* — A service class in Spring that coordinates several repositories, or `Files` in NIO.

## 12. Quick Summary

> **Many complicated parts. One simple button.**
> Think: *"Movie Night" — one tap, six steps, zero stress.*
