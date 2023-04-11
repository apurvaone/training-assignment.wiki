In Java, an inner class is a class that is defined inside another class. There are four types of inner classes: regular inner classes, method-local inner classes, anonymous inner classes, and static inner classes.

## **Regular Inner Classes**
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

## **Method-Local Inner Class**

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

## **Anonymous Inner Class**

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

## **Static Inner Class**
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

![Types-of-Nested-Class-in-Java](https://user-images.githubusercontent.com/57245377/231071438-eb39ea3d-81ab-4dfd-b533-08e8109817d6.jpg)


