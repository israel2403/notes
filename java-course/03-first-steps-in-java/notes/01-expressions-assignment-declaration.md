# Expressions, Assignment Statements, and Declaration Statements

Corrected and improved version for Java SE 25 OCP study.

Key correction from the original note:

> `x + 5;` and `42;` do **not** compile as standalone statements in Java.  
> Java allows only certain expressions to be used as expression statements.


/*
Allowed expression statements:

assignment
pre/post increment
pre/post decrement
method invocation
class instance creation
*/

A full corrected version:

```md
# Expressions, Assignment Statements, and Declaration Statements

These are foundational building blocks in Java. For the OCP exam, you must distinguish clearly between:

- **Declarations**
- **Assignments**
- **Expressions**
- **Expression statements**

---

## 1. Declaration Statements

A declaration introduces a variable into scope and gives it a compile-time type.

```java
int x;
int y = 10;
String name = "Alice";
final double PI = 3.14159;
int a, b, c;
int m = 1, n = 2, o;

A declaration may include an initializer, but it does not have to.

int x;      // declaration only
x = 10;     // later assignment
2. Local Variables vs Fields

Local variables do not get default values.

void method() {
    int x;
    System.out.println(x); // DOES NOT COMPILE
}

Fields do get default values.

class Example {
    int number;       // 0
    boolean flag;     // false
    char letter;      // '\u0000'
    String text;      // null
}

Default values:

Type	Default
byte, short, int, long	0
float, double	0.0
boolean	false
char	'\u0000'
Reference types	null

Important correction:

A declaration itself does not necessarily allocate an object on the heap.

String s;              // declares a reference variable
String t = new String("hi"); // creates an object

The object is created by new, not by the declaration alone.

3. Multiple Declarations

Initializers are processed from left to right.

int a = 5, b = a + 2; // OK, b is 7

int c, d = c + 1;     // DOES NOT COMPILE

c exists, but it has not been definitely assigned.

4. var

var is local variable type inference.

var x = 10;       // int
var s = "Java";   // String
var list = new ArrayList<String>(); // ArrayList<String>

The type is inferred at compile time.

Invalid uses:

var x;                // DOES NOT COMPILE
var y = null;         // DOES NOT COMPILE
var lambda = x -> x;  // DOES NOT COMPILE
var arr = {1, 2, 3};  // DOES NOT COMPILE

var cannot be used for:

var field = 10;       // field: DOES NOT COMPILE
void method(var x) {} // parameter: DOES NOT COMPILE
var method() {}       // return type: DOES NOT COMPILE
5. Assignment Statements

An assignment stores a value into an existing variable.

x = 5;
name = "Bob";
count = count + 1;

The assignment operator =:

Evaluates the right-hand side
Converts the value if allowed
Stores the value in the left-hand side variable
Produces the assigned value as the result of the expression

Therefore, assignment is also an expression.

int x;
int y = (x = 10); // x = 10, y = 10
6. Chained Assignment

Assignment is right-associative.

int a, b, c;
a = b = c = 10;

This means:

a = (b = (c = 10));

Invalid example:

long value = 10L;
int a, b;

a = b = value; // DOES NOT COMPILE

value is a long, and it cannot be assigned to int without a cast.

7. Compound Assignment
x += 5;
x -= 3;
x *= 2;
x /= 4;
x %= 3;
x &= 1;
x |= 2;
x ^= 3;
x <<= 1;
x >>= 1;
x >>>= 1;

Compound assignment includes an implicit cast.

byte b = 10;

b = b + 1; // DOES NOT COMPILE
b += 1;    // OK

Equivalent to:

b = (byte)(b + 1);

This is a common OCP trap.

byte b = 10;
b += 200;

System.out.println(b); // -46

Because the result is narrowed back to byte.

8. Assignment vs Equality
boolean flag = false;

if (flag = true) {
    System.out.println("Runs");
}

This compiles because flag = true evaluates to true.

But this is usually a bug.

Correct comparison:

if (flag == true) {
    System.out.println("Runs");
}

Better:

if (flag) {
    System.out.println("Runs");
}
9. Expressions

An expression is code that evaluates to a value.

Examples:

42
x
x + 5
a > b
x = 5
++i
i++
a ? b : c
Math.max(10, 20)
"Hello" + " Java"
(int) 3.14
new StringBuilder()

Expressions have a compile-time type.

int x = 5;

var a = x + 3;       // int
var b = x > 0;       // boolean
var c = "Java" + x;  // String
10. Conditional Operator ? :

The second and third operands must be type-compatible.

var result = true ? "yes" : "no"; // String

This also compiles:

var value = true ? "yes" : 42;

The inferred type is a common supertype of String and Integer, commonly involving Serializable, Comparable<?>, etc.

So this original statement is wrong:

var value = x > 0 ? "yes" : 42; // This can compile

For the exam, remember:

Object value = true ? "yes" : 42; // OK

But this may fail depending on target type:

String value = true ? "yes" : 42; // DOES NOT COMPILE
11. Side Effects

Some expressions change state.

int i = 0;

System.out.println(i++); // prints 0, then i becomes 1
System.out.println(++i); // i becomes 2, then prints 2

