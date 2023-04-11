**Java** is a popular high-level, object-oriented programming language that is widely used to build web, mobile, and desktop applications. It was first released in 1995 and has since become one of the most widely used programming languages in the world.

Java offers many features, including its platform independence, which means that programs written in Java can run on any platform that supports Java without requiring modification. This is because Java code is compiled into bytecode that is then interpreted by the Java Virtual Machine (JVM), which provides platform independence.

## Java Components

Java Components refer to the key software components that are required for developing, running, and executing Java applications. The three primary components of the Java platform are:

### JVM
JVM stands for **Java Virtual Machine**. It is an abstract machine that provides the runtime environment in which Java bytecode can be executed. The JVM is responsible for _converting the bytecode into machine code_ that can be understood by the operating system. It is _platform-dependent_, meaning that the JVM for one platform, such as Windows, is different from the JVM for another platform, such as Linux.

### JRE
JRE stands for **Java Runtime Environment**. It is a software package that includes the _**JVM**_, _**libraries**_, and **_other components_** needed to run Java applications. The JRE provides a runtime environment for Java applications, but it does not include the development tools required to create Java programs.

### JDK
JDK stands for **Java Development Kit**. It is a software development kit that includes the _**JRE**_ , development tools such as a _**compiler, debugger, other utilities**_, and _**documentation**_ . The JDK provides everything needed to develop and run Java applications, including tools for writing, testing, and debugging Java code.

**Graphical Representation-**

