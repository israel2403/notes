# Overflow and Underflow in Java (Java 25 OCP Certification Guide)

## Introduction

When working with primitive numeric data types in Java, every type has a **fixed range of values** that it can store.

For example:

| Type | Size | Minimum Value | Maximum Value |
|--------|--------|--------|--------|
| byte | 8 bits | -128 | 127 |
| short | 16 bits | -32,768 | 32,767 |
| int | 32 bits | -2,147,483,648 | 2,147,483,647 |
| long | 64 bits | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |

When a calculation produces a value outside these limits, **overflow** or **underflow** occurs.

---

# Overflow

## Definition

**Overflow** happens when a calculation produces a value greater than the maximum value a numeric type can hold.

Instead of throwing an exception, Java silently wraps the value around to the opposite side of the range.

---

## Example: int Overflow

```java
public class Main {
    public static void main(String[] args) {

        int max = Integer.MAX_VALUE;

        System.out.println(max);

        max++;

        System.out.println(max);
    }
}
```

### Output

```text
2147483647
-2147483648
```

---

## What Happened?

The maximum `int` value is:

```text
2147483647
```

Adding one gives:

```text
2147483648
```

But this value cannot be represented in 32 bits.

Java wraps around to:

```text
-2147483648
```

which is:

```java
Integer.MIN_VALUE
```

---

## Visual Representation

```text
INT RANGE

-2147483648                           2147483647
      |-----------------------------------|
                                          ^
                                          |
                                 Integer.MAX_VALUE

MAX + 1

-2147483648 <---------------------------- wraps here
```

---

# Underflow

## Definition

**Underflow** happens when a calculation produces a value smaller than the minimum value a numeric type can hold.

Again, Java wraps the value around.

---

## Example: int Underflow

```java
public class Main {
    public static void main(String[] args) {

        int min = Integer.MIN_VALUE;

        System.out.println(min);

        min--;

        System.out.println(min);
    }
}
```

### Output

```text
-2147483648
2147483647
```

---

## What Happened?

The minimum `int` value is:

```text
-2147483648
```

Subtracting one gives:

```text
-2147483649
```

which cannot be represented by an `int`.

Java wraps around to:

```text
2147483647
```

which is:

```java
Integer.MAX_VALUE
```

---

## Visual Representation

```text
INT RANGE

-2147483648                           2147483647
      |-----------------------------------|
      ^
      |
Integer.MIN_VALUE

MIN - 1

wraps here --------------------------> 2147483647
```

---

# Why Does Java Behave This Way?

Java uses **two's complement arithmetic** for signed integer types.

The JVM performs arithmetic using fixed-size binary values.

For an `int`:

```text
32 bits
```

For a `long`:

```text
64 bits
```

When a calculation exceeds the available bits, the extra bits are discarded.

This naturally causes wrap-around behavior.

---

# Binary Example of Overflow

Maximum byte:

```java
byte b = 127;
```

Binary:

```text
01111111
```

Add one:

```text
10000000
```

Java interprets this as:

```text
-128
```

because bytes use two's complement representation.

---

## Example

```java
byte b = 127;

b++;

System.out.println(b);
```

Output:

```text
-128
```

---

# Overflow During Multiplication

Overflow is not limited to increment operations.

---

## Example

```java
int x = 1_000_000;
int y = 3_000;

int result = x * y;

System.out.println(result);
```

Expected:

```text
3000000000
```

Actual:

```text
-1294967296
```

Reason:

```text
3,000,000,000 > Integer.MAX_VALUE
```

Overflow occurs.

---

# Overflow During Addition

```java
int a = 2_000_000_000;
int b = 1_000_000_000;

int c = a + b;

System.out.println(c);
```

Output:

```text
-1294967296
```

Again, the result exceeds the `int` range.

---

# Preventing Overflow

## Use a Larger Type

Instead of:

```java
int total = 2_000_000_000 + 1_000_000_000;
```

Use:

```java
long total = 2_000_000_000L + 1_000_000_000L;
```

Output:

```text
3000000000
```

---

## Use Math Exact Methods

Java provides methods that detect overflow.

### Example

```java
int x = Integer.MAX_VALUE;

int result = Math.addExact(x, 1);
```

Output:

```text
Exception in thread "main"
java.lang.ArithmeticException: integer overflow
```

---

## Useful Methods

