# JShell — The Java REPL (Read-Eval-Print Loop)

Introduced in Java 9. An interactive tool for evaluating Java expressions, testing snippets, and exploring APIs without writing a full class.

## Starting JShell

```bash
jshell                    # start interactive session
jshell --version          # show version
jshell myscript.jsh       # run a script file
jshell --class-path lib/* # load dependencies
```

---

## 1. Evaluating Expressions

JShell evaluates any valid Java expression or statement immediately.

```java
jshell> 2 + 2
$1 ==> 4

jshell> 42 * 3
$2 ==> 126

jshell> "Hello, " + "World"
$3 ==> "Hello, World"

jshell> Math.sqrt(144)
$4 ==> 12.0

jshell> 3 > 5
$5 ==> false
```

JShell auto-assigns results to scratch variables (`$1`, `$2`, `$3`, …). You can reference them later.

```java
jshell> $1 + $3
$6 ==> "4Hello, World"
```

Wait — `$1` is `int 4`, `$3` is `String "Hello, World"`. `4 + "Hello, World"` is string concatenation.

---

## 2. Declarations

Declare variables, methods, classes — all persist for the session.

### Variables

```java
jshell> int x = 10
x ==> 10

jshell> String name = "Java"
name ==> "Java"

jshell> var list = new java.util.ArrayList<String>()
list ==> []

jshell> final double PI = 3.14159
PI ==> 3.14159
```

### Methods

```java
jshell> int square(int n) { return n * n; }
|  created method square(int)

jshell> square(5)
$7 ==> 25

jshell> void greet(String name) { System.out.println("Hello, " + name); }
|  created method greet(String)

jshell> greet("Alice")
Hello, Alice
```

### Classes

```java
jshell> record Point(int x, int y) { }
|  created record Point

jshell> Point p = new Point(3, 4)
p ==> Point[x=3, y=4]

jshell> class Calculator {
   ...>     static int add(int a, int b) { return a + b; }
   ...> }
|  created class Calculator

jshell> Calculator.add(10, 20)
$8 ==> 30
```

---

## 3. JShell Commands (meta-commands)

All start with `/`. These are **not Java** — they control JShell itself.

| Command | Description |
|---|---|
| `/list` | List all source code entered |
| `/list 3` | List entry #3 |
| `/list x` | List all entries that reference variable `x` |
| `/list square` | List method `square` |
| `/var` | List all **variables** with their values |
| `/vars` | Same as `/var` |
| `/methods` | List all methods |
| `/types` | List all classes, interfaces, enums, records |
| `/imports` | List all imports |
| `/history` | History of all commands |
| `/edit` | Open editor to modify the last snippet |
| `/edit 5` | Open editor to modify snippet #5 |
| `/edit square` | Open editor to modify method `square` |
| `/drop 5` | Delete snippet #5 |
| `/drop x` | Delete variable `x` |
| `/drop square` | Delete method `square` |
| `/set` | Configure JShell settings |
| `/set editor vim` | Use vim as the editor |
| `/reset` | Reset JShell to initial state (clears everything) |
| `/reload` | Restore previous session snippets |
| `/replay` | Re-run all valid snippets |
| `/env` | View/change environment settings |
| `/env --class-path /path` | Set classpath |
| `/exit` | Exit JShell |
| `/help` | General help |
| `/help /var` | Help for a specific command |
| `/help intro` | Introduction to JShell |

### `/var` in detail

```java
jshell> int a = 1
a ==> 1

jshell> String b = "hello"
b ==> "hello"

jshell> var list = java.util.List.of(1, 2, 3)
list ==> [1, 2, 3]

jshell> /var
|    int a = 1
|    String b = "hello"
|    java.util.List<Integer> list = [1, 2, 3]
```

Shows variable name, type, and current value. Perfect for keeping track of what you've declared during a session.

### `/list` with snippets

```java
jshell> /list

   1 : int a = 1;
   2 : String b = "hello";
   3 : var list = java.util.List.of(1, 2, 3);
   4 : int square(int n) { return n * n; }
```

Snippets are numbered sequentially. Use these IDs with `/edit`, `/drop`, `/list`, etc.

### `/set` — customising JShell

```bash
/set start feedback verbose     # verbose feedback (shows types)
/set start feedback normal      # default feedback
/set start feedback silent      # only errors
/set start feedback concise     # minimal output

/set editor vim                 # use vim for /edit
/set editor nano
/set editor "code --wait"       # VS Code

/set truncation 500             # don't truncate output until 500 chars
```

Create `~/.jshellrc` for persistent defaults:

```java
/import java.util.*
/set start feedback verbose
/set start mode verbose
```

---

