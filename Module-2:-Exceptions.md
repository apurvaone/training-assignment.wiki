**Exceptions** in Java are a way of handling errors and unexpected situations in a program. When an error occurs, an exception object is created and thrown by the Java runtime system. If the exception is not caught and handled, the program will terminate with an error message.

**Exception handling** is a mechanism in Java that helps deal with runtime errors that may occur during the execution of a program. An _exception is an event that disrupts the normal flow of the program and can cause it to terminate abnormally_. Exception handling in Java involves detecting, handling, and recovering from such errors.

## Using Try-Catch and Try-with-Resource

### The try-catch
The `try-catch` block in Java is _used to catch exceptions that may be thrown by a piece of code_. The code that might throw an exception is enclosed in the try block, and the code that handles the exception is enclosed in the catch block.

Example:

```java
try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
}
```

### Try with resources
The `try-with-resources` block is _used to automatically close resources that are opened in the try block_. The resources must implement the AutoCloseable interface.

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

The `finally` block in Java is used to execute code that should always be executed, regardless of whether an exception is thrown or not. The finally block is typically used to release resources that were acquired in the try block.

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

* **`Throwable`** - This is the root class of the Java exception hierarchy. It has two subclasses: Error and Exception.
* **`Error`** - This class represents errors that are not recoverable. Examples include OutOfMemoryError, StackOverflowError, and VirtualMachineError.
* **`Exception`** - This class represents exceptional conditions that can be recovered from. It has two subclasses: RuntimeException and Checked Exception.
* **`RuntimeException`** - This class represents exceptions that occur due to programming errors such as accessing an array element outside of its bounds or dividing by zero.
* **`Checked Exception`** - This class represents exceptions that are checked at compile-time. These exceptions must be either caught or declared in the method signature using the throws keyword.

* **`Throw`**- In Java, `throw` is a keyword that is used to explicitly throw an exception within a method or block of code. When a method throws an exception, it means that it has encountered an error or exceptional condition that it cannot handle and needs to pass on to the calling method to handle.

* **`Throws`** - The `Throws` keyword, on the other hand, is used in the method signature to declare that the method may throw one or more types of exceptions. This is used to provide information to the calling method or the compiler that the method may potentially throw an exception and that the caller should be prepared to handle it.

Example
```java
public void withdraw(double amount) throws InsufficientFundsException {
  if (amount > balance) {
    throw new InsufficientFundsException("Withdrawal amount is greater than account balance.");
  }
  balance -= amount;
  System.out.println("Withdrawal of " + amount + " successful. New balance is " + balance);
}
```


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