```java
Math.addExact()
Math.subtractExact()
Math.multiplyExact()
Math.incrementExact()
Math.decrementExact()
Math.negateExact()
```

These are OCP exam favorites.

---

# Floating-Point Underflow

Floating-point types (`float`, `double`) behave differently.

Instead of wrapping around, values can become:

```text
0.0
Infinity
-Infinity
NaN
```

---

## Example

```java
double x = Double.MIN_VALUE;

System.out.println(x / 2);
```

Output:

```text
0.0
```

This is called **floating-point underflow**.

The value becomes too small to represent.

---

# Floating-Point Overflow

```java
double x = Double.MAX_VALUE;

System.out.println(x * 2);
```

Output:

```text
Infinity
```

No wrap-around occurs.

---

# OCP Java 25 Exam Facts

## Integer Types

The following types can overflow and underflow:

```java
byte
short
int
long
char
```

---

## No Exception by Default

This compiles and runs:

```java
int x = Integer.MAX_VALUE;
x++;
```

No exception is thrown.

---

## Exact Arithmetic Methods Throw Exceptions

```java
Math.addExact()
Math.multiplyExact()
Math.subtractExact()
```

throw:

```java
ArithmeticException
```

when overflow occurs.

---

## Literal Out of Range → Compile-Time Error

When you write a **literal** that exceeds the type's range, the compiler rejects it immediately.

```java
int x = 2147483648;          // ❌ COMPILE ERROR: integer number too large
int y = 9999999999;          // ❌ COMPILE ERROR: integer number too large
long z = 9999999999L;        // ✅ fits in long (use L suffix)
```

The literal `2147483648` is too large to be an `int` literal at all — the compiler never lets it through.

## Constant Expression Overflow → Compile-Time Error

The compiler also evaluates constant expressions at compile time and rejects overflow:

```java
int x = 2147483647 + 1;      // ❌ COMPILE ERROR: integer overflow in expression
int y = Integer.MAX_VALUE + 1; // ❌ COMPILE ERROR (treated as constant expression)
final int MAX = 2147483647;
int z = MAX + 1;             // ❌ COMPILE ERROR: constant expression overflow
```

The compiler detects that the result won't fit in `int` and refuses to compile.

## Runtime Overflow → No Error (Silent Wrap)

When variables are involved, the compiler cannot predict the value. Overflow occurs at runtime **silently** — no exception, no error, just wraparound.

```java
int x = Integer.MAX_VALUE;   // ✅ compiles fine
x++;                         // ✅ compiles fine — runtime wraparound
System.out.println(x);       // -2147483648

int a = 2_000_000_000;
int b = 1_000_000_000;
int c = a + b;              // ✅ compiles fine — runtime overflow
System.out.println(c);       // -1294967296
```

## The Rule for the OCP Exam

| Code | Overflows? | When? | Result |
|---|---|---|---|
| `int x = 2147483648;` | ❌ Literal too large | **Compile-time** | Error: `integer number too large` |
| `int x = Integer.MAX_VALUE + 1;` | Yes | **Compile-time** (constant expr) | Error: `integer overflow` |
| `int x = Integer.MAX_VALUE; x++;` | Yes | **Runtime** | Silent wraparound to `-2147483648` |

**Key exam tip:** If the compiler can prove overflow will happen (literals, constant expressions), it errors. If not (variables, method calls), it silently wraps at runtime.

---

# OCP Exam Summary

| Concept | Integer Types | Floating-Point Types |
|----------|----------|----------|
| Overflow | Wraps around | Infinity |
| Underflow | Wraps around | 0.0 |
| Exception thrown automatically | No | No |
| Detect overflow | Math.addExact() family | Not applicable |
| Representation | Two's complement | IEEE 754 |

---

# Key Takeaways

1. **Overflow** occurs when a value exceeds the maximum range of a type.
2. **Underflow** occurs when a value goes below the minimum range of a type.
3. Integer types (`byte`, `short`, `int`, `long`) wrap around silently.
4. Java does **not** throw exceptions for normal overflow/underflow.
5. `Math.addExact()`, `subtractExact()`, and `multiplyExact()` can detect overflow.
6. Floating-point types behave differently and produce:
   - `Infinity`
   - `-Infinity`
   - `0.0`
   - `NaN`
7. Understanding overflow behavior is important for the Java 25 OCP exam because many certification questions test integer promotion, numeric ranges, and arithmetic edge cases.
