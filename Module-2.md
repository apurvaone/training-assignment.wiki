# Java Fundamentals
Java is a popular high-level, object-oriented programming language that is widely used to build web, mobile, and desktop applications. It was first released in 1995 and has since become one of the most widely used programming languages in the world.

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

* **Defining interfaces**: In Java, an interface is defined using the "interface" keyword followed by the interface name. An interface can contain only abstract methods and final variables, but not instance variables or concrete methods.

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

1. **Default constructor**: A default constructor is a constructor with no parameters. It is provided by Java automatically if no constructor is defined explicitly. The default constructor initializes all instance variables to their default values.

2. **Parameterized constructor**: A parameterized constructor is a constructor with one or more parameters. It is used to initialize the instance variables of an object with values passed in as arguments.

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

* **public**: The public access specifier is the _least restrictive_. It allows classes, interfaces, methods, and instance variables to be _a**ccessed from anywhere in the program**_.

* **protected**: The protected access specifier allows _**access within the same package as well as by any subclass**_ of the class in which the protected member is declared.

* **default** (also known as package-private): The default access specifier does not use a keyword. It allows _**access within the same package only**_.

* **private**: The private access specifier is the most restrictive. It allows access only _**within the same class**_ in which the private member is declared.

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

# OOPs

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

# Operators
**Operators** in Java are symbols that perform operations on one or more operands. There are different types of operators in Java, including arithmetic, relational, logical, and bitwise operators.

## instanceof
The instanceof operator in Java is used to test if an object is an instance of a particular class or an interface. The instanceof operator returns a boolean value.

Example:

```java
public class ExampleClass {
    //class body here
}
ExampleClass exampleObject = new ExampleClass();
if (exampleObject instanceof ExampleClass) {
    System.out.println("exampleObject is an instance of ExampleClass");
}

```
## Conditional
**Conditional** operators in Java are used to perform conditional operations. The ? and : operators form the conditional operator, also known as the ternary operator.

Example:
```java
int x = 10;
int y = 20;
int max = (x > y) ? x : y;
System.out.println("The maximum value is: " + max);

```

## Logical
**Logical** operators in Java are used to perform logical operations. The logical operators are && (logical AND), || (logical OR), and ! (logical NOT).

Example:
```java
boolean a = true;
boolean b = false;
boolean result1 = (a && b);
boolean result2 = (a || b);
boolean result3 = !a;

```

## Arithmetic

**Arithmetic** operators in Java are used to perform basic arithmetic operations such as _**addition**_, _**subtraction**_, _**multiplication**_, and _**division**_. The arithmetic operators are + (addition), - (subtraction), * (multiplication), / (division), and % (modulus).

Example:
```java
int x = 10;
int y = 5;
int sum = x + y;
int difference = x - y;
int product = x * y;
int quotient = x / y;
int remainder = x % y;

```

# Control Flow Statements in Java

Control flow statements in Java are used to control the order in which statements are executed in a program. There are several types of control flow statements in Java, including the _**for loop,**_ _**enhanced for loop**_, _**while loop**_, _**do loop**_, _**switch statement**_, _**continue**_ and _**break**_ statements, and labeled and unlabeled statements.

## For Loop
The for loop is used to execute a block of code repeatedly for a specified number of times. The loop consists of three parts: initialization, condition, and update. The initialization statement is executed only once at the beginning of the loop. The condition is checked before each iteration of the loop. The update statement is executed after each iteration of the loop.

Example:

```java
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
```

## Enhanced For Loop

The enhanced for loop (also known as the for-each loop) is used to iterate over an array or a collection. The loop automatically iterates through each element of the array or collection.

Example:

```java
int[] arr = {1, 2, 3, 4, 5};
for (int num : arr) {
    System.out.println(num);
}
```
## While Loop

The while loop is used to execute a block of code repeatedly as long as a condition is true. The condition is checked before each iteration of the loop.

Example:
```java
int i = 0;
while (i < 10) {
    System.out.println(i);
    i++;
}
```

## Do Loop
The do loop is used to execute a block of code repeatedly as long as a condition is true. The condition is checked after each iteration of the loop.

Example:
```java
int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 10);
```

## Switch Statement
The switch statement is used to execute different blocks of code based on the value of a variable or an expression. The switch statement compares the value of the variable or expression to a list of possible values and executes the block of code associated with the matching value.

Example:
```java
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Invalid day");
        break;
}
```

## Continue and Break Statements
The **continue** statement is used to skip the current iteration of a loop and continue with the next iteration. The **break** statement is used to exit a loop prematurely.

Example:
```java
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        continue;
    }
    if (i == 8) {
        break;
    }
    System.out.println(i);
}
```

## Labeled and Unlabeled Statements

* **Labeled** statements are used to label a block of code, such as a loop or a switch statement. The label is used with the break and continue statements to specify which block of code to exit or continue with. Unlabeled statements are not associated with a label.

* **Labeled** statements can be useful when there are nested loops or when you want to break out of a specific loop from within an inner loop. However, they can also make the code more complex and harder to read. It is generally recommended to use labeled statements sparingly and only when necessary.

Example:

```java
outer:
for (int i = 0; i < 10; i++) {
    inner:
    for (int j = 0; j < 10; j++) {
        if (i == 5 && j == 5) {
            break outer;
        }
        if (i == 3 && j == 3) {
            continue;}
       }
```


