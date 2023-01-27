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


# Comparator and Comparable interfaces:

# Collections Sorting:

# Generics: