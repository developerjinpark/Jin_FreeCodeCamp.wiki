# Basic Data Structures: Add and Remove Items to an Array 

The `push()` method adds elements to the end of an array, and `unshift()` adds elements to the beginning. 

Consider the following:

```javascript
let romanNumerals = ['XXI', 'XXII'];
romanNumerals.unshift('XIX', 'XX');  // now equals ['XIX', 'XX', 'XXI', 'XXII']
```

To remove elements from the beginning and end of arrays using `shift()` and `pop()`, but what if we want to remove an element from somewhere in the middle? Or remove more than one element at once? Well, that's where `splice()` comes in. 
`splice()` can take up to 3 parameters: 

```javascript
splice(index to begin removing, number to delete, adding elements)
myArray.splice(index, howmany, element1, /*…,*/ elementX);
```

# Basic Data Structures: Copy Array Items Using `slice()`

`slice()`, rather than modifying an array, copies, or extracts, a given number of elements to a new array, leaving the array it is called upon untouched. `slice()` takes only 2 parameters — the first is the index at which to begin extraction, and the second is the index at which to stop extraction (extraction will occur up to, but not including the element at this index). 

Consider this:

```javascript
let weatherConditions = ['rain', 'snow', 'sleet', 'hail', 'clear'];

let todaysWeather = weatherConditions.slice(1, 3);
// todaysWeather equals ['snow', 'sleet'];
// weatherConditions still equals ['rain', 'snow', 'sleet', 'hail', 'clear']
```

# Basic Data Structures: Check if an Object has a Property

JavaScript provides us with two different ways to do this. One uses the `hasOwnProperty()` method and the other uses the inkeyword. If we have an object users with a property of Alan, we could check for its presence in either of the following ways:

```javascript
users.hasOwnProperty('Alan');
'Alan' in users;  // both return true
```

# Basic Data Structures: Iterate Through the Keys of an Object with a `for...in` Statement

Sometimes you may need to iterate through all the keys within an object. This requires a specific syntax in JavaScript called a `for...in` statement. For our users object, this could look like:

```javascript
for (let user in users) {
  console.log(user);
};

// logs:
Alan
Jeff
Sarah
Ryan
```

In this statement, we defined a variable user, and as you can see, this variable was reset during each iteration to each of the object's keys as the statement looped through the object, resulting in each user's name being printed to the console.

**NOTE: **
Objects do not maintain an ordering to stored keys like arrays do; thus a keys position on an object, or the relative order in which it appears, is irrelevant when referencing or accessing that key.

We've defined a function, `countOnline`; use a `for...in` statement within this function to loop through the users in the users object and return the number of users whose online property is set to true.

```javascript
let users = {
  Alan: {
    age: 27,
    online: false
  },
  Jeff: {
    age: 32,
    online: true
  },
  Sarah: {
    age: 48,
    online: false
  },
  Ryan: {
    age: 19,
    online: true
  }
};

function countOnline(obj) {
let count = 0;
  for (let user in obj) {
    if (obj[user].online) {	// user is not property but a string, so it should be obj[user]
      count++;
    }
  }
  return count;
}

console.log(countOnline(users));  // return 2
```