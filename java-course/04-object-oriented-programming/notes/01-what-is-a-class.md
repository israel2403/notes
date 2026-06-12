# What Is a Class in Java? (Object-Oriented Design Perspective)

## Definition

A **class** is a blueprint, template, or specification that defines the **state** (data) and **behavior** (operations) of a set of objects.

From an Object-Oriented Design (OOD) perspective, a class represents a **concept, entity, or abstraction** from the problem domain and describes:

- What information an object stores.
- What actions an object can perform.
- What rules govern the object's behavior.

A class itself is not an object; it is the definition used to create objects.

---

## Real-World Analogy

Imagine an architectural blueprint for a house.

The blueprint defines:

- Number of rooms
- Number of windows
- Location of doors
- Overall structure

However, the blueprint is **not** an actual house.

Using the same blueprint, many houses can be built.

In Java:

- **Class** → Blueprint
- **Object** → Actual house built from the blueprint

---

## Class Structure

A class typically contains:

### 1. Attributes (State)

These represent the data of the object.

```java
private String name;
private int age;
```

Attributes describe what the object **knows**.

---

### 2. Methods (Behavior)

These represent the actions the object can perform.

```java
public void speak() {
    System.out.println("Hello");
}
```

Methods describe what the object **does**.

---

## Example

```java
public class Person {

    private String name;
    private int age;

    public void speak() {
        System.out.println("My name is " + name);
    }
}
```

This class defines:

### State

```java
name
age
```

### Behavior

```java
speak()
```

---

## Creating Objects from a Class

Class:

```java
public class Person {
    String name;
}
```

Objects:

```java
Person person1 = new Person();
Person person2 = new Person();
```

Memory representation:

```text
Class:
┌─────────────┐
│   Person    │
│-------------│
│ name        │
└─────────────┘

Objects:
┌─────────────┐
│ Person #1   │
│ name=John   │
└─────────────┘

┌─────────────┐
│ Person #2   │
│ name=Mary   │
└─────────────┘
```

One class can create many objects.

---

## Object-Oriented Design View

In Object-Oriented Design, a class is more than a container for variables and methods.

A class should represent a meaningful concept in the domain.

Examples:

### Banking System

```text
Customer
Account
Transaction
Loan
```

### E-Commerce System

```text
Product
ShoppingCart
Order
Customer
Payment
```

### School System

```text
Student
Teacher
Course
Classroom
```

Good classes model real business concepts.

---

## Responsibilities of a Class

According to Object-Oriented Design principles, every class should have responsibilities.

Example:

```java
public class BankAccount {
}
```

Responsibilities:

```text
- Store account balance
- Deposit money
- Withdraw money
- Validate operations
```

Not responsibilities:

```text
- Send emails
- Generate PDF reports
- Connect to social media
```

Those belong to other classes.

This idea is closely related to the **Single Responsibility Principle (SRP)**.

---

## Encapsulation

A class protects its internal data and exposes only what is necessary.

Example:

```java
public class BankAccount {

    private double balance;

    public void deposit(double amount) {
        balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

Benefits:

- Protects data integrity
- Prevents invalid states
- Reduces coupling
- Improves maintainability

---

## Class vs Object

| Class | Object |
|---------|---------|
| Blueprint | Instance |
| Defines structure | Contains actual data |
| Created once | Many can exist |
| No runtime state by itself | Has runtime state |
| Describes behavior | Executes behavior |

Example:

```java
public class Car {
}
```

Class:

```text
Car
```

Objects:

```java
Car car1 = new Car();
Car car2 = new Car();
Car car3 = new Car();
```

---

## Class in Terms of OOP Fundamentals

A class is the foundation that enables:

### Encapsulation

```java
private fields + public methods
```

### Inheritance

```java
class Employee extends Person
```

### Polymorphism

```java
Animal animal = new Dog();
```

### Abstraction

```java
abstract class Payment
```

Without classes, these OOP concepts cannot exist.

---

## What Makes a Good Class?

A good class:

- Represents a single concept.
- Has a clear purpose.
- Hides implementation details.
- Exposes meaningful behavior.
- Maintains its own consistency.
- Has high cohesion.
- Has low coupling.

Example:

```java
public class Customer {

    public void changeAddress() {
    }

    public void updatePhoneNumber() {
    }
}
```

The class manages customer-related responsibilities only.

---

## Definition from an Object-Oriented Design Perspective

> A class is a software abstraction that models a real-world or conceptual entity by defining its state, behavior, and responsibilities. It serves as a blueprint from which objects are instantiated and is the primary mechanism for achieving encapsulation, abstraction, inheritance, and polymorphism in Java.
