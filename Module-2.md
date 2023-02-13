# Java Fundamentals:





## Declarations and Access Controls:
This is a class declaration. The class body (the area between the braces) contains all the code that provides for the life cycle of the objects created from the class, constructors for initializing new objects, declarations for the fields that provide the state of the class and its objects, and methods to implement the behavior of the class and its objects.
```
class MyClass {
    // field, constructor, and 
    // method declarations
}
```
* Member variables in a class—these are called fields.
* Variables in a method or block of code—these are called local variables.
* Variables in method declarations—these are called parameters.

## Declare Classes:
You can declare a class by writing the name of the next to the class keyword, followed by the flower braces. Within these, you need to define the body (contents) of the class i.e. fields and methods.
```
public class MyClass {
   //contents of the class (fields and methods)
}
```

## Declare Interfaces:
An interface in Java is a blueprint of a behaviour. A Java interface contains static constants and abstract methods.The interface in Java is a mechanism to achieve abstraction. There can be only abstract methods in the Java interface, not the method body. It is used to achieve abstraction and multiple inheritance in Java. Java Interface also represents the IS-A relationship.
```
interface {

    // declare constant fields
    // declare methods that abstract by default.   
}
```
 **Why do we use an Interface?**
* It is used to achieve total abstraction.
* Since java does not support multiple inheritances in the case of class, by using an interface it can achieve multiple inheritances.
* Any class can extend only 1 class but can any class implement infinite number of interface.
* It is also used to achieve loose coupling

## Declare Class Members:
* Class members are the fields and method declared inside the class.
* A class can have any or unlimlited number of methods defined inside it.
```
public class Bicycle {
        
    private int cadence;
    private int gear;
    private int speed;

    public int getCadence() {
        return cadence;
    }
        
    public void setCadence(int newValue) {
        cadence = newValue;
    }
}
```
## Constructors:
In Java a constructor is a block of codes similar to the method. It is called when an instance of the class is created. It is a special type of method which is used to initialize the object. Every time an object is created using the new() keyword, at least one constructor is called.

## Default constructor (no-arg constructor)
A constructor is called "Default Constructor" when it doesn't have any parameter.
```
<class_name>(){}  
```
## Parameterized Constructor
The parameterized constructor is used to provide different values to distinct objects. However, you can provide the same values also.
```
public MyData(int i, String s) {
   this.id = i;
   this.name = s;
}
```
## Destructor:
It is a special method that automatically gets called when an object is no longer used. When an object completes its life-cycle the garbage collector deletes that object and deallocates or releases the memory occupied by the object.It is also known as finalizers that are non-deterministic.The allocation and deallocation of objects handled by the garbage collector. The invocation of finalizers is not guaranteed because it invokes implicitly.
## Advantages:
* It releases the resources occupied by the object.
* No explicit call is required, it is automatically invoked at the end of the program execution.
* It does not accept any parameter and cannot be overloaded.

## Access Modifiers:
The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class.
There are four types of Java access modifiers.
* Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
* Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
* Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.
* Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

## Initialization Blocks:
* Initialization blocks are executed whenever the class is initialized and before constructors are invoked.
* They are typically placed above the constructors within braces.
* It is not at all necessary to include them in your classes.
* Instance Initialization Blocks run every time a new instance is created.
* Initialization Blocks run in the order they appear in the program
* The Instance Initialization Block is invoked after the parent class constructor is invoked (i.e. after super() constructor call)

## Arrays:
Java array is an object which contains elements of a similar data type. Additionally, The elements of an array are stored in a contiguous memory location. It is a data structure where we store similar elements. We can store only a fixed set of elements in a Java array.
* Syntax:
```
dataType[] arr; (or)  
dataType []arr; (or)  
dataType arr[];  
```


* Instantiation:
`arrayRefVar=new datatype[size];`

## Enums:
The Enum in Java is a data type which contains a fixed set of constants.The Java enum constants are static and final implicitly.Enums are used to create our own data type like classes. The enum data type (also known as Enumerated Data Type) is used to define an enum in Java. Unlike C/C++, enum in Java is more powerful. Here, we can define an enum either inside the class or outside the class.
* Enum improves type safety
* Enum can be easily used in switch
* Enum can be traversed
* Enum can have fields, constructors and methods
* Enum may implement many interfaces but cannot extend any class because it internally extends Enum class
Syntax:
```
class EnumExample1{  
    public enum Season { WINTER, SPRING, SUMMER, FALL }  
    public static void main(String[] args) {    
       for (Season s : Season.values())  
            System.out.println(s);  
       }
}  
```
## Naming Convention:
By using standard Java naming conventions, you make your code easier to read for yourself and other programmers. The readability of Java programs is very important. It indicates that less time is spent figuring out what the code does.Java follows the camel-case syntax for naming the class, interface, method, and variable. If the name is combined with two words, the second word will start with uppercase letters always such as actionPerformed(), firstName, ActionEvent, ActionListener, etc.


# OOPS



# Encapsulation:
It is the mechanism that binds together the code and the data it manipulates. Another way to think about encapsulation is that it is a protective shield that prevents the data from being accessed by the code outside this shield.
* Technically, in encapsulation, the variables or the data in a class are hidden from any other class and can be accessed only through any member function of the class in which they are declared.
* In encapsulation, the data in a class is hidden from other classes, which is similar to what data hiding does. So, the terms “encapsulation” and “data-hiding” are used interchangeably.
* Encapsulation can be achieved by declaring all the variables in a class as private and writing public methods in the class to set and get the values of the variables.

# Inheritance:
Inheritance is an important pillar of OOP (Object Oriented Programming). It is the mechanism in Java by which one class is allowed to inherit the features (fields and methods) of another class. 
* Superclass: The class whose features are inherited is known as the superclass (also known as base or parent class).
* Subclass: The class that inherits the other class is known as a subclass (also known as derived or extended or child class). The subclass can add its own fields and methods in addition to the superclass fields and methods.
* Reusability: Inheritance supports the concept of “reusability”, i.e. when we want to create a new class and there is already a class that includes some of the code that we want, we can derive our new class from the existing class. By doing this, we are reusing the fields and methods of the existing class.

