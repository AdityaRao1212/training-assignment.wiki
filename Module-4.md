# What is functional programming?

Functional programming (FP) is an approach to software development that uses pure functions to create maintainable software. In other words, building programs by applying and composing functions. 

Functional programming harnesses language support by using functions as variables, arguments, and return values—creating elegant and clean code. FP also uses immutable data and avoids concepts like shared states. This contrasts object-oriented programming (OOP), which uses mutable data and shared states.

Functional programming languages focus on declarations and expressions rather than the execution of statements. Functions are also treated like first-class citizens—meaning they can pass as arguments, return from other functions, and attach to names.

FP focuses on the results, not the process, while iterations like loop statements and conditional statements (e.g., If-Else) aren’t supported. 

## **Why does functional programming matter??**

* While FP has generally been less popular than object-oriented programming, it has grown in popularity in recent years due to the rise of machine learning and big data. 
* Functional programming is notable for its ability to efficiently parallelize pure functions. 
* Code for data analysis workflows and tasks is easier to analyze, test, and maintain using the functional programming paradigm.

* Due to its pure nature, FP is ideally suited for analyzing extensive data sets and machine learning. 
* Pure functions will always generate the same results, with no outside values to influence the final results. 

* Algorithms created using FP can also quickly identify and correct errors. Many programmers and software developers would instead work with a programming paradigm that is easy to debug because of its pure functions. 


## Rules of functional programming:

* **Data is immutable**: If you want to change data, such as an array, you return a new array with the changes, not the original.
* **Functions are stateless**: The function always gives the same return value for the same arguments.

## Best practices to be followed while doing functional programming:

* Don’t use loops.
* Your functions should accept at least one argument.
* Your functions should return data, or another function.

## Some Important points in functional programming:

* In functional programming, we can’t modify a variable after it’s been initialized.
* We can create new variables, but we can’t modify existing variables.
* This really helps to maintain state throughout the runtime of a program.
* Once we create a variable and set its value, we can have full confidence knowing that the value of that variable will never change.

## Advantages of Functional Programming

* **Modularity** – As previously mentioned, functional programming is highly modular. This makes the resulting code shorter and easier to read. Anyone who has tried to decipher monolithic code would appreciate the simplicity. 
* **You can implement lambda calculus in the program** – You can use this to solve complex problems. 
* **Contains many functional constructs** – These include a lazy map, lazy evaluation, and lists.
* **Some programming languages support nested functions** – This significantly improves the maintainability of the code.
* **Problems are easier to pinpoint and solve** – FP’s reliance on pure functions makes debugging and unit testing easier. Pure functions also prevent confusing issues and errors from developing in the code.
* **Keeps concurrency safe** – Code is thread-safe when no two concurrent processes try to access the same data simultaneously. This bug is a race condition. Since pure functions never share a state with other sections of the program, race conditions can’t occur. 

# Important terms in functional programming

## Immutability:

* Immutability means that once a value is assigned, it cannot be changed. This applies to both variables and data structures.

* Instead of modifying existing values, immutable programming encourages creating new values that incorporate the desired changes.

* Immutable data structures are often implemented as persistent data structures, which means that previous versions of the data structure are still available even after new versions have been created.

* In functional programming, immutability is closely related to the idea of referential transparency. A function is referentially transparent if it always returns the same result for the same inputs, and immutability helps ensure that this is the case.

* Immutability has several benefits, including increased safety and predictability, easier testing, and better support for concurrency and parallelism.

```
// Creating an array
const myArray = [1, 2, 3];

// Adding a new value to the array
const newArray = [...myArray, 4];

// The original array is unchanged
console.log(myArray); // [1, 2, 3]

// The new array contains the original values plus the new value
console.log(newArray); // [1, 2, 3, 4]
```

## Function composition:

* Function Composition is the chaining of functions together in a way that allows the output of one function to be passed directly to the next function as input.
* The output of one function is used as the input of the next function, and so on, until the final output is produced.

```
// Two functions to compose
const addTwo = (x) => x + 2;
const multiplyByThree = (x) => x * 3;

// Compose the two functions
const addTwoAndMultiplyByThree = (x) => multiplyByThree(addTwo(x));

// Test the composed function
console.log(addTwoAndMultiplyByThree(4)); // Output: 18

```

## Deterministic function:

* A deterministic function is a function that always returns the same output for a given input.
* The output of the function is fully determined by its input and any internal state that it depends on.
* This property of determinism makes it easier to reason about the behavior of the function, and it also makes it easier to test the function because we can use the same inputs in our test cases each time.

```
// A deterministic function that adds two numbers
const add = (a, b) => a + b;

// Test the function
console.log(add(2, 3)); // Output: 5
console.log(add(2, 3)); // Output: 5
console.log(add(2, 3)); // Output: 5
```

## Non-Deterministic function:

* In contrast, a non-deterministic function is one that can produce different outputs for the same input, or can produce different outputs when called at different times. 
* Non-deterministic functions are generally considered to be harder to reason about and to test because their output is not fully predictable based on their input.

