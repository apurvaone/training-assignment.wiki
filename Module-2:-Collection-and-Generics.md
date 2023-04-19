Collections and generics are important concepts in Java programming. Collections are used to store and manipulate groups of objects, while generics provide a mechanism for creating parameterized types.

## HashCode and Equals methods

In Java, the `hashCode()` and `equals()` methods are used to compare objects for equality. The `hashCode()` method returns an integer value that represents the object's unique hash code, while the `equals()` method compares two objects for equality.

When implementing the `equals()` method, it is important to also implement the `hashCode() `method to ensure that equal objects have the same hash code.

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

The _**java.util**_ package provides a set of classes that implement various collection types, such as lists, sets, and maps. These classes provide a convenient and efficient way to store and manipulate groups of objects.

![Collection-Framework-1](https://user-images.githubusercontent.com/57245377/231064173-8dd09c11-667b-4a70-bcb5-a8fe4dc93972.png)


Example:

```java
//ArrayList
List<String> myList = new ArrayList<String>();
myList.add("John");
myList.add("Mary");
myList.add("Bob");

//HashSet
Set<Integer> mySet = new HashSet<Integer>();
mySet.add(1);
mySet.add(2);
mySet.add(3);

//HashMap
Map<String, Integer> myMap = new HashMap<String, Integer>();
myMap.put("John", 30);
myMap.put("Mary", 25);
myMap.put("Bob", 40);

//LinkedList
LinkedList<String> myLinkedList = new LinkedList<String>();
myLinkedList.add("apple");
myLinkedList.add("banana");
myLinkedList.add("cherry");

//Stack
Stack<String> myStack = new Stack<String>();
myStack.push("apple");
myStack.push("banana");
myStack.push("cherry");

//Queue
Queue<String> myQueue = new LinkedList<String>();
myQueue.add("apple");
myQueue.add("banana");
myQueue.add("cherry");

//TreeSet
TreeSet<Integer> myTreeSet = new TreeSet<Integer>();
myTreeSet.add(3);
myTreeSet.add(1);
myTreeSet.add(2);

//Priority Queue
PriorityQueue<String> myPriorityQueue = new PriorityQueue<String>();
myPriorityQueue.add("apple");
myPriorityQueue.add("banana");
myPriorityQueue.add("cherry");


```

## Comparator and Comparable interfaces

The `Comparator` and `Comparable` interfaces are used to define custom sorting order for objects. `Comparable` is an interface that defines a natural ordering for objects, while `Comparator` is an interface that defines a custom ordering.


Here are the key differences between **`Comparable`** and **`Comparator`**:

* **`Comparable`** is an interface that is implemented by a class to define a natural ordering for objects of that class. In other words, it specifies how objects of that class can be compared to each other. For example, the String class implements Comparable to define a natural ordering based on lexicographic order (alphabetical order).
* **`Comparator`** is an interface that defines a custom ordering for objects of a class that may not have a natural ordering. This allows you to sort objects based on specific criteria that you define. For example, you might define a Comparator to sort a list of Person objects based on their age, or based on their name length.
* With **`Comparable`**, the natural ordering is built into the class itself, so you can simply call `compareTo()` on any two objects of that class to compare them. For example, you can compare two String objects using the `compareTo()` method because String implements Comparable.
* With **`Comparator`**, you need to define a separate class that implements the **`Comparator`** interface and provides the custom ordering logic. You then use that **`Comparator`** object to sort a collection of objects using `Collections.sort()` or another sorting method.
* The **`Comparable`** interface provides a single method, `compareTo()`, which takes one argument (the object to compare to) and returns an integer value indicating the order of the two objects. The Comparator interface provides a single method, `compare()`, which takes two arguments (the two objects to compare) and returns an integer value indicating their order.
* **`Comparable`** is used when you want to define a default ordering for objects of a class, whereas **`Comparator`** is used when you want to define a custom ordering based on specific criteria.

**Comparable Example:**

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
```

**Comparator Example**
```java
import java.util.Comparator;

public class Student {
    private String name;
    private int grade;

    public Student(String name, int grade) {
        this.name = name;
        this.grade = grade;
    }

    // Getters and setters omitted for brevity

    public static Comparator<Student> gradeComparator = new Comparator<Student>() {
        @Override
        public int compare(Student s1, Student s2) {
            if (s1.getGrade() == s2.getGrade()) {
                return s1.getName().compareTo(s2.getName());
            } else {
                return Integer.compare(s1.getGrade(), s2.getGrade());
            }
        }
    };
}
```

## Collections Sorting

The `Collections` class provides a set of static methods that can be used to sort collections. The `sort()` method is used to sort a collection in natural order, while the `sort()` method that takes a Comparator argument is used to sort a collection using a custom ordering.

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
_**Generics**_ provide a way to create parameterized types, enabling the type safety of a programming language to be extended to collections and other generic types. Generics allow a single class or method to be used with different types of objects.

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
