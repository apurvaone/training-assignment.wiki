## Functional Programming

Functional programming (often abbreviated FP) is the process of building software by composing _**pure functions**_, _**avoiding shared state**_, _**mutable data**_, and _**side-effects**_. Functional programming is _declarative_ rather than imperative, and application state flows through _pure functions_. Contrast with object oriented programming, where application state is usually shared and colocated with methods in objects.

Functional code tends to be more concise, more predictable, and easier to test than imperative or object oriented code — but if you’re unfamiliar with it and the common patterns associated with it, functional code can also seem a lot more dense, and the related literature can be impenetrable to newcomers.

## Features of Functional Programming

* **Pure functions**
* **Function composition**
* **Avoid shared state**
* **Immutability**
* **Recursion**
* **Declarative approach**
* **Currying**
* **Partial Application**
* **Higher order functions**


## Pure Functions

A pure function is a function which:

* Given the same inputs, always returns the same output, and
* Has no side-effects

Pure functions have lots of properties that are important in functional programming, including referential transparency (you can replace a function call with its resulting value without changing the meaning of the program). 

in other words

In functional programming, _**a pure function is a function that has no side effects and always produces the same output for the same input**_. It means that a pure function only relies on its input and doesn't modify any external state or variables.

Example
```js
function add(a, b) {
  return a + b;
}
```

In functional programming, pure functions are preferred because they are easier to reason about, test and maintain. They are also more composable, which means that we can combine them to create more complex functions without worrying about side effects or unexpected interactions with other parts of the program.

Pure Functions are preferred in functional programming because

* They are easier to reason about, test and maintain.
* Pure functions have no side effects and always produce the same output for the same input.
* Pure functions are more composable, allowing for the creation of complex functions without worrying about side effects or unexpected interactions with other parts of the program.


## Funtion Composition

In functional programming, function composition is the **process of combining multiple functions into a single function to create more complex behaviour.** This can be achieved by passing the output of one function as the input of another function, creating a chain of functions that operate on the input data.

In JavaScript, function composition can be implemented using **higher-order functions**, which are functions that take other functions as arguments or return functions as their results. There are several ways to compose functions in JavaScript:

1. **Using the compose() function:**

The `compose()` function is a utility function provided by libraries such as Ramda and Lodash. It takes multiple functions as arguments and returns a new function that applies those functions in reverse order. For example, if we have three functions `f(), g(), and h()`, we can compose them as follows:
```js
const composed = _.compose(f, g, h);
const result = composed(input);
```

This will apply the functions h(), g(), and f() in that order to the input data.

2. **Using the pipe() function**: 

The `pipe()` function is similar to the `compose()` function but applies the functions in the order they are provided. For example:
```js
const piped = _.pipe(h, g, f);
const result = piped(input);
```
This will apply the functions f(), g(), and h() in that order to the input data.

3. **Using function chaining:** 

Function chaining is a technique where functions are called in a chain, with each function modifying the output of the previous function. This can be achieved using _**the dot notation**_ in JavaScript. For example:
```js
const result = input
  .h()
  .g()
  .f();
```
This will apply the functions f(), g(), and h() in that order to the input data.

Function composition is a powerful technique that can simplify complex data transformations and make code more modular and reusable. By breaking down complex behaviour into smaller, composable functions, we can create more flexible and maintainable code.

## Avoiding Shared state

**Shared state** is any variable, object, or memory space that exists in a shared scope, or as the property of an object being passed between scopes. A shared scope can include global scope or closure scope. Often, in object-oriented programming, objects are shared between scopes by adding properties to other objects.


* Functional programming avoids shared state by relying on **immutable data structures** and **pure calculations** to derive new data from existing data.
* **Shared state** can make it difficult to understand the effects of a function, as you have to know the _**entire history**_ of every shared variable that the function uses or affects.
* _**Race conditions**_ are a common bug associated with shared state, where changing the order in which functions are called can cause failures because functions that act on the shared state are timing-dependent.
* A specific example of a race condition is when a user object is being saved, and a second save request is triggered before the first response is received, causing the second response to overwrite the first and resulting in incorrect data being saved.


Example
```js
const originalArray = [1, 2, 3, 4, 5];

// Use map() to create a new array with each element doubled
const doubledArray = originalArray.map(x => x * 2);

// The original array is unchanged
console.log(originalArray); // [1, 2, 3, 4, 5]

// The new array contains the doubled values
console.log(doubledArray); // [2, 4, 6, 8, 10]
```




## Immutability

In functional programming, immutability is the concept of _**creating data structures that cannot be changed once they are created**_. This means that any modifications to the data must create a new data structure rather than modifying the existing one. Immutability is a core principle of functional programming and is important because it helps to prevent unintended side effects and makes code easier to reason about.


In JavaScript, we can create immutable data structures using various techniques such as:

