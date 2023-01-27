# String, StringBuilder and StringBuffer:
Strings in Java are objects used to represent a sequence of characters. They can be either created using the String Literal or by using the NEW keyword. Strings are immutable in Java and are represented in the UTF-16 format. When a new String is created, it looks for the String with the same value in the JVM string pool. If it finds the same value, then it returns the reference else it created a String object and places that object in the String pool.

Well, to avoid garbage in the heap, Java came up with StringBuffer and StringBuilder.

StringBuffer and StringBuilder are classes used for String manipulation. These are mutable objects, which provide methods such as substring(), insert(), append(), and delete() for String manipulation.

## StringBuffer
* StringBuffer operations are thread-safe and synchronized
* StringBuffer is to used when [multiple threads](https://www.edureka.co/blog/java-thread/) are working on the same String
* StringBuffer performance is slower when compared to StringBuilder

Syntax: 
```
StringBuffer var = new StringBuffer(str);
```
## StringBuilder
* StringBuilder operations are not thread-safe and are not-synchronized.
* StringBuilder is used in a single-threaded environment.
* StringBuilder performance is faster when compared to StringBuffer 

Syntax:
```
StringBuilder str1 = new StringBuilder(str);
```
* **For manipulation of strings use StringBuilder and when using files use StringBuffer.**

# String manipulation and various methods on String class.

* charAt(index): It returns the char value for the particular index.
* length(): It returns string length.
* substring(int beginIndex, int endIndex): It returns a substring for the given begin index and end index.
* contains(str): It returns true or false after matching the sequence of char value.
* indexOf(string subString): It returns the specified substring index.

# String and Memory:
As we know both Stack and Heap space are part of [Java Virtual Machine (JVM)](https://www.geeksforgeeks.org/jvm-works-jvm-architecture/). But these memory spaces are used for different purposes. Stack space contains specific values that are short-lived whereas Heap space is used by Java Runtime to allocate memory to objects and JRE classes. In Java, strings are stored in the heap area.

By the use of the ‘new’ keyword, the JVM will create a new string object in the normal heap area even if the same string object is present in the string pool. 

![image](https://user-images.githubusercontent.com/72941052/215026610-3fb448f1-28fb-4c4d-945d-2201ae0ee1a0.png)

* All objects in Java are stored in the heap. The reference variable to the object is stored in the stack area or they can be contained in other objects which puts them in the heap area also.
* The string is passed by reference by java.
* A string reference variable is not a reference itself. It is a variable that stores a reference (memory address).






























[String substring(int beginIndex, int endIndex)](https://www.javatpoint.com/java-string-substring)