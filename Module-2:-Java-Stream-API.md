**Java Stream API** is a set of classes and interfaces in the Java programming language that supports functional-style operations on streams of elements. Streams are a way of processing collections of data in a declarative way, without the need for explicit iteration or looping constructs.

The **Stream API** was introduced in Java 8 and has since become an essential part of the Java ecosystem.**Streams** can be created from various data sources, such as collections, arrays, I/O channels, and generators. Once a stream is created, it can be transformed and manipulated using a rich set of operations, such as `filtering`, `mapping`, `reducing`, and `collecting`.

One of the main benefits of the **Stream** API is that it allows for parallel processing of data, making use of multiple CPU cores and increasing the performance of the application. Another advantage is that it encourages a more functional programming style, which can lead to more concise and readable code.

To use the Stream API, you first need to create a stream from a data source.

Example
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
List<Integer> evenNumbers = numbers.stream()
                                    .filter(n -> n % 2 == 0)
                                    .collect(Collectors.toList());
```

## Lambda Expressions

**Lambda** expressions in Java are a concise way to represent a functional interface implementation. They are essentially _**anonymous functions**_ that can be passed around as objects, just like any other object in Java. Lambda expressions were introduced in Java 8, and they provide a way to write more concise and readable code, particularly when working with collections and streams.

In Java, a lambda expression is made up of three parts:

* **The parameter list**: This defines the parameters that the lambda expression will take. It's similar to the parameter list in a method definition, except that the types of the parameters can often be inferred by the compiler.

* **The arrow token**: This separates the parameter list from the body of the lambda expression. It's represented by the `-> `symbol.

* **The body** of the lambda expression: This is the code that will be executed when the lambda expression is called. It can be a single expression or a block of code enclosed in braces. If the body contains a single expression, the braces can be omitted.

Example:
```java
List<String> list = Arrays.asList("apple", "banana", "orange");
list.stream()
    .filter(s -> s.startsWith("a"))
    .forEach(System.out::println);
```

## Functional Interfaces

**Functional interfaces** are interfaces that have`** only one abstract method**`. They are used extensively in the Stream API as the types of lambda expressions.

Example:
```java
@FunctionalInterface
interface MyFunctionalInterface {
    void doSomething();
}

```

## **Supplier, Consumer, and BiConsumer**

The **`Supplier`** interface represents a function that takes no arguments and returns a value. The **`Consumer`** interface represents a function that takes an argument and returns no value. The BiConsumer interface represents a function that takes two arguments and returns no value.

Example:

```java
Supplier<Integer> supplier = () -> 42;
Consumer<String> consumer = s -> System.out.println(s);
BiConsumer<String, Integer> biConsumer = (s, i) -> System.out.println(s + i);

```

## Predicate and BiPredicate

The `**Predicate**` interface represents a function that takes an argument and returns a boolean value. The `**BiPredicate**` interface represents a function that takes two arguments and returns a boolean value.

Example:

```java
Predicate<String> predicate = s -> s.startsWith("a");
BiPredicate<String, Integer> biPredicate = (s, i) -> s.length() == i;
```

## Function and BiFunction

The **`Function`** interface represents a function that takes an argument and returns a value. The **`BiFunction`** interface represents a function that takes two arguments and returns a value.

Example:

```java
Function<String, Integer> function = s -> s.length();
BiFunction<String, Integer, String> biFunction = (s, i) -> s.substring(0, i);
```

## UnaryOperator and BinaryOperator

The **`UnaryOperator`** interface represents a function that takes one argument and returns a value of the same type. The **`BinaryOperator`** interface represents a function that takes two arguments of the same type and returns a value of the same type.

Example:
```java
UnaryOperator<Integer> unaryOperator = i -> i * i;
BinaryOperator<Integer> binaryOperator = (i1, i2) -> i1 + i2;

```
![Functional interface examples in Java](https://user-images.githubusercontent.com/57245377/231068470-b0603a97-4f70-4fc9-92cc-142cdee035ff.png)



## Using Java Streams with Collections

Java Streams can be used to process any type of collection, including `lists`, `sets`, and `maps`.

Example:

```java
List<String> list = Arrays.asList("apple", "banana", "orange");
list.stream()
    .filter(s -> s.startsWith("a"))
    .map(String::toUpperCase)
    .forEach(System.out::println);
```
This code creates a stream from the list, filters out all the elements that do not start with "a", converts the remaining elements to upper case, and then prints them to the console.