# Exceptions in Java

**Exceptions** in Java are a way of handling errors and unexpected situations in a program. When an error occurs, an exception object is created and thrown by the Java runtime system. If the exception is not caught and handled, the program will terminate with an error message.

**Exception handling** is a mechanism in Java that helps deal with runtime errors that may occur during the execution of a program. An _exception is an event that disrupts the normal flow of the program and can cause it to terminate abnormally_. Exception handling in Java involves detecting, handling, and recovering from such errors.

## Using Try-Catch and Try-with-Resource

### The try-catch
The try-catch block in Java is _used to catch exceptions that may be thrown by a piece of code_. The code that might throw an exception is enclosed in the try block, and the code that handles the exception is enclosed in the catch block.

Example:

```java
try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
}
```

### Try with resources
The try-with-resources block is _used to automatically close resources that are opened in the try block_. The resources must implement the AutoCloseable interface.

Prior to Java 7, it was necessary to manually close resources like files, sockets, and database connections using a finally block. This could be tedious and error-prone, as it was easy to forget to close a resource or to close it more than once.
Java 7 introduced the try-with-resources statement as a new language feature that simplifies the handling of resources that require closing. The try-with-resources statement automatically closes the resources declared within the statement.

Example:
```java
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    // Code that reads from the file
} catch (IOException e) {
    // Code that handles the exception
}
```

## Finally

The finally block in Java is used to execute code that should always be executed, regardless of whether an exception is thrown or not. The finally block is typically used to release resources that were acquired in the try block.

Example:
```java
try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
} finally {
    // Code that is always executed
}
```

## Exception Hierarchy
The Java exception hierarchy is a tree-like structure that represents the relationships between different types of exceptions. At the top of the hierarchy is the _**Throwable**_ class, which has two subclasses: _**Error and Exception**_. Error objects represent serious errors that cannot be handled by the program, while Exception objects represent less serious errors that can be handled by the program.

