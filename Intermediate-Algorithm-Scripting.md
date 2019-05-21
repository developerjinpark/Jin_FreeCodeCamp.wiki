# Intermediate Algorithm Scripting: Sum All Numbers in a Range

We'll pass you an array of two numbers. Return the sum of those two numbers plus the sum of all the numbers between them.

The lowest number will not always come first.

```javascript
function sumAll(arr) {
  function sortNumber (a, b) {
      return a - b;
  }
  let temp = arr.slice().sort(sortNumber);	
  // using sortNumber not sortNumber() because I want the reference to it so that .sort() can use it as it wants to use it. 
  let sum = 0;
  for (let i = temp[0]; i <= temp[1]; i++) {
     sum += i;
  }
  return sum;
}

sumAll([1, 4]);
```

# Intermediate Algorithm Scripting: Diff Two Arrays

Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.

```javascript
function diffArray(arr1, arr2) {
var newArr = [];

function eleInFirst(arrA, arrB) {
    if (arrA.filter(ele => !arrB.includes(ele))) {
    arrA.filter(ele => !arrB.includes(ele)).forEach(a => newArr.push(a));
    }
}

eleInFirst(arr1, arr2);
eleInFirst(arr2, arr1);

return newArr;	// [“diorite”, “pink wool”]
}

diffArray(["andesite", "grass", "dirt", "pink wool", "dead shrub"], ["diorite", "andesite", "grass", "dirt", "dead shrub"]);
```

# Intermediate Algorithm Scripting: Seek and Destroy

You will be provided with an initial array (the first argument in the destroyer function), followed by one or more arguments. Remove all elements from the initial array that are of the same value as these arguments.

```javascript
function destroyer(arr, ...args) {
  let temp = arr.slice();
  for (let i = arr.length - 1; i >= 0; i--) {
    for (let j = 0; j < args.length; j++) {
      if (arr[i] === args[j]) {
          temp.splice(i, 1);
      }
    }
  }
  console.log(temp);
  return temp;
}

destroyer([1, 2, 3, 1, 2, 3], 2, 3);
// Another solution:
function destroyer(arr) {
  var args = Array.from(arguments).slice(1);
  return arr.filter(function(val) {
    return !args.includes(val);
  });
}
```

# Intermediate Algorithm Scripting: Wherefore art thou

Make a function that looks through an array of objects (first argument) and returns an array of all objects that have matching name and value pairs (second argument). Each name and value pair of the source object has to be present in the object from the collection if it is to be included in the returned array.

For example, if the first argument is [{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }], and the second argument is { last: "Capulet" }, then you must return the third object from the array (the first argument), because it contains the name and its value, that was passed on as the second argument.

```javascript
function whatIsInAName(collection, source) {
  var arr = [];
  collection.forEach(cols => {
    let count = 0;
    for (let s of Object.keys(source)) {
      if (Object.keys(cols).includes(s) && cols[s] == source[s]) {
         count++;
      }
    }
    if (count == Object.keys(source).length) {
      arr.push(cols);
    }
  });
  return arr;	// [{ "apple": 1, "bat": 2, "cookie": 2 }]
}

whatIsInAName([{ "apple": 1, "bat": 2 }, { "apple": 1 }, { "apple": 1, "bat": 2, "cookie": 2 }], { "apple": 1, "cookie": 2 });
```

Note: get the number of properties in an object without looping

Unlike arrays, JavaScript objects do not have a length property. 

Using Object.keys() static method which accepts an objects and returns an array of natively defined keys of the objects, those which pass the hasOwnProperty() test. And then, just count the length of the returned array.

```javascript
var o = {a:5, b:9, c:2};
var ol = Object.keys(o);
ol // ["a", "b", "c"]
ol.length  // 3
```

# Note: for ...in versus for ...of Loops

### The for..in Statement

`for..in` is a method for iterating over "enumerable" properties of an object. It therefore applies to all objects (not only Object()s) that have these properties.

An enumerable property is defined as a property of an object that has an Enumerable value of true. Essentially, a property is "enumerable", if it is enumerable. We can check if a property is enumerable by calling property.enumerable, which will return true or false.

We use the for..in loop with the following syntax - 

```javascript
for (variable in enumerable) {
  // do stuff
}
```

For example, to loop through and console.log all the values in this Object, we can do the following -

```javascript
const obj = { a: 1, b: 2, c: 3, d: 4 };
for (const key in obj) {
  console.log( obj[key] ); // Result: 1, 2, 3, 4
}
```

`The for ... in loop` will iterate over inherited properties as well, as long as they are enumerable properties. The for ... in iteration happens in an arbitrary order. Therefore, it should not be used if things need to happen in their defined sequence.

