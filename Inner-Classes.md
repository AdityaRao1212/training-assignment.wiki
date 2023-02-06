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


