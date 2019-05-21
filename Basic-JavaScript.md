# A string value is immutable

In JavaScript, you can get a `string value` but you cannot alter the value because it is `immutable`. The only way to `change string` would be to `assign it with a new string`.

```javascript
var myStr = "Bob";
var firstLetterOfmyStr = myStr[0];    // firstLetterOfmyStr is "B".
myStr[0] = "J";                       // myStr is not changed. myStr is still "Bob".
myStr = "Job";                        // msStr is "Job".
```

# shift() vs. unshift()

`.shift()` removes the first element of an array.

`.unshift()` adds the element at the beginning of the array.  

# var

Variables which are used `without the var keyword` are automatically created in the `global scope`. This can create unintended consequences elsewhere in your code or when running a function again. `You should always declare your variables with var.`

# Strict mode

`"use strict";` Defines that JavaScript code should be executed in "strict mode". With strict mode, you can not, for example, use undeclared variables. 

Mistyping a variable name creates a new global variable. In strict mode, this will throw an error, making it impossible to accidentally create a global variable.

All modern browsers support "use strict" except Internet Explorer 9 and lower.

Declared inside a function, it has local scope (only the code inside the function is in strict mode).

# Properties

Delete properties from objects like this:

```javascript
delete ourDog.tails;
```

To check if the property of a given object exists or not.

```javascript
.hasOwnProperty(propname)   // return true or false
```

# Bracket notation

Use bracket notation when accessing object properties with variables. Dot notation is not working for that.

```javascript
var prop = "cats";
var sounds = {
  cats: "meow",
  dogs: "bark",
  ducks: "quack"
};
console.log(sounds[prop]);  // meow
```