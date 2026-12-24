# Encapsulation

Encapsulation means an object owns its data **and** the rules about that data, so no outside code can put it in an invalid state. `private` is only the tool for getting there.

## Example: a stock position

### Without real encapsulation

```java
class Position {
    private int shares;
    private BigDecimal totalCost;
    // getters and setters for both
}

// Every caller has to know the rules:
p.setShares(p.getShares() - 50);   // may go negative, and totalCost is now wrong
```

The fields are private, but the setters make them effectively public.

### With encapsulation

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public final class Position {
    private int shares;
    private BigDecimal totalCost = BigDecimal.ZERO;

    public void buy(int qty, BigDecimal price) {
        if (qty <= 0 || price.signum() <= 0)
            throw new IllegalArgumentException("qty and price must be positive");
        shares += qty;
        totalCost = totalCost.add(price.multiply(BigDecimal.valueOf(qty)));
    }

    public void sell(int qty) {
        if (qty <= 0 || qty > shares)
            throw new IllegalArgumentException("invalid sell quantity");
        int left = shares - qty;
        totalCost = totalCost.multiply(BigDecimal.valueOf(left))
                .divide(BigDecimal.valueOf(shares), 4, RoundingMode.HALF_UP);
        shares = left;
    }

    public int shares() { return shares; }
    public BigDecimal costBasis() { return totalCost; }
}
```

## Key ideas

### 1. Bundle data and logic

The code that changes `shares` lives beside `shares`. If callers get values, calculate, then set them back, that logic belongs inside the class. This is called "Tell, Don't Ask".

### 2. Keep invariants safe

An invariant is a rule that is always true, such as "shares are never negative" or "shares and cost change together". Validate in constructors and methods, before changing any field, so a failure never leaves a half-updated object.

### 3. Reduce coupling

Callers depend on what the object does (`buy`, `sell`), not how it stores things. A rule change then touches one class instead of every caller.

### 4. Avoid needless getters and setters

- Start with none, and add a getter only when a caller really needs the value.
- Replace setters with named actions: `cancel()` rather than `setStatus(CANCELLED)`.
- Make fields `final` where you can.
- Don't leak mutable internals. Return `List.copyOf(trades)`, not `trades`, and copy lists passed into constructors too.
- Plain data carriers such as DTOs are fine as records, because they have no changing state to protect.

### 5. Change internals safely

You could later replace both fields with a `List<Trade>` and calculate `shares()` and `costBasis()` from it, and no caller would change.

The limit is behavior: switching from average cost to FIFO keeps the signatures but returns different numbers, so that would still break callers.

## Interview check

"If I change this field's type, how many files change?" Ideally, one.

## Practice

A `Portfolio` holds cash and a `Map<String, Position>`, and has a `getPositions()` method that returns the map. What can go wrong, and which methods would you expose instead?