![Exception-in-java1](https://user-images.githubusercontent.com/57245377/230777833-29f7d9a3-cf89-43bd-856e-c001f5cacb95.png)

In Java, _**all exception classes are subclasses of the Throwable class.**_ The Throwable class is at the top of the exception hierarchy. The exception hierarchy is as follows:

* **Throwable** - This is the root class of the Java exception hierarchy. It has two subclasses: Error and Exception.
* **Error** - This class represents errors that are not recoverable. Examples include OutOfMemoryError, StackOverflowError, and VirtualMachineError.
* **Exception** - This class represents exceptional conditions that can be recovered from. It has two subclasses: RuntimeException and Checked Exception.
* **RuntimeException** - This class represents exceptions that occur due to programming errors such as accessing an array element outside of its bounds or dividing by zero.
* **Checked Exception** - This class represents exceptions that are checked at compile-time. These exceptions must be either caught or declared in the method signature using the throws keyword.


## Creating a Custom Exception
In Java, it is possible to create your own exception classes by extending the Exception class or one of its subclasses. Custom exceptions are useful when you want to create a specific type of exception that is not covered by the standard Java exception classes.

Example:
```java
public class MyException extends Exception {
    public MyException(String message) {
        super(message);
    }
}

try {
    // Code that might throw a MyException
} catch (MyException e) {
    // Code that handles the exception
}
```

# Strings in Java

Strings in Java are used to represent a sequence of characters. In Java, strings are objects of the String class. Strings are immutable, which means that once a string object is created, its value cannot be changed.

## String, StringBuilder and StringBuffer

In Java, Strings are immutable, which means once a String object is created, it cannot be modified. If we try to modify the string, a new String object is created, which is not efficient in terms of memory and performance.

To solve this problem, Java provides two mutable classes - StringBuffer and StringBuilder. These classes are designed to work with String manipulation, where we can append, insert or delete characters from a String object.

The StringBuffer class is thread-safe, which means that it can be safely accessed by multiple threads at the same time. The StringBuilder class is not thread-safe.

Difference b/w StringBuilder and StringBuffer

* Thread-safety: StringBuffer is thread-safe, which means that it can be used in a multi-threaded environment without any issues. On the other hand, StringBuilder is not thread-safe and can lead to issues in a multi-threaded environment.

* Performance: StringBuilder is faster than StringBuffer because it is not thread-safe and does not have the overhead of synchronization.

* Mutability: Both classes are mutable, which means that they allow changes to the string. However, StringBuffer is more flexible because it can be modified at any time, whereas StringBuilder is not thread-safe and should not be modified during a multi-threaded operation.

Example:

```java
// Create a new StringBuffer object
StringBuffer sb = new StringBuffer();

// Append some text to the StringBuffer
sb.append("Hello");

// Append more text to the StringBuffer
sb.append(" world!");

// Insert some text at the beginning of the StringBuffer
sb.insert(0, "Greetings, ");

// Replace a portion of the text in the StringBuffer
sb.replace(11, 16, "there");

// Convert the StringBuffer to a String and print it
String str = sb.toString();
System.out.println(str);

```


## String Manipulation and Various Methods on String Class

The String class in Java provides a wide range of methods for manipulating strings. Some of the most commonly used methods are:

* length(): Returns the length of the string.
* charAt(int index): Returns the character at the specified index.
* substring(int beginIndex, int endIndex): Returns a new string that is a substring of the original string.
* indexOf(String str): Returns the index of the first occurrence of the specified string.
* split(String regex): Splits the string into an array of substrings based on the specified regular expression.
* trim(): Returns a new string with leading and trailing white space removed.

## String and Memory

In Java, strings are stored in the heap memory. When a string object is created, it is stored in the heap memory and a reference to the object is returned. If another string object is created with the same value, it will be stored in a different location in memory.

Because strings are immutable, creating a new string object every time a modification is made to a string can be inefficient in terms of memory usage. In these cases, it is recommended to use the StringBuilder or StringBuffer class to create mutable strings. These classes allow you to modify a string without creating a new object every time.

# Dates in Java

Working with dates in Java is done using the Date class and related classes in the java.time package, which were introduced in Java 8. Dates in Java are represented as the number of milliseconds since January 1, 1970, 00:00:00 GMT (also known as the "epoch").

## Working with Dates and Time Zones
The Date class represents a specific moment in time, but it does not contain any information about time zones. Time zones are handled in Java using the TimeZone class.

To create a Date object representing the current date and time, you can use the new Date() constructor. To create a Date object representing a specific date and time, you can use the Date(long milliseconds) constructor, where milliseconds is the number of milliseconds since the epoch.

To work with time zones in Java, you can use the TimeZone class. To get the default time zone for the system, you can use the TimeZone.getDefault() method. To set the time zone for a Calendar object, you can use the Calendar.setTimeZone(TimeZone timezone) method.

## Date Parsing and Conversion
To parse a string into a Date object, you can use the SimpleDateFormat class. The SimpleDateFormat class allows you to specify a pattern that describes the format of the date string.

Example:

```java
String dateString = "2023-03-05";
SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
Date date = dateFormat.parse(dateString);
```

To convert a Date object to a string, you can use the SimpleDateFormat class again.

Example:

```java
Date date = new Date();
SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
String dateString = dateFormat.format(date);

```

The java.time package introduced in Java 8 provides a new set of classes for working with dates and times, including LocalDate, LocalTime, LocalDateTime, ZonedDateTime, Period, Duration, and more. These classes provide improved functionality over the Date and Calendar classes, and are recommended for new development.

In Java, the java.time package provides classes for working with dates, times, and time zones. Here's an overview of some of the key classes and concepts in this package:

1. LocalDate - This class represents a date (year, month, and day) without a time component. You can create a LocalDate instance using the of method, passing in the year, month, and day values. Here's an example:
 ```java
LocalDate date = LocalDate.of(2023, 4, 10);
 ```

2. LocalTime - This class represents a time without a date component. You can create a LocalTime instance using the of method, passing in the hour, minute, second, and nanosecond values. Here's an example:
```java
LocalTime time = LocalTime.of(14, 30, 0, 0);
```

3. LocalDateTime - This class represents a date and time. You can create a LocalDateTime instance using the of method, passing in the year, month, day, hour, minute, second, and nanosecond values. Here's an example:
```java
LocalDateTime dateTime = LocalDateTime.of(2023, 4, 10, 14, 30, 0, 0);
```

4. ZonedDateTime - This class represents a date and time with a time zone. You can create a ZonedDateTime instance using the of method, passing in the LocalDateTime and the time zone. Here's an example:
```java
ZonedDateTime zonedDateTime = ZonedDateTime.of(LocalDateTime.now(), ZoneId.of("America/New_York"));
```

5. DateTimeFormatter - This class allows you to format and parse dates and times. You can create a DateTimeFormatter instance using the ofPattern method, passing in a pattern string that specifies the format. Here's an example:
```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
```
Once you have a DateTimeFormatter instance, you can use it to format a LocalDateTime or ZonedDateTime instance as a string:
``` java
String formattedDateTime = dateTime.format(formatter);
```


6. TimeZone - This class represents a time zone. You can create a TimeZone instance using the getTimeZone method, passing in the ID of the time zone. Here's an example:
```java
TimeZone timeZone = TimeZone.getTimeZone("America/New_York");
Date date = new Date();
Calendar calendar = Calendar.getInstance(timeZone);
calendar.setTime(date);

```

# Wrapper Classes

Wrapper classes are classes that encapsulate primitive types within an object. In Java, there are eight primitive types, and each has a corresponding wrapper class. The wrapper classes provide a mechanism to convert primitive data types into objects and vice versa.

The eight wrapper classes in Java are:

* Byte
* Short
* Integer
* Long
* Float
* Double
* Character
* Boolean

### Primitive data types vs Wrapper Objects

* In Java, the primitive data types such as int, double, boolean, etc. are not objects, which means they cannot be used with methods that only accept objects. To overcome this limitation, Java provides wrapper classes such as Integer, Double, Boolean, etc. that wrap around the primitive data types, converting them into objects.

* One major difference between int and Integer is that int is a primitive data type, while Integer is a class. Because of this, int variables can be declared and initialized without the use of the new keyword, while Integer variables must be created using the new keyword.

* Another difference is that int variables cannot be set to null, while Integer variables can. This is because int is a primitive data type that always has a value, while Integer is an object that can be set to null.

## Using Wrapper Classes

Wrapper classes can be used in a variety of ways, such as:

* Converting primitive data types into objects
* Performing mathematical operations on primitive data types
* Storing primitive data types in collections or arrays
* Creating Wrapper Objects
* Wrapper objects can be created using the constructor of the corresponding wrapper class.

Example:

```java
Integer myInt = new Integer(10);
Double myDouble = new Double(3.14);
Character myChar = new Character('a');
Boolean myBoolean = new Boolean(true);
```

## Autoboxing

Autoboxing is the automatic conversion of a primitive type into its corresponding wrapper class. Autoboxing allows us to use primitive data types as objects without the need for explicit instantiation of the wrapper class.

Example:
```java
int myInt = 10;
Integer myInteger = myInt; // autoboxing

```

## Wrapper Objects Conversion
Wrapper objects can be converted to primitive data types using the xxxValue() methods provided by the wrapper classes.

Example:
```java
Integer myInt = new Integer(10);
int primitiveInt = myInt.intValue(); // converting Integer to int
```

```java
int num1 = 10;        // primitive int variable
Integer num2 = 20;    // Integer object variable
Integer num3 = null;  // Integer object variable set to null

int sum = num1 + num2;  // using int and Integer together (autoboxing)
// int sum2 = num1 + num3;  // error: cannot convert null to int (unboxing)
```

# Garbage Collection

Garbage collection is an automatic memory management process in Java. It is the process of reclaiming memory that is no longer being used by the program. In Java, the garbage collector runs in the background, periodically scanning the heap for objects that are no longer referenced by the program.

The garbage collector identifies and deletes objects that are no longer being used by the program, freeing up memory for new objects to be created. Garbage collection ensures that memory is used efficiently, preventing memory leaks and out-of-memory errors.

## Java Memory Management Overview

Java's memory management is automatic and transparent to the developer. Memory is managed by the Java Virtual Machine (JVM), which provides a heap where objects are allocated and managed.

Java's memory management consists of three main components:

* Heap: This is where objects are allocated and managed. The heap is divided into two areas: the young generation and the old generation.
* Stack: This is where method calls and local variables are stored. The stack is organized as a stack of frames, with each frame containing the state of a method invocation.
* Method Area: This is where class-level data is stored, such as class definitions, static variables, and method code.

When an object is created in Java, memory is allocated from the heap. When an object is no longer referenced by the program, it becomes eligible for garbage collection. The garbage collector periodically scans the heap for objects that are no longer referenced and frees up memory for new objects to be created.

Java's memory management is designed to be automatic and efficient, reducing the risk of memory leaks and other memory-related issues. However, it is important for developers to understand how memory is managed in Java to avoid common pitfalls and optimize their programs for performance.


# Collections and Generics

Collections and generics are important concepts in Java programming. Collections are used to store and manipulate groups of objects, while generics provide a mechanism for creating parameterized types.

## HashCode and Equals methods

In Java, the hashCode() and equals() methods are used to compare objects for equality. The hashCode() method returns an integer value that represents the object's unique hash code, while the equals() method compares two objects for equality.

When implementing the equals() method, it is important to also implement the hashCode() method to ensure that equal objects have the same hash code.

Example:

```java
public class Person {
    private int id;
    private String name;
    
    // constructors, getters and setters
    
    @Override
    public boolean equals(Object obj) {
        if (obj == this) return true;
        if (!(obj instanceof Person)) return false;
        Person other = (Person) obj;
        return other.getId() == this.getId() &&
               other.getName().equals(this.getName());
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }
}

```

## Collections classes

The java.util package provides a set of classes that implement various collection types, such as lists, sets, and maps. These classes provide a convenient and efficient way to store and manipulate groups of objects.

Example:

```java
List<String> myList = new ArrayList<String>();
myList.add("John");
myList.add("Mary");
myList.add("Bob");

Set<Integer> mySet = new HashSet<Integer>();
mySet.add(1);
mySet.add(2);
mySet.add(3);

Map<String, Integer> myMap = new HashMap<String, Integer>();
myMap.put("John", 30);
myMap.put("Mary", 25);
myMap.put("Bob", 40);
```

## Comparator and Comparable interfaces

The Comparator and Comparable interfaces are used to define custom sorting order for objects. Comparable is an interface that defines a natural ordering for objects, while Comparator is an interface that defines a custom ordering.

Example:

```java
public class Person implements Comparable<Person> {
    private String name;
    private int age;
    
    // constructors, getters and setters
    
    @Override
    public int compareTo(Person other) {
        return this.getAge() - other.getAge();
    }
}

List<Person> myList = new ArrayList<Person>();
myList.add(new Person("John", 30));
myList.add(new Person("Mary", 25));
myList.add(new Person("Bob", 40));

Collections.sort(myList); // sorts by age in ascending order
```java

## Collections Sorting

The Collections class provides a set of static methods that can be used to sort collections. The sort() method is used to sort a collection in natural order, while the sort() method that takes a Comparator argument is used to sort a collection using a custom ordering.

Example:

```java
List<String> myList = new ArrayList<String>();
myList.add("John");
myList.add("Mary");
myList.add("Bob");

Collections.sort(myList); // sorts in natural order

Collections.sort(myList, new Comparator<String>() {
    public int compare(String s1, String s2) {
        return s1.length() - s2.length();
    }
}); // sorts by length of strings in ascending order

```

## Generics
Generics provide a way to create parameterized types, enabling the type safety of a programming language to be extended to collections and other generic types. Generics allow a single class or method to be used with different types of objects.

Generics are defined using angle brackets (< and >), and can be used with classes, interfaces, and methods. The type parameter is specified inside the angle brackets, and can be any valid Java type.

Example:

```java
public class Box<T> {
    private T item;
    
    public void setItem(T item) {
        this.item = item;
    }
    
    public T getItem() {
        return item;
    }
}

Box<String> boxOfStrings = new Box<String>();
boxOfStrings.setItem("Hello");
String s = boxOfStrings.getItem();

Box<Integer> boxOfIntegers = new Box<Integer>();
boxOfIntegers.setItem(42);
int i = boxOfIntegers.getItem();

```

# File IO

File I/O (input/output) is a way of working with files to read from and write to them. Java provides a variety of classes to work with files and streams.

## File Class
The File class is used to work with files and directories on the file system. It provides methods for creating, deleting, and renaming files and directories.

Example:
```java
File file = new File("example.txt");
if (!file.exists()) {
    file.createNewFile();
}
File directory = new File("example_directory");
if (!directory.exists()) {
    directory.mkdir();
}
```

## FileInputStream and FileOutputStream Classes

The FileInputStream and FileOutputStream classes are used to read and write files as streams of bytes. They can be used to read and write any type of file, including text files and binary files.

Example:

```java
try (FileInputStream input = new FileInputStream("example.txt");
     FileOutputStream output = new FileOutputStream("example_copy.txt")) {
    byte[] buffer = new byte[1024];
    int bytesRead;
    while ((bytesRead = input.read(buffer)) != -1) {
        output.write(buffer, 0, bytesRead);
    }
} catch (IOException e) {
    e.printStackTrace();
}

```

## BufferedReader and BufferedWriter Classes

The BufferedReader and BufferedWriter classes are used to read and write text files. They can be used to read and write text files line by line, which is more efficient than reading and writing the entire file at once.

Example:

```java
try (BufferedReader reader = new BufferedReader(new FileReader("example.txt"));
     BufferedWriter writer = new BufferedWriter(new FileWriter("example_copy.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        writer.write(line);
        writer.newLine();
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

There are several file-related classes in Java that are used for performing file input/output operations. Here are some of the most commonly used file-related classes in Java:

* File: The File class is used to represent a file or directory path in the file system. It provides methods for creating, deleting, renaming, and listing files and directories.

* FileInputStream and FileOutputStream: These classes are used for reading and writing binary data to and from files.

* FileReader and FileWriter: These classes are used for reading and writing character data to and from files.

* BufferedReader and BufferedWriter: These classes are used for reading and writing text data to and from files with improved performance by buffering data.

* RandomAccessFile: This class provides methods for both reading and writing data to a file at a specific position.

* Scanner: The Scanner class is used to parse data from a file or other input source.

* Path and Paths: These classes provide methods for working with file paths in a platform-independent way.

* Files: The Files class provides methods for performing common file operations such as copying, moving, deleting, and checking for file existence.

* DirectoryStream: This interface is used for iterating over the contents of a directory.

* ZipInputStream and ZipOutputStream: These classes are used for reading and writing data to and from compressed ZIP files.

## Various IO Stream Classes and their usages.


In Java, there are two types of I/O streams: byte streams and character streams. Byte streams are used to handle I/O of raw binary data, while character streams are used to handle I/O of character data.

Here are some of the commonly used I/O stream classes in Java:

### FileInputStream/FileOutputStream 
Used to read/write binary data from/to a file, respectively.

Example:
```java
FileInputStream in = null;
FileOutputStream out = null;

try {
    in = new FileInputStream("input.txt");
    out = new FileOutputStream("output.txt");
    int c;

    while ((c = in.read()) != -1) {
        out.write(c);
    }
} catch (IOException e) {
    e.printStackTrace();
} finally {
    try {
        if (in != null) {
            in.close();
        }
        if (out != null) {
            out.close();
        }
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

### FileReader/FileWriter
Used to read/write character data from/to a file, respectively.

Example:
```java
FileReader reader = null;
FileWriter writer = null;

try {
    reader = new FileReader("input.txt");
    writer = new FileWriter("output.txt");
    int c;

    while ((c = reader.read()) != -1) {
        writer.write(c);
    }
} catch (IOException e) {
    e.printStackTrace();
} finally {
    try {
        if (reader != null) {
            reader.close();
        }
        if (writer != null) {
            writer.close();
        }
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

### ByteArrayInputStream/ByteArrayOutputStream
Used to read/write binary data to/from a byte array, respectively.

Example
```java
byte[] bytes = "Hello World".getBytes();
ByteArrayInputStream in = new ByteArrayInputStream(bytes);
ByteArrayOutputStream out = new ByteArrayOutputStream();

int c;

while ((c = in.read()) != -1) {
    out.write(c);
}

byte[] outputBytes = out.toByteArray();
```

### CharArrayReader/CharArrayWriter
Used to read/write character data to/from a character array, respectively.

Example
```java
char[] chars = "Hello World".toCharArray();
CharArrayReader reader = new CharArrayReader(chars);
CharArrayWriter writer = new CharArrayWriter();

int c;

while ((c = reader.read()) != -1) {
    writer.write(c);
}

char[] outputChars = writer.toCharArray();
```

### DataInputStream/DataOutputStream
Used to read/write primitive data types from/to a stream, respectively.

Example:
```java
FileOutputStream fileOut = new FileOutputStream("data.txt");
DataOutputStream out = new DataOutputStream(fileOut);

out.writeInt(123);
out.writeDouble(3.14);
out.writeUTF("Hello World");

out.close();

FileInputStream fileIn = new FileInputStream("data.txt");
DataInputStream in = new DataInputStream(fileIn);

int intValue = in.readInt();
double doubleValue = in.readDouble();
String stringValue = in.readUTF();

in.close();
```

### FilterInputStream/FilterOutputStream

FilterInputStream and FilterOutputStream are classes in Java that are used to wrap other input/output streams and provide additional functionality. They are subclasses of InputStream and OutputStream, respectively, and can be used to add buffering, encryption, compression, or other types of filtering to an input/output stream.

FilterInputStream is a class that provides methods for reading bytes from an input stream and can be used to filter data as it is read. Some examples of filters that can be applied to an input stream include buffering, decryption, and decompression.FilterInputStream class is an abstract class and must be extended by a concrete subclass that implements the read method.

FilterOutputStream is a class that provides methods for writing bytes to an output stream and can be used to filter data as it is written

## Class Hierarchy

The File, InputStream, OutputStream, Reader, and Writer classes are all part of the Java I/O class hierarchy. The FileInputStream and FileOutputStream classes are subclasses of InputStream and OutputStream, respectively. The BufferedReader and BufferedWriter classes are subclasses of Reader and Writer, respectively.

```
    java.lang.Object
        |
    java.io.InputStream        java.io.OutputStream
        |                             |
    java.io.FileInputStream   java.io.FileOutputStream
                                |
                           java.io.FilterOutputStream
                                |
                           java.io.PrintStream
                                
    java.io.Reader             java.io.Writer
        |                             |
    java.io.BufferedReader   java.io.BufferedWriter

```

![file_io](https://user-images.githubusercontent.com/57245377/230833448-e093f5f4-a1d4-4935-8c0e-86a1f5eda1e8.jpg)



# Java Stream API

Java Stream API is a set of classes and interfaces in the Java programming language that supports functional-style operations on streams of elements. Streams are a way of processing collections of data in a declarative way, without the need for explicit iteration or looping constructs.

The Stream API was introduced in Java 8 and has since become an essential part of the Java ecosystem. Streams can be created from various data sources, such as collections, arrays, I/O channels, and generators. Once a stream is created, it can be transformed and manipulated using a rich set of operations, such as filtering, mapping, reducing, and collecting.

One of the main benefits of the Stream API is that it allows for parallel processing of data, making use of multiple CPU cores and increasing the performance of the application. Another advantage is that it encourages a more functional programming style, which can lead to more concise and readable code.

To use the Stream API, you first need to create a stream from a data source.

Example
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
List<Integer> evenNumbers = numbers.stream()
                                    .filter(n -> n % 2 == 0)
                                    .collect(Collectors.toList());
```

## Lambda Expressions

Lambda expressions in Java are a concise way to represent a functional interface implementation. They are essentially anonymous functions that can be passed around as objects, just like any other object in Java. Lambda expressions were introduced in Java 8, and they provide a way to write more concise and readable code, particularly when working with collections and streams.

In Java, a lambda expression is made up of three parts:

* The parameter list: This defines the parameters that the lambda expression will take. It's similar to the parameter list in a method definition, except that the types of the parameters can often be inferred by the compiler.

* The arrow token: This separates the parameter list from the body of the lambda expression. It's represented by the -> symbol.

* The body of the lambda expression: This is the code that will be executed when the lambda expression is called. It can be a single expression or a block of code enclosed in braces. If the body contains a single expression, the braces can be omitted.

Example:
```java
List<String> list = Arrays.asList("apple", "banana", "orange");
list.stream()
    .filter(s -> s.startsWith("a"))
    .forEach(System.out::println);
```

## Functional Interfaces

Functional interfaces are interfaces that have only one abstract method. They are used extensively in the Stream API as the types of lambda expressions.

Example:
```java
@FunctionalInterface
interface MyFunctionalInterface {
    void doSomething();
}

```

## Supplier, Consumer, and BiConsumer

The Supplier interface represents a function that takes no arguments and returns a value. The Consumer interface represents a function that takes an argument and returns no value. The BiConsumer interface represents a function that takes two arguments and returns no value.

Example:

```java
Supplier<Integer> supplier = () -> 42;
Consumer<String> consumer = s -> System.out.println(s);
BiConsumer<String, Integer> biConsumer = (s, i) -> System.out.println(s + i);

```

## Predicate and BiPredicate

The Predicate interface represents a function that takes an argument and returns a boolean value. The BiPredicate interface represents a function that takes two arguments and returns a boolean value.

Example:

```java
Predicate<String> predicate = s -> s.startsWith("a");
BiPredicate<String, Integer> biPredicate = (s, i) -> s.length() == i;
```

## Function and BiFunction

The Function interface represents a function that takes an argument and returns a value. The BiFunction interface represents a function that takes two arguments and returns a value.

Example:

```java
Function<String, Integer> function = s -> s.length();
BiFunction<String, Integer, String> biFunction = (s, i) -> s.substring(0, i);
```

## UnaryOperator and BinaryOperator

The UnaryOperator interface represents a function that takes one argument and returns a value of the same type. The BinaryOperator interface represents a function that takes two arguments of the same type and returns a value of the same type.

Example:
```java
UnaryOperator<Integer> unaryOperator = i -> i * i;
BinaryOperator<Integer> binaryOperator = (i1, i2) -> i1 + i2;
```
## Using Java Streams with Collections

Java Streams can be used to process any type of collection, including lists, sets, and maps.

Example:

```java
List<String> list = Arrays.asList("apple", "banana", "orange");
list.stream()
    .filter(s -> s.startsWith("a"))
    .map(String::toUpperCase)
    .forEach(System.out::println);
```
This code creates a stream from the list, filters out all the elements that do not start with "a", converts the remaining elements to upper case, and then prints them to the console.


# Serialization

Serialization is the process of converting an object into a stream of bytes that can be sent over a network or saved to a file. Deserialization is the process of converting the byte stream back into an object. In Java, serialization is done through the java.io.Serializable interface.

## ObjectOutputStream and ObjectInputStream

The ObjectOutputStream and ObjectInputStream classes are used to serialize and deserialize objects. ObjectOutputStream writes objects to a stream, and ObjectInputStream reads objects from a stream.

Example:
```java
class MyClass implements Serializable {
    private int x;
    private transient String s; // transient fields are not serialized
    
    public MyClass(int x, String s) {
        this.x = x;
        this.s = s;
    }
}

MyClass obj = new MyClass(42, "hello");
ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("file.dat"));
out.writeObject(obj);
out.close();

ObjectInputStream in = new ObjectInputStream(new FileInputStream("file.dat"));
MyClass obj2 = (MyClass) in.readObject();
in.close();

```
## Object Graphs

An object graph is a collection of objects that are connected to each other through references. When an object graph is serialized, all the objects in the graph are serialized.

Example:

```java
class Person implements Serializable {
    private String name;
    private Address address;
    // ...
}

class Address implements Serializable {
    private String street;
    private String city;
    // ...
}

Person person = new Person("John", new Address("123 Main St", "Anytown"));
ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("file.dat"));
out.writeObject(person);
out.close();

ObjectInputStream in = new ObjectInputStream(new FileInputStream("file.dat"));
Person person2 = (Person) in.readObject();
in.close();

```

In this example, both the Person and Address objects are serialized because they are connected to each other through the Person object's address field.

## Using writeObject and readObject

The writeObject and readObject methods can be used to customize the serialization and deserialization process. These methods are called by the ObjectOutputStream and ObjectInputStream classes, respectively, during serialization and deserialization.

Example:

```java
class MyClass implements Serializable {
    private int x;
    private String s;
    
    public MyClass(int x, String s) {
        this.x = x;
        this.s = s;
    }
    
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();
        out.writeInt(x * 2); // serialize a modified value of x
    }
    
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        x = in.readInt() / 2; // deserialize the modified value of x
    }
}

MyClass obj = new MyClass(42, "hello");
ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("file.dat"));
out.writeObject(obj);
out.close();

ObjectInputStream in = new ObjectInputStream(new FileInputStream("file.dat"));
MyClass obj2 = (MyClass) in.readObject();
in.close();

```

In this example, the writeObject method multiplies the value of x by 2 before serialization, and the readObject method divides the value of x by 2 after deserialization. This allows the object to be serialized and deserialized in a customized way.


# Inner Classes
In Java, an inner class is a class that is defined inside another class. There are four types of inner classes: regular inner classes, method-local inner classes, anonymous inner classes, and static inner classes.

## Regular Inner Classes
A regular inner class is a non-static inner class that is defined inside another class. It has access to the outer class's fields and methods.

Example:

```java
public class Outer {
    private int x;
    
    public class Inner {
        public void foo() {
            x = 42; // access the outer class's field
            bar(); // access the outer class's method
        }
    }
    
    public void bar() {
        // ...
    }
}

Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
inner.foo();

```

In this example, the Inner class is defined inside the Outer class. It can access the Outer class's x field and bar method.

## Method-Local Inner Class

A method-local inner class is a class that is defined inside a method. It has access to the method's final or effectively final variables.

Example:
```java
public class Outer {
    public void foo() {
        final int x = 42;
        
        class Inner {
            public void bar() {
                System.out.println(x); // access the method's variable
            }
        }
        
        Inner inner = new Inner();
        inner.bar();
    }
}

Outer outer = new Outer();
outer.foo();
```
In this example, the Inner class is defined inside the foo method. It can access the x variable because it is final.

## Anonymous Inner Class

An anonymous inner class is a class that is defined and instantiated at the same time. It is typically used to implement an interface or extend a class.

Example:

```java
public class Outer {
    public void foo() {
        Runnable r = new Runnable() { // anonymous inner class
            public void run() {
                // ...
            }
        };
        
        Thread t = new Thread(r);
        t.start();
    }
}

Outer outer = new Outer();
outer.foo();
```
In this example, the anonymous inner class implements the Runnable interface. It is defined and instantiated at the same time, and then passed as an argument to the Thread constructor.

## Static Inner Class
A static inner class is a class that is defined inside another class and marked as static. It does not have access to the outer class's fields and methods.

Example:
```java
public class Outer {
    private static int x;
    
    public static class Inner {
        public void foo() {
            x = 42; // access the outer class's static field
        }
    }
}

Outer.Inner inner = new Outer.Inner();
inner.foo();
```
In this example, the Inner class is defined inside the Outer class and marked as static. It can access the Outer class's static x field.


# Threads

Thread is a lightweight process that enables concurrent execution of two or more parts of a program for maximum utilization of CPU. Threads can be used to perform complex tasks in the background while keeping the main thread responsive to user input.

## Creating Threads and starting
To create a new thread in Java, there are two ways:

1.Extending the Thread class:
To create a new thread, we can create a class that extends the Thread class and override its run method. The run method contains the code that is executed in the new thread.
Example:

```java
class MyThread extends Thread {
   public void run() {
      System.out.println("MyThread is running.");
   }
}

public class Main {
   public static void main(String[] args) {
      MyThread myThread = new MyThread();
      myThread.start();
   }
}
```

2.Implementing the Runnable interface:

To create a new thread, we can create a class that implements the Runnable interface and override its run method. The run method contains the code that is executed in the new thread.

Example
``` java
class MyRunnable implements Runnable {
   public void run() {
      System.out.println("MyRunnable is running.");
   }
}

public class Main {
   public static void main(String[] args) {
      MyRunnable myRunnable = new MyRunnable();
      Thread thread = new Thread(myRunnable);
      thread.start();
   }
}
```

## Thread States
A thread can be in one of the following states: new, runnable, blocked, waiting, timed waiting, or terminated.

* New: A thread that has been created but not yet started.
* Runnable: A thread that is eligible to run but may not be currently executing.
* Blocked: A thread that is waiting for a monitor lock to enter a synchronized block or method.
* Waiting: A thread that is waiting for another thread to perform a particular action.
* Timed waiting: A thread that is waiting for a specified period of time.
* Terminated: A thread that has completed execution.
* Sleep, notify, notifyAll, yield, join methods

There are several methods that can be used to control a thread's behavior:

* sleep(): Causes the thread to sleep for a specified amount of time.
* notify(): Wakes up a single thread that is waiting on the object's monitor.
* notifyAll(): Wakes up all threads that are waiting on the object's monitor.
* yield(): This method causes the currently executing thread to pause and allows other threads to execute
* join(): This method waits for the completion of the specified thread.


Example:

```java
public class MyThread extends Thread {
    public void run() {
        synchronized(this) {
            try {
                wait(); // wait for notify() or notifyAll()
            } catch (InterruptedException e) {
                // handle exception
            }
        }
    }
}

MyThread thread = new MyThread();
thread.start();
synchronized(thread) {
    thread.notify(); // wake up the thread
}
```
In this example, the wait() method is called to put the thread in the waiting state. The notify() method is called to wake up the thread.

## Synchronization
In Java, synchronization is used to control access to shared resources. A block of code can be marked as synchronized to ensure that only one thread can execute it at a time.

Example:

```java
public class MyThread extends Thread {
    private int count;
    
    public synchronized void increment() {
        count++;
    }
    
    public void run() {
        for (int i = 0; i < 10; i++) {
            increment();
        }
    }
}

MyThread t1 = new MyThread();
MyThread t2 = new MyThread();
t1.start();
t2.start();
t1.join();
t2.join();
System.out.println(t1.getCount() + t2.getCount());
```
In this example, the increment() method is marked as synchronized to ensure that only one thread can modify the count variable at a time.

## Locks:

Locks are used to synchronize access to shared resources and to prevent thread interference and memory consistency errors. They provide a more flexible way to obtain and release locks than the synchronized block.

Java provides two types of locks: ReentrantLock and ReentrantReadWriteLock. ReentrantLock is used for exclusive access to a shared resource, while ReentrantReadWriteLock is used for shared access, allowing multiple readers but only one writer at a time.

Here's an example of how to use ReentrantLock to synchronize access to a shared resource:
```java
import java.util.concurrent.locks.*;

public class Example {
    private final ReentrantLock lock = new ReentrantLock();
    private int count;

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }

    public int getCount() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }
}
```

## Thread Interaction:

Thread interaction refers to the way threads communicate with each other in order to coordinate their activities. There are several ways to achieve thread interaction in Java, such as wait/notify mechanism, join() method, and inter-thread communication using shared objects.

One common way to achieve thread interaction is through the wait/notify mechanism. In this mechanism, one thread waits for another thread to notify it when a certain condition is met. Here's an example:

```java
public class WaitNotifyExample {
    private boolean isReady = false;

    public synchronized void waitForSignal() throws InterruptedException {
        while (!isReady) {
            wait();
        }
    }

    public synchronized void setSignal() {
        isReady = true;
        notifyAll();
    }
}
```

In this example, one thread calls the waitForSignal() method and waits until the setSignal() method is called by another thread. The setSignal() method sets the isReady flag to true and notifies all waiting threads. When the waiting thread wakes up, it checks the isReady flag again to make sure the condition has been met before proceeding.





