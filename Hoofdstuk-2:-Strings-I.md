```
let text = "Hello World";
text.length; // 11
```

```
"BLUE".toLowerCase(); // "blue";
```
```
"red".toUpperCase(); // "RED";
```

Recap:
- You can create strings with " or '
- length is a property that gives you the length of a string
- toUpperCase() is a function that converts the string to upper case
- toLowerCase() is a function that converts the string to lower case
- parentheses () on function calls are required. .length is a property that is already pre-computed; therefore, it does not need parentheses.
- console.log(...) is used for debugging and is NOT a replacement for return.

```
"Nice!".length;
 //5
```
```
const language = "JavaScript";

language[0]; //first character
language[1]; //second character
language[2]; //third character
```
```
const language = "JavaScript";

language[ language.length - 2 ]; // "p" because it's the second to last character from "JavaScript"
```
```
const language = "JavaScript";
language.at(0); // "J"
language.at(1); // "a"
language.at(-1); // "t"
language.at(-2); // "p"
```

Recap:
- Square brackets [index] are used to access a specific index from a string.
- The index starts at 0. So the first character is index 0.
- You can combine it with the length of a string to get another character in another position.
- The .at() method allows you to read a character at an index (which can also be negative).

someString.substring(indexStart, indexEnd) This means that when you call substring, you can give it 2 parameters, the first one for the indexStart and the second one for indexEnd.

- indexStart: the position of the first character you'd like to include
- indexEnd: the position of the first character you'd like to ignore

```
const language = "JavaScript";
language.substring(1, 4); //"ava"
```
```
language.substring(4); //"Script"
```

Recap:
- A substring is a part or a portion of a string.
- string.substring(indexStart, indexEnd) is used to return a portion of the string.
- indexStart: the position of the first character you'd like to include.
- indexEnd: the position of the first character you'd like to ignore.
- the indexEnd argument is optional which means you can leave it out.
However, you could also use the + to concatenate 2 strings together, which means merging them together into 1 string

```
"Hello" + "World" //"HelloWorld"
```
```
let prefix = "Mrs.";
let name = "Sam";
let string = prefix + " " + name; // "Mrs. Sam"
```

You can rewrite the name = name + in a shorter way using the += operator:

```
let name = "Sam";
name += " Blue";
console.log(name); // "Sam Blue"
```

Recap:
- The + operator is used to add 2 numbers
- The + operator is used to concatenate 2 strings
The only difference is that template strings start and end with a backtick ` character

```
let text = `This is a multiline
string that
just works!`
```
```
let language = "JavaScript";
`I am learning ${language}`; //"I am learning JavaScript";
```

Recap:
- A template string is a string created with the backtick character: `
- Template strings can span multiple lines
- Template strings support interpolation with the ${variableName} syntax


Chapter Recap:
- You can create strings with " or '.
- .length is a property that gives you the length of a string.
- .toUpperCase() is a function that converts the string to upper case.
- .toLowerCase() is a function that converts the string to lower case.
- parentheses () on function calls are required. .length is a property that is already pre-computed; therefore, it does not need parentheses.
- console.log(...) is used for debugging and is NOT a replacement for return.
- Square brackets [index] are used to access a specific index from a string.
- The index starts at 0. So the first character is index 0.
- You can combine it with the length of a string to get another character in another position.
- The .at() method allows you to read a character at an index (which can also be negative).
- A substring is a part or a portion of a string.
- string.substring(indexStart, indexEnd) is used to return a portion of the string.
- indexStart: the position of the first character you'd like to include.
- indexEnd: the position of the first character you'd like to ignore.
- the indexEnd argument is optional which means you can leave it out.
- The + operator is used to add 2 numbers
- The + operator is used to concatenate 2 strings
- A template string is a string created with the backtick character: `
- Template strings can span multiple lines
- Template strings support interpolation with the ${variableName} syntax