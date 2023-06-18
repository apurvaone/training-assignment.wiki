Strings in Java are used to represent a sequence of characters. In Java, strings are objects of the String class. Strings are immutable, which means that once a string object is created, its value cannot be changed.

## String, StringBuilder and StringBuffer

In Java, Strings are immutable, which means once a `String` object is created, it cannot be modified. If we try to modify the string, a new String object is created, which is not efficient in terms of memory and performance.

To solve this problem, Java provides two mutable classes - `StringBuffer` and `StringBuilder`. These classes are designed to work with String manipulation, where we can append, insert or delete characters from a String object.

The _**StringBuffer**_ class is thread-safe, which means that it can be safely accessed by multiple threads at the same time. The StringBuilder class is not thread-safe.

Difference b/w _**StringBuilder**_ and _**StringBuffer**_

* **Thread-safety:** StringBuffer is thread-safe, which means that it can be used in a multi-threaded environment without any issues. On the other hand, StringBuilder is not thread-safe and can lead to issues in a multi-threaded environment.

* **Performance**: StringBuilder is faster than StringBuffer because it is not thread-safe and does not have the overhead of synchronization.

* **Mutability**: Both classes are mutable, which means that they allow changes to the string. However, StringBuffer is more flexible because it can be modified at any time, whereas StringBuilder is not thread-safe and should not be modified during a multi-threaded operation.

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

```java

StringBuilder sb = new StringBuilder();
sb.append("Hello");
sb.append(" World");
sb.append("!");

String result = sb.toString();
System.out.println(result); // Output: Hello World!
```


## String Manipulation and Various Methods on String Class

The String class in Java provides a wide range of methods for manipulating strings. Some of the most commonly used methods are:

* `length():` Returns the length of the string.
* `charAt(int index):` Returns the character at the specified index.
* `substring(int beginIndex, int endIndex)`: Returns a new string that is a substring of the original string.
*` indexOf(String str)`: Returns the index of the first occurrence of the specified string.
* `split(String regex)`: Splits the string into an array of substrings based on the specified regular expression.
* `trim()`: Returns a new string with leading and trailing white space removed.

## String and Memory

In Java, strings are stored in the _**heap memory**_. When a string object is created, it is stored in the heap memory and a reference to the object is returned. If another string object is created with the same value, it will be stored in a different location in memory.

Because strings are _**immutable,**_ creating a new string object every time a modification is made to a string can be inefficient in terms of memory usage. In these cases, it is recommended to use the StringBuilder or StringBuffer class to create mutable strings. These classes allow you to modify a string without creating a new object every time.
