# Java Fundamentals
Java is a popular high-level, object-oriented programming language that is widely used to build web, mobile, and desktop applications. It was first released in 1995 and has since become one of the most widely used programming languages in the world.

Java offers many features, including its platform independence, which means that programs written in Java can run on any platform that supports Java without requiring modification. This is because Java code is compiled into bytecode that is then interpreted by the Java Virtual Machine (JVM), which provides the platform independence.

## Declarations and Access Controls
In Java, declarations and access controls are used to specify the visibility and scope of various components of a program, such as classes, interfaces, methods, and variables.

Example:
```
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}

```

## Declare Classes
In Java, a class is a blueprint or template for creating objects that define the properties and behaviors of the objects. A class can contain fields, methods, constructors, and other components that define its behavior. To declare a class in Java, use the class keyword followed by the class name.

Example:
```
public class Car {
    private String make;
    private String model;
    private int year;
    public void start() {
        //method body here
    }
}

```


## Declare Interfaces
In Java, an interface is a collection of abstract methods and constants that define a contract between two or more components of a program. Interfaces are used to establish a common protocol that components can use to communicate with each other. To declare an interface in Java, use the interface keyword followed by the interface name.

Example:
```
public interface Animal {
    public void move();
    public void makeSound();
}

```
## Declare Class Members
In Java, class members are the variables, methods, constructors, and other components that define the behavior of a class. Class members can be declared using various access modifiers, such as public, private, and protected.

Example:
```
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}

```

## Constructors, Deconstructors

In Java, a constructor is a special method that is used to initialize objects of a class. Constructors are called when an object is created and can be used to set the initial values of the object's fields. Java does not have a built-in deconstructor, but it does have a garbage collector that automatically frees memory when an object is no longer needed.

Example:
```
public class Car {
    private String make;
    private String model;
    private int year;
    public Car(String make, String model, int year) {
        this.make = make;
        this.model = model;
        this.year = year;
    }
}
```

## Access Modifiers (Public, Private, Protected)
In Java, access modifiers are used to control the visibility and accessibility of class members. The three access modifiers in Java are public, private, and protected. Public members are accessible to all classes, private members are only accessible within the same class, and protected members are accessible within the same package and in subclasses.

Example:

```
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}
```

## Initialization Blocks
In Java, initialization blocks are used to initialize class variables and instance variables. Initialization blocks are executed before the constructors of the class ar

```
public class ExampleClass {
    private static int exampleStaticVariable;
    private int exampleInstanceVariable;
    static {
        exampleStaticVariable = 0;
    }
    {
        exampleInstanceVariable = 0;
    }
}

```

## Arrays, Enums
Arrays are used in Java to store a collection of elements of the same type. Arrays in Java are objects, and they can be of any primitive or reference type. Enums, short for enumerations, are a special data type in Java that allows you to define a set of named constants.

Example:
```

int[] intArray = new int[10];
String[] stringArray = {"foo", "bar", "baz"};
enum ExampleEnum {
    ONE, TWO, THREE
}

```

## Naming Conventions
Naming conventions are important in Java to make code more readable and maintainable. In general, class names should start with a capital letter, and variable and method names should start with a lowercase letter. Also, names should be descriptive and avoid abbreviations.

Example:
```
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}
```

# OOPs

Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code. OOP is used to organize and structure code in a way that is easy to understand and maintain. The four pillars of OOP are encapsulation, inheritance, polymorphism, and abstraction.

## Encapsulation
Encapsulation is a mechanism in Java that allows you to hide the implementation details of a class from other classes. This is done by making the class variables private and providing public getter and setter methods to access and modify them.

Example:
```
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
## Inheritance

Inheritance is a mechanism in Java that allows you to create a new class based on an existing class. The new class, called the subclass, inherits the properties and methods of the existing class, called the superclass. Inheritance is used to achieve code reuse and to create a hierarchical class structure.

Example:
```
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

## Polymorphism
Polymorphism is a mechanism in Java that allows you to use a single interface to represent multiple different types of objects. This is done through method overloading and method overriding. Polymorphism is used to write more flexible and reusable code.

Example:
```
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

Overriding is a mechanism in Java that allows you to provide a new implementation for a method that already exists in a superclass. This is done by creating a method in the subclass with the same name, return type, and parameters as the method in the superclass.

Example:
```
public class Animal {
    public void makeSound() {
        System.out.println("Animal is making a sound...");
    }
}
public class Dog extends Animal {
    public void makeSound() {
        System.out.println("Dog is barking...");
    }
}
```

Overloading is a mechanism in Java that allows you to create multiple methods with the same name, but with different parameters. Overloading is used to create methods with different functionalities but with the same name for easy invocation.

Example:

```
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