![jdk-1](https://user-images.githubusercontent.com/57245377/230885710-b4412d9c-ca9f-40e1-8fc1-1c4eb357fdcc.jpg)

## Declarations and Access Controls
In Java, declarations and access controls are used to specify the visibility and scope of various components of a program, such as classes, interfaces, methods, and variables.

Example:
```java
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
```java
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
```java
public interface Animal {
    public void move();
    public void makeSound();
}

```

Here are some key features and uses of Java interfaces:

* **Defining interfaces**: In Java, an interface is defined using the `interface` keyword followed by the interface name. An interface can contain only abstract methods and final variables, but not instance variables or concrete methods.

* **Implementing interfaces**: A class implements an interface by providing concrete implementations for all of the abstract methods defined in the interface. A class can implement multiple interfaces, which allows for greater flexibility in designing software.

* **Separation of concerns**: Interfaces help separate the definition of a type from its implementation. This can be useful in large software projects where different teams may be responsible for different parts of the code.

* **Polymorphism**: Interfaces are also used to implement polymorphism in Java. Since a class can implement multiple interfaces, it can be treated as different types of objects, depending on the interfaces it implements.

* **API design**: Interfaces are often used to define APIs (Application Programming Interfaces) in Java libraries. This allows library developers to specify a contract that other developers must follow when using their library.

* **Default methods**: Starting from Java 8, interfaces can also include default methods that provide a default implementation for a method. This feature is useful for adding new methods to existing interfaces without breaking the existing implementations.

### Interface vs Abstract classes

![5137999](https://user-images.githubusercontent.com/57245377/230889463-d6f11604-23ac-4d1f-ac94-36aea79cebfc.png)

* Abstract classes are used to represent common characteristics and behaviour for a family of related classes, whereas interfaces are used to define a set of common methods that can be implemented by unrelated classes.
* Abstract classes are typically used when you want to share code between related classes that have similar behaviour, whereas interfaces are used when you want to ensure that unrelated classes implement a common set of methods.


## Declare Class Members
In Java, class members are the variables, methods, constructors, and other components that define the behavior of a class. Class members can be declared using various access modifiers, such as public, private, and protected.

Example:
```java
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}

```

## Constructors, Destructors

In Java, a constructor is a special method that is used to initialize objects of a class. Constructors are called when an object is created and can be used to set the initial values of the object's fields. Java does not have a built-in destructor, but it does have a garbage collector that automatically frees memory when an object is no longer needed.

```java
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


In Java, there are four types of constructors:

1. **Default constructor**: A default constructor is a constructor with _**no parameters**_. It is provided by Java automatically if no constructor is defined explicitly. The default constructor initializes all instance variables to their default values.

2. **Parameterized constructor**: A parameterized constructor is a constructor with _**one or more parameters**_. It is used to initialize the instance variables of an object with values passed in as arguments.

3. **Copy constructor**: A copy constructor is a constructor that creates a new object by copying the values of an existing object. It takes an object of the same class as a parameter and creates a new object with the same values.

4. **Private constructor**: A private constructor is a constructor that is marked as private. It can only be called from within the same class and is typically used to enforce singleton patterns or prevent the creation of objects of a class.

Example:

```java
public class MyClass {
    private int value;

    // Default constructor
    public MyClass() {
        value = 0;
    }

    // Parameterized constructor
    public MyClass(int value) {
        this.value = value;
    }

    // Copy constructor
    public MyClass(MyClass other) {
        this.value = other.value;
    }

    // Private constructor
    private MyClass(boolean isPrivate) {
        value = 0;
    }
}

```

## Access Modifiers (Public, Private, Protected)
In Java, access modifiers are used to control the visibility and accessibility of class members. The three access modifiers in Java are public, private, and protected. Public members are accessible to all classes, private members are only accessible within the same class, and protected members are accessible within the same package and in subclasses.

More about specific specifiers

* **public**: The `public` access specifier is the _least restrictive_. It allows classes, interfaces, methods, and instance variables to be _a**ccessed from anywhere in the program**_.

* **protected**: The `protected` access specifier allows _**access within the same package as well as by any subclass**_ of the class in which the protected member is declared.

* **default** (also known as package-private): The `default` access specifier does not use a keyword. It allows _**access within the same package only**_.

* **private**: The `private` access specifier is the most restrictive. It allows access only _**within the same class**_ in which the private member is declared.

Example:

```java
public class MyClass {
    public int publicVar; // accessible from anywhere in the program
    protected int protectedVar; // accessible within the same package and any subclass
    int defaultVar; // accessible within the same package only
    private int privateVar; // accessible within the same class only
}

```

## Initialization Blocks
Initialization blocks in Java are code blocks that are executed when an instance of a class is created or a static member of a class is initialized. There are two types of initialization blocks in Java:

### Instance Initialization Blocks (IIBs): 
These blocks are enclosed in curly braces and are defined within a class, but outside of any method, constructor, or static block. They are executed every time an instance of the class is created, before the constructor is called.
Here's an example of an instance initialization block:

```java
public class MyClass {
    int x;

    {
        x = 10;
        System.out.println("Instance initialization block: x = " + x);
    }

    public MyClass() {
        System.out.println("Constructor called: x = " + x);
    }
}

```
In this example, the instance initialization block initializes the x variable to 10 and prints a message to the console. When an instance of MyClass is created, the instance initialization block is executed first, followed by the constructor.


### Static Initialization Blocks (SIBs): 
These blocks are also enclosed in curly braces, but are defined with the static keyword. They are executed when the class is loaded into the JVM, before any static member of the class is accessed.
Here's an example of a static initialization block:

```java
public class MyClass {
    static int x;

    static {
        x = 10;
        System.out.println("Static initialization block: x = " + x);
    }
}
```



## Arrays, Enums
Arrays are used in Java to store a collection of elements of the same type. Arrays in Java are objects, and they can be of any primitive or reference type. Enums, short for enumerations, are a special data type in Java that allows you to define a set of named constants.

Example:
```java

int[] intArray = new int[10];
String[] stringArray = {"foo", "bar", "baz"};
enum ExampleEnum {
    ONE, TWO, THREE
}

```

## Naming Conventions
Naming conventions are important in Java to make code more readable and maintainable. In general, class names should start with a capital letter, and variable and method names should start with a lowercase letter. Also, names should be descriptive and avoid abbreviations.

Example:
```java
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}
```


![naming_conventions_in_java-f](https://user-images.githubusercontent.com/57245377/231040967-3ba03b93-821a-4f73-a519-5b90b43c3956.png)