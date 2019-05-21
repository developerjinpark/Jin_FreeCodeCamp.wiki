# ES6: Explore Differences Between the `var` and `let` Keywords

One of the biggest problems with declaring variables with the var keyword is that you can overwrite variable declarations without an error.

So unlike var, when using let, a variable with the same name can only be declared once. When you try to overwrite variable declarations with using let, the error can be seen in the console of your browser. This enables Strict Mode, like "use strict", which catches common coding mistakes and "unsafe" actions. 

When you declare a variable with the var keyword, it is declared globally, or locally if declared inside a function.

The let keyword behaves similarly, but with some extra features. When you declare a variable with the let keyword inside a block, statement, or expression, its scope is limited to that block, statement, or expression.

# ES6: Mutate an Array Declared with const

Objects (including arrays and functions) assigned to a variable using const are still mutable. Using the const declaration only prevents reassignment of the variable identifier.

```javascript
"use strict";
const s = [5, 6, 7];
s = [1, 2, 3]; // throws error, trying to assign a const
s[2] = 45; // works just as it would with an array declared with var or let
console.log(s); // returns [5, 6, 45]
```

**Reordering an array**

```javascript
myArray.splice(index, howmany, element1, /*…,*/ elementX);
// index:                the position in the array, you want to start removing elements from
// howmany:              how may elements, you want to remove from index
// element1, …, element: elements, you want inserted from position index.
```

# ES6: Prevent Object Mutation

To ensure your data doesn't change, JavaScript provides a function `Object.freeze(obj)` to prevent data mutation.

Once the object is frozen, you can no longer add, update, or delete properties from it. Any attempt at changing the object will be rejected without an error.

# ES6: Write Higher Order `Arrow Functions`

Arrow functions work really well with higher order functions, such as map(), filter(), and reduce(), that take other functions as arguments for processing collections of data.

Use arrow function syntax to compute the square of only the positive integers (decimal numbers are not integers) in the array realNumberArray

```javascript
realNumberArray.filter(arr => arr > 0 && Number.isInteger(arr)).map(arr => arr * arr);
```

## Memo: `myArray.reduce()` method

It reduces the array to a single value. It executes a provided function for each value of the array (from left-to-right). The return value of the function is stored in an accumulator (result/total).

```javascript
const numbers = [2, 4, 8, 5];
const sum = numbers.reduce( (total, num) => total + num ); 	// 19
const multipleWithInitialValue = numbers.reduce( (total, num) => total * num, 10); // 3,200
const doubled = numbers.reduce( (total, num) => {
  total.push(num * 2);
  return total;
}, []);		// [4, 8, 16, 10]
const fruitBasket = ['banana', 'cherry', 'orange', 'apple', 'cherry', 'orange', 'apple', 'banana', 'cherry', 'orange', 'fig'];
const count = fruitBasket.reduce( (tally, fruit) => {
  tally[fruit] = (tally[fruit] || 0) + 1;
  return tally;
}, {});		// { banana: 2, cherry: 3, orange: 3, apple: 2, fig: 1 }
```

# ES6: Use the `Rest Operator` with Function Parameters

In order to help us create more flexible functions, ES6 introduces the `rest operator` for function parameters. With the rest operator, you can create functions that take a variable number of arguments. These arguments are stored in an array that can be accessed later from inside the function.

Check out this code:

```javascript
function howMany(...args) {
  return "You have passed " + args.length + " arguments.";
}
```

# ES6: Use the `Spread Operator` to Evaluate Arrays In-Place

ES6 introduces the `spread operator`, which allows us to expand arrays and other expressions in places where multiple parameters or elements are expected.

The ES5 code below uses apply()to compute the maximum value in an array:

```javascript
var arr = [6, 89, 3, 45];
var maximus = Math.max.apply(null, arr); // returns 89
```

We had to use `Math.max.apply(null, arr)` because `Math.max(arr)` returns `NaN`. `Math.max()` expects comma-separated arguments, but not an array.

The spread operator makes this syntax much better to read and maintain.

```javascript
const arr = [6, 89, 3, 45];
const maximus = Math.max(...arr); // returns 89
```

`...arr` returns an unpacked array. In other words, it spreads the array. However, the `spread operator` only works in-place, like in an argument to a function or in an array literal. The following code will not work:

```javascript
const spreaded = ...arr; // will throw a syntax error
const arr2 = […arr];	// will copy all contents of arr into arr2
```

# ES6: Use Destructuring Assignment to Assign Variables from Objects

Destructuring assignment is special syntax for neatly assigning values taken directly from an object to variables.

```javascript
var voxel = {first: 3.6, second: 7.4, third: 6.54 };
const { first, second, third } = voxel;  // first = 3.6, second = 7.4, third = 6.54
const { second : a } = voxel;            // a = 7.4

const a = {
  start: { x: 5, y: 6},
  end: { x: 6, y: -9 }
};
const { start : { x: startX, y: startY }} = a;
console.log(startX, startY);            // 5, 6
```

# ES6: Use Destructuring Assignment to Assign Variables from Arrays

One key difference between the spread operator and array destructuring is that the spread operator unpacks all contents of an array into a comma-separated list. Consequently, you cannot pick or choose which elements you want to assign to variables.

Destructuring an array lets us do exactly that:

```javascript
const [a, b,,, c] = [1, 2, 3, 4, 5, 6];
console.log(a, b, c); // 1, 2, 5
```

# ES6: Use Destructuring Assignment to Pass an Object as a Function's Parameters

This effectively destructures the object sent into the function. This can also be done in-place:

```javascript
Const half = ({ max, min }) => (max + min) / 2.0;
```

# ES6: Use getters and setters to Control Access to an Object

```javascript
function makeClass() {
  "use strict";
  class Thermostat {
    constructor(feh) {
      this.temp = (feh - 32) * 5 / 9;
    }
    get temperature() {
      return this.temp;
    }
    set temperature(cel) {
      this.temp = cel;
    }
  }
  return Thermostat;
}
const Thermostat = makeClass();
const thermos = new Thermostat(76);  // setting in Fahrenheit scale
let temp = thermos.temperature;      // 24.44 in C, using getter
thermos.temperature = 26;	     // using setter
temp = thermos.temperature;          // 26 in C
```

# ES6: Understand the Differences Between `import` and `require`

In the past, the function `require()` would be used to import the functions and code in external files and modules.  The old `require()` approach would force me to bring in all functions. With this new `import` syntax, you can bring in just the desired function, like so:

```javascript
import { function or variable } from "file_path_goes_here";

import * as object_with_name_of_your_choice from "file_path_goes_here"
object_with_name_of_your_choice.imported_function
```

# ES6: Use `export` to Reuse a Code Block

```javascript
const capitalizeString = (string) => {
  return string.charAt(0).toUpperCase() + string.slice(1);
}
export { capitalizeString }       //How to export functions.
export const foo = "bar";         //How to export variables.
Export { capitalizeString, foo }; // How to export them into one line
```

There is another `export` syntax you need to know, known as export default. Usually you will use this syntax if only one value is being exported from a file. It is also used to create a fallback value for a file or module.

Here is a quick example of export default:

```javascript
export default function add(x,y) {
  return x + y;
}
```

Note: Since `export` default is used to declare a fallback value for a module or file, you can only have one value be a default export in each module or file. Additionally, you cannot use export default with `var`, `let`, or `const`.

To import a default export, the syntax differs in one key place - the imported value, add, is not surrounded by curly braces, {}. Unlike exported values, the primary method of importing a default export is to simply write the value's name after import.

```javascript
import add from "math_functions";
add(5,4); //Will return 9
```