# JavaScript Algorithms and Data Structures Projects

## Roman Numeral Converter

Convert the given number into a roman numeral.

All roman numerals answers should be provided in upper-case.

```javascript
function convertToRoman(num) {
  let romans = [['I','V'],['X','L'],['C','D'],['M']];
  let count = 0;
  let result = '';
  while (num > 0 ) {
    let temp = num % 10;  // remainder
    num = Math.floor(num / 10); // quotient
    romans[count];
    result = romans[count][0].repeat(temp) + result;
    if (romans[count][1]) {
                    // change 'IIIII' to 'V' in case of units
      result = result.replace(romans[count][0].repeat(5), romans[count][1])
                    // change 'VIII' to 'VX' in case of units
                     .replace(romans[count][1] + romans[count][0].repeat(4), romans[count][0] + romans[count + 1][0])
                    // change 'IIII' to 'IV' in case of units
                     .replace(romans[count][0].repeat(4), romans[count][0] + romans[count][1]);
    }
    count++;
  }

  return result;
}

convertToRoman(3999);# JavaScript Algorithms and Data Structures Projects: Roman Numeral Converter
```
Convert the given number into a roman numeral.

All roman numerals answers should be provided in upper-case.

```javascript
function convertToRoman(num) {
  let romans = [['I','V'],['X','L'],['C','D'],['M']];
  let count = 0;
  let result = '';
  while (num > 0 ) {
    let temp = num % 10;  // remainder
    num = Math.floor(num / 10); // quotient
    romans[count];
    result = romans[count][0].repeat(temp) + result;
    if (romans[count][1]) {
                    // change 'IIIII' to 'V' in case of units
      result = result.replace(romans[count][0].repeat(5), romans[count][1])
                    // change 'VIII' to 'VX' in case of units
                     .replace(romans[count][1] + romans[count][0].repeat(4), romans[count][0] + romans[count + 1][0])
                    // change 'IIII' to 'IV' in case of units
                     .replace(romans[count][0].repeat(4), romans[count][0] + romans[count][1]);
    }
    count++;
  }

  return result;
}

convertToRoman(3999); // "MMMCMXCIX"
```

## Caesars Cipher

One of the simplest and most widely known ciphers is a Caesar cipher, also known as a shift cipher. In a shift cipherthe meanings of the letters are shifted by some set amount.

A common modern use is the ROT13 cipher, where the values of the letters are shifted by 13 places. Thus 'A' ↔ 'N', 'B' ↔ 'O' and so on.
Write a function which takes a ROT13 encoded string as input and returns a decoded string.

All letters will be uppercase. Do not transform any non-alphabetic character (i.e. spaces, punctuation), but do pass them on.

```javascript
function rot13(str) {
  let result = [];
  for (let i = 0; i < str.length; i++) {
    let code = str.charCodeAt(i);
    if (code >= 65 && code < 78) {
      result.push(String.fromCharCode(str.charCodeAt(i) + 13));
    } else if (code >= 78 && code <= 90) {
      result.push(String.fromCharCode(str.charCodeAt(i) - 13))
    } else {
      result.push(str[i]);
    }
  }
  console.log(result.join(''));
  return result.join('');
}

// Change the inputs below to test
rot13("GUR DHVPX OEBJA SBK WHZCF BIRE GUR YNML QBT."); // THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.
```

**Advanced Code Solution:**

```javascript
function rot13(str) { // LBH QVQ VG!
  return str.replace(/[A-Z]/g, L => String.fromCharCode((L.charCodeAt(0) % 26) + 65));
}
```

Algorithm Explanation:

