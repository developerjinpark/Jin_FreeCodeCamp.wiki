# Basic Algorithm Scripting: Falsy Bouncer

Remove all falsy values from an array.

Falsy values in JavaScript are false, null, 0, "", undefined, and NaN.

```javascript
function bouncer(arr) {
  return arr.filter(Boolean);
}
array.sort( (a,b) => a - b );		// sort by comparing numbers
```

# Basic Algorithm Scripting: Chunky Monkey

Write a function that splits an array (first argument) into groups the length of size(second argument) and returns them as a two-dimensional array.

```javascript
function chunkArrayInGroups(arr, size) {
  let newArr = [];
  let subArr = [];
  for (let i = 0; i < arr.length; i++) {
    if (i % size === size -1) {
      subArr.push(arr[i]);
      newArr.push(subArr);
      subArr = [];
    } else {
      subArr.push(arr[i]);
    }
  }
  if (subArr.length != 0) {
    newArr.push(subArr);
  }
  return newArr;
}

chunkArrayInGroups([0, 1, 2, 3, 4, 5], 4);  // return [[0,1,2,3],[4,5]]
```