# Polymorphism:
In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. A person at the same time can have different characteristics. Like a man at the same time is a father, a husband, and an employee. So the same person possesses different behavior in different situations. This is called polymorphism. 
Polymorphism is considered one of the important features of Object-Oriented Programming. Polymorphism allows us to perform a single action in different ways. In other words, polymorphism allows you to define one interface and have multiple implementations. The word “poly” means many and “morphs” means forms, So it means many forms.
* Types of polymorphism:
* Compile-time Polymorphism
* Runtime Polymorphism

# Overloading:
It is also known as static/Compile-time polymorphism. This type of polymorphism is achieved by function overloading or operator overloading. 
* But java doesn't support operator overloading.
* Method Overloading: 
When there are multiple functions with the same name but different parameters then these functions are said to be overloaded. Functions can be overloaded by changes in the number of arguments or/and a change in the type of arguments.

```
public int func1(int a, int b) {
    return (a+b);
}

public int func1(int a, int b, int c) {
    return (a+b+c);
}
```

#Overriding:
It is also known as Dynamic Method Dispatch/runtime polymorphism. It is a process in which a function call to the overridden method is resolved at Runtime. This type of polymorphism is achieved by Method Overriding.  On the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.
```
class Helper1{
    void print() {
        System.out.println("Parent print.");
    }
}

class A1 extends Helper1 {
    void print() {
        System.out.println("Overridden 1");
    }
}

class A2 extends Helper1 {
    void print() {
        System.out.println("Overrriden 2");
    } 
}

public class learningOver {
    public static void main(String[] args) {
        Helper1 a;
        a = new A1();
        a.print();
        a = new A2();
        a.print();
    }
}


```

When an object of a child class is created, then the method inside the child class is called. This is because The method in the parent class is overridden by the child class. Since The method is overridden, This method has more priority than the parent method inside the child class. So, the body inside the child class is executed.


# Operators:



# instanceOf:
The instanceof operator in Java is used to check whether an object is an instance of a particular class or not.
* Syntax:
```
objectName instanceOf className;
```
Returns answer in either true or false.