### for..in and Objects

`The for..in method` provides us the most straightforward way to loop over Object keys and values, since Objects do not have access to the forEach method that Arrays do.

### for..in and Arrays

The "key" for values in an Array are the numerical indexes. Therefore, these indexes are essentially just enumerable properties, like Object keys, except they are integers instead of strings.
This means that we can loop over all the values in an Array by retrieving their index using the for..in Array.

```javascript
const array = ['a', 'b', 'c', 'd'];
for (const index in array) {
    console.log(array[index])	 // Result: a, b, c, d
}
```

However, `it is generally advised that for..in not be used with Arrays, particularly because it cannot be guaranteed that the iteration happens in sequence`, which is usually important for Arrays.

### for..in and Strings

Each character in a string has an index. Therefore, similar to Arrays, the indexes are enumerable properties that just happen to be integers.

```javascript
const string = 'Ire Aderinokun';
for (const index in string) {
    console.log(string[index]) 	// Result: I, r, e, , A, d, e, r, i, n, o, k, u, n
}
```

## The for..of Statement

`for..of` is a method, introduced in ES2015, for iterating over "iterable collections". These are objects that have a [Symbol.iterator] property.

The [Symbol.iterator] property allows us to manually iterate over the collection by calling the [Symbol.iterator]().next() method to retrieve the next item in the collection.

```javascript
const array = ['a','b','c', 'd'];
const iterator = array[Symbol.iterator]();
console.log( iterator.next().value )
console.log( iterator.next().value )
console.log( iterator.next().value )
console.log( iterator.next().value )
// Result: a, b, c, d
```

