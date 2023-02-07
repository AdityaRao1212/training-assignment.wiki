# Creating Threads and starting:

Threads allow a program to operate more efficiently by doing multiple things at the same time.
Threads can be used to perform complicated tasks in the background without interrupting the main program.

There are two ways to create a thread:

* It can be created by extending the Thread class and overriding its run() method:
```
public class Main extends Thread {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

* Another way to create a thread is to implement the Runnable interface:
```
public class Main implements Runnable {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```
If the class extends the Thread class, the thread can be run by creating an instance of the class and calling its start() method.

If the class implements the Runnable interface, the thread can be run by passing an instance of the class to a Thread object's constructor and then calling the thread's start() method.

**Differences between "extending" and "implementing" Threads**

The major difference is that when a class extends the Thread class, you cannot extend any other class, but by implementing the Runnable interface, it is possible to extend from another class as well like the class MyClass extends OtherClass implements Runnable.


# Thread States:

![image](https://user-images.githubusercontent.com/72941052/217145663-37d60c45-a3d6-4c7f-8d70-f78e4da3fc4e.png)


# Sleep, notify, notifyAll, yield, join methods:

## Yield:

Suppose there are three threads t1, t2, and t3. Thread t1 gets the processor and starts its execution and thread t2 and t3 are in a Ready/Runnable state. The completion time for thread t1 is 5 hours and the completion time for t2 is 5 minutes. Since t1 will complete its execution after 5 hours, t2 has to wait for 5 hours to just finish 5 minutes job. In such scenarios where one thread is taking too much time to complete its execution, we need a way to prevent the execution of a thread in between if something important is pending. yield() helps us in doing so. 

The yield() basically means that the thread is not doing anything particularly important and if any other threads or processes need to be run, they should run. Otherwise, the current thread will continue to run.

## Sleep:

This method causes the currently executing thread to sleep for the specified number of milliseconds, subject to the precision and accuracy of system timers and schedulers. 

## Join:

The join() method of a Thread instance is used to join the start of a thread’s execution to the end of another thread’s execution such that a thread does not start running until another thread ends. If join() is called on a Thread instance, the currently running thread will block until the Thread instance has finished executing. The join() method waits at most this many milliseconds for this thread to die. A timeout of 0 means waiting forever.

## Notify:

he [notify() method ](https://www.geeksforgeeks.org/java-notify-method-in-threads-synchronization-with-examples/)is defined in the [Object class](https://www.geeksforgeeks.org/classes-objects-java/), which is Java’s top-level class. It’s used to wake up only one[ thread](https://www.geeksforgeeks.org/java-threads/) that’s waiting for an object, and that thread then begins execution. The thread class notify() method is used to wake up a single thread.

## NotifyAll:

The notifyAll() wakes up all threads that are waiting on this object’s monitor. A thread waits on an object’s monitor by calling one of the [wait methods](https://www.geeksforgeeks.org/wait-method-in-java-with-examples/). The awakened threads will not be able to proceed until the current thread relinquishes the lock on this object.

![image](https://user-images.githubusercontent.com/72941052/217149284-0fcca4a9-fecb-4dac-8542-14fbadca1c0f.png)


# Synchronization:

Synchronization in Java is the capability to control the access of multiple threads to any shared resource.
Java Synchronization is a better option where we want to allow only one thread to access the shared resource.

The synchronization is mainly used to

* To prevent thread interference.
* To prevent consistency problems.

**Types of Synchronization**

* Process Synchronization
* Thread Synchronization

There are two types of thread synchronization mutual exclusive and inter-thread communication.

1. Mutual Exclusive
* Synchronized method.
* Synchronized block.
* Static synchronization.

2. Cooperation (Inter-thread communication in java)

### Mutual Exclusive

Mutual Exclusive helps keep threads from interfering with one another while sharing data. It can be achieved by using the following three ways:

* By Using the Synchronized Method
* By Using Synchronized Block
* By Using Static Synchronization

# Locks:

In multithreaded programming, locks are synchronization mechanisms used to ensure that only one thread at a time can access a shared resource. Locks are used to preventing race conditions and data inconsistencies that can occur when multiple threads try to access the same resource simultaneously. When a thread acquires a lock, it gains exclusive access to the protected resource, and other threads must wait until the lock is released before they can access it. This helps to maintain the integrity of the shared resource and ensures that the results of operations are predictable and consistent.

# Thread Interaction:

Thread interaction refers to the communication and coordination between multiple threads in a program. This is necessary to ensure that different threads work together correctly and to avoid race conditions and other synchronization issues that can arise when multiple threads access shared resources simultaneously.

There are various methods for achieving thread interaction, including locks, semaphores, condition variables, and message passing. These synchronization mechanisms allow threads to coordinate their access to shared resources, signal each other, wait for each other, and exchange data.

Proper use of synchronization mechanisms is crucial for building correct and efficient multithreaded programs. It can be a complex and error-prone task, as it requires careful consideration of the interactions between threads, the order in which they access shared resources, and the conditions under which they should wait or signal each other.