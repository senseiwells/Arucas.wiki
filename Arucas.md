# Welcome to the Arucas wiki!

### What is Arucas? 

Arucas is an interpreted language using Java as it's host language. 

The reference code can be found [here](https://github.com/davidcallanan/py-myopl-code). This is what I based this language off of, however I changed
much of the syntax and logic to work with Java and optimised a lot of the code.

The main purpose of this language was for my Minecraft mod which can be found [here](https://github.com/senseiwells/EssentialClient).

The syntax is very similar to Java, [here](https://cdn.discordapp.com/attachments/559400132710236160/894015460360749056/arucas.xml)
is a link to syntax highlighting for NotePad++ 

##

# What's available in the language?

## Variables:

There are 6 variable types that this language supports:

`Double` - This stores floating point numbers, can store integers too

`String` - This stores any text

`Boolean` - This stores either a true or false

`Functions` - This can store a function as a variable

`Null` - This just means that there is no value

`List` - This can store a list of any other values that the language supports

## Basic Operators:

`+` - Adds 2 numbers together, or concatenates 2 strings

`-` - Subtracts 1 number from another

`*` - Multiplies 2 numbers together

`/` - Divides ` number from another

`^` - Exponent of one number to another

`++` - Increments the value by 1

`--` - Decrements the value by 1

`//` - Used to comment

`/* */` - Used for multiline comments

## Logical Operators:

`and` or `&&` - This is the logical AND

`or` or `||` - This is the logical OR

`not` or `!` - This is the logical NOT

## Keywords:

### `var`

- This is used for initialising any variables, this is not required for initialising variables, think of it as a notation
- Examples:
    - `var number = 0;`
    - `var string = "foo";`

### `fun`

- This is used for defining functions, or for defining lambdas
- Example: 
  - `fun foo(bar) { print(bar); }`
  - `fun () { print("this is a lambda"); }`

### `return`

- This is used for returning values in functions
- Example: `fun example() { return "foo bar"; }`

### `if`

- This is used to evaluate a conditional statement
- Examples: `if(true) { print("bar"); }`

### `else`

- This is used to further evaluate a conditional statement following an `if`, can also be used in conjuction with `if`
  for an `else if` statement
- Examples: `if (false) { print("foo"); } else if (false) { print("bar"); } else { print("baz"); }`

### `while`

- This is used to loop while evaluating a conditional statement
- Example: `while (true) { print("This infinite loop with crash"); }`

### `foreach`

- This is used to iterate the values in a list
- Example: `list = [1, 2, 3, 4]; number = 0; foreach(listValue : list) { number = number + listValue; }`

### `continue`

- This keyword is used to return to the top of the loop in a `while` loop
- Example: `continue;`

### `break`

- This is used to break out of a loop
- Example: `break;`

### `{`

- This is used to create a scope block that can contain multiple lines
- Example: `fun example() { print("foo"); print("bar"); print("baz"); }`

### `}`

- This is used after the ending of your code block to close it off
- Example: `fun example() { print("foo"); print("bar"); print("baz"); }`

### `try`

- This is used for a try block which is accompanied with a `catch` keyword, used in case the block may throw an error
- Example: `try { (-2)^0.5; } catch (error) { print("This is an imaginary number!"); }`

### `catch`

- This must be used with `try` at the end of the block. It has a parameter that will contain the error message, this will only catch `RuntimeError`s
- Example: `try { (-2)^0.5; } catch (error) { print(error); }`

## Basic Functions:

These are the functions that Acuras Supports:

Anything inside brackets are parameters and these values are used in the function to perform an action

All functions can Throw an error if you input the incorrect Value type

### `run(filePath)`

- This is used to run a `.acuras` file, you can use one script to run other scripts
- Parameter - StringValue - as a file path 
- Example: `run("E:/foo/bar.acuras");`

### `stop()`

- This is used to stop a program
- Example: `stop();`

### `debug(boolean)`

- This is used to enable debug mode, which just prints all returns to console
- Parameter - BooleanValue
- Example: `debug(true);`

### `print(value)`

- This is used to print a string value to console
- Parameter - Value - any value that you want to print
- Examples: `print("Hello World");`, `print(90);`

### `sleep(milliseconds)`

- This pauses your program for set amount of ms
- Parameter - NumberValue - any number that you want to sleep for in ms
- Example: `sleep(1000);`

### `random(bound)`

- This gets a pseudo random integer between 0 and the bound
- Parameter - NumberValue - the max number you want
- Returns NumberValue: `5`
- Example: `random(10);`

### `round(number)`

- This rounds a number to the nearest integer
- Parameter - NumberValue - any number that you want to round
- Returns NumberValue: `100`
- Example: `round(99.9);`

### `roundUp(number)`

- This rounds a number up to the next integer

- Returns NumberValue: `1`
- Example: `roundUp(0.1);`

### `roundDown(number)`

- This rounds a number down to the next integer
- Parameter - NumberValue - any number that you want to round down
- Returns NumberValue: `0`
- Example: `roundDown(0.9);`

### `modulus(num1, num2)`

- This returns the remainder of num1/num2
- Parameters - NumberValue, NumberValue - the number that you to be divided, the number you want it to be divided by
- Returns NumberValue: `1`
- Example: `modulus(9, 2);`

### `len(value)`

- Returns the length of a value passed in, works with strings and lists
- Parameter - StringValue/ListValue - any string or list
- Returns NumberValue `34`
- Example: `len("What is the length of this string?");`

### `replaceAll(string, regex, replacement)`

- Returns a string that has had a regex been replaced
- Parameters - StringValue, StringValue, StringValue - the string you want to modify, the regex, the replacement
- Example: `randomString = "this/is/random"; randomString = replaceAll(randomString, "/", " ");`

### `uppercase(string)`

- Returns the string but uppercase
- Parameter - StringValue - the string that you want to be converted
- Example: `randomString = "this is random"; randomString = uppercase(randomString);`

### `lowercase(string)`

- Returns the string but lowercase
- Parameter - StringValue - the string that you want to be converted
- Example: `randomString = "THiS iS rANdOm"; randomString = lowercase(randomString);`


### `stringToList(string)`

- Returns a list of characters from the string
- Parameter - StringValue - any string
- Returns ListValue: `["s", "t", "r", "i", "n", "g", " ", "T", "o", " ", "L", "i", "s", "t"]`
- Example: `stringToList("stringToList");`

### `stringOf(value)`

- Returns string of whatever value input
- Parameter - Value - any value that you want a string of
- Returns StringValue: `"9008"`
- Example: `stringOf(9008);`

### `numberOf(string)`

- Returns number of a string
- Parameter - StringValue - a number that is in string form
- Returns NumberValue: `8892`
- Example: `numberOf("8892");`

### `getTime()`

- This gets the current time as a string
- Returns NumberValue: `00:18`
- Example: `getTime();`

### `isNumber(value)`

- This returns a boolean based on whether value is a number

- Returns BooleanValue: `false`
- Example: `isNumber("this is not a number");`

### `isString(value)`

- This returns a boolean based on whether value is a string
- Parameter - Value - any value 
- Returns BooleanValue: `true`
- Example: `isString("this is a string");`

### `isBoolean(value)`

- This returns a boolean based on whether value is a boolean
- Parameter - Value - any value 
- Returns BooleanValue: `false`
- Example: `isBoolean(80);`

### `isFunction(value)`

- This returns a boolean based on whether value is a function
- Parameter - Value - any value 
- Returns BooleanValue: `false`
- Example: `isFunction(false);`

### `isList(value)`

- This returns a boolean based on whether value is a list
- Parameter - Value - any value 
- Returns BooleanValue: `false`
- Example: `isList(null);`

### `getIndex(list, index)`

- This is a list variable specific function, it returns the value at index of a list, index starts at 0
- Parameters - ListValue, NumberValue - the list you want the index of, the index you want
- Returns Value: `"foo"`
- Throws `"Parameter 2 is out of bounds"`
- Example: `var stringList = ["foo", "bar", "baz"]; getIndex(stringList, 0);`

### `removeIndex(list, index)`

- This is a list variable specific function, it removes a value from a list at index
- Parameters - ListValue, NumberValue - the list you want to remove the index of, the index you want to remove
- Returns Value: `"foo"`
- Throws `"Parameter 2 is out of bounds"`
- Example: `var stringList = ["foo", "bar", "baz"]; removeIndex(stringList, 0);`

### `append(list, value)`

- This is a list variable specific function, it allows you to add a value to a list
- Parameters - ListValue, Value - the list you want to append to, the value you want to append
- Example: `var list = []; append(list, 3.14159);`

### `concat(list, otherList)`

- This is a list variable specific function, it allows you to concatenate two lists
- Parameters - ListValue, ListValue - a list you want to concatenate, another list you want to concatenate
- Returns ListValue: `["foo", "bar", "baz"]`
- Example: `var list1 = ["foo"]; var list2 = ["bar", "baz"]; concat(list1, list2);`
##

### Example code

Loops 100 times printing numbers from 1 to 100:

```
var i = 0;

while (i < 100) {
    i = i + 1;
    print(i);
}
```

Program that prints "Hello World" every second infinitely:

```
while (true) {
    sleep(1000);
    print("Hello World");
}
```

Iterating through a list:

```
var i = 0;
var list = ["value1", "value2", "value3", "value4", "value5"];

while(len(list) > i) {
    var value = getIndex(list, i);
    print(value);
    i = i + 1;
}
```

Basic function that only adds to a list if value is a string:

```
var i = 0;
const list = [true, "foo", 9, false, null, "bar"];
var stringList = [];

fun addToListIfString(value) {
    if (isString(value)) -> append(stringList, value);
}

while(len(list) > i) {
    var listValue = getIndex(list, i);
    addToListIfString(listValue);
    i = i + 1;
}

print(stringList);
```
