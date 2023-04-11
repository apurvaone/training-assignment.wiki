**Thread** is a lightweight process that enables concurrent execution of two or more parts of a program for maximum utilization of CPU. Threads can be used to perform complex tasks in the background while keeping the main thread responsive to user input.

## Creating **Threads** and starting
To create a new thread in Java, there are two ways:

1.Extending the **Thread** class:
To create a new thread, we can create a class that extends the Thread class and override its run method. The run method contains the code that is executed in the new thread.
Example:

```java
class MyThread extends Thread {
   public void run() {
      System.out.println("MyThread is running.");
   }
}

public class Main {
   public static void main(String[] args) {
      MyThread myThread = new MyThread();
      myThread.start();
   }
}
```

2.Implementing the Runnable interface:

To create a new thread, we can create a class that implements the Runnable interface and override its run method. The run method contains the code that is executed in the new thread.

Example
``` java
class MyRunnable implements Runnable {
   public void run() {
      System.out.println("MyRunnable is running.");
   }
}

public class Main {
   public static void main(String[] args) {
      MyRunnable myRunnable = new MyRunnable();
      Thread thread = new Thread(myRunnable);
      thread.start();
   }
}
```

## Thread States
A thread can be in one of the following states: `new,` `runnable`, `blocked`,` waiting`, `timed waiting`, or `terminated`.

* **New**: A thread that has been created but not yet started.
* **Runnable**: A thread that is eligible to run but may not be currently executing.
* **Blocked**: A thread that is waiting for a monitor lock to enter a synchronized block or method.
* **Waiting**: A thread that is waiting for another thread to perform a particular action.
* **Timed waiting**: A thread that is waiting for a specified period of time.
* **Terminated**: A thread that has completed execution.
* `Sleep`, `notify`, `notifyAll`, `yield`, `join` methods

**Thread Lifecycle:**

![lifecycleofthread](https://user-images.githubusercontent.com/57245377/231072810-c465c3d0-c197-4e84-bbd4-066973e790c6.jpg)

There are several methods that can be used to control a thread's behavior:

* `sleep()`: Causes the thread to sleep for a specified amount of time.
* `notify()`: Wakes up a single thread that is waiting on the object's monitor.
* `notifyAll()`: Wakes up all threads that are waiting on the object's monitor.
* `yield()`: This method causes the currently executing thread to pause and allows other threads to execute
* `join()`: This method waits for the completion of the specified thread.


Example:

```java
public class MyThread extends Thread {
    public void run() {
        synchronized(this) {
            try {
                wait(); // wait for notify() or notifyAll()
            } catch (InterruptedException e) {
                // handle exception
            }
        }
    }
}

MyThread thread = new MyThread();
thread.start();
synchronized(thread) {
    thread.notify(); // wake up the thread
}
```
In this example, the wait() method is called to put the thread in the waiting state. The notify() method is called to wake up the thread.

## **Synchronization**
In Java, synchronization is used to control access to shared resources. A block of code can be marked as `synchronized` to ensure that only one thread can execute it at a time.

Example:

```java
public class MyThread extends Thread {
    private int count;
    
    public synchronized void increment() {
        count++;
    }
    
    public void run() {
        for (int i = 0; i < 10; i++) {
            increment();
        }
    }
}

MyThread t1 = new MyThread();
MyThread t2 = new MyThread();
t1.start();
t2.start();
t1.join();
t2.join();
System.out.println(t1.getCount() + t2.getCount());
```
In this example, the increment() method is marked as synchronized to ensure that only one thread can modify the count variable at a time.

## Locks:

**Locks** are used to synchronize access to shared resources and to prevent thread interference and memory consistency errors. They provide a more flexible way to obtain and release locks than the synchronized block.

Java provides two types of locks: `ReentrantLock` and `ReentrantReadWriteLock`. `ReentrantLock` is used for exclusive access to a shared resource, while `ReentrantReadWriteLock` is used for shared access, allowing multiple readers but only one writer at a time.

Here's an example of how to use `ReentrantLock` to synchronize access to a shared resource:
```java
import java.util.concurrent.locks.*;

public class Example {
    private final ReentrantLock lock = new ReentrantLock();
    private int count;

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }

    public int getCount() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }
}
```

## Thread Interaction:

Thread interaction refers to the way threads communicate with each other in order to coordinate their activities. There are several ways to achieve thread interaction in Java, such as `wait`/`notify` mechanism, `join()` method, and inter-thread communication using shared objects.

One common way to achieve thread interaction is through the `wait`/`notify `mechanism. In this mechanism, one thread waits for another thread to notify it when a certain condition is met. Here's an example:

```java
public class WaitNotifyExample {
    private boolean isReady = false;

    public synchronized void waitForSignal() throws InterruptedException {
        while (!isReady) {
            wait();
        }
    }

    public synchronized void setSignal() {
        isReady = true;
        notifyAll();
    }
}
```

In this example, one thread calls the `waitForSignal()` method and waits until the `setSignal()` method is called by another thread. The `setSignal() `method sets the isReady flag to true and notifies all waiting threads. When the waiting thread wakes up, it checks the isReady flag again to make sure the condition has been met before proceeding.






