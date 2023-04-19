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




* ### **ArrayList:** 
`ArrayList` is a dynamic data structure in Java that implements the `List` interface and is part of the Java Collections Framework. It provides a way to store and manipulate a collection of objects that can dynamically grow or shrink in size as needed. It is similar to an array but has additional functionality such as the ability to add and remove elements at any position within the list, as well as other methods for searching, sorting, and manipulating the data. `ArrayList` is widely used in Java programming for its flexibility and ease of use.

```java
import java.util.ArrayList;

public class ExampleArrayList {
    public static void main(String[] args) {
        
        // Create an ArrayList to store integers
        ArrayList<Integer> numbers = new ArrayList<Integer>();
        
        // Add some numbers to the ArrayList
        numbers.add(1);
        numbers.add(2);
        numbers.add(3);
        
        // Print out the ArrayList
        System.out.println("Numbers: " + numbers);
        
        // Access an element in the ArrayList
        int firstNumber = numbers.get(0);
        System.out.println("The first number is: " + firstNumber);
        
        // Remove an element from the ArrayList
        numbers.remove(1);
        System.out.println("Numbers after removing 2: " + numbers);
        
        // Check if the ArrayList contains an element
        boolean containsThree = numbers.contains(3);
        System.out.println("Does numbers contain 3? " + containsThree);
        
        // Get the size of the ArrayList
        int size = numbers.size();
        System.out.println("The size of the ArrayList is: " + size);
        
        // Loop through the ArrayList and print out each element
        System.out.println("Printing out each element in numbers:");
        for (int i = 0; i < numbers.size(); i++) {
            int number = numbers.get(i);
            System.out.println(number);
        }
    }
}
```

**Output:**

Numbers: [1, 2, 3]\
The first number is: 1\
Numbers after removing 2:[1, 3]\
Does numbers contain 3? true\
The size of the ArrayList is: 2\
Printing out each element in numbers:\
1\
3




* ### **Linked List**
`LinkedList` is a dynamic data structure in Java that implements the `List` and `Deque` interfaces and is part of the Java Collections Framework. It is similar to an ArrayList in that it provides a way to store and manipulate a collection of objects, but uses a linked list data structure internally to provide dynamic resizing and efficient insertion and deletion of elements.

Here is an example of how to use some of the methods provided by the LinkedList class in Java:

Example: 

```java
import java.util.LinkedList;

public class ExampleLinkedList {
    public static void main(String[] args) {
        
        // Create a LinkedList to store strings
        LinkedList<String> names = new LinkedList<String>();
        
        // Add some names to the LinkedList
        names.add("Alice");
        names.add("Bob");
        names.add("Charlie");
        
        // Print out the LinkedList
        System.out.println("Names: " + names);
        
        // Access an element in the LinkedList
        String firstPerson = names.getFirst();
        System.out.println("The first person is: " + firstPerson);
        
        // Remove an element from the LinkedList
        names.removeLast();
        System.out.println("Names after removing Charlie: " + names);
        
        // Check if the LinkedList contains an element
        boolean containsBob = names.contains("Bob");
        System.out.println("Does names contain Bob? " + containsBob);
        
        // Get the size of the LinkedList
        int size = names.size();
        System.out.println("The size of the LinkedList is: " + size);
        
        // Loop through the LinkedList and print out each element
        System.out.println("Printing out each name in names:");
        for (String name : names) {
            System.out.println(name);
        }
    }
}
```


Output:

Names: [Alice, Bob, Charlie]\
The first person is: Alice\
Names after removing Charlie: [Alice, Bob]\
Does names contain Bob? true\
The size of the LinkedList is: 2\
Printing out each name in names:\
Alice\
Bob




* ### **Hashmap**

`HashMap` is a data structure in Java that implements the `Map` interface and is part of the Java Collections Framework. It provides a way to store and manipulate a collection of key-value pairs, where each key is unique and maps to a specific value. The `HashMap` class uses hashing internally to provide constant-time performance for basic operations such as insertion, deletion, and lookup.

```java
import java.util.HashMap;

public class ExampleHashMap {
    public static void main(String[] args) {
        
        // Create a HashMap to store student grades
        HashMap<String, Integer> grades = new HashMap<String, Integer>();
        
        // Add some grades to the HashMap
        grades.put("Alice", 90);
        grades.put("Bob", 80);
        grades.put("Charlie", 95);
        
        // Print out the HashMap
        System.out.println("Grades: " + grades);
        
        // Access a value in the HashMap using a key
        int aliceGrade = grades.get("Alice");
        System.out.println("Alice's grade is: " + aliceGrade);
        
        // Remove an element from the HashMap
        grades.remove("Charlie");
        System.out.println("Grades after removing Charlie: " + grades);
        
        // Check if the HashMap contains a key
        boolean containsBob = grades.containsKey("Bob");
        System.out.println("Does grades contain Bob? " + containsBob);
        
        // Get the size of the HashMap
        int size = grades.size();
        System.out.println("The size of the HashMap is: " + size);
        
        // Loop through the HashMap and print out each key-value pair
        System.out.println("Printing out each student's name and grade:");
        for (String name : grades.keySet()) {
            int grade = grades.get(name);
            System.out.println(name + ": " + grade);
        }
    }
}
```

