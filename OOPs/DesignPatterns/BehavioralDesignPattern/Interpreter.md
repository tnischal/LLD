# Interpreter Design Pattern

> "Your calculator app understands '2 + 3 * 4'. A chatbot understands 'remind me tomorrow at 5'. Each sentence is broken into small pieces, and each piece knows what it means."

**Type:** Behavioral
**Difficulty:** Hard (but the idea is simple once you see the tree)

---

## 1. Definition

**Interpreter** defines a **grammar** for a simple language and provides an **interpreter** that understands sentences written in that language. Each grammar rule becomes a **class**, and a sentence becomes a **tree of objects**. To run the sentence, you ask the tree to `interpret()` itself.

In short: **a tiny language, one class per rule, and a tree that evaluates itself.**

## 2. Real-World Example (Funny but true)

**The Math Teacher's Grammar.**

Take the sentence: `"5 plus 3 minus 2"`.

Your brain does not read it as one lump. It sees:
- `5` is a **number**.
- `plus` is an **operator**.
- `3` is a number.
- `minus 2` is another operation.

It builds a tree: `(5 + 3) - 2`, then calculates it. Each piece knows how to evaluate itself: a number returns its value, an addition adds its two children, a subtraction subtracts.

The **grammar** is the list of allowed words and their meanings. The **interpreter** is the tree that reads the sentence and computes the answer.

| Real life | Code |
|---|---|
| `5`, `3`, `2` | `NumberExpression` (terminal) |
| `plus`, `minus` | `AddExpression`, `SubtractExpression` (non-terminal) |
| The whole sentence | The root of the expression tree |
| Teacher's grammar book | The set of expression classes |

## 3. When to Use It

- You have a **simple, repeated language**: search queries, business rules, maths formulas, command scripts.
- The grammar is simple enough that one class per rule is manageable.
- Efficiency is not critical, and clarity matters more.

## 4. When NOT to Use It

- For complex languages. The number of classes explodes; use a parser generator (ANTLR) instead.
- When performance matters a lot. Tree interpretation is slow compared to compiled code.
- When a simple library (like a regex or expression engine) already exists.

## 5. Structure

```
   AbstractExpression (interface)  interpret(context)
            ^                         ^
            |                         |
   TerminalExpression          NonTerminalExpression
   (number, variable)          (plus, minus; holds left & right)

   Example tree for "5 + 3":
              [Add]
             /     \
        [Number 5] [Number 3]
```

## 6. Java Code

```java
import java.util.Map;

// Abstract expression: every grammar rule can interpret itself
interface Expression {
    int interpret(Map<String, Integer> variables);
}

// Terminal expression: a plain number, like 5
class NumberExpression implements Expression {
    private final int value;

    NumberExpression(int value) {
        this.value = value;
    }

    public int interpret(Map<String, Integer> variables) {
        return value;
    }
}

// Terminal expression: a variable, like x
class VariableExpression implements Expression {
    private final String name;

    VariableExpression(String name) {
        this.name = name;
    }

    public int interpret(Map<String, Integer> variables) {
        return variables.get(name);
    }
}

// Non-terminal expression: addition
class AddExpression implements Expression {
    private final Expression left;
    private final Expression right;

    AddExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    public int interpret(Map<String, Integer> variables) {
        return left.interpret(variables) + right.interpret(variables);
    }
}

// Non-terminal expression: subtraction
class SubtractExpression implements Expression {
    private final Expression left;
    private final Expression right;

    SubtractExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    public int interpret(Map<String, Integer> variables) {
        return left.interpret(variables) - right.interpret(variables);
    }
}

public class Main {
    public static void main(String[] args) {
        // Sentence: (x + 5) - 2   where x = 10
        Expression sentence = new SubtractExpression(
                new AddExpression(new VariableExpression("x"), new NumberExpression(5)),
                new NumberExpression(2));

        Map<String, Integer> context = Map.of("x", 10);
        System.out.println("(x + 5) - 2 with x = 10 is: " + sentence.interpret(context));

        Map<String, Integer> context2 = Map.of("x", -4);
        System.out.println("(x + 5) - 2 with x = -4 is: " + sentence.interpret(context2));
    }
}
```

