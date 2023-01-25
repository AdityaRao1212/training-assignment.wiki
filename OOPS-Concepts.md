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



