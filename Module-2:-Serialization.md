**Serialization** is the process of converting an object into a stream of bytes that can be sent over a network or saved to a file. **Deserialization** is the process of converting the byte stream back into an object. In Java, serialization is done through the `java.io.Serializable` interface.

![1628497417-103268](https://user-images.githubusercontent.com/57245377/231070878-6941d9c0-ee8d-40a6-b05a-26407d3a4067.png)

## **ObjectOutputStream** and **ObjectInputStream**

The `ObjectOutputStream` and `ObjectInputStream` classes are used to serialize and deserialize objects. ObjectOutputStream writes objects to a stream, and ObjectInputStream reads objects from a stream.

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
## **Object Graphs**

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

## Using **writeObject** and **readObject**

The `writeObject` and `readObject` methods can be used to customize the serialization and deserialization process. These methods are called by the `ObjectOutputStream` and `ObjectInputStream` classes, respectively, during serialization and deserialization.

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
