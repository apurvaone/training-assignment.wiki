File I/O (input/output) is a way of working with files to read from and write to them. Java provides a variety of classes to work with files and streams.

## File Class
The **`File`** class is used to work with files and directories on the file system. It provides methods for creating, deleting, and renaming files and directories.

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

## **FileInputStream** and **FileOutputStream** Classes

The `FileInputStream` and `FileOutputStream` classes are used to read and write files as _**streams of bytes**_. They can be used to read and write any type of file, including text files and binary files.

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

## **BufferedReader** and **BufferedWriter** Classes

The **`BufferedReader`** and **`BufferedWriter`** classes are used to read and write text files. They can be used to read and write text files line by line, which is more efficient than reading and writing the entire file at once.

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

* **`File`**: The `File` class is used to represent a file or directory path in the file system. It provides methods for creating, deleting, renaming, and listing files and directories.

* **`FileInputStream`** and **`FileOutputStream`**: These classes are used for reading and writing binary data to and from files.

* **`FileReader`** and **`FileWriter`**: These classes are used for reading and writing character data to and from files.

* **`BufferedReader`** and **`BufferedWriter`**: These classes are used for reading and writing text data to and from files with improved performance by buffering data.

* **`RandomAccessFile`**: This class provides methods for both reading and writing data to a file at a specific position.

* **`Scanner`**: The `Scanner` class is used to parse data from a file or other input source.

* **`Path`** and **`Paths`**: These classes provide methods for working with file paths in a platform-independent way.

* **`Files`**: The Files class provides methods for performing common file operations such as copying, moving, deleting, and checking for file existence.

* **`DirectoryStream`**: This interface is used for iterating over the contents of a directory.

* **`ZipInputStream`** and **`ZipOutputStream`**: These classes are used for reading and writing data to and from compressed ZIP files.

## Various IO Stream Classes and their usages.


In Java, there are two types of I/O streams: `byte streams` and `character streams`. Byte streams are used to handle I/O of raw binary data, while character streams are used to handle I/O of character data.

Here are some of the commonly used I/O stream classes in Java:

### **FileInputStream**/**FileOutputStream**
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

### **FileReader**/**FileWriter**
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

### **ByteArrayInputStream**/**ByteArrayOutputStream**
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

### **CharArrayReader**/**CharArrayWriter**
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

### **DataInputStream**/**DataOutputStream**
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

### **FilterInputStream**/**FilterOutputStream**

`FilterInputStream` and `FilterOutputStream` are classes in Java that are used to wrap other input/output streams and provide additional functionality. They are subclasses of InputStream and OutputStream, respectively, and can be used to add buffering, encryption, compression, or other types of filtering to an input/output stream.

`FilterInputStream` is a class that provides methods for reading bytes from an input stream and can be used to filter data as it is read. Some examples of filters that can be applied to an input stream include buffering, decryption, and decompression.FilterInputStream class is an abstract class and must be extended by a concrete subclass that implements the read method.

`FilterOutputStream` is a class that provides methods for writing bytes to an output stream and can be used to filter data as it is written

## Class Hierarchy

The `File`, `InputStream`, `OutputStream`, `Reader`, and `Writer` classes are all part of the _**Java I/O class **_hierarchy. The `FileInputStream` and `FileOutputStream` classes are subclasses of **`InputStream`** and **`OutputStream`**, respectively. The `BufferedReader` and `BufferedWriter` classes are subclasses of **`Reader`** and **`Writer`**, respectively.


![file_io](https://user-images.githubusercontent.com/57245377/230833448-e093f5f4-a1d4-4935-8c0e-86a1f5eda1e8.jpg)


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