`The for..of syntax` is essentially a wrapper around the [Symbol.iterator] to create loops. It uses the following syntax - for (variable of iterable) { // do stuff }

### for..of and Objects

`The for..of loop` doesn't work with Objects because they are not "iterable", and therefore don't have a [Symbol.iterator] property.

### for..of and Arrays/Strings

`The for..of loop` works well with Arrays and Strings, as they are iterable. This method is a more reliable way of looping through an Array in sequence.

```javascript
const array = ['a', 'b', 'c', 'd'];
for (const item of array) {
  console.log(item);  // Result: a, b, c, d
}
const string = 'Ire Aderinokun';
for (const character of string) {
  console.log(character); // Result: I, r, e, , A, d, e, r, i, n, o, k, u, n
}
```

### for..of and NodeLists

Finally, another really useful case for for..of is in iterating of NodeLists. When we query the document for a group of elements, what we get returned is a NodeList, not an Array. This means that we can't iterate over the list using Array methods like forEach.

To solve this, we can either convert it to an Array using Array.from(), or use the for..of loop, which is applicable to more than just Arrays.

```javascript
const elements = document.querySelectorAll('.foo');
for (const element of elements) {
  element.addEventListener('click', doSomething);
}
```

## A Comparison

Table | for .. in | for .. of
---|:---:|:---:
Applies to | Enumerable Properties | Iterable Collections
Use with Objects?| Yes | No
Use with Arrays? | Yes, but not advised | Yes
Use with Strings? | Yes, but not advised | Yes

# Intermediate Algorithm Scripting: Spinal Tap Case

Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

```javascript
function spinalCase(str) {
  let result = [];
  let temp = str.slice().trim().split('');
  /* if it is index = 0 and letter change it to lowercase
   * if it is not (index = 0 and letter) change it to '-'
   * if it is uppercase and previous one is letter add '-' and the lowercase
   */
  if (temp[0] === temp[0].toUpperCase()) {
    temp[0] = temp[0].toLowerCase();
  }
  result.push(temp[0]);
  for (let i = 1; i < temp.length; i++) {
    if ((/[\W_]/).test(temp[i])) {
      result.push('-');
    } else if ((/[A-Z]/).test(temp[i])) {
      if ((/[a-zA-Z]/).test(temp[i-1])) {
        result.push('-');
      }
      result.push(temp[i].toLowerCase());
    } else {
      result.push(temp[i]);
    }
  }
  console.log(result);

  return result.join('');
}

spinalCase('The_Andy-Griffith famousShow');
```

# Intermediate Algorithm Scripting: Pig Latin

Translate the provided string to pig latin.

Pig Latin takes the first consonant (or consonant cluster) of an English word, moves it to the end of the word and suffixes an "ay".
If a word begins with a vowel you just add "way" to the end.

Input strings are guaranteed to be English words in all lowercase.

```javascript
function translatePigLatin(str) {
  let temp = str.split('');
  let vowel = /[aeiou]/;
  let result = [];
  for (let i = 0; i < temp.length; i++) {
    if (vowel.test(temp[i])) {
      result.unshift(temp.splice(i).join(''));
      break;
    } else {
      result.push(temp[i]);
    }
  }
  if (result == str) {
    result.push('w');
  } 
  result.push('ay');
  return result.join('');
}

translatePigLatin("consonant");
```

**Advanced Code Solution:**

```javascript
function translatePigLatin(str) {
  var strArr = [];
  var tmpChar;

  // check if the char is consonant using RegEx
  function isConsonant(char) {
    return !/[aeiou]/.test(char);
  }

  // return initial str + "way" if it starts with vowel
  // if not - convert str to array
  if (!isConsonant(str.charAt(0)))
    return str + "way";
  else
    strArr = str.split("");

  // push all consonats to the end of the array
  while (isConsonant(strArr[0])) {
    tmpChar = strArr.shift();
    strArr.push(tmpChar);
  }
  // convert array to string and concatenate "ay" at the end  
  return strArr.join("")+"ay";
}

// test here
translatePigLatin("consonant");
```

# Intermediate Algorithm Scripting: Search and Replace

Perform a search and replace on the sentence using the arguments provided and return the new sentence.

First argument is the sentence to perform the search and replace on.

Second argument is the word that you will be replacing (before).

Third argument is what you will be replacing the second argument with (after).

**Note:**

Preserve the case of the first character in the original word when you are replacing it. For example if you mean to replace the word "Book" with the word "dog", it should be replaced as "Dog"

```javascript
function myReplace(str, before, after) {
  // replace 'before' to 'after' on 'str'
  // if 'before' is a capital letter 'after' should change to a capital letter

  let result = str.split(' ');
  let index = result.indexOf(before);
  if (before[0] === before[0].toUpperCase()) {
    let tempChar;
    let strArr = after.split('');
    tempChar = strArr.shift();
    strArr.unshift(tempChar.toUpperCase());
    result.splice(index, 1, strArr.join(''));
  } else {
    result.splice(index, 1, after);
  }
  console.log(result.join(' '));
  return result.join(' ');
}

myReplace("He is Sleeping on the couch", "Sleeping", "sitting");
```

**Advanced Code Solution:**

```javascript
function myReplace(str, before, after) {
  // create a function that will change the casing of any number of letter in parameter "target"
  // matching parameter "source"
  function applyCasing(source, target) {
    // split the source and target strings to array of letters
    var targetArr = target.split("");
    var sourceArr = source.split("");
    // iterate through all the items of sourceArr and targetArr arrays till loop hits the end of shortest array
    for (var i = 0; i < Math.min(targetArr.length, sourceArr.length); i++){
      // find out the casing of every letter from sourceArr using regular expression
      // if sourceArr[i] is upper case then convert targetArr[i] to upper case
      if (/[A-Z]/.test(sourceArr[i])) {
          targetArr[i] = targetArr[i].toUpperCase();
      }
      // if sourceArr[i] is not upper case then convert targetArr[i] to lower case
      else targetArr[i] = targetArr[i].toLowerCase();
    }
    // join modified targetArr to string and return
    return (targetArr.join(""));
  }

  // replace "before" with "after" with "before"-casing
  return str.replace(before, applyCasing(before, after));
}

// test here
myReplace("A quick brown fox jumped over the lazy dog", "jumped", "leaped");
```

# Intermediate Algorithm Scripting: Missing letters

Find the missing letter in the passed letter range and return it.
If all letters are present in the range, return undefined.

```javascript
str.charCodeAt(0)		// return UTF-16 code (integer 0 to 65535) of character from str[0]
String.fromCharCode(code)	// return a string related to the code
```

# Intermediate Algorithm Scripting: Sorted Union

Write a function that takes two or more arrays and returns a new array of unique values in the order of the original provided arrays.

In other words, all values present from all arrays should be included in their original order, but with no duplicates in the final array.

The unique numbers should be sorted by their original order, but the final array should not be sorted in numerical order.

```javascript
function uniteUnique(...arr) {
  let result = [];
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr[i].length; j++) {
      if (!result.includes(arr[i][j])) {
        result.push(arr[i][j]);
      }
    }
  }
  return result;
}

uniteUnique([1, 3, 2], [5, 2, 1, 4], [2, 1]);
```

**Advanced Code Solution:**
```javascript
function uniteUnique() {
  var concatArr = [];
  var i = 0;
  while (arguments[i]){
    concatArr = concatArr.concat(arguments[i]); i++;
  }
  uniqueArray = concatArr.filter(function(item, pos) {
    return concatArr.indexOf(item) == pos;
  });
  return uniqueArray;
}

// test here
uniteUnique([1, 3, 2], [5, 2, 1, 4], [2, 1]);
```

**Alternative Code Solution using ES2015:**

```javascript
//jshint esversion:6

function uniteUnique(...arrays) {

  //make an array out of the given arrays and flatten it (using the spread operator)
  const flatArray = [].concat(...arrays);

  // create a Set which clears any duplicates since it's a regularly set and not a multiset
  return [...new Set(flatArray)];
}

// test here
uniteUnique([1, 3, 2], [5, 2, 1, 4], [2, 1]);
```

# Intermediate Algorithm Scripting: Sum All Odd Fibonacci Numbers
Given a positive integer num, return the sum of all odd Fibonacci numbers that are less than or equal to num.

The first two numbers in the Fibonacci sequence are 1 and 1. Every additional number in the sequence is the sum of the two previous numbers. The first six numbers of the Fibonacci sequence are 1, 1, 2, 3, 5 and 8.

For example, sumFibs(10)should return 10because all odd Fibonacci numbers less than or equal to 10are 1, 1, 3, and 5.

```javascript
function sumFibs(num) {
let a = 1; 
let b = 1; 
let t = 0;
let result = 2;
while (a + b <= num) {
  t = a + b;
  a = b;
  b = t;
  if ( b % 2 != 0) {
    result += b;
  }
}
return result;
}

sumFibs(4);		// 5
```

**Intermediate Code Solution:**

```javascript
function sumFibs(num) {
  // Perform checks for the validity of the input
  if (num < 0) return -1;
  if (num === 0 || num === 1) return 1;

  // Create an array of fib numbers till num
  const arrFib = [1, 1];
  let nextFib = 0;
  
  // We put the new Fibonacci numbers to the front so we
  // don't need to calculate the length of the array on each
  // iteration
  while((nextFib = arrFib[0] + arrFib[1]) <= num) {
      arrFib.unshift(nextFib);
  }

  // Sum only the odd numbers and return the value
  return arrFib.reduce((acc, curr) => {
      return acc + curr * (curr % 2);
  });
}

// test here
sumFibs(1000);		// 1785
```

# Intermediate Algorithm Scripting: Smallest Common Multiple

Find the smallest common multiple of the provided parameters that can be evenly divided by both, as well as by all sequential numbers in the range between these parameters.

The range will be an array of two numbers that will not necessarily be in numerical order.

For example, if given 1 and 3, find the smallest common multiple of both 1 and 3 that is also evenly divisible by all numbers between 1 and 3. The answer here would be 6.

```javascript
function smallestCommons(arr) {
  let min = Math.min(arr[0], arr[1]);
  let max = Math.max(arr[0], arr[1]);

  // making a prime array
  function primeArr(a, b) {
    let arr = []
    for (let i = a; i <= b; i++) {
      let count = 0;
      for (let j = 1; j <= b; j++) {
        if (i % j == 0) count++;
      }
      if (count == 2) arr.push(i);
    }
    return arr;
  }
  let prime = primeArr(2, max);

  // divide by prime
  function divideByPrime (num, arr) {
    let p_result = [];
    let p_temp = num;
    while (p_temp > 1) {
      for (let p of arr) {
        if (p_temp % p == 0) {
          p_result.push(p);
          p_temp /= p;
          if (p_temp <= p) break;
        }
      }
    }
    return p_result;
  }
  console.log('prime: ' + prime);
  console.log('min: '+min, 'max: ' +max);
  // making a result array
  let result = [];
  for (let i = min; i <= max; i++) {
    if (prime.indexOf(i) >= 0) {
      result.push(i);
      continue;
    }
    let temp = divideByPrime(i, prime);
    console.log('temp: ' + temp, 'result: ' + result);
    // if elements of temp are not in result add them to result
    if (result.length == 0) {
      result = temp.slice();
    } else {
      for (let r of result) {
        if (temp.indexOf(r) != -1) {
          temp.splice(temp.indexOf(r), 1);
        }
      }
      for (let t of temp) {
        result.push(t);
      }
    }
  }
  return result.reduce( (a, r) => a * r);
}

smallestCommons([19,23]);
```

**Advanced Code Solution:**

```javascript
function smallestCommons(arr) {

  // range
  let min = Math.min.apply(null, arr);
  let max = Math.max.apply(null, arr);
  
  // smallest common multiple between continues numbers
  let smallestCommon = lcm(min, min + 1);

// smallest common multiple in the range
  while(min < max) {
    min++;
    smallestCommon = lcm(smallestCommon, min);
  }

  return smallestCommon;
}

/**
  * Calculates Greatest Common Divisor
  * of two numbers using Euclidean algorithm
  * https://en.wikipedia.org/wiki/Euclidean_algorithm
  */
function gcd(a, b) {
  while (b > 0) {
    let tmp = a;
    a = b;
    b = tmp % b;
  }
  return a;
}

/**
  * Calculates Least Common Multiple
  * for two numbers utilising GCD
  */
function lcm(a, b) {
  return (a * b / gcd(a, b));
}

// test here
smallestCommons([1,5]);
```

# Intermediate Algorithm Scripting: Drop it

Given the array arr, iterate through and remove each element starting from the first element (the 0 index) until the function funcreturns truewhen the iterated element is passed through it.

Then return the rest of the array once the condition is satisfied, otherwise, arrshould be returned as an empty array.

```javascript
function dropElements(arr, func) {
  // Drop them elements.
  let index = 0;
  let result = arr.slice();
  for (let i = 0; i < arr.length; i++) {
    if (!func(arr[i])) {
      result.shift();
    } else {
      break;
    }
  }
  return result;
}

dropElements([1, 2, 3, 4], function(n) {return n >= 1; });
```

**Advanced Code Solution:**

```javascript
function dropElements(arr, func) {
  while(arr.length > 0 && !func(arr[0])) {
    arr.shift();
  }
  return arr;
}

// test here
dropElements([1, 2, 3, 4], function(n) {return n >= 3;});
```

# Intermediate Algorithm Scripting: Steamroller

Flatten a nested array. You must account for varying levels of nesting.

```javascript
function steamrollArray(arr) {
  let result = [];

  checkLowerArray(arr);
  function checkLowerArray(input) {
    for (let i = 0; i < input.length; i++) {
      if (input[i] == null) {
        console.log('input1: '+input);
        result.push(input);
      } else if (!Array.isArray(input[i])) {
        console.log('input2: '+input[i]);
        result.push(input[i]);
      } else {
        console.log('input3: ' + input[i]);
        checkLowerArray(input[i]);
      }
    }
  }
  console.log(result);
  return result;
}

steamrollArray([1, {}, [3, [[4]]]]);
```

**Intermediate Code Solution:**

```javascript
function steamrollArray(arr) {
  let flat = [].concat(...arr);
  return flat.some(Array.isArray) ? steamrollArray(flat) : flat;
}

flattenArray([1, [2], [3, [[4]]]]);
```

**Advanced Code Solution:**

```javascript
function steamrollArray(arr) {
  return arr.toString()
  .replace(',,', ',')       // "1,2,,3" => "1,2,3"
  .split(',')               // ['1','2','3']
  .map(function(v) {
    if (v == '[object Object]') { // bring back empty objects
      return {};
    } else if (isNaN(v)) {        // if not a number (string)
      return v;
    } else {
      return parseInt(v);         // if a number in a string, convert it
    }
  });
}
```

# Intermediate Algorithm Scripting: Binary Agents

Return an English translated sentence of the passed binary string.
The binary string will be space separated.

```javascript
function binaryAgent(str) {
  let arr = str.split(' ');
  let result = '';
  for (let i = 0; i < arr.length; i++) {
    result += String.fromCharCode(parseInt(arr[i], 2));
  }
  console.log(result);
  return result;
}

binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111");
```

**Advanced Code Solution:**

```javascript
function binaryAgent(str) {
  return String.fromCharCode(...str.split(" ").map(function(char){ return parseInt(char, 2); }));
}
```

# Intermediate Algorithm Scripting: Arguments Optional

Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.

For example, addTogether(2, 3)should return 5, and addTogether(2)should return a function.

Calling this returned function with a single argument will then return the sum:

var sumTwoAnd = addTogether(2);

sumTwoAnd(3)returns 5.

If either argument isn't a valid number, return undefined.

```javascript
function addTogether(a, b) {
  if (typeof a !== 'number') {
    return undefined;
  } else if (typeof b !== 'number') {
    if (b == null) {
      return function (b) {
        if (typeof b !== 'number') {
          return undefined;
        } else {
          return a + b;
        }
      }
    } else {
      return undefined;
    }
  } else {
    return a + b;
  }
}

addTogether(2)([3]);
```

**Advanced Code Solution:**

```javascript
//jshint esversion: 6
function addTogether() {
  var args = Array.from(arguments);
  return args.some(n => typeof n !== 'number') ? 
    undefined: 
    args.length > 1 ?
      args.reduce((acc, n) => acc += n, 0):
      (n) => typeof n === "number" ? 
        n + args[0]:
        undefined;
}

// test here
addTogether(2,3);
```