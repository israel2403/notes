# Section 1 — Java Language Foundations for OCP

> [!abstract] Goal
> Master Java syntax and semantics deeply enough to reason about compilation, runtime behavior, and common OCP exam traps.

## Notes

1. [[01-switch-overview|Choosing `switch` or `if`]]
2. [[02-traditional-switch-statement|Traditional `switch` Statements]]
3. [[03-modern-switch|Modern `switch` Expressions and Rules]]
4. [[04-switch-ocp-rules|OCP Rules and Traps for `switch`]]

## Study method

For every example, answer these questions before running it:

1. Does it compile?
2. If it compiles, which label matches?
3. Is the construct a statement or an expression?
4. Can execution fall through?
5. What value is produced, or what side effect occurs?

## Core mental model

```text
switch statement  → controls which statements execute
switch expression → computes and returns a value

colon label (`:`) → traditional control flow; fall-through is possible
arrow rule (`->`) → exactly one matching rule; no fall-through
```

> [!tip]
> Prefer modern arrow rules for normal application code. Learn colon-style fall-through thoroughly because it remains legal Java and is a frequent source of certification questions.