**Output:**
```
(x + 5) - 2 with x = 10 is: 13
(x + 5) - 2 with x = -4 is: -1
```

## 7. Line-by-Line Explanation

| Code | What happens |
|---|---|
| `interface Expression { int interpret(Map<String,Integer> variables); }` | The **abstract expression**. Every grammar rule must know how to evaluate itself, given the variable values (the **context**). |
| `class NumberExpression implements Expression` | A **terminal** expression: the simplest piece. It cannot be broken down further. |
| `public int interpret(...) { return value; }` | A number just returns itself. |
| `class VariableExpression implements Expression` | Another terminal: a name like `x` whose value comes from the context. |
| `return variables.get(name);` | Looks up `x` in the map. |
| `class AddExpression implements Expression` | A **non-terminal** expression: it *contains* other expressions. |
| `private final Expression left; private final Expression right;` | Its two children. This is how the tree is built. |
| `return left.interpret(variables) + right.interpret(variables);` | Asks both children to evaluate, then adds the results. Recursion does the work. |
| `class SubtractExpression` | Same idea as addition, but subtracts. |
| `new SubtractExpression(new AddExpression(new VariableExpression("x"), new NumberExpression(5)), new NumberExpression(2))` | Builds the tree for `(x + 5) - 2`. Read it from the inside out. |
| `Map.of("x", 10)` | The context: x is 10. |
| `sentence.interpret(context)` | Starts at the root. The root asks its children, which ask their children, until the numbers are reached. Result: `(10+5)-2 = 13`. |
| `Map.of("x", -4)` | Same sentence, different context. The tree is reused without changes. |

## 8. Real-World Scenarios

1. **Search query parser** — `price < 500 AND brand = "Nike"` is split into expressions that filter a product list.
2. **Business rules engine** — `if age > 18 AND country == "IN" then eligible`. Rules are stored as text and interpreted at runtime.
3. **Spreadsheet formulas** — `=SUM(A1:A5) * 2` is a tree of cell references and operators.
4. **Regular expressions** — The regex engine interprets patterns like `\d+@\w+\.com`.
5. **Robot / drone commands** — A tiny language: `FORWARD 10 TURN LEFT REPEAT 4 [...]`.
6. **SQL WHERE clauses** — A database interprets `age > 18 AND city = 'Pune'`.
7. **Voice assistant commands** — "Set alarm for 6 am tomorrow" is parsed into an `AlarmCommand` expression tree.

## 9. Pros and Cons

| Pros | Cons |
|---|---|
| Grammar is easy to extend: add a class for a new rule | Number of classes grows quickly with grammar size |
| Clear one-to-one mapping between rules and code | Slow for large inputs |
| Good for simple, domain-specific languages | Not suitable for complex languages (use ANTLR/parsers) |
| Expressions can be built, reused and combined | Parsing text into the tree is extra work (not shown here) |

## 10. Key Notes (Book Style)

- **Terminal vs Non-terminal expressions:**
  - *Terminal* — a leaf: number, variable, constant.
  - *Non-terminal* — an operator that holds other expressions.
- **The context** — holds the global information needed while interpreting, such as variable values.
- **Parsing is separate.** This pattern covers the tree and `interpret()`. Turning text like `"x + 5"` into the tree is done by a parser (often hand-written or generated).
- **Interpreter vs Visitor:** Interpreter puts the evaluation logic inside each expression class. Visitor moves that logic outside. Visitor is often used alongside Interpreter for other operations (printing, optimising).
- **Java examples:** `java.util.regex.Pattern`, Spring's `SpelExpressionParser`, `javax.script` engines.
- **Recommendation:** For a real language, use ANTLR or a parser library. Interpreter is for learning and small DSLs.

## 11. Common Interview Questions

1. *What is the Interpreter pattern?* — Representing a grammar as classes and evaluating sentences as expression trees.
2. *What are terminal and non-terminal expressions?* — Leaves (numbers, variables) and operators that hold children.
3. *Where is the context used?* — It stores variable values needed during evaluation.
4. *When should you not use it?* — For large or complex grammars; use a parser generator.

## 12. Quick Summary

> **Break the sentence into pieces. Each piece knows its meaning. The tree evaluates itself.**
> Think: *"A calculator that reads words, one rule per class."*