Output:

Grades: {Alice=90, Bob=80, Charlie=95}\
Alice's grade is: 90\
Grades after removing Charlie: {Alice=90, Bob=80}\
Does grades contain Bob? true\
The size of the HashMap is: 2\
Printing out each student's name and grade:\
Alice: 90\
Bob: 80





* ### **Stack**

`Stack` is a data structure in Java that implements the Last-In-First-Out (LIFO) principle. It is part of the Java Collections Framework and provides a way to store and manipulate a collection of elements in which the last element added is the first one to be removed. The `Stack` class provides several methods for adding, removing, and accessing elements in the stack.


```java
import java.util.Stack;

public class ExampleStack {
    public static void main(String[] args) {
        
        // Create a Stack to store some books
        Stack<String> books = new Stack<String>();
        
        // Push some books onto the stack
        books.push("The Great Gatsby");
        books.push("To Kill a Mockingbird");
        books.push("1984");
        books.push("Pride and Prejudice");
        
        // Print out the stack
        System.out.println("Books on the stack: " + books);
        
        // Peek at the top of the stack
        String topBook = books.peek();
        System.out.println("The top book on the stack is: " + topBook);
        
        // Pop the top element from the stack
        String poppedBook = books.pop();
        System.out.println("Popped book: " + poppedBook);
        
        // Print out the stack again
        System.out.println("Books on the stack after popping: " + books);
        
        // Search for an element in the stack
        int index = books.search("1984");
        if (index != -1) {
            System.out.println("1984 is at position " + index + " in the stack.");
        } else {
            System.out.println("1984 is not in the stack.");
        }
        
        // Check if the stack is empty
        boolean isEmpty = books.empty();
        System.out.println("Is the stack empty? " + isEmpty);
    }
}
```


**Output:**

Books on the stack: [The Great Gatsby, To Kill a Mockingbird, 1984, Pride and Prejudice]\
The top book on the stack is: Pride and Prejudice\
Popped book: Pride and Prejudice\
Books on the stack after popping: [The Great Gatsby, To Kill a Mockingbird, 1984]\
1984 is at position 1 in the stack.\
Is the stack empty? false





* ### **Queue**

`Queue` is a data structure in Java that implements the First-In-First-Out (FIFO) principle. It is part of the Java Collections Framework and provides a way to store and manipulate a collection of elements in which the first element added is the first one to be removed. The `Queue` interface provides several methods for adding, removing, and accessing elements in the queue.

Example
```java
import java.util.LinkedList;
import java.util.Queue;

public class ExampleQueue {
    public static void main(String[] args) {
        
        // Create a Queue to store some customers
        Queue<String> customers = new LinkedList<String>();
        
        // Add some customers to the queue
        customers.add("Alice");
        customers.add("Bob");
        customers.add("Charlie");
        customers.add("Dave");
        
        // Print out the queue
        System.out.println("Customers in the queue: " + customers);
        
        // Peek at the head of the queue
        String firstCustomer = customers.peek();
        System.out.println("The first customer in the queue is: " + firstCustomer);
        
        // Remove the head element from the queue
        String removedCustomer = customers.remove();
        System.out.println("Removed customer: " + removedCustomer);
        
        // Print out the queue again
        System.out.println("Customers in the queue after removing one: " + customers);
        
        // Add a new customer to the queue
        customers.add("Eve");
        System.out.println("Added customer: Eve");
        
        // Print out the queue again
        System.out.println("Customers in the queue after adding one: " + customers);
        
        // Check if the queue contains a specific element
        boolean containsCharlie = customers.contains("Charlie");
        System.out.println("Does the queue contain Charlie? " + containsCharlie);
        
        // Retrieve and remove the head of the queue
        String retrievedCustomer = customers.poll();
        System.out.println("Retrieved and removed customer: " + retrievedCustomer);
        
        // Print out the queue again
        System.out.println("Customers in the queue after polling one: " + customers);
    }
}
```

**Output:**

Customers in the queue: [Alice, Bob, Charlie, Dave]\
The first customer in the queue is: Alice\
Removed customer: Alice\
Customers in the queue after removing one: [Bob, Charlie, Dave]\
Added customer: Eve\
Customers in the queue after adding one: [Bob, Charlie, Dave, Eve]\
Does the queue contain Charlie? true\
Retrieved and removed customer: Bob\
Customers in the queue after polling one: [Charlie, Dave, Eve]\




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