```
// A non-deterministic function that returns a random number between 1 and 10
const random = () => Math.floor(Math.random() * 10) + 1;

// Test the function
console.log(random()); // Output: a random number between 1 and 10
console.log(random()); // Output: a different random number between 1 and 10
console.log(random()); // Output: yet another random number between 1 and 10
```

## Pure function:

* A pure function always returns the same output for a given input. It does not depend on any external state or mutable data.

* Pure functions do not have any side effects, such as modifying global state or performing I/O operations. They only compute a result based on their input.

* A pure function does not modify any of its input parameters. It creates a new output value based on the input data.

* Pure functions are referentially transparent, which means that a function call can be replaced with its result without affecting the behavior of the program.

* Pure functions are composable, which means that they can be combined with other pure functions to create new functions.

* Pure functions are easier to reason about, test, and debug, since they do not depend on external state or produce side effects.

* Pure functions can be optimized more easily, since they have no hidden dependencies or state that could affect their behavior.

* Pure functions are often used in functional programming to ensure that programs are correct, reliable, and maintainable.

```
// A pure function that returns the sum of two numbers
function add(a, b) {
  return a + b;
}

// Test the function
console.log(add(2, 3)); // Output: 5
console.log(add(2, 3)); // Output: 5
console.log(add(2, 3)); // Output: 5

```
## Recursion:

* Recursion is a programming technique where a function calls itself to solve a problem.

* Recursion is a powerful tool for functional programming, as it allows us to express complex algorithms in a simple and elegant way.

* Recursive functions have two parts: a base case that terminates the recursion, and a recursive case that calls the function again with a smaller version of the input.

* Recursion is used to solve problems that can be broken down into smaller sub-problems of the same type.

* Recursion can be used to traverse data structures like lists and trees, and to perform operations like mapping, filtering, and folding.

* Recursive functions are often used to express complex algorithms in a simple and elegant way, since they allow us to break down a problem into smaller, more manageable sub-problems.

* Recursion can be less efficient than iterative solutions, as it can consume more memory and be slower due to the overhead of function calls.

* Tail recursion is a specific type of recursion where the recursive call is the last operation performed by the function. Tail recursion can be optimized by the compiler to use constant stack space and improve performance.

```
// A recursive function that calculates the factorial of a number
function factorial(n) {
  if (n === 0 || n === 1) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}

// Test the function
console.log(factorial(5)); // Output: 120
console.log(factorial(7)); // Output: 5040
console.log(factorial(10)); // Output: 3628800

```

## Higher Order Functions:

* A higher-order function is a function that takes one or more functions as input, and/or returns a function as output.

* Higher-order functions are a fundamental concept in functional programming, as they allow for the creation of more abstract and reusable code.

* Higher-order functions can be used to encapsulate behavior that can be reused across multiple contexts, without having to rewrite the same code multiple times.

* Higher-order functions can be used to implement many common programming patterns, such as callbacks, event handlers, and function composition.

* Higher-order functions can also be used to implement functional programming concepts like map, filter, and reduce.

* Higher-order functions are often used to create abstractions and reusable building blocks that can be composed together to solve complex problems.

* Higher-order functions can be more expressive and concise than their lower-order counterparts, as they allow for more generic and reusable code.

* Higher-order functions can also improve code readability and maintainability, as they make it easier to reason about complex code.

**Three important higher order functions in are:**

### Map:
* Map is a higher-order function that takes a function and a list as inputs, and returns a new list where each element has been transformed by applying the function to it.

* Map is a fundamental concept in functional programming, as it allows for the transformation of data in a declarative and composable way.

* Map can be used to transform data in many ways, such as changing the data type, filtering out certain values, or applying some computation to each value.

* Map is often used in conjunction with other higher-order functions like filter and reduce to implement complex transformations of data.

* Map preserves the original list and produces a new list, which makes it a pure function.


```
// Define an array of strings
const words = ['apple', 'banana', 'cherry', 'date', 'elderberry'];

// Define a function that returns the length of a string
function getLength(word) {
  return word.length;
}

// Use the map function to transform the array of strings into an array of their lengths
const lengths = words.map(getLength);

// Log the result to the console
console.log(lengths); // Output: [5, 6, 6, 4, 10]
```

