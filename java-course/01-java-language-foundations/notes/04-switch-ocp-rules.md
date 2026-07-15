# OCP Rules and Traps for `switch`

## 1. Know the selector rules

For a traditional constant switch, common selector types include:

- `byte`, `short`, `char`, and `int`
- Their wrapper types
- `String`
- Enum types

Traditional constant switches do not accept `boolean`, `long`, `float`, or `double` selectors.

Modern pattern matching broadens switch to suitable reference types, so always identify which switch feature the question uses.

## 2. Case constants must be compile-time compatible

```java
final int ONE = 1;
final int calculatedAtRuntime = Integer.parseInt("2");

switch (value) {
    case ONE:                 // Compiles: constant expression
    // case calculatedAtRuntime: // Does not compile
}
```

`final` alone does not make a variable a compile-time constant. It must have a constant type and a constant-expression initializer.

The label must also be assignable to the selector type without an invalid narrowing conversion:

```java
byte value = 1;

switch (value) {
    case 1:   // Compiles: constant 1 fits in byte
    // case 128: // Does not compile: outside byte range
}
```

## 3. Duplicate labels do not compile

```java
switch (value) {
    case 1:
    // case 1: // Duplicate label: compilation error
}
```

Equivalent constant expressions also count as duplicates.

## 4. Fall-through ignores later label tests

Once a colon-style label matches, Java executes sequentially. Labels below are entry points, not conditional barriers.

```java
int n = 1;

switch (n) {
    case 1:
        System.out.print("A");
    default:
        System.out.print("D");
    case 2:
        System.out.print("B");
}
```

Output:

```text
ADB
```

`default` can appear in the middle and does not stop fall-through.

## 5. `null` depends on the switch form

A legacy switch over a `String`, enum, or wrapper normally throws `NullPointerException` when the selector is `null`:

```java
String command = null;
switch (command) { // NullPointerException at runtime
    case "start":
        break;
}
```

A modern pattern switch can handle `null` explicitly with `case null` when the language rules permit it.

## 6. Unboxing can fail

Traditional switches over wrapper selectors perform unboxing:

```java
Integer number = null;
switch (number) { // NullPointerException during unboxing
    case 1:
        break;
}
```

## 7. Statement versus expression

```java
switch (value) {             // statement
    case 1 -> use(10);
    default -> use(0);
}

int result = switch (value) { // expression
    case 1 -> 10;
    default -> 0;
};
```

An expression must produce a compatible value on every reachable path and must be exhaustive.

## 8. `break`, `yield`, and `return` differ

| Keyword | Effect |
|---|---|
| `break` | Exits the nearest switch or loop |
| `yield value` | Produces a value from a switch-expression block |
| `return value` | Exits the enclosing method |
| `throw` | Completes abruptly by raising an exception |

## 9. Scope can surprise you

Colon-style case labels do not automatically create separate scopes:

```java
switch (value) {
    case 1: {
        int result = 10;
        use(result);
        break;
    }
    case 2: {
        int result = 20; // Separate block, so reuse is legal
        use(result);
        break;
    }
}
```

Explicit blocks make variable lifetime and definite assignment easier to reason about.

## Exam checklist

When reading a switch question:

1. Identify the selector's compile-time type.
2. Determine whether labels are constants or patterns.
3. Check constant compatibility and duplicates.
4. Locate `default`; do not assume it is last.
5. Find the first matching label.
6. For colon labels, trace until `break`, `return`, `throw`, or the end.
7. For arrow rules, execute only the selected rule.
8. If it is an expression, verify exhaustiveness and every yielded result type.
9. Check `null`, unboxing, scope, and definite assignment.

## Related

- [[02-traditional-switch-statement|Traditional `switch` Statements]]
- [[03-modern-switch|Modern `switch` Expressions and Rules]]
- [[01-switch-overview|Choosing `switch` or `if`]]