1. **Using const keyword to declare variables:** 
We can declare variables using the const keyword to ensure that their values cannot be reassigned. For example:
```js
const x = 1; // x is immutable
```
2. **Using Object.freeze():**
We can use the Object.freeze() method to make an object immutable. Once an object is frozen, its properties cannot be modified. For example:
```
const obj = Object.freeze({ x: 1, y: 2 }); // obj is immutable


// Trying to modify obj will result in an error
obj.x = 3;
console.log(obj); // { x: 1, y: 2 }
```
3. **Using libraries:**
There are several libraries such as Immutable.js and Mori that provide immutable data structures for JavaScript.
Here's an example of using immutability to create a new array with a modified element:
```js
const originalArray = [1, 2, 3];

// Create a new array with the second element replaced with 4
const newArray = [
  ...originalArray.slice(0, 1),
  4,
  ...originalArray.slice(2),
];

// The original array is unchanged
console.log(originalArray); // [1, 2, 3]

// The new array contains the modified element
console.log(newArray); // [1, 4, 3]
```

In this example, we use the spread operator (...) to create a new array with the second element replaced with 4. We create a copy of the `originalArray` up to the first element using slice(), add the new element, and then add the rest of the `originalArray`. This creates a new array with the modified element, leaving the `originalArray` unchanged.

By using immutable data structures, we can create more predictable and maintainable code that is less prone to errors and easier to reason about.


## Recursion

Recursion is a technique in programming where a function calls itself to solve a problem that can be broken down into smaller sub-problems. Recursion is a powerful concept in functional programming and is particularly useful when working with data structures that have a recursive structure, such as trees, graphs, and lists.

Here's an example of using recursion in JavaScript to compute the factorial of a number:

```js
function factorial(n) {
  if (n === 0) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}


console.log(factorial(5)); // 120
```

Recursion can be a powerful technique for solving problems in functional programming because it allows us to break down complex problems into smaller, more manageable sub-problems. However, it's important to be careful when using recursion, since it can lead to stack overflow errors if the function calls itself too many times without returning.



## Declarative Programming

Declarative programming is a programming paradigm that _**emphasizes the use of declarative statements to express what should be done, rather than how it should be done.**_ In contrast to imperative programming, where code describes how to perform a task, declarative programming focuses on what the program should achieve.

In functional programming, declarative programming is particularly powerful, since many functional programming languages provide high-level abstractions for common tasks, such as filtering, mapping, and reducing arrays. These abstractions allow developers to write code that is more concise and easier to understand.

Here's an example of using declarative programming in JavaScript to filter an array:

```js
const numbers = [1, 2, 3, 4, 5, 6];
const evenNumbers = numbers.filter(n => n % 2 === 0);
console.log(evenNumbers); // [2, 4, 6]
```


## Currying

Currying is a technique used in functional programming where a function that takes multiple arguments is transformed into a series of functions that take one argument each. The process of transforming a function that takes multiple arguments into a series of functions that take one argument each is called currying.

For example, consider a function that takes two arguments add(x, y) and returns their sum. In a curried form, this function can be transformed into a function that takes one argument add(x) and returns another function that takes one argument add(x)(y) which returns the sum of x and y.

```js

function add(x) {
  return function(y) {
    return x + y;
  }
}

// Usage:
add(3)(4); // Returns 7


```


## Partial Application

Partial application is a technique in functional programming where a function that takes multiple arguments is transformed into a new function that takes fewer arguments by fixing some of its arguments. The resulting function can be called with the remaining arguments at a later time, or used as an argument to another function.

```js
function add(x, y) {
  return x + y;
}

const addFive = add.bind(null, 5); // partial application
console.log(addFive(3)); // 8
console.log(addFive(7)); // 12
``` 


## Higher Order functions

In JavaScript functional programming, a higher-order function is a function that either takes another function as an argument or returns a function as its result.

Here are some examples of higher-order functions in JavaScript:

### map: 
This higher-order function takes a function as an argument and applies it to each element of an array, returning a new array with the results.
```js
const numbers = [1, 2, 3, 4];
const doubledNumbers = numbers.map(number => number * 2);
console.log(doubledNumbers); // [2, 4, 6, 8]
```

### filter: 
This higher-order function takes a function as an argument and returns a new array with only the elements that pass a certain condition.
```js
const numbers = [1, 2, 3, 4];
const evenNumbers = numbers.filter(number => number % 2 === 0);
console.log(evenNumbers); // [2, 4]
```

### reduce: 
This higher-order function takes a function as an argument and applies it to the elements of an array, returning a single value as the result.
```js
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, number) => acc + number, 0);
console.log(sum); // 10
```

Higher-order functions are powerful tools in functional programming because they allow you to create abstractions and compose functions in interesting ways. By passing functions as arguments, you can create more generic and reusable code, and by returning functions as results, you can create functions that are customized for specific use cases.

## Things to avoid in functional programming 

* **Loops**
    * while
    * do...while
    * for
    * for...of
    * for...in
    * Variable declarations with var or let

* **Variable declarations with var or let**
* **Void functions**
* **Object mutation (for example: o.x = 5;)**
* **Array mutator methods**
    * js
    * fill
    * pop
    * push
    * reverse
    * shift
    * sort
    * splice
    * unshift

* **Map mutator methods**
   * clear
   * delete
   * set

* **Set mutator methods**
   * add
   * clear
   * delete


































