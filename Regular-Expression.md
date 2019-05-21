# Regular Expressions: Using the Test Method

JavaScript has multiple ways to use regexes. One way to test a regex is using the `.test()` method. The `.test()` method takes the regex, applies it to a string (which is placed inside the parentheses), and returns `true` or `false` if your pattern finds something or not.

If you want to find the word "the" in the string "The dog chased the cat", you could use the following regular expression: `/the/`.  

```javascript
“The dog chased the cat”.test(/the/);		// return true
```

# Regular Expressions: Match a Literal String with Different Possibilities `|`

You can search for multiple patterns using the alternation or OR operator: `|` , like `/yes|no|maybe/`.

# Regular Expressions: Ignore Case While Matching `/i`

You can match both cases using what is called a flag. There are other flags but here you'll focus on the flag that ignores case - the `i` flag. You can use it by appending it to the regex. An example of using this flag is `/ignorecase/i`. 

# Regular Expressions: Extract Matches

You can also extract the actual matches you found with the `.match()` method.

```javascript
"Hello, World!".match(/Hello/);     // Returns ["Hello"]
let ourStr = "Regular expressions";
let ourRegex = /expressions/;
ourStr.match(ourRegex);             // Returns ["expressions"]
```

# Regular Expressions: Find More Than the First Match `/g`

To search or extract a pattern more than once, you can use the `g` flag.

```javascript
let repeatRegex = /Repeat/g;
testStr.match(repeatRegex);  // Returns ["Repeat", "Repeat", "Repeat"]
```

You can have multiple flags on your regex like `/search/gi`

# Regular Expressions: Match Anything with Wildcard Period `.`

The wildcard character `.` will match any one character. The wildcard is also called dot and period. You can use the wildcard character just like any other character in the regex. For example, if you wanted to match "hug", "huh", "hut", and "hum", you can use the regex `/hu./` to match all four words.

# Regular Expressions: Match Single Character with Multiple Possibilities `[]`

You can search for a literal pattern with some flexibility with character classes. Character classes allow you to define a group of characters you wish to match by placing them inside square `[` and `]` brackets.

For example, you want to match "bag", "big", and "bug" but not "bog". You can create the regex `/b[aiu]g/` to do this. The `[aiu]` is the character class that will only match the characters "a", "i", or "u".

# Regular Expressions: Match Numbers and Letters of the Alphabet `-`

Inside a character set, you can define a range of characters to match using a hyphen character: `-`.

For example, to match lowercase letters a through e you would use `[a-e]`.

# Regular Expressions: Match Single Characters Not Specified `[^ ]`

To create a negated character set, you place a caret character `^` after the opening bracket and before the characters you do not want to match.

