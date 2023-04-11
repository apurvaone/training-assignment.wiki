Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code. OOP is used to organize and structure code in a way that is easy to understand and maintain. The four pillars of OOP are **encapsulation, inheritance, polymorphism, and abstraction**.

## Encapsulation
Encapsulation is a mechanism in Java that allows you to **_hide the implementation details of a class_** from other classes. This is done by making the class variables private and providing public getter and setter methods to access and modify them.

Example:
```java
public class ExampleClass {
    private int exampleVariable;
    public int getExampleVariable() {
        return exampleVariable;
    }
    public void setExampleVariable(int exampleVariable) {
        this.exampleVariable = exampleVariable;
    }
}
```

Encapsulation provides several benefits, including:

* **Security**: By hiding the internal details of an object, you can prevent unauthorized access and modification of the object's state.

* **Flexibility**: Encapsulation allows you to change the internal details of an object without affecting the rest of the program, as long as the external interface remains the same.

* **Modularity**: Encapsulation helps to break a program down into smaller, more manageable pieces, making it easier to develop and maintain.

* **Code reuse**: By encapsulating complex logic into an object, you can reuse that object in different parts of your program.

* **Testing**: Encapsulation helps to isolate different parts of a program, making it easier to test them individually.

In Java, encapsulation is achieved by defining private variables and methods inside a class. Private variables and methods can only be accessed from within the class itself. Public methods are then defined to provide access to the private variables and methods from outside the class.

## Inheritance

Inheritance is a mechanism in Java that _**allows you to create a new class based on an existing class**_. The new class, called the subclass, inherits the properties and methods of the existing class, called the superclass. Inheritance is used to achieve code reuse and to create a hierarchical class structure.

![Screenshot (3190)](https://user-images.githubusercontent.com/57245377/231046215-deed7af3-4b6e-489a-b61e-f6bc20ca7faa.png)

Example:
``` java
public class Animal {
    public void eat() {
        System.out.println("Eating...");
    }
}
public class Dog extends Animal {
    public void bark() {
        System.out.println("Barking...");
    }
}
```


In Java, there are four types of inheritance that you can use to create relationships between classes. These are:

### Single Inheritance
Single Inheritance refers to the concept of _**inheriting properties and methods from a single parent class**_. In other words, a child class can only inherit from one parent class. This is the most common type of inheritance.

### Multilevel Inheritance
Multilevel Inheritance refers to the concept of _inheriting properties and methods from a parent class_, which itself is derived from another parent class**_. This creates a chain of inheritance.

### Hierarchical Inheritance
Hierarchical Inheritance refers to the concept of _inheriting properties and methods from a single-parent class to multiple child classes_. In other words, a parent class can have multiple child classes.

### Multiple Inheritance (through interfaces)
Multiple inheritance in Java can be achieved through interfaces. In Java, a class can implement multiple interfaces, which means it can _inherit from multiple sources._ This allows for greater flexibility and code reuse.



Example
```java
public interface Shape {
    double calculateArea();
}

public interface Color {
    void setColor(String color);
}

public class Square implements Shape, Color {
    private double size;
    private String color;

    public Square(double size) {
        this.size = size;
    }

    @Override
    public double calculateArea() {
        return size * size;
    }

    @Override
    public void setColor(String color) {
        this.color = color;
    }

    public void setSize(double size) {
        this.size = size;
    }

    public String getColor() {
        return color;
    }
}
```


## Polymorphism
Polymorphism is a feature in object-oriented programming that allows an object to take on multiple forms. In Java, polymorphism can be achieved through two mechanisms: **method overloading** and  **method overriding**.
Example:
```java
public interface Shape {
    public void draw();
}
public class Circle implements Shape {
    public void draw() {
        System.out.println("Drawing Circle...");
    }
}
public class Rectangle implements Shape {
    public void draw() {
        System.out.println("Drawing Rectangle...");
    }
}

```

## Overriding/Overloading

**Overriding** in Java is a process of _**providing a specific implementation for a method that is already implemented in a parent class or an interface**_. The method in the subclass or implementing class must have the same signature (name, parameters, and return type) as the one in the parent class or interface.

Example:
```java
class Animal {
    public void makeSound() {
        System.out.println("The animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("The dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal();
        animal.makeSound(); // Output: The animal makes a sound
        
        Dog dog = new Dog();
        dog.makeSound(); // Output: The dog barks
        
        Animal anotherAnimal = new Dog();
        anotherAnimal.makeSound(); // Output: The dog barks
    }
}

```

**Overloading** is a mechanism in Java that _**allows you to create multiple methods with the same name, but with different parameters**_. Overloading is used to create methods with different functionalities but with the same name for easy invocation.

Example:

```java
public class ExampleClass {
    public void exampleMethod() {
        //method body here
    }
    public void exampleMethod(int arg) {
        //method body here
    }
    public void exampleMethod(String arg) {
        //method body here
    }
}

```
