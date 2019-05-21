# Functional Programming: Learn About Functional Programming

Functional programming is a style of programming where solutions are simple, isolated functions, without any side effects outside of the function scope.

INPUT -> PROCESS -> OUTPUT

## Functional programming is about:

- Isolated functions - there is no dependence on the state of the program, which includes global variables that are subject to change

- Pure functions - the same input always gives the same output

- Functions with limited side effects - any changes, or mutations, to the state of the program outside the function are carefully controlled

## Let's cover some functional terminology:

- Callbacks are the functions that are slipped or passed into another function to decide the invocation of that function. You may have seen them passed to other methods, for example in filter, the callback function tells JavaScript the criteria for how to filter an array.

- Functions that can be assigned to a variable, passed into another function, or returned from another function just like any other normal value, are called first class functions. In JavaScript, all functions are first class functions.

- The functions that take a function as an argument, or return a function as a return value are called higher order functions.

- When the functions are passed in to another function or returned from another function, then those functions which gets passed in or returned can be called a lambda.

## Principles for functional programming:

1. Don't alter a variable or object - create new variables and objects and return them if need be from a function.

   - One of the core principle of functional programming is to not change things. Changes lead to bugs. It's easier to prevent bugs knowing that your functions don't change anything, including the function arguments or any global variable.

   - Recall that in functional programming, changing or altering things is called mutation, and the outcome is called a side effect. A function, ideally, should be a pure function, meaning that it does not cause any side effects.

2. Declare function arguments - any computation inside a function depends only on the arguments, and not on any global object or variable.

   - Another principle of functional programming is to always declare your dependencies explicitly. This means if a function depends on a variable or object being present, then pass that variable or object directly into the function as an argument.

3. Refactor (rewrite) a code so a global array is not changed inside either function. 

# Functional Programming: Introduction to Currying and Partial Application

The arity of a function is the number of arguments it requires. Currying a function means to convert a function of N arity into N functions of arity 1.

In other words, it restructures a function so it takes one argument, then returns another function that takes the next argument, and so on. Here's an example:

```javascript
//Un-curried function
function unCurried(x, y) {
  return x + y;
}
//Curried function
function curried(x) {
  return function(y) {
    return x + y;
  }
}
curried(1)(2) // Returns 3; 1 is value of x, 2 is value of y
```

This is useful in your program if you can't supply all the arguments to a function at one time. You can save each function call into a variable, which will hold the returned function reference that takes the next argument when it's available. 

Here's an example using the curried function in the example above:

```javascript
// Call a curried function in parts:
var funcForY = curried(1);
console.log(funcForY(2)); // Prints 3; 2 is value of x, 1 is value of y
```

Similarly, partial application can be described as applying a few arguments to a function at a time and returning another function that is applied to more arguments.

Here's an example:

```javascript
//Impartial function
function impartial(x, y, z) {
  return x + y + z;
}
var partialFn = impartial.bind(this, 1, 2);
partialFn(10); // Returns 13; 10 is x, 1 is y, 2 is z
```