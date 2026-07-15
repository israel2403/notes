# Traditional `switch` Statements

## Syntax

A traditional switch uses colon labels and statement-style control flow:

```java
switch (selector) {
    case CONSTANT_1:
        statements;
        break;
    case CONSTANT_2:
        statements;
        break;
    default:
        statements;
}
```

- `case` introduces a label.
- The colon is required after a traditional label.
- `break` exits the nearest enclosing switch or loop.
- `default` handles values not matched by another label.
- `default` is optional and can appear anywhere in the block.

## Multiple labels with the same behavior

Traditional labels may be stacked intentionally:

```java
switch (day) {
    case SATURDAY:
    case SUNDAY:
        System.out.println("Weekend");
        break;
    default:
        System.out.println("Weekday");
}
```

There is no executable statement between the first and second labels, so both values reach the same body.

## Fall-through

After a colon label matches, execution continues sequentially until it reaches an abrupt-completion statement such as `break`, `return`, or `throw`, or reaches the end of the switch.

```java
int value = 2;

switch (value) {
    case 1:
        System.out.print("A");
    case 2:
        System.out.print("B");
    case 3:
        System.out.print("C");
    default:
        System.out.print("D");
}
```

Output:

```text
BCD
```

Java finds `case 2`, then executes downward. It does **not** test whether `case 3` or `default` matches after execution has begun.

## Intentional fall-through

Fall-through can combine behavior, but it should be obvious:

```java
switch (access) {
    case ADMIN:
        enableAdministration();
        // fall through: admins also receive user features
    case USER:
        enableUserFeatures();
        break;
    default:
        enableGuestFeatures();
}
```

Modern comma-separated labels or arrow rules are clearer when cases need identical—not cumulative—behavior.

## Is the final `break` required?

No. A `break` in the final group has no observable effect because execution would leave the switch anyway. It may be retained for consistency, but the OCP exam can test that it is optional.

## `break` scope

An unlabeled `break` exits the nearest switch or loop:

```java
while (true) {
    switch (value) {
        case 1:
            break; // exits switch, not while
        default:
            return;
    }
}
```

## Related

- [[01-switch-overview|Choosing `switch` or `if`]]
- [[03-modern-switch|Modern `switch` Expressions and Rules]]
- [[04-switch-ocp-rules|OCP Rules and Traps]]