# Conditional Operator:
Conditional operators check the condition and decides the desired result on the basis of both conditions.
* Ternary operator
The ternary operator (? :) consists of three operands. It is used to evaluate Boolean expressions. The operator decides which value will be assigned to the variable. It is the only conditional operator that accepts three operands. It can be used instead of the if-else statement. It makes the code much more easy, readable, and shorter.
Syntax:
```
variable = (condition) ? expression1 : expression2  
```
![image](https://user-images.githubusercontent.com/72941052/214298548-54a8c362-53e7-41b9-9446-3742bd055365.png)

# Logical Operators:
* Logical AND
The operator is applied between two Boolean expressions. It is denoted by the two AND operators (&&). It returns true if and only if both expressions are true, else returns false.
Syntax:`condition1 && condition2`
* Logical OR
The operator is applied between two Boolean expressions. It is denoted by the two OR operator (||). It returns true if any of the expression is true, else returns false.
Syntax: `condition1 || condition2`
* Logical NOT
This is a unary operator and returns true when the condition under consideration is not satisfied or is a false condition. 
Basically, if the condition is false, the operation returns true and when the condition is true, the operation returns false. 
* Syntax: `!(condition)`

# Arithmetic:
```
+    Addition
-    Subtraction
*    Multiplication
/    Division
%    Modulo Operation (Remainder after division)
```



# Control flow Statements:



# For Loop:
In Java, for loop is similar to C and C++. It enables us to initialize the loop variable, check the condition, and increment/decrement in a single line of code. We use the for loop only when we know precisely the number of times, we want to execute the block of code.

* Syntax:
```
for(initialization, condition, increment/decrement) {    
//block of statements    
}    
```
![image](https://user-images.githubusercontent.com/72941052/214496244-1edc449f-98fc-4654-9ad2-477324f09cad.png)

# Enhanced for loop:
It is mainly used to traverse the array or collection elements. The advantage of the for-each loop is that it eliminates the possibility of bugs and makes the code more readable. It is known as the for-each loop because it traverses each element one by one.
* The drawback of the enhanced for loop is that it cannot traverse the elements in reverse order. Here, you do not have the option to skip any element because it does not work on an index basis. Moreover, you cannot traverse the odd or even elements only.
## Advantages:
* It makes the code more readable.
* It eliminates the possibility of programming errors.
Syntax:
```
for(data_type variable : array | collection){  
//body of for-each loop  
}  
```

# While loop:
The while loop is also used to iterate over the number of statements multiple times.
* However, if we don't know the number of iterations in advance, it is recommended to use a while loop. Unlike for loop, the initialization and increment/decrement doesn't take place inside the loop statement in the while loop.
* It is also known as the entry-controlled loop since the condition is checked at the start of the loop. If the condition is true, then the loop body will be executed; otherwise, the statements after the loop will be executed.
Syntax:
```
while(condition){    
//looping statements    
}    
```
![image](https://user-images.githubusercontent.com/72941052/214499905-4b23d35b-4bf8-4548-8343-4acbc9e0eff6.png)

# Switch:
Are similar to if-else-if statements. The switch statement contains multiple blocks of code called cases and a single case is executed based on the variable which is being switched. The switch statement is easier to use instead of if-else-if statements. It also enhances the readability of the program.
* The case variables can be int, short, byte, char, or enumeration. String type is also supported since version 7 of Java
* Cases cannot be duplicated
* Default statement is executed when any of the cases doesn't match the value of an expression. It is optional.
* Break statement terminates the switch block when the condition is satisfied.
* It is optional, if not used, the next case is executed.
* While using switch statements, we must notice that the case expression will be of the same type as the variable. However, it will also be a constant value.
Syntax:
```
switch (expression){  
    case value1:  
     statement1;  
     break;  
    .  
    .  
    .  
    case valueN:  
     statementN;  
     break;  
    default:  
     default statement;  
}  
```
# Do-While loop:
This loop checks the condition at the end of the loop after executing the loop statements. When the number of iterations is not known and we have to execute the loop at least once, we can use the do-while loop.
* It is also known as the exit-controlled loop since the condition is not checked in advance.
Syntax:
```
do     
{    
//statements    
} while (condition);    
```
![image](https://user-images.githubusercontent.com/72941052/214502408-b06cfa4f-5df9-4a54-bc60-faeac137787f.png)

# Break Statement:
As the name suggests, it is used to break the current flow of the program and transfer the control to the next statement outside a loop or switch statement. However, it breaks only the inner loop in the case of the nested loop. The break statement cannot be used independently in the Java program, i.e., it can only be written inside the loop or switch statement.

# Continue Statement:
The continue statement doesn't break the loop, whereas, it skips the specific part of the loop and jumps to the next iteration of the loop immediately.

# Labelled/Unlabelled Statements:
A label is a valid variable name that denotes the name of the loop to where the control of execution should jump. To label a loop, place the label before the loop with a colon at the end. Therefore, a loop with the label is called a labeled loop. In layman terms, we can say that label is nothing but to provide a name to a loop. It is a good habit to label a loop when using a nested loop. We can also use labels with continue and break statements.
* Syntax for labelled for loop:
```
labelname:    
for(initialization; condition; incr/decr)  
{    
//functionality of the loop    
}    
```
* Syntax for labelled while loop:
```
labelName:   
while ( ... )    
{  
//statements to execute  
}  
```



# Exceptions:


# What is an exception:
The exception is an unwanted or unexpected event, which occurs during the execution of a program, i.e. at run time, that disrupts the normal flow of the program’s instructions. Exceptions can be caught and handled by the program. When an exception occurs within a method, it creates an object. This object is called the exception object. It contains information about the exception, such as the name and description of the exception and the state of the program when the exception occurred.

**Major reasons why an exception Occurs**
* Invalid user input
* Device failure
* Loss of network connection
* Physical limitations (out-of-disk memory)
* Code errors
* Opening an unavailable file


# Using Try-Catch:
The try statement allows you to define a block of code to be tested for errors while it is being executed.

The catch statement allows you to define a block of code to be executed if an error occurs in the try block.

The try-and-catch keywords come in pairs

Syntax:
```
try {
  //  Block of code to try
}
catch(Exception e) {
  //  Block of code to handle errors
}
```


# Using try-with-resource:
The try-with-resources statement is a try statement that declares one or more resources. A resource is an object that must be closed after the program is finished with it. The try-with-resources statement ensures that each resource is closed at the end of the statement. Any object that implements java.lang.AutoCloseable, which includes all objects which implement java.io.Closeable, can be used as a resource. 
```
static String readFirstLineFromFile(String path) throws IOException {
	    try (FileReader fr = new FileReader(path);
	         BufferedReader br = new BufferedReader(fr)) {
	        return br.readLine();
	    }
	}
```
* In simple words we can say that try has arguments then it is try-with -resource.

The following example reads the first line from a file. It uses an instance of FileReader and BufferedReader to read data from the file. FileReader and BufferedReader are resources that must be closed after the program is finished with it:




# Finally:
The finally statement lets you execute code, after try...catch, regardless of the result.
```
public class Main {
  public static void main(String[] args) {
    try {
      int[] numbers = {1, 2, 3};
      System.out.println(myNumbers[10]);
    } catch (Exception e) {
      System.out.println("Something went wrong.");
    } finally {
      System.out.println("The 'try catch' is finished.");
    }
  }
}
```
![image](https://user-images.githubusercontent.com/72941052/215008185-6b982af6-a2dd-4d7c-83d2-1a201a6f8a2d.png)

# Exception Hierarchy
All exception and error types are subclasses of the class Throwable, which is the base class of the hierarchy. One branch is headed by Exception. This class is used for exceptional conditions that user programs should catch. NullPointerException is an example of such an exception. Another branch, Error is used by the Java run-time system([JVM](https://www.geeksforgeeks.org/jvm-works-jvm-architecture/)) to indicate errors having to do with the run-time environment itself(JRE). StackOverflowError is an example of such an error.


![image](https://user-images.githubusercontent.com/72941052/215010425-552d2b93-4d9c-4602-8dd5-8a0734fff9f5.png)


Types of Exceptions:

Java defines several types of exceptions that relate to its various class libraries. Java also allows users to define their own exceptions.


![image](https://user-images.githubusercontent.com/72941052/215010502-533c0db7-2ece-46ae-803c-fd3d87f8c095.png)


## Types of built-in exception:

* Checked Exceptions: Checked exceptions are called compile-time exceptions because these exceptions are checked at compile-time by the compiler.

* Unchecked Exceptions: The unchecked exceptions are just opposite to the checked exceptions. The compiler will not check these exceptions at compile time. In simple words, if a program throws an unchecked exception, and even if we didn’t handle or declare it, the program would not give a compilation error.

# Creating a custom Exception or user-defined exception:
Creating our own Exception is known as custom exception or user-defined exception. Basically, Java custom exceptions are used to customize the exception according to user need.

Following are some of the reasons to use custom exceptions:

* To catch and provide specific treatment to a subset of existing Java exceptions.
* Business logic exceptions: These are the exceptions related to business logic and workflow. It is useful for the application users or the developers to understand the exact problem.

```
class InvalidAgeException  extends Exception  
{  
    public InvalidAgeException (String str)  
    {  
        // calling the constructor of parent Exception  
        super(str);  
    }  
}  
    
// class that uses custom exception InvalidAgeException  
public class TestCustomException1  
{  
  
    // method to check the age  
    static void validate (int age) throws InvalidAgeException{    
       if(age < 18){  
  
        // throw an object of user defined exception  
        throw new InvalidAgeException("age is not valid to vote");    
    }  
       else {   
        System.out.println("welcome to vote");   
        }   
     }    
  
    // main method  
    public static void main(String args[])  
    {  
        try  
        {  
            // calling the method   
            validate(13);  
        }  
        catch (InvalidAgeException ex)  
        {  
            System.out.println("Caught the exception");  
    
            // printing the message from InvalidAgeException object  
            System.out.println("Exception occured: " + ex);  
        }  
  
        System.out.println("rest of the code...");    
    }  
}  
```


# Strings:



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


# Dates:


# Working with Dates, TimeZone
The class Date represents a specific instant in time, with millisecond precision. The Date class of java.util package implements Serializable, Cloneable, and Comparable interfaces. It provides constructors and methods to deal with date and time with java.
## Constructors

* Date(): Creates date object representing current date and time.
* Date(long milliseconds) : Creates a date object for the given milliseconds since January 1, 1970, 00:00:00 GMT.
* Date(int year, int month, int date)
* Date(int year, int month, int date, int hrs, int min)
* Date(int year, int month, int date, int hrs, int min, int sec)
* Date(String s)
## Important Methods:
* boolean after(Date date): Tests if current date is after the given date.
* boolean before(Date date): Tests if current date is before the given date.
* int compareTo(Date date): Compares current date with given date. Returns 0 if the argument Date is equal to the Date; a value less than 0 if the Date is before the Date argument; and a value greater than 0 if the Date is after the Date argument.
* long getTime(): Returns the number of milliseconds since January 1, 1970, 00:00:00 GMT represented by this Date object.
* void setTime(long time): Changes the current date and time to given time.
## Timezone:
A time zone is a region of the earth where the same standard time is used. Each time zone is described by an identifier and usually has the format region/city (Asia/Tokyo) and an offset from Greenwich/UTC time. For example, the offset for Tokyo is +09:00.

The Date-Time API provides two classes for specifying a time zone or an offset:
* ZoneId specifies a time zone identifier and provides rules for converting between an Instant and a LocalDateTime.
* ZoneOffset specifies a time zone offset from Greenwich/UTC time.


# Date Parsing, Conversion
Before Java 8, the Java date and time mechanism were provided by the old APIs of java.util.Date, java.util.Calendar, and java.util.TimeZone classes, which we sometimes still need to work with.
```
import java.text.ParseException;  
import java.text.SimpleDateFormat;  
import java.util.Date;  
public class SimpleDateFormatExample3 {  
public static void main(String[] args) {  
    SimpleDateFormat formatter = new SimpleDateFormat("dd/MM/yyyy");  
    try {  
        Date date = formatter.parse("31/03/2015");  
        System.out.println("Date is: "+date);  
    } catch (ParseException e) {e.printStackTrace();}  
  }  
}  
```




# Wrapper Class:



# What is wrapper class?
The wrapper class in Java provides the mechanism to convert primitive into object and object into primitive.

The wrapper class in Java provides the mechanism to convert primitive into object and object into primitive.
* Change the value in Method: Java supports only call by value. So, if we pass a primitive value, it will not change the original value. But, if we convert the primitive value in an object, it will change the original value.
* Serialization: We need to convert the objects into streams to perform the serialization. If we have a primitive value, we can convert it in objects through the wrapper classes.
* Synchronization: Java synchronization works with objects in Multithreading.
* java.util package: The java.util package provides the utility classes to deal with objects.
* Collection Framework: Java collection framework works with objects only. All classes of the collection framework (ArrayList, LinkedList, Vector, HashSet, LinkedHashSet, TreeSet, PriorityQueue, ArrayDeque, etc.) deal with objects only.

# Autoboxing:
The automatic conversion of primitive data type into its corresponding wrapper class is known as autoboxing, for example, byte to Byte, char to Character, int to Integer, long to Long, float to Float, boolean to Boolean, double to Double, and short to Short. Since Java 5, we do not need to use the valueOf() method of wrapper classes to convert the primitive into objects.

# Wrapper Object Conversion:
```  
//Autoboxing example of int to Integer  
public class WrapperExample1{  
public static void main(String args[]){  
//Converting int into Integer  
   int a=20;  
   Integer i=Integer.valueOf(a);//converting int into Integer explicitly  
   Integer j=a;//autoboxing, now compiler will write Integer.valueOf(a) internally  
  
   System.out.println(a+" "+i+" "+j);  
  }
}  
```
# Unboxing:
The automatic conversion of wrapper type into its corresponding primitive type is known as unboxing. It is the reverse process of autoboxing. Since Java 5, we do not need to use the intValue() method of wrapper classes to convert the wrapper type into primitives.

``` 
//Unboxing example of Integer to int  
public class WrapperExample2{    
public static void main(String args[]){    
//Converting Integer to int    
  Integer a=new Integer(3);    
  int i=a.intValue();//converting Integer to int explicitly  
  int j=a;//unboxing, now compiler will write a.intValue() internally    
    
  System.out.println(a+" "+i+" "+j);    
 }
}   
```




# Garbage Collection:



# Java Memory Management:
We all know that Java itself manages the memory and needs no explicit intervention from the programmer. The garbage collector itself ensures that the unused space gets cleaned and memory can be freed when not needed.

## Why Learn Java Memory Management?
However, automatic garbage collection doesn’t guarantee everything. If we don’t know how memory management works, often we will end up amidst things that are not managed by JVM (Java Virtual Machine). Some objects aren’t eligible for automatic garbage collection. Hence knowing memory management is essential as it will benefit the programmer to write high-performance-based programs that will not crash, or if it does happen, the programmer will know how to debug or overcome the crashes.


The major concepts in Java Memory Management :

* JVM Memory Structure
* Working of Garbage Collector

## JVM Memory Structure:
JVM defines various run-time data areas which are used during the execution of a program. Some of the areas are created by the JVM whereas some are created by the threads that are used in a program. However, the memory area created by JVM is destroyed only when the JVM exits. The data areas of the thread are created during instantiation and destroyed when the thread exits.
![image](https://user-images.githubusercontent.com/72941052/214566860-e6d5870e-1743-49a7-9c8c-c69be504c24d.png)

### Heap:
* It is a shared runtime data area and stores the actual object in memory. It is instantiated during the virtual machine startup.
* This memory is allocated for all class instances and array. Heap can be of fixed or dynamic size depending upon the system’s configuration.
* JVM provides the user control to initialize or vary the size of heap as per the requirement. When a new keyword is used, object is assigned a space in heap, but the reference of the same exists onto the stack.
* There exists one and only one heap for a running JVM process.

### Method Area:
* It is a logical part of the heap area and is created on virtual machine startup.
* This memory is allocated for class structures, method data and constructor field data, and also for interfaces or special methods used in class. Heap can be of fixed or dynamic size depending upon the system’s configuration.
* Can be of a fixed size or expanded as required by the computation. Needs not to be contiguous.
* Though the method area is logically a part of the heap, it may or may not be garbage collected even if garbage collection is compulsory in the heap area.

### JVM Stacks:
* A stack is created at the same time when a thread is created and is used to store data and partial results which will be needed while returning value for the method and performing dynamic linking.
* Stacks can either be of fixed or dynamic size. The size of a stack can be chosen independently when it is created.
* The memory for stack needs not to be contiguous.

### Native method Stacks:
Also called C stacks, native method stacks are not written in Java language. This memory is allocated for each thread when its created. And it can be of fixed or dynamic nature.

### Program counter (PC) registers:
Each JVM thread that carries out the task of a specific method has a program counter register associated with it. The nonnative method has a PC that stores the address of the available JVM instruction whereas, in a native method, the value of the program counter is undefined. PC register is capable of storing the return address or a native pointer on some specific platform.

# Working of a Garbage Collector:
* JVM triggers this process and as per the JVM garbage collection, the process is done or else withheld. It reduces the burden of the programmer by automatically performing the allocation or deallocation of memory.

* Garbage collection process causes the rest of the processes or threads to be paused and thus is costly in nature. This problem is unacceptable for the client but can be eliminated by applying several garbage collector-based algorithms. This process of applying an algorithm is often termed Garbage Collector tuning and is important for improving the performance of a program.

* Another solution is the generational garbage collectors that add an age field to the objects that are assigned a memory. As more and more objects are created, the list of garbage grows thereby increasing the garbage collection time. On the basis of how many clocks cycles the objects have survived, objects are grouped and allocated an ‘age’ accordingly. This way the garbage collection work gets distributed.

* In the current scenario, all garbage collectors are generational, and hence, optimal.



# Collections and Generics:

# Equals method:
In java equals() method is used to compare equality of two Objects. The equality can be compared in two ways:

* Shallow comparison: The default implementation of equals method is defined in Java.lang.Object class which simply checks if two Object references (say x and y) refer to the same Object. i.e. It checks if x == y. Since Object class has no data members that define its state, it is also known as shallow comparison.
* Deep Comparison: Suppose a class provides its own implementation of equals() method in order to compare the Objects of that class w.r.t state of the Objects. That means data members (i.e. fields) of Objects are to be compared with one another. Such Comparison based on data members is known as deep comparison.

Syntax:
```
public boolean equals(Object obj)
// This method checks if some other Object passed to it as an argument is equal to the Object on which it is invoked.
```

Some principles of equals() method of Object class : If some other object is equal to a given object, then it follows these rules:

* Reflexive : for any reference value a, a.equals(a) should return true.
* Symmetric : for any reference values a and b, if a.equals(b) should return true then b.equals(a) must return true.
* Transitive : for any reference values a, b, and c, if a.equals(b) returns true and b.equals(c) returns true, then a.equals(c) should return true.
* Consistent : for any reference values a and b, multiple invocations of a.equals(b) consistently return true or consistently return false, provided no information used in equals comparisons on the object is modified.
* Note: For any non-null reference value a, a.equals(null) should return false.

# HashCode method:
This function returns the hashcode value as an Integer. Hashcode value is mostly used in hashing based collections like HashMap, HashSet, HashTable….etc. This method must be overridden in every class which overrides equals() method.

Syntax:
```
public int hashCode()

// This method returns the hash code value for the object on which this method is invoked.
```

# Collections classes:
Java Collections framework comes with many implementation classes for the interfaces. Most common implementations are [ArrayList](https://www.digitalocean.com/community/tutorials/java-arraylist), [HashMap](https://www.digitalocean.com/community/tutorials/java-hashmap) and HashSet. Java 1.5 included Concurrent implementations; for example ConcurrentHashMap and CopyOnWriteArrayList. Usually Collection classes are not thread-safe and their iterator is fail-fast. In this section, we will learn about commonly used collection classes.

## 1. HashSet Class
[Java HashSet](https://www.digitalocean.com/community/tutorials/java-hashset) is the basic implementation the Set interface that is backed by a [HashMap](https://www.digitalocean.com/community/tutorials/java-hashmap). It makes no guarantees for iteration order of the set and permits the null element.

This class offers constant time performance for basic operations (add, remove, contains and size), assuming the hash function disperses the elements properly among the buckets. We can set the initial capacity and load factor for this collection. The load factor is a measure of how full the hash map is allowed to get before its capacity is automatically increased.

## 2. TreeSet Class
A NavigableSet implementation based on a TreeMap. The elements are ordered using their natural ordering, or by a Comparator provided at set creation time, depending on which constructor is used.

Refer: [Java Comparable Comparator](https://www.digitalocean.com/community/tutorials/comparable-and-comparator-in-java-example)

This implementation provides guaranteed log(n) time cost for the basic operations (add, remove, and contains).

Note that the ordering maintained by a set (whether or not an explicit comparator is provided) must be consistent with equals if it is to correctly implement the Set interface. (See Comparable or Comparator for a precise definition of consistent with equals.) This is so because the Set interface is defined in terms of the equals operation, but a TreeSet instance performs all element comparisons using its compareTo (or compare) method, so two elements that are deemed equal by this method are, from the standpoint of the set, equal.

## 3. ArrayList Class
[Java ArrayList](https://www.digitalocean.com/community/tutorials/java-arraylist) is the resizable-array implementation of the List interface. Implements all optional list operations, and permits all elements, including null. In addition to implementing the List interface, this class provides methods to manipulate the size of the array that is used internally to store the list. (This class is roughly equivalent to Vector, except that it is unsynchronized.)

The size, isEmpty, get, set, iterator, and list iterator operations run in constant time. The add operation runs in amortized constant time, that is, adding n elements requires O(n) time. All of the other operations run in linear time (roughly speaking). The constant factor is low compared to that for the LinkedList implementation.

Further reading: [Java ArrayList and Iterator](https://www.digitalocean.com/community/tutorials/copyonwritearraylist-java)

## 4. LinkedList Class
Doubly-linked list implementation of the List and Deque interfaces. Implements all optional list operations, and permits all elements (including null).

All of the operations perform as expected for a doubly-linked list. Operations that index into the list will traverse the list from the start or the end, whichever is closer to the specified index.

## 5. HashMap Class
Hash table based implementation of the Map interface. This implementation provides all of the optional map operations and permits null values and the null key. HashMap class is roughly equivalent to Hashtable, except that it is unsynchronized and permits null. This class makes no guarantees for the order of the map.

This implementation provides constant-time performance for the basic operations (get and put). It provides constructors to set initial capacity and load factor for the collection.

Further Read: [HashMap vs ConcurrentHashMap](https://www.digitalocean.com/community/tutorials/concurrenthashmap-in-java)

## 6. TreeMap Class
A Red-Black tree based NavigableMap implementation. The map is sorted according to the natural ordering of its keys, or by a Comparator provided at map creation time, depending on which constructor is used.

This implementation provides guaranteed log(n) time cost for the containsKey, get, put, and remove operations. Algorithms are adaptations of those in Cormen, Leiserson, and Rivest’s Introduction to Algorithms.

Note that the ordering maintained by a TreeMap, like any sorted map, and whether or not an explicit comparator is provided, must be consistent with equals if this sorted map is to correctly implement the Map interface. (See Comparable or Comparator for a precise definition of consistent with equals.) This is so because the Map interface is defined in terms of the equals operation, but a sorted map performs all key comparisons using its compareTo (or compare) method, so two keys that are deemed equal by this method are, from the standpoint of the sorted map, equal. The behavior of a sorted map is well-defined even if its ordering is inconsistent with equals; it just fails to obey the general contract of the Map interface.

## 7. PriorityQueue Class
Queue processes its elements in FIFO order but sometimes we want elements to be processed based on their priority. We can use PriorityQueue in this case and we need to provide a Comparator implementation while instantiation the PriorityQueue. PriorityQueue doesn’t allow null values and it’s unbounded. For more details about this, please head over to [Java Priority Queue](https://www.digitalocean.com/community/tutorials/java-priority-queue-priorityqueue-example) where you can check its usage with a sample program.

# Comparator and Comparable interfaces:
**What is Comparable in Java?**

Comparable in Java is an object to compare itself with another object. It helps to sort the list of custom objects. The java.lang.Comparable interface should be implemented by a class in order to compare its instances. Array of objects implementing a comparable interface is sorted automatically by Arrays.sort and Collections.sort methods.

**What is Comparator in Java?**

Comparator in Java is an object for comparing different objects of different classes. Comparator interface in Java is also used to arrange the objects of user-defined classes. It includes two important comparator interface methods known as compare (Object obj1, Object obj2) and equals (Object element).

![image](https://user-images.githubusercontent.com/72941052/216242216-4d5552ce-cf59-4732-aa37-ca6c14bd0d93.png)

![image](https://user-images.githubusercontent.com/72941052/216242333-e6ecfa25-d6eb-4f95-b1f2-d3840477912c.png)


# Collections Sorting:
java.util.Collections.sort() method is present in java.util.Collections class. It is used to sort the elements present in the specified [list](https://www.geeksforgeeks.org/list-interface-java-examples/) of Collection in ascending order. It works similar to [java.util.Arrays.sort()](https://www.geeksforgeeks.org/arrays-sort-in-java-with-examples/) method but it is better than as it can sort the elements of Array as well as linked list, queue and many more present in it.

**Arrays.sort() vs Collections.sort() time complexity :**

Arrays.sort() uses a Dual-Pivot Quicksort algorithm which gives a time complexity of O(N.log N) which is typically faster than traditional Quicksort algorithms. On the other hand, Collections.sort() creates an array of list elements, sorts them using an adaptive Mergesort algorithm, and iterates over the list to position each element at its correct location. Thus for primitive datatypes like int, char, double, etc. Arrays.sort() proves to be way more time efficient than Collections.sort(). Problems involving primitive datatypes should be tried to solve using Arrays.sort() for better optimisation.

# Generics:
Generics means parameterized types. The idea is to allow type (Integer, String, … etc., and user-defined types) to be a parameter to methods, classes, and interfaces. Using Generics, it is possible to create classes that work with different data types. An entity such as class, interface, or method that operates on a parameterized type is a generic entity.

## **Why Generics?**

The Object is the superclass of all other classes, and Object reference can refer to any object. These features lack type safety. Generics add that type of safety feature. We will discuss that type of safety feature in later examples.

Generics in Java are similar to templates in C++. For example, classes like HashSet, ArrayList, HashMap, etc., use generics very well. There are some fundamental differences between the two approaches to generic types. 

## **Types of Java Generics**

### Generic Method: 

Generic Java method takes a parameter and returns some value after performing a task. It is exactly like a normal function, however, a generic method has type parameters that are cited by actual type. This allows the generic method to be used in a more general way. The compiler takes care of the type of safety which enables programmers to code easily since they do not have to perform long, individual type castings.

### Generic Classes: 

A generic class is implemented exactly like a non-generic class. The only difference is that it contains a type parameter section. There can be more than one type of parameter, separated by a comma. The classes, which accept one or more parameters, ​are known as parameterized classes or parameterized types.

Generic Class 

Like C++, we use <> to specify parameter types in generic class creation. To create objects of a generic class, we use the following syntax. 
```
// To create an instance of generic class 
BaseType <Type> obj = new BaseType <Type>()
```
**Note**: In Parameter type we can not use primitives like ‘int’,’char’ or ‘double’.



# File IO:



# Understanding of various File related classes:
The file class, as the name suggests, has methods for performing various operations on files and directories. Why is this needed? There are tons of different ways to represent filenames and paths across all operating systems. This class extends the Object class and implements the serializable and comparable interfaces.

The file class is essential when you need to work on files and directories. For example, if you need to check whether a file has the appropriate directory name you need the file class.

The file class package is present in the java.io package. The abstract pathname of the file or a directory is a java.io.File object whether the pathname string is actually a String object.

One thing to know before we dive into the concepts is that the instances of the file classes that you create are immutable. This means that the instances do not change their values. They return errors if you try to change their individual values explicitly. The abstract pathname of the file will remain intact throughout the duration of the program.

## Creating File Object in Java:

Syntax:
```
File <objectname>=new File(<Directory>)
```
This will create a file with the name objectname. However, do note that the name of the object is abstract and absolute in nature.

However, there are a few constructors in the File class which help in creating filenames and directories. They are:

* File(File parent, String child): This constructor creates a file instance from a parent pathname and a child string pathname.
* File(String pathname): This converts the given pathname to an abstract pathname and converts it to a new file instance.
* File(String parent, String child): It takes the parent pathname and child pathname and creates a file instance from it.
* File(URI uri): This constructor converts the URI abstract pathname to a file instance.

![image](https://user-images.githubusercontent.com/72941052/215049902-ce410fee-e567-45ba-a7e5-4a190c4459fc.png)


# Write Files:
We use the FileWriter class together with its write() method to write some text to the file. Note that when you are done writing to the file, you should close it with the close() method:
```
import java.io.FileWriter;   // Import the FileWriter class
import java.io.IOException;  // Import the IOException class to handle errors

public class WriteToFile {
  public static void main(String[] args) {
    try {
      FileWriter myWriter = new FileWriter("filename.txt");
      myWriter.write("Files in Java might be tricky, but it is fun enough!");
      myWriter.close();
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

# Read Files:
We use Scanner class to read the content from the files.

```
import java.io.File;  // Import the File class
import java.io.FileNotFoundException;  // Import this class to handle errors
import java.util.Scanner; // Import the Scanner class to read text files

public class ReadFile {
  public static void main(String[] args) {
    try {
      File myObj = new File("filename.txt");
      Scanner myReader = new Scanner(myObj);
      while (myReader.hasNextLine()) {
        String data = myReader.nextLine();
        System.out.println(data);
      }
      myReader.close();
    } catch (FileNotFoundException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

# Various IO Stream Classes and their usages:
A stream is a sequence of data. In Java, a stream is composed of bytes. It's called a stream because it is like a stream of water that continues to flow.


In Java, 3 streams are created for us automatically. All these streams are attached with the console.

1) System.out: standard output stream
Java application uses an output stream to write data to a destination; it may be a file, an array, peripheral device or socket.

2) System.in: standard input stream
Java application uses an input stream to read data from a source; it may be a file, an array, peripheral device or socket

3) System.err: standard error stream

Code for output:
```
System.out.println("simple message");  
```

Code for error:
```
System.err.println("error message");  
```

Code for input:
```
int i=System.in.read();//returns ASCII code of 1st character  
System.out.println((char)i);//will print the character  
```

![image](https://user-images.githubusercontent.com/72941052/215054371-a9fe20d6-a3c4-449b-84e4-d8dcf6449c4c.png)


![image](https://user-images.githubusercontent.com/72941052/215054419-84eed5b7-b8f9-4167-a644-057158c35b79.png)


# Class Hierarchy of various File IO classes:

![image](https://user-images.githubusercontent.com/72941052/215051807-bcffabf8-f044-4cef-a7ae-6615a9130f14.png)

![image](https://user-images.githubusercontent.com/72941052/215051854-0f3ad7b8-80f7-4146-8f75-267242ea4276.png)



# Java Stream API:


# Lambda Expressions:

Lambda Expressions were added in Java 8.

A lambda expression is a short block of code that takes in parameters and returns a value. Lambda expressions are similar to methods, but they do not need a name and they can be implemented right in the body of a method.

Syntax:
```
(parameter1, parameter2) -> { code block }
```
Example:
```
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(5);
    numbers.add(9);
    numbers.add(8);
    numbers.add(1);
    numbers.forEach( (n) -> { System.out.println(n); } );
  }
}
```
# Functional Interfaces:

A functional interface is an interface that contains only one abstract method. They can have only one functionality to exhibit. From Java 8 onwards, [lambda expressions](https://www.geeksforgeeks.org/lambda-expressions-java-8/) can be used to represent the instance of a functional interface. A functional interface can have any number of default methods. Runnable, ActionListener, and Comparable are some examples of functional interfaces. 

Functional Interface is additionally recognized as Single Abstract Method Interfaces. In short, they are also known as SAM interfaces. Functional interfaces in Java are the new feature that provides users with the approach of fundamental programming. 

Functional interfaces are included in Java SE 8 with Lambda expressions and Method references in order to make code more readable, clean, and straightforward. Functional interfaces are interfaces that ensure that they include precisely only one abstract method. Functional interfaces are used and executed by representing the interface with an annotation called @FunctionalInterface. As described earlier, functional interfaces can contain only one abstract method. However, they can include any quantity of default and static methods. 

In Functional interfaces, there is no need to use the abstract keyword as it is optional to use the abstract keyword because, by default, the method defined inside the interface is abstract only. We can also call Lambda expressions as the instance of functional interface.

# SupplierConsumer and BiConsumer:

The consumer interface of the functional interface is the one that accepts only one argument or a gentrified argument. The consumer interface has no return value. It returns nothing. There are also functional variants of the Consumer — DoubleConsumer, IntConsumer, and LongConsumer. These variants accept primitive values as arguments. 

Bi-Consumer is the most exciting variant of the Consumer interface. The consumer interface takes only one argument, but on the other side, the Bi-Consumer interface takes two arguments. Both, Consumer and Bi-Consumer have no return value. It also returns nothing just like the Consumer interface. It is used in iterating through the entries of the map. 

Syntax / Prototype of Consumer Functional Interface – 
```
Consumer<Integer> consumer = (value) -> System.out.println(value);
```

# Predicate and BiPredicate:
In scientific logic, a function that accepts an argument and, in return, generates a boolean value as an answer is known as a predicate. Similarly, in the java programming language, a predicate functional interface of java is a type of function that accepts a single value or argument and does some sort of processing on it, and returns a boolean (True/ False) answer. The implementation of the Predicate functional interface also encapsulates the logic of filtering (a process that is used to filter stream components on the base of a provided predicate) in Java.

Just like the Consumer functional interface, Predicate functional interface also has some extensions. These are IntPredicate, DoublePredicate, and LongPredicate. These types of predicate functional interfaces accept only primitive data types or values as arguments.  

Bi-Predicate – Bi-Predicate is also an extension of the Predicate functional interface, which, instead of one, takes two arguments, does some processing, and returns the boolean value.

Syntax of Predicate Functional Interface:

```
public interface Predicate<T> {
 
    boolean test(T t);
 
}
```

# Function and BiFunction:

A function is a type of functional interface in Java that receives only a single argument and returns a value after the required processing. There are many versions of Function interfaces because a primitive type can’t imply a general type argument, so we need these versions of function interfaces. Many different versions of the function interfaces are instrumental and are commonly used in primitive types like double, int, and long. The different sequences of these primitive types are also used in the argument.

These versions are:

Bi-Function – The Bi-Function is substantially related to a Function. Besides, it takes two arguments, whereas Function accepts one argument. 

The prototype and syntax of Bi-Function are given below –
```
@FunctionalInterface
public interface BiFunction<T, U, R> 
{
 
   R apply(T t, U u);
    .......
}
```

# UnaryOperator and BinaryOperator:

There are also two other functional interfaces which are named Unary Operator and Binary Operator. They both extend the Function and Bi-Function, respectively. In simple words, Unary Operator extends Function, and Binary Operator extends Bi-Function. 

The prototype of the Unary Operator and Binary Operator is given below –

**1. Unary Operator**
```
@FunctionalInterface
public interface UnaryOperator<T> extends Function<T, U> 
{
    ……...
}
```

**2. Binary Operator**

```
@FunctionalInterface
public interface BinaryOperator<T> extends BiFunction<T, U, R> 
{
    ……...
}
```
We can understand from the above example that the Unary Operator accepts only one argument and returns a single argument only. Still, in Unary Operator both the input and output values must be identical and of the same type. 

On the other way, Binary Operator takes two values and returns one value comparable to a Bi-Function but similar to a Unary Operator, the input and output value types must be identical and of the same type.

# Using Java Streams with Collections.

Java provides a new additional package in Java 8 called java.util.stream. This package consists of classes, interfaces, and enum to allow functional-style operations on the elements. You can use stream by importing java.util.stream package.

Stream provides the following features:

* Stream does not store elements. It simply conveys elements from a source such as a data structure, an array, or an I/O channel, through a pipeline of computational operations.
* The stream is functional in nature. Operations performed on a stream do not modify its source. For example, filtering a Stream obtained from a collection produces a new Stream without the filtered elements, rather than removing elements from the source collection.
* Stream is lazy and evaluates code only when required.
* The elements of a stream are only visited once during the life of a stream. Like an Iterator, a new stream must be generated to revisit the same elements of the source.
* You can use the stream to filter, collect, print, and convert from one data structure to another, etc. In the following examples, we have applied various operations with the help of the stream.

![image](https://user-images.githubusercontent.com/72941052/216285894-31b42c73-1987-4068-bc4f-b16cfe130239.png)

![image](https://user-images.githubusercontent.com/72941052/216285970-aa1d52ea-c949-4852-8f23-92c3fa54aecf.png)


# Serialization:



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



# Inner Classes:



# Regular Inner Classes:

Inner classes in Java are classes defined within the scope of another class. Regular inner classes are inner classes that are not anonymous and have a name. They have access to all members (instance variables and methods) of the enclosing class, and can also be declared with any access modifiers (public, private, protected, and default). They can be instantiated just like any other class but must be instantiated within the scope of the outer class.

**Advantages:**
* Nested classes represent a particular type of relationship that can access all the members (data members and methods) of the outer class, including private.
* Nested classes are used to develop more readable and maintainable code because they logically group classes and interfaces in one place.
* Code Optimization: It requires less code to write.


# Method-Local Inner Class:

Local Inner Classes are the inner classes that are defined inside a block. Generally, this block is a method body. Sometimes this block can be a for loop or an if clause. Local Inner classes are not a member of any enclosing classes. They belong to the block they are defined within, due to which local inner classes cannot have any access modifiers associated with them. However, they can be marked as final or abstract. This class has access to the fields of the class enclosing it. Local inner class must be instantiated in the block they are defined in. 

![image](https://user-images.githubusercontent.com/72941052/216964970-86bdfe91-3d72-443d-95ab-423560814afe.png)


# Anonymous Inner Class:

[Nested Classes in Java](https://www.geeksforgeeks.org/nested-classes-java/) is a prerequisite required before adhering forward to grasp about anonymous Inner class. It is an inner class without a name and for which only a single object is created. An anonymous inner class can be helpful when making an instance of an object with certain “extras” such as overriding methods of a class or interface, without having actually to subclass a class.

**Note:** Anonymous inner classes are useful in writing implementation classes for listener interfaces in graphics programming. 

## Types of Anonymous Inner Class:
* Anonymous Inner class that extends a class
* Anonymous Inner class that implements an interface
* Anonymous Inner class that defines inside method/constructor argument


# Static Inner Class:

A static inner class in Java is an inner class that is declared as static. It is associated with the outer class, rather than with an instance of the outer class. As a result, a static inner class cannot access non-static members (instance variables and methods) of the outer class. However, it can access static members of the outer class and can be instantiated without an instance of the outer class.

Static inner classes are often used as utility classes or to define implementations of a listener interface. They can also be used to provide a namespace for class members that are related to the outer class, but don't need access to its instance variables.

* It can access static data members of the outer class, including private.
* The static nested class cannot access non-static (instance) data members.


# Threads:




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






















