## 4. Tab Completion

JShell has full tab completion:

```java
jshell> Math.        # press Tab → shows all Math members
jshell> Math.sq      # Tab → completes to Math.sqrt
jshell> "hello".     # Tab → shows String methods
jshell> List.        # Tab → shows List static methods
jshell> List.of(1, 2, 3).     # Tab → methods on the result
```

Useful for exploring unfamiliar APIs during the exam prep.

---

## 5. Forward References

JShell allows forward references — you can call methods declared later:

```java
jshell> int result = add(3, 4)   // forward reference — works!
|  created variable result, however method add(int, int) is not yet defined

jshell> int add(int a, int b) { return a + b; }
|  created method add(int, int)

jshell> result
result ==> 7
```

JShell re-evaluates dependent snippets automatically when you define the missing method.

---

## 6. Editing Snippets

```bash
/edit          Open editor for the last snippet
/edit 3        Open editor for snippet #3
/edit square   Open editor for the method `square`
```

Edit in your preferred editor, save and close — JShell re-evaluates automatically.

---

## 7. Resetting and Replaying

```bash
/reset         # Clears everything — variables, methods, classes, imports
/reload        # Restores snippets from the previous session
/replay        # Re-runs all valid snippets in order
```

`/reload` is useful when you had a good session yesterday and want to continue.

---

## 8. Loading Scripts

Save a file (e.g., `demo.jsh`) and load it:

```java
// demo.jsh
int a = 10
int b = 20
int sum(int x, int y) { return x + y; }
sum(a, b)
```

```bash
jshell demo.jsh           # runs all snippets in the file
jshell> /open demo.jsh    # same, but from inside JShell
```

Output:

```
a ==> 10
b ==> 20
|  created method sum(int, int)
$3 ==> 30
```

---

## 9. Exceptions in JShell

JShell shows the full exception stack trace:

```java
jshell> int x = 5 / 0
|  java.lang.ArithmeticException thrown: / by zero
|        at (#1:1)
```

No crash — you stay in the session and can fix the code.

---

## 10. Pipes and Redirection

```bash
echo "1 + 2" | jshell      # evaluate one-liner and exit
jshell --execution local    # avoid network issues (Linux)
```

---

## 11. Practical Certification Prep Workflows

### Test operator precedence

```java
jshell> 5 + 3 * 4
$1 ==> 17         // confirms * before +

jshell> 2 + 3 * 4 - 1
$2 ==> 13

jshell> 10 / 3.0
$3 ==> 3.3333333333333335   // floating-point division

jshell> 10 / 3
$4 ==> 3                    // integer division truncates
```

### Experiment with assignment semantics

```java
jshell> int x = 5
x ==> 5

jshell> int y = (x = 10) + 2   // assignment as expression
y ==> 12

jshell> x
x ==> 10

jshell> int a, b, c
jshell> a = b = c = 5
$5 ==> 5

jshell> /var
|    int x = 10
|    int y = 12
|    int a = 5
|    int b = 5
|    int c = 5
```

### Test compound assignment narrowing

```java
jshell> byte b = 10
b ==> 10

jshell> b += 200       // implicit cast — compiles
b ==> -56              // overflow: (byte)(10 + 200) = 210 - 256 = -46

jshell> b = b + 200    // compile error — int can't narrow to byte
|  Error:
|  incompatible types: possible lossy conversion from int to byte
```

### Check variable type with /var

```java
jshell> var list = new java.util.ArrayList<String>()
list ==> []

jshell> /var
|    java.util.ArrayList<String> list = []
```

### Test `var` restrictions

```java
jshell> var x = null
|  Error:
|  cannot infer type for local variable x
|    (variable initializer is 'null')
```

```java
jshell> var lambda = x -> x
|  Error:
|  cannot infer type for local variable lambda
|    (lambda expression needs an explicit target-type)
```

---

## Quick Reference Card

| Command | What it does |
|---|---|
| `/var` | List all variables with values |
| `/vars` | Same as `/var` |
| `/methods` | List all methods |
| `/types` | List all classes, records, enums, interfaces |
| `/list` | List all source snippets |
| `/list 3` | List snippet #3 |
| `/list x` | List snippet(s) that defined variable `x` |
| `/drop 3` | Delete snippet #3 |
| `/drop x` | Delete variable `x` |
| `/edit` | Edit last snippet in external editor |
| `/edit 3` | Edit snippet #3 |
| `/reset` | Wipe everything clean |
| `/reload` | Restore previous session |
| `/replay` | Re-run all snippets |
| `/imports` | List current imports |
| `/history` | List everything typed |
| `/help` | General help |
| `/exit` | Goodbye |