![image](https://user-images.githubusercontent.com/72941052/221108735-996fe079-acbb-4872-aa5a-d28e6f4a8475.png)

### Filter:
* Filter is a higher-order function that takes a function and a list as inputs, and returns a new list containing only the elements for which the function returns true.

* Filter is a fundamental concept in functional programming, as it allows for the selection of data in a declarative and composable way.

* Filter is often used in conjunction with other higher-order functions like map and reduce to implement complex transformations of data.

* Filter preserves the original list and produces a new list, which makes it a pure function.

```
// Define an array of numbers
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Define a function that checks whether a number is even
function isEven(x) {
  return x % 2 === 0;
}

// Use the filter function to select only the even numbers from the array
const evenNumbers = numbers.filter(isEven);

// Log the result to the console
console.log(evenNumbers); // Output: [2, 4, 6, 8, 10]
```

![image](https://user-images.githubusercontent.com/72941052/221109543-0ddcebc0-ae96-4555-80dd-2c63e3f88dc2.png)

### Reduce:

* reduce is a higher-order function that takes a function and a list as inputs, and applies the function to each element in the list to produce a single result.

* reduce is a fundamental concept in functional programming, as it allows for the aggregation and transformation of data in a declarative and composable way.

* reduce is often used in conjunction with other higher-order functions like map and filter to implement complex transformations of data.

* reduce can be used to implement a variety of operations, such as summing the values in a list, finding the maximum or minimum value, and computing averages.

```
// Define an array of numbers
const numbers = [1, 2, 3, 4, 5];

// Define a function that adds two numbers
function add(x, y) {
  return x + y;
}

// Use the reduce function to compute the sum of the numbers in the array
const sum = numbers.reduce(add, 0);

// Log the result to the console
console.log(sum); // Output: 15

```

![image](https://user-images.githubusercontent.com/72941052/221110346-d5756e6f-cf36-4c70-908e-8668383368b7.png)


## Arity:

* Arity refers to the number of arguments a function takes.
* A function with arity 0 takes no arguments and is called nullary.
* A function with arity 1 takes one argument and is called unary.
* A function with arity 2 takes two arguments and is called binary.
* Functions with higher arity are sometimes called n-ary or variadic functions.
* Understanding the arity of a function is important when working with higher-order functions, which are functions that take other functions as arguments or return functions as results.
* In functional programming, functions are treated as first-class citizens, meaning they can be passed as arguments to other functions, returned as values from functions, and assigned to variables.
* Knowing the arity of a function helps ensure that the correct number of arguments are passed to it when calling it.

```
function add(x, y) {
  return x + y;
}

function multiply(x, y, z) {
  return x * y * z;
}

console.log(add.length);        // Output: 2
console.log(multiply.length);   // Output: 3

```

![image](https://user-images.githubusercontent.com/72941052/221110977-b0e59755-664d-46aa-92c1-00e6f44bad91.png)


## Curried Functions:

* A curried function is a function that takes its arguments one at a time, returning a new function that takes the next argument until all arguments have been supplied and the final result is returned.
* Currying is a technique used in functional programming to transform a function that takes multiple arguments into a series of functions that each take a single argument.
* The resulting sequence of functions can be called in a chain, with each function returning a new function that takes the next argument in the sequence.
* Currying allows for greater flexibility and composition of functions, as it enables the creation of specialized functions that can be reused in different contexts.
* A curried function can be created manually using closures and partial function application, or using built-in functions like Function.prototype.bind() or the ramda library in JavaScript.
* In a curried function, the first function in the sequence takes the first argument and returns a new function that takes the next argument, and so on, until the final function in the sequence returns the result.
* Currying can simplify complex functions by breaking them down into smaller, more manageable parts, and can also make them more flexible by allowing different combinations of arguments to be passed in.

```
function add(x) {
  return function(y) {
    return x + y;
  }
}

const increment = add(1);
console.log(increment(5));    // Output: 6
console.log(increment(10));   // Output: 11

```

![image](https://user-images.githubusercontent.com/72941052/221113296-30f1a151-364e-46da-9c25-1f3cd7e5f42b.png)


## Functors:

* A functor is an object that wraps another value or data type, and provides a way to apply a function to the wrapped value without changing its type or structure.

* In JavaScript, we can create functors using objects with a map method that takes a function as its argument and returns a new functor with the same structure but with the function applied to its wrapped value.

```
// Define a functor
class MyFunctor {
  constructor(value) {
    this.value = value;
  }

  map(fn) {
    return new MyFunctor(fn(this.value));
  }
}

// Create a functor instance
const myValue = new MyFunctor(5);

// Define a function to apply to the functor
function double(x) {
  return x * 2;
}

// Apply the function to the functor using map
const doubledValue = myValue.map(double);

console.log(doubledValue); // Output: MyFunctor { value: 10 }

```

![image](https://user-images.githubusercontent.com/72941052/221113987-b3ec66f7-b4bc-44ad-8b3d-c5c81d0e95ee.png)


## Closure:

In programming, a closure is a feature of a programming language that allows a function to access and use variables that are not in its immediate scope or environment. Specifically, a closure is created when a function is defined inside another function, and the inner function has access to the outer function's variables, even after the outer function has returned.

* Closures allow functions to "remember" their original scope even when they are invoked in a different scope.
* Closures are created whenever a function accesses a variable defined outside of its immediate scope.
* Closures can be used to create private variables or functions in JavaScript by enclosing them within a function.
* Closures can also be used to create functions with "partial application" by returning a new function that remembers the arguments passed to the original function.

```
function createCounter() {
  let count = 0;

  return function() {
    count++;
    console.log(count);
  }
}

const counter = createCounter();
counter(); // Output: 1
counter(); // Output: 2
counter(); // Output: 3

```

![image](https://user-images.githubusercontent.com/72941052/221114339-530a17c2-228e-4032-9c75-2b909d39b3a1.png)
