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

# Operators
Operators in Java are symbols that perform operations on one or more operands. There are different types of operators in Java, including arithmetic, relational, logical, and bitwise operators.

## Instanceof
The instanceof operator in Java is used to test if an object is an instance of a particular class or an interface. The instanceof operator returns a boolean value.

Example:

```
public class ExampleClass {
    //class body here
}
ExampleClass exampleObject = new ExampleClass();
if (exampleObject instanceof ExampleClass) {
    System.out.println("exampleObject is an instance of ExampleClass");
}

```
## Conditional
Conditional operators in Java are used to perform conditional operations. The ? and : operators form the conditional operator, also known as the ternary operator.

Example:
```
int x = 10;
int y = 20;
int max = (x > y) ? x : y;
System.out.println("The maximum value is: " + max);

```

## Logical
Logical operators in Java are used to perform logical operations. The logical operators are && (logical AND), || (logical OR), and ! (logical NOT).

Example:
```
boolean a = true;
boolean b = false;
boolean result1 = (a && b);
boolean result2 = (a || b);
boolean result3 = !a;

```

## Arithmetic

Arithmetic operators in Java are used to perform basic arithmetic operations such as addition, subtraction, multiplication, and division. The arithmetic operators are + (addition), - (subtraction), * (multiplication), / (division), and % (modulus).

Example:
```
int x = 10;
int y = 5;
int sum = x + y;
int difference = x - y;
int product = x * y;
int quotient = x / y;
int remainder = x % y;

```

# Control Flow Statements in Java

Control flow statements in Java are used to control the order in which statements are executed in a program. There are several types of control flow statements in Java, including the for loop, enhanced for loop, while loop, do loop, switch statement, continue and break statements, and labeled and unlabeled statements.

## For Loop
The for loop is used to execute a block of code repeatedly for a specified number of times. The loop consists of three parts: initialization, condition, and update. The initialization statement is executed only once at the beginning of the loop. The condition is checked before each iteration of the loop. The update statement is executed after each iteration of the loop.

Example:

```
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
```

## Enhanced For Loop

The enhanced for loop (also known as the for-each loop) is used to iterate over an array or a collection. The loop automatically iterates through each element of the array or collection.

Example:

```
int[] arr = {1, 2, 3, 4, 5};
for (int num : arr) {
    System.out.println(num);
}
```
## While Loop

The while loop is used to execute a block of code repeatedly as long as a condition is true. The condition is checked before each iteration of the loop.

Example:
```
int i = 0;
while (i < 10) {
    System.out.println(i);
    i++;
}
```

## Do Loop
The do loop is used to execute a block of code repeatedly as long as a condition is true. The condition is checked after each iteration of the loop.

Example:
```
int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 10);
```

## Switch Statement
The switch statement is used to execute different blocks of code based on the value of a variable or an expression. The switch statement compares the value of the variable or expression to a list of possible values and executes the block of code associated with the matching value.

Example:
```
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
The continue statement is used to skip the current iteration of a loop and continue with the next iteration. The break statement is used to exit a loop prematurely.

Example:
```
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

Labeled statements are used to label a block of code, such as a loop or a switch statement. The label is used with the break and continue statements to specify which block of code to exit or continue with. Unlabeled statements are not associated with a label.

Example:

```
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

Exceptions in Java are a way of handling errors and unexpected situations in a program. When an error occurs, an exception object is created and thrown by the Java runtime system. If the exception is not caught and handled, the program will terminate with an error message.

## Using Try-Catch and Try-with-Resource

The try-catch block in Java is used to catch exceptions that may be thrown by a piece of code. The code that might throw an exception is enclosed in the try block, and the code that handles the exception is enclosed in the catch block.

Example:

```
try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
}
```

The try-with-resources block is used to automatically close resources that are opened in the try block. The resources must implement the AutoCloseable interface.

Example:
```
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    // Code that reads from the file
} catch (IOException e) {
    // Code that handles the exception
}
```

## Finally

The finally block in Java is used to execute code that should always be executed, regardless of whether an exception is thrown or not. The finally block is typically used to release resources that were acquired in the try block.

Example:
```
try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
} finally {
    // Code that is always executed
}
```

## Exception Hierarchy
The Java exception hierarchy is a tree-like structure that represents the relationships between different types of exceptions. At the top of the hierarchy is the Throwable class, which has two subclasses: Error and Exception. Error objects represent serious errors that cannot be handled by the program, while Exception objects represent less serious errors that can be handled by the program.

Exception has many subclasses, such as IOException, NullPointerException, NumberFormatException, and so on.

## Creating a Custom Exception
In Java, it is possible to create your own exception classes by extending the Exception class or one of its subclasses. Custom exceptions are useful when you want to create a specific type of exception that is not covered by the standard Java exception classes.

Example:
```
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

In addition to the String class, Java provides two other classes for working with strings: StringBuilder and StringBuffer. These classes are used to create mutable strings, which means that their values can be changed.

The StringBuffer class is thread-safe, which means that it can be safely accessed by multiple threads at the same time. The StringBuilder class is not thread-safe.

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

```
String dateString = "2023-03-05";
SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
Date date = dateFormat.parse(dateString);
```

To convert a Date object to a string, you can use the SimpleDateFormat class again.

Example:

```
Date date = new Date();
SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
String dateString = dateFormat.format(date);

```

The java.time package introduced in Java 8 provides a new set of classes for working with dates and times, including LocalDate, LocalTime, LocalDateTime, ZonedDateTime, Period, Duration, and more. These classes provide improved functionality over the Date and Calendar classes, and are recommended for new development.



