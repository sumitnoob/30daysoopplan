# Introduction to Object-Oriented Programming (OOP) in Java

**Name:** Ridhikanta Sarkar Sumit
**ID:** IT-24045
**Topic:** Day 1 — Classes, Objects & Modifiers

---

## 📚 Table of Contents

- [Class](#class)
- [Subclass](#subclass)
- [Object](#object)
- [Access Modifiers](#access-modifiers)
- [Non-Access Modifiers](#non-access-modifiers)

---

## Class

A **class** in Java serves as a blueprint or a template for creating objects. It defines the properties, attributes, and behaviors (methods) that objects created from the class will have.

**Example:**

```java
public class Car {
    // Attributes of the class
    String color;
    String model;
    int year;

    // Method to display car information
    void displayInfo() {
        System.out.println("Car model: " + model);
        System.out.println("Car color: " + color);
        System.out.println("Car year: " + year);
    }
}
```

---

## Subclass

A **subclass** in Java inherits properties and methods from a larger class known as a **superclass**, allowing the creation of a new class with added or modified features. A subclass is created using the `extends` keyword.

---

## Object

An **object** is an instance of a class, created when memory is allocated based on the class definition.

**Example:**

```java
public class Day1_Main {
    public static void main(String[] args) {
        // Creating an object of the Day1_Car class
        Day1_Car myCar = new Day1_Car();

        // Assigning values to the object's attributes
        myCar.model = "Pagani";
        myCar.color = "Silver";
        myCar.year = 2040;

        // Showing the information of the object
        myCar.displayInfo();
    }
}
```

**Output:**
```
Car model: Pagani
Car color: Silver
Car year: 2040
```

---

## Access Modifiers

Access modifiers in Java are keywords that control the visibility and accessibility of classes, methods, and variables. They help in encapsulation and define how different parts of a program interact. There are **4 types** of access modifiers:

### (i) Public Access Modifier
Allows elements such as classes, methods, or variables to be accessible from any other class in any package — making the element **globally accessible** throughout the program.

```java
public class Car {
    public String model;
}
```

### (ii) Private Access Modifier
Restricts access to an element, allowing it to be accessed **only within the same class** where it is declared.

```java
public class Car {
    private String model;
}
```

### (iii) Protected Access Modifier
Allows access to a class member within the **same package** and by **subclasses**, even in different packages.

```java
public class Car {
    protected int year;
}
```

### (iv) Default Modifier
Used when **no access modifier is specified**. It allows an element to be accessible only within the **same package**.

---

## Non-Access Modifiers

### (i) Static Modifier
The `static` modifier implies that a member **belongs to the class**, not to instances — allowing access without creating an object.

```java
public class Car {
    static int numberOfCar = 0; // static variable

    public Car() {
        numberOfCar++; // Incrementing the static variable
    }

    static void displayCount() { // static method
        System.out.println("Total Cars: " + numberOfCar);
    }
}
```

### (ii) Final Variable Modifier
The `final` modifier ensures that:
- A **variable's value** cannot be changed
- A **method** cannot be overridden
- A **class** cannot be subclassed

```java
public final class Vehicle { // final class
    final int maxSpeed = 120; // final variable

    final void displayMaxSpeed() { // final method
        System.out.println("Max speed: " + maxSpeed);
    }
}
```

### (iii) Abstract Modifier
`abstract` modifiers are used for classes and methods.
- **Abstract classes** cannot be instantiated and must be extended.
- **Abstract methods** must be implemented in subclasses.

```java
public abstract class Shape { // abstract class
    abstract void draw(); // abstract method
}

public class Circle extends Shape {
    @Override
    void draw() { // Implementing abstract method
        System.out.println("Drawing Circle");
    }
}
```

---

## 📝 Summary Table

| Modifier | Type | Scope / Effect |
|---|---|---|
| `public` | Access | Accessible everywhere |
| `private` | Access | Same class only |
| `protected` | Access | Same package + subclasses |
| *(default)* | Access | Same package only |
| `static` | Non-Access | Belongs to class, not instance |
| `final` | Non-Access | Cannot be changed/overridden/subclassed |
| `abstract` | Non-Access | Must be extended/implemented |

---

*Notes taken from Day 1 — Video 3: Classes and Objects*
