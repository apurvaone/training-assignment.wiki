## Functional Programming

Functional programming (often abbreviated FP) is the process of building software by composing _**pure functions**_, _**avoiding shared state**_, _**mutable data**_, and _**side-effects**_. Functional programming is _declarative_ rather than imperative, and application state flows through _pure functions_. Contrast with object oriented programming, where application state is usually shared and colocated with methods in objects.

Functional code tends to be more concise, more predictable, and easier to test than imperative or object oriented code — but if you’re unfamiliar with it and the common patterns associated with it, functional code can also seem a lot more dense, and the related literature can be impenetrable to newcomers.

## Best Practices for Functional Programming

* Pure functions
* Function composition
* Avoid shared state
* Avoid mutating state
* Avoid side effects


## Pure Functions

A pure function is a function which:

* Given the same inputs, always returns the same output, and
* Has no side-effects

Pure functions have lots of properties that are important in functional programming, including referential transparency (you can replace a function call with its resulting value without changing the meaning of the program). 

in other words

In functional programming, a pure function is a function that has no side effects and always produces the same output for the same input. It means that a pure function only relies on its input and doesn't modify any external state or variables.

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


## Avoiding Shared state

**Shared state** is any variable, object, or memory space that exists in a shared scope, or as the property of an object being passed between scopes. A shared scope can include global scope or closure scopes. Often, in object oriented programming, objects are shared between scopes by adding properties to other objects.

> The problem with shared state is that in order to understand the effects of a function, you have to know the entire history of every shared variable that the function uses or affects.


## Immutability

An immutable object is an object that can’t be modified after it’s created. Conversely, a mutable object is any object which can be modified after it’s created.

