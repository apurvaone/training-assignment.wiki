Wrapper classes are classes that encapsulate primitive types within an object. In Java, there are eight primitive types, and each has a corresponding wrapper class. The wrapper classes provide a mechanism to convert primitive data types into objects and vice versa.

The eight wrapper classes in Java are:

* **`Byte`**
* **`Short`**
* **`Integer`**
* **`Long`**
* **`Float`**
* **`Double`**
* **`Character`**
* **`Boolean`**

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

`autoboxing` is the automatic conversion of a primitive type into its corresponding wrapper class. Autoboxing allows us to use primitive data types as objects without the need for explicit instantiation of the wrapper class.

Example:
```java
int myInt = 10;
Integer myInteger = myInt; // autoboxing

```

## Unboxing

In Java, `unboxing` refers to the process of converting a wrapper class object to its corresponding primitive data type.

For example, let's say you have an Integer object and you want to get its value as an int. You can use the intValue() method to "unbox" the Integer object and get its value as an int:

Example:
```java

Integer myInteger = 10;
int myInt = myInteger.intValue();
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

![java-wrapper-classes-1024x477](https://user-images.githubusercontent.com/57245377/231062293-1cc6a822-9e6d-40ce-a41c-d094ce14c201.png)
