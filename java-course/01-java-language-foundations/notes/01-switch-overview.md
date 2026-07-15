# Choosing `switch` or `if`

## Purpose of `switch`

A `switch` selects behavior by comparing one selector expression against a set of labels.

```java
int status = 2;

switch (status) {
    case 1:
        System.out.println("New");
        break;
    case 2:
        System.out.println("Processing");
        break;
    default:
        System.out.println("Unknown");
}
```

This is similar to:

```java
if (status == 1) {
    System.out.println("New");
} else if (status == 2) {
    System.out.println("Processing");
} else {
    System.out.println("Unknown");
}
```

## When `switch` communicates intent well

Use `switch` when one selector determines several discrete alternatives:

- An enum value
- A command or token
- A status code
- A character category
- A sealed-type hierarchy with pattern matching

## When `if` is usually clearer

Use `if` when conditions involve:

- Ranges: `age >= 18`
- Unrelated variables
- Complex boolean expressions
- Conditions whose order matters
- Arbitrary predicates rather than discrete alternatives

```java
if (temperature < 0) {
    warnAboutIce();
} else if (humidity > 90 && isRaining) {
    warnAboutFlooding();
}
```

## Important distinction

Traditional constant labels are not general boolean conditions:

```java
switch (score) {
    // case score > 90:  // Does not compile
}
```

Modern pattern switches can use guarded patterns, but that is different from turning each `case` into an unrestricted `if` condition.

## Selector evaluation

The selector expression is evaluated once when the `switch` begins. An `if`/`else if` chain evaluates conditions in order until one succeeds.

## Related

- [[02-traditional-switch-statement|Traditional `switch` Statements]]
- [[03-modern-switch|Modern `switch` Expressions and Rules]]
- [[04-switch-ocp-rules|OCP Rules and Traps]]

