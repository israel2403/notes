# Modern `switch` Expressions and Rules

Modern Java supports arrow rules and switch expressions. These avoid accidental fall-through and make exhaustive value computation concise.

## Arrow-style switch statement

```java
switch (status) {
    case 1 -> System.out.println("New");
    case 2 -> System.out.println("Processing");
    default -> System.out.println("Unknown");
}
```

Only the matching rule executes. No `break` is needed, and execution never falls into the next rule.

## Comma-separated labels

```java
switch (month) {
    case 12, 1, 2 -> System.out.println("Winter");
    case 3, 4, 5 -> System.out.println("Spring");
    default -> System.out.println("Another season");
}
```

This expresses shared behavior without relying on fall-through.

## Switch expression

A switch expression produces a value:

```java
String category = switch (status) {
    case 1 -> "New";
    case 2 -> "Processing";
    default -> "Unknown";
};
```

The semicolon after the closing brace terminates the variable-declaration statement.

## Rule blocks

Use a block when a rule needs several statements. A block in a switch expression uses `yield` to provide its result:

```java
int discount = switch (customerType) {
    case REGULAR -> 0;
    case PREMIUM -> {
        audit(customerType);
        yield 15;
    }
    case VIP -> 25;
};
```

`yield` returns a value from the switch expression. It is not the same as `return`, which exits the enclosing method.

## Exhaustiveness

A switch expression must cover every possible selector value. This usually requires `default`:

```java
int length = switch (code) {
    case 1 -> 10;
    case 2 -> 20;
    default -> 0;
};
```

A `default` can be omitted when the compiler can prove exhaustiveness, such as a switch covering every constant of an enum. Exhaustive enum switches are especially valuable because adding a new enum constant can expose code that must be reconsidered.

## Colon labels in a switch expression

Colon-style groups can also form a switch expression, but they must yield a value on every reachable path:

```java
int result = switch (code) {
    case 1:
        yield 10;
    case 2:
        yield 20;
    default:
        yield 0;
};
```

Prefer arrow rules unless you specifically need traditional control-flow behavior.

## Pattern matching context

Modern Java can switch over reference types using type patterns:

```java
static String describe(Object value) {
    return switch (value) {
        case null -> "null";
        case Integer number when number > 0 -> "positive integer";
        case Integer number -> "integer: " + number;
        case String text -> "text: " + text;
        default -> "other";
    };
}
```

Pattern dominance, exhaustiveness, guarded patterns, and `null` handling add rules beyond a traditional constant switch. Treat them as part of modern switch semantics rather than applying the old “limited selector types” list blindly.

## Related

- [[02-traditional-switch-statement|Traditional `switch` Statements]]
- [[04-switch-ocp-rules|OCP Rules and Traps]]
- [[01-switch-overview|Choosing `switch` or `if`]]