Assignment also has a side effect.

int x = 5;
int y = (x = 10) + 2;

System.out.println(x); // 10
System.out.println(y); // 12
12. Expression Statements

Not every expression can be used as a statement.

Allowed expression statements:

x = 5;        // assignment
x++;          // post-increment
++x;          // pre-increment
x--;          // post-decrement
--x;          // pre-decrement
method();     // method invocation
new Object(); // class instance creation

Invalid expression statements:

x + 5;  // DOES NOT COMPILE
42;     // DOES NOT COMPILE
x > 0;  // DOES NOT COMPILE

This is very important for the OCP exam.

13. Evaluation Order

Java evaluates operands from left to right.

int result = methodA() + methodB() * methodC();

Execution order:

methodA()
methodB()
methodC()
Multiplication
Addition

Precedence controls grouping, not operand evaluation order.

14. Precedence vs Evaluation Order
int x = 2 + 3 * 4;

Grouped as:

int x = 2 + (3 * 4);

Result:

14

But operands are still evaluated left to right.

15. Operator Precedence

Highest to lowest:

Level	Operators
1	postfix expr++, expr--
2	unary ++expr, --expr, +, -, !, ~, cast
3	*, /, %
4	+, -
5	<<, >>, >>>
6	<, <=, >, >=, instanceof
7	==, !=
8	&
9	^
10	`
11	&&
12	`
13	? :
14	assignment operators
15	-> lambda

Assignment is right-associative.

a = b = c = 10;

Most binary operators are left-associative.

a - b - c

Means:

(a - b) - c
16. Short-Circuit Operators

&& and || short-circuit.

int x = 0;

boolean a = (x != 0) && (10 / x > 1); // OK
boolean b = (x == 0) || (10 / x > 1); // OK

& and | do not short-circuit when used with booleans.

boolean c = (x != 0) & (10 / x > 1); // ArithmeticException
17. Unary Promotion

Unary operators promote byte, short, and char to int.

byte b = 1;

b = -b;        // DOES NOT COMPILE
b = (byte)-b;  // OK

Same idea:

short s = 10;
s = s + 1; // DOES NOT COMPILE
s += 1;    // OK
18. String Concatenation

String concatenation is left-associative.

System.out.println(1 + 2 + "3"); // "33"
System.out.println("1" + 2 + 3); // "123"

Explanation:

1 + 2 + "3"   -> 3 + "3"   -> "33"
"1" + 2 + 3   -> "12" + 3  -> "123"
19. Declaration vs Assignment
Concept	Declaration	Assignment
Introduces a variable	Yes	No
Requires a type	Yes	No
Can have initializer	Yes	No
Stores a value	Only if initialized	Yes
Can be repeated for same local variable	No	Yes
Produces a value	No	Yes

Example:

int x;    // declaration
x = 10;   // assignment

This is both declaration and initialization:

int y = 20;
20. Statement Types
Type	Example
Declaration statement	int x = 10;
Assignment expression statement	x = 20;
Method invocation statement	System.out.println(x);
Increment/decrement statement	x++;
Object creation statement	new Object();
if statement	if (x > 0) {}
Loop statement	for (int i = 0; i < 10; i++) {}
Block	{ int x = 10; }
21. Common OCP Traps
Trap 1: Assignment in condition
boolean flag = false;

if (flag = true) {
    System.out.println("Runs");
}

Compiles and runs.

Trap 2: Assignment in non-boolean condition
int x = 0;

if (x = 1) { // DOES NOT COMPILE
}

The condition must be boolean.

Trap 3: Compound assignment narrowing
byte b = 10;

b += 1;      // OK
b = b + 1;   // DOES NOT COMPILE
Trap 4: Post-increment
int i = 0;
int result = i++;

System.out.println(result); // 0
System.out.println(i);      // 1
Trap 5: Pre-increment
int i = 0;
int result = ++i;

System.out.println(result); // 1
System.out.println(i);      // 1
Trap 6: var cannot infer from null
var x = null; // DOES NOT COMPILE
Trap 7: var with array initializer
var nums = {1, 2, 3};      // DOES NOT COMPILE
var nums = new int[]{1, 2, 3}; // OK
Trap 8: Expression statements are restricted
int x = 10;

x++;       // OK
x = 20;    // OK
x + 1;     // DOES NOT COMPILE
10;        // DOES NOT COMPILE
22. Summary
Term	Definition
Expression	Code that evaluates to a value
Statement	Complete unit of execution
Declaration statement	Introduces a variable
Assignment expression	Stores a value and evaluates to that value
Expression statement	An allowed expression followed by ;
Initialization	First value assigned during declaration
23. Exam Checklist

Before answering OCP questions, ask:

Is this a declaration, assignment, expression, or statement?
Is the variable definitely assigned before use?
Is the expression allowed as a standalone statement?
Is there implicit numeric promotion?
Is compound assignment doing an implicit cast?
Is var being used legally?
Is assignment being confused with equality?
Are side effects changing the value before or after use?
Is precedence affecting grouping?
Is evaluation short-circuited? 
```