Alphakey | BASE | Rotated ROT13
---|:---:|---:
A  65 |  0 + 13 => 13 % 26 | 13 + 65 = 78 N
B  66 |  1 + 13 => 14 % 26 | 14 + 65 = 79 O
C  67 |  2 + 13 => 15 % 26 | 15 + 65 = 80 P
D  68 |  3 + 13 => 16 % 26 | 16 + 65 = 81 Q
E  69 |  4 + 13 => 17 % 26 | 17 + 65 = 82 R
F  70 |  5 + 13 => 18 % 26 | 18 + 65 = 83 S
G  71 |  6 + 13 => 19 % 26 | 19 + 65 = 84 T
H  72 |  7 + 13 => 20 % 26 | 20 + 65 = 85 U
I  73 |  8 + 13 => 21 % 26 | 21 + 65 = 86 V
J  74 |  9 + 13 => 22 % 26 | 22 + 65 = 87 W
K  75 | 10 + 13 => 23 % 26 | 23 + 65 = 88 X
L  76 | 11 + 13 => 24 % 26 | 24 + 65 = 89 Y
M  77 | 12 + 13 => 25 % 26 | 25 + 65 = 90 Z
N  78 | 13 + 13 => 26 % 26 |  0 + 65 = 65 A
O  79 | 14 + 13 => 27 % 26 |  1 + 65 = 66 B
P  80 | 15 + 13 => 28 % 26 |  2 + 65 = 67 C
Q  81 | 16 + 13 => 29 % 26 |  3 + 65 = 68 D
R  82 | 17 + 13 => 30 % 26 |  4 + 65 = 69 E
S  83 | 18 + 13 => 31 % 26 |  5 + 65 = 70 F
T  84 | 19 + 13 => 32 % 26 |  6 + 65 = 71 G
U  85 | 20 + 13 => 33 % 26 |  7 + 65 = 72 H
V  86 | 21 + 13 => 34 % 26 |  8 + 65 = 73 I
W  87 | 22 + 13 => 35 % 26 |  9 + 65 = 74 J
X  88 | 23 + 13 => 36 % 26 |  10 + 65 = 75 K
Y  89 | 24 + 13 => 37 % 26 |  11 + 65 = 76 L
Z  90 | 25 + 13 => 38 % 26 |  12 + 65 = 77 M

## Telephone Number Validator

Return true if the passed string looks like a valid US phone number.

The user may fill out the form field any way they choose as long as it has the format of a valid US number. The following are examples of valid formats for US numbers (refer to the tests below for other variants):

```
555-555-5555
(555)555-5555
(555) 555-5555
555 555 5555
5555555555
1 555 555 5555
```

For this challenge you will be presented with a string such as 800-692-7753 or 8oo-six427676;laskdjf. Your job is to validate or reject the US phone number based on any combination of the formats provided above. The area code is required. If the country code is provided, you must confirm that the country code is 1. Return true if the string is a valid US phone number; otherwise return false.

```javascript
function telephoneCheck(str) {
  // digits are 10 or 11
  // if index 0 is '(' and index 4 is ')' return true
  // if index 1 is '(' and index 5 is ')' return true
// if digits are 11 first number should be 1 and its index should be 0

  let regNum = /[0-9]/g;
  let regNotTel = /[^0-9\(\)\-\s]/g;

  if (str[0] !== '(' && !regNum.test(str[0])) {
    console.log('not matched');
    return false;
  }
  if (regNotTel.test(str)) {
    console.log('It has an invalid string');
    return false;
  }
  if (str.match(regNum).length === 10) {
    if (str[0] === '(' && str[4] !== ')') {
      return false;
    } else if (regNum.test(str[0])) {
      if ((/\(/).test(str) || (/\)/).test(str)) {
        return false;
      }
    }
    return true; 
  } else if (str.match(regNum).length === 11) {
    if (str[0] != '1') {
      return false;
    }
    if (str[1] !== ' ' && str[1] !== '(') {
      return false;
    }
    if (str.indexOf('(') > 0 && str.indexOf('(') < 3) {
      if (str[str.indexOf('(') + 4] !== ')') {
        return false;
      } else {
        return true;
      }
    } else if ((/\(/).test(str) || (/\)/).test(str)) {
      return false;
    } else if (!regNum.test(str[2])) {
      return false;
    } else {
      return true;
    }
  } else {
    return false;
  }
}

telephoneCheck("1 555)555-5555")
```

**Another Code Solution:**

```javascript
function telephoneCheck(str) {
    var regex = /^(1\s?)?(\(\d{3}\)|\d{3})[\s\-]?\d{3}[\s\-]?\d{4}$/;
    return regex.test(str);
}
telephoneCheck("555-555-5555");
```

