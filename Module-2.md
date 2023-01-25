# # 1. Java Fundamentals:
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

### Default constructor (no-arg constructor)
A constructor is called "Default Constructor" when it doesn't have any parameter.
```
<class_name>(){}  
```
### Parameterized Constructor
The parameterized constructor is used to provide different values to distinct objects. However, you can provide the same values also.
```
public MyData(int i, String s) {
   this.id = i;
   this.name = s;
}
```
## Deconstructor or Destructor:
It is a special method that automatically gets called when an object is no longer used. When an object completes its life-cycle the garbage collector deletes that object and deallocates or releases the memory occupied by the object.It is also known as finalizers that are non-deterministic.The allocation and deallocation of objects handled by the garbage collector. The invocation of finalizers is not guaranteed because it invokes implicitly.
### Advantages:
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
By using standard Java naming conventions, you make your code easier to read for yourself and other programmers. Readability of Java program is very important. It indicates that less time is spent to figure out what the code does.Java follows camel-case syntax for naming the class, interface, method, and variable. If the name is combined with two words, the second word will start with uppercase letter always such as actionPerformed(), firstName, ActionEvent, ActionListener, etc.


# #3. Operators:
## instanceOf:
The instanceof operator in Java is used to check whether an object is an instance of a particular class or not.
* Syntax:
```
objectName instanceOf className;
```
Returns answer in either true or false.

## Conditional Operator:
Conditional operators check the condition and decides the desired result on the basis of both conditions.
* Ternary operator
The ternary operator (? :) consists of three operands. It is used to evaluate Boolean expressions. The operator decides which value will be assigned to the variable. It is the only conditional operator that accepts three operands. It can be used instead of the if-else statement. It makes the code much more easy, readable, and shorter.
Syntax:
```
variable = (condition) ? expression1 : expression2  
```
![image](https://user-images.githubusercontent.com/72941052/214298548-54a8c362-53e7-41b9-9446-3742bd055365.png)

## Logical Operators:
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

## Arithmetic:
```
+    Addition
-    Subtraction
*    Multiplication
/    Division
%    Modulo Operation (Remainder after division)
```




