For example, `/[^aeiou]/gi` matches all characters that are not a vowel. Note that characters like ., !, [, @, / and white space are matched - the negated vowel character set only excludes the vowel characters.

# Regular Expressions: Match the Same Character that Occur One or More Times `+`

Sometimes, you need to match a character (or group of characters) that appears one or more times in a row. This means it occurs at least once, and may be repeated.

You can use the `+`character to check if that is the case. Remember, the character or pattern has to be present consecutively. That is, the character has to repeat one after the other.

For example, `/a+/g` would find one match in "abc" and return ["a"]. Because of the `+`, it would also find a single match in "aabc" and return ["aa"].

If it were instead checking the string "abab", it would find two matches and return ["a", "a"]because the a characters are not in a row - there is a b between them. Finally, since there is no "a" in the string "bcd", it wouldn't find a match.

# Regular Expressions: Match Characters that Occur Zero or More Times `*`

The last challenge used the plus `+` sign to look for characters that occur one or more times. There's also an option that matches characters that occur zero or more times.

The character to do this is the asterisk or star: `*`.

```javascript
let soccerWord = "gooooooooal!";
let gPhrase = "gut feeling";
let oPhrase = "over the moon";
let goRegex = /go*/;
soccerWord.match(goRegex); // Returns ["goooooooo"]
gPhrase.match(goRegex);    // Returns ["g"]
oPhrase.match(goRegex);    // Returns null
```

# Regular Expressions: Find Characters with Lazy Matching `*?`

In regular expressions, a greedy match finds the longest possible part of a string that fits the regex pattern and returns it as a match. The alternative is called a lazy match, which finds the smallest possible part of the string that satisfies the regex pattern.

You can apply the regex `/t[a-z]*i/` to the string "titanic". This regex is basically a pattern that starts with t, ends with i, and has some letters in between.

Regular expressions are by default **greedy**, so the match would return ["titani"]. It finds the largest sub-string possible to fit the pattern.

However, you can use the `?` character to change it to **lazy** matching. "titanic" matched against the adjusted regex of /t[a-z]*?i/ returns ["ti"].

# Regular Expressions: Match Beginning String Patterns `^`

Prior challenges showed that regular expressions can be used to look for a number of matches. They are also used to search for patterns in specific positions in strings.

In an earlier challenge, you used the caret character `^` inside a character set to create a negated character set in the form `[^thingsThatWillNotBeMatched]`. Outside of a character set, the caret is used to search for patterns at the beginning of strings.

```javascript
let firstString = "Ricky is first and can be found.";
let firstRegex = /^Ricky/;
firstRegex.test(firstString);  // Returns true
let notFirst = "You can't find Ricky now.";
firstRegex.test(notFirst);     // Returns false
```

# Regular Expressions: Match Ending String Patterns `$/`

You can search the end of strings using the dollar sign character `$` at the end of the regex.

```javascript
let theEnding = "This is a never ending story";
let storyRegex = /story$/;
storyRegex.test(theEnding);  // Returns true
let noEnding = "Sometimes a story will have to end";
storyRegex.test(noEnding);   // Returns false
```

# Regular Expressions: Match All Letters and Numbers `\w`

The closest character class in JavaScript to match the alphabet is `\w`. This shortcut is equal to `[A-Za-z0-9_]`. This character class matches upper and lowercase letters plus numbers. Note, this character class also includes the underscore character `_`.

```javascript
let longHand = /[A-Za-z0-9_]+/;
let shortHand = /\w+/;
let numbers = "42";
let varNames = "important_var";
longHand.test(numbers);   // Returns true
shortHand.test(numbers);  // Returns true
longHand.test(varNames);  // Returns true
shortHand.test(varNames); // Returns true
```

You can search for the opposite of the `\w` with `\W`. **Note**, the opposite pattern uses a capital letter. This shortcut is the same as `[^A-Za-z0-9_]`.

The shortcut to look for digit characters is `\d`, with a lowercase d. This is equal to the character class `[0-9]`, which looks for a single character of any number between zero and nine.

The shortcut to look for non-digit characters is `\D`. This is equal to the character class `[^0-9]`.

You can search for whitespace using `\s`, which is a lowercase s. This pattern not only matches whitespace, but also carriage return, tab, form feed, and new line characters. You can think of it as similar to the character class `[\r\t\f\n\v]`.

Search for non-whitespace using `\S`, which is an uppercase s. This pattern will not match whitespace, carriage return, tab, form feed, and new line characters. You can think of it being similar to the character class `[^ \r\t\f\n\v]`.

# Regular Expressions: Specify Upper and Lower Number of Matches

You can specify the lower and upper number of patterns with quantity specifiers. Quantity specifiers are used with curly brackets `{ and }`. You put two numbers between the curly brackets - for the lower and upper number of patterns.

For example, to match only the letter a appearing between 3 and 5 times in the string "ah", your regex would be `/a{3,5}h/`.

To only specify the lower number of patterns, keep the first number followed by a comma.

For example, to match only the string "hah" with the letter a appearing at least 3 times, your regex would be `/ha{3,}h/`.

To specify a certain number of patterns, just have that one number between the curly brackets.

For example, to match only the word "hah" with the letter a 3 times, your regex would be `/ha{3}h/`.

# Regular Expressions: Check for All or None `?`

Sometimes the patterns you want to search for may have parts of it that may or may not exist. However, it may be important to check for them nonetheless.

You can specify the possible existence of an element with a question mark, `?`. This checks for zero or one of the preceding element. You can think of this symbol as saying the previous element is optional.

For example, there are slight differences in American and British English and you can use the question mark to match both spellings.

```javascript
let american = "color";
let british = "colour";
let rainbowRegex= /colou?r/;
rainbowRegex.test(american); // Returns true
rainbowRegex.test(british);  // Returns true
```

# Regular Expressions: Positive and Negative Lookahead

Lookaheads are patterns that tell JavaScript to look-ahead in your string to check for patterns further along. This can be useful when you want to search for multiple patterns over the same string.

There are two kinds of lookaheads: positive lookahead and negative lookahead.

A positive lookahead will matches at a position where the pattern inside the lookahead can be matched. Matches only the position. It does not consume any characters or expand the match. A positive lookahead is used as `?=...`

Example: /t(?=s)/ matches the second t in streets.

On the other hand, a negative lookahead will look to make sure the element in the search pattern is not there. A negative lookahead is used as `?!...` where the `...` is the pattern that you do not want to be there. The rest of the pattern is returned if the negative lookahead part is not present.

Example: /t(?!s)/ matches the first t in streets.

For example, here is a (naively) simple password checker that looks for greater than 5 characters long and have two consecutive digits:

```javascript
let pwRegex = /(?=\w{5,})(?=\D*\d{2})/; 
console.log(pwRegex.test("astronaut"));  // return false
console.log(pwRegex.test("pass112"));    // return true
```

# Regular Expressions: Reuse Patterns Using Capture Groups

Some patterns you search for will occur multiple times in a string. It is wasteful to manually repeat that regex. There is a better way to specify when you have multiple repeat substrings in your string.

You can search for repeat substrings using capture groups. Parentheses, `( and )`, are used to find repeat substrings. You put the regex of the pattern that will repeat in between the parentheses.

To specify where that repeat string will appear, you use a backslash `\` and then a number. This number starts at 1 and increases with each additional capture group you use. An example would be `\1` to match the first group.

The example below matches numbers that are repeated only three times in a string, each separated by a space:

```javascript
let repeatNum = "42 42 42";
let reRegex = /^(\d+)\s\1\s\1$/;
let result = reRegex.test(repeatNum);		// Returns true
let match = repeatNum.match(reRegex);		// Returns [“42 42 42”, “42”]
console.log(match);
// “101 102 103” is not matched, in this case /^(\d+)\s(\d+)\s(\d+)$/ is matched
```

Using the `.match()` method on a string will return an array with the string it matches, along with its capture group.

You can search and replace text in a string using `.replace()` on a string. The inputs for `.replace()` is first the regex pattern you want to search for. The second parameter is the string to replace the match or a function to do something.

```javascript
let wrongText = "The sky is silver.";
let silverRegex = /silver/;
wrongText.replace(silverRegex, "blue");  // Returns "The sky is blue."
```

You can also access capture groups in the replacement string with dollar signs `$`.

```javascript
"Code Camp".replace(/(\w+)\s(\w+)/, '$2 $1');  // Returns "Camp Code"
```