## Cash Register

Design a cash register drawer function checkCashRegister()that accepts purchase price as the first argument (price), payment as the second argument (cash), and cash-in-drawer (cid) as the third argument.
cidis a 2D array listing available currency.

The checkCashRegister()function should always return an object with a statuskey and a changekey.

Return {status: "INSUFFICIENT_FUNDS", change: []}if cash-in-drawer is less than the change due, or if you cannot return the exact change.
Return {status: "CLOSED", change: [...]}with cash-in-drawer as the value for the key changeif it is equal to the change due.

Otherwise, return {status: "OPEN", change: [...]}, with the change due in coins and bills, sorted in highest to lowest order, as the value of the changekey.

```javascript
function checkCashRegister(price, cash, cid) {
  let change = cash - price;
  let currency = [0.01, 0.05, 0.1, 0.25, 1, 5, 10, 20, 100];
  // let newCid = cid.slice();   // it’s working as references for multiple dimensional array
  // let newCid = [...cid];      // it’s working as references
  // let newCid = $.extend(true, [], cid);  // it’s working as deep copy
  let newCid = JSON.parse(JSON.stringify(cid)); // it’s working as deep copy
  newCid.map( (c, index) => {
    c[0] = currency[index];
    c[1] = Math.round(c[1]/currency[index]);
  });
  let totalCurrency = cid.reduce( (a, c) => a + c[1], 0);
  if (change > totalCurrency) {
    return {status: 'INSUFFICIENT_FUNDS', change: []};
  } else if (change == totalCurrency) {
    return {status: 'CLOSED', change: cid.reverse()};
  } else {
    let fromDrawer = []; 
    for (let i = cid.length - 1; i >= 0; i--) {
      if (change >= cid[i][1]) {
        fromDrawer.push(cid[i]);
        change = (change - cid[i][1]).toFixed(2);
      } else if (change >= newCid[i][0]) {
        let temp = Math.floor(change / newCid[i][0]);
        if (temp <= newCid[i][1]) {
          cid[i][1] = temp * newCid[i][0];
          fromDrawer.push(cid[i]);
          change = (change - cid[i][1]).toFixed(2);
        }
      }
    }
    if (change == 0) {
      return {status: 'OPEN', change: fromDrawer};
    } else {
      return {status: 'INSUFFICIENT_FUNDS', change: []};
    }
  }
}

checkCashRegister(3.26, 100, [["PENNY", 1.01], ["NICKEL", 2.05], ["DIME", 3.1], ["QUARTER", 4.25], ["ONE", 90], ["FIVE", 55], ["TEN", 20], ["TWENTY", 60], ["ONE HUNDRED", 100]]);
```

### Note: JavaScript Deep Copy of Array and Object

The JSON.stringify() method converts a JavaScript value to a JSON string. The JSON.parse() method parses a JSON string, constructing the JavaScript value or Object described by the string.

```javascript
// Deep Copy
let a = { x : { z : 1 }, y : 2 };
let b = JSON.parse(JSON.stringify(a));
b.x.z = 0;
console.log(JSON.stringify(a));	// { “x” : { “z” : 1 }, “y” : 2 }
console.log(JSON.stringify(b));	// { “x” : { “z” : 0 }, “y” : 2 }
let c = [{ x : { z : 1 }, y : 2 }];
let d = JSON.parse(JSON.stringify(c));
d[0].x.z = 0;
console.log(JSON.stringify(c));	// [{ “x” : { “z” : 1 }, “y” : 2 }]
console.log(JSON.stringify(d));	// [{ “x” : { “z” : 0 }, “y” : 2 }]
let e = [[“PENNY’, 1.01], [“NICKEL’, 2.05]];
let f = JSON.parse(JSON.stringify(e));
f[0][0] = 0.01;
console.log(JSON.stringify(e));	// [[“PENNY’, 1.01], [“NICKEL’, 2.05]]
console.log(JSON.stringify(f));	// [[0.01, 1.01], [“NICKEL’, 2.05]]
```