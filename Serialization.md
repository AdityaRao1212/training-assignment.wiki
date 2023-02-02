# ObjectOutputStream and ObjectInputStream:

In a software project, in many instances, there are necessities to transfer the data, and it can be handled by using [ObjectOutputStream ](https://www.geeksforgeeks.org/java-io-objectoutputstream-class-java-set-1/)and [ObjectInputStream](https://www.geeksforgeeks.org/java-io-objectinputstream-class-java-set-2/) from Java IO packages. Usually, the data is written in binary format and hence we cannot view the contents. [Serialization](https://www.geeksforgeeks.org/serialization-in-java/) is the process of writing an object to an output stream. We can write a class object itself, which contains a combination of primitive datatypes and graphs of Java objects. Deserialization is the process of reconstructing an object from an input stream.

![image](https://user-images.githubusercontent.com/72941052/216293321-e0233112-e725-4c09-a738-40c6b6e9354f.png)

![image](https://user-images.githubusercontent.com/72941052/216293482-0e1b2dd3-e3c4-44d7-9b53-aab573931171.png)

![image](https://user-images.githubusercontent.com/72941052/216293675-9769e08a-3e58-4c5e-93dc-5f04285b5857.png)


# Object Graphs:

An Object Graph is a set of objects which will be serialized automatically if the object which contains reference to them is serialized.
In other words, we can say that when we serialize any object and if it contains any other object reference then JVM serializes the object as well as its object references.

In an object graph, every object should be serializable. If at least one object is not serializable then we will get runtime execution saying NonSerializableExecution.

# Using writeObject and readObject:

To customize serialization and deserialization, define readObject() and writeObject() methods in the class.

* Inside writeObject() method, write class attributes using writeXXX methods provided by ObjectOutputStream.
* Inside readObject() method, read class attributes using readXXX methods provided by ObjectInputStream.
* Please note that the sequence of class attributes in read and write methods MUST BE the same.
