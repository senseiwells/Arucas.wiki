
# Welcome to the Arucas wiki!

### What is Arucas? 

Arucas is an interpreted language using Java as it's host language. 

The reference code can be found [here](https://github.com/davidcallanan/py-myopl-code). This is what I based this language off of, however I changed
much of the syntax and logic to work with Java and optimised a lot of the code.

The main purpose of this language was for my Minecraft mod which can be found [here](https://github.com/senseiwells/EssentialClient).

The syntax is very similar to Java.

##

# What's available in the language?

## Variables:

There are 6 variable types that this language supports:

`Number` - This stores floating point numbers, can store integers too

`String` - This stores any text

`Boolean` - This stores either a true or false

`Functions` - This can store a function as a variable

`List` - This can store a list of any other values that the language supports

`Maps` - This can store keys and values of any other value type

`Null` - This just means that there is no value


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

- This is used for defining functions, or for defining lambdas. 
- Example: 
  - `fun foo(bar) { print(bar); } foo("hi");`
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

- This is used to create a scope block that can contain multiple lines, you can also have empty scopes.
- Anything defined inside a scope can only be accessed within the scope, unless for example a variable is defined outside of the scope and you assign it inside the scope it will assign to the variable outside the scope.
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

These are the functions that Arucas Supports:

Anything inside brackets are parameters and these values are used in the function to perform an action

All functions can Throw an error if you input the incorrect Value type

### `run(filePath)`

- This is used to run a `.acuras` file, you can use one script to run other scripts
- Parameter - String- as a file path 
- Example: `run("E:/foo/bar.acuras");`

### `stop()`

- This is used to stop a program
- Example: `stop();`

### `sleep(milliseconds)`

- This pauses your program for set amount of ms
- Parameter - Number- any number that you want to sleep for in ms
- Example: `sleep(1000);`

### `print(value)`

- This is used to print a string value to console
- Parameter - Value - any value that you want to print
- Examples: `print("Hello World");`, `print(90);`

### `input(prompt)`

- This is used to take an input from the user in the console
- Parameter - String, the prompt you want to send the user for their input
- Example: `input("What's your name? ");`

### `debug(boolean)`

- This is used to enable debug mode, which just prints all returns to console
- Parameter - Boolean
- Example: `debug(true);`

### `suppressDeprecated(boolean)`

- This is used to suppress deprecation warning printing
- Parameter - Boolean
- Example: `suppressDeprecated(true);`

### `random(bound)`

- This gets a pseudo random integer between 0 and the bound
- Parameter - Number- the max number you want
- Returns Number: `5`
- Example: `random(10);`

### `getTime()`

- This gets the current time as a string
- Returns Number: `00:18:00`
- Example: `getTime();`

### `getDirectory()`

- This will get the current directory that the program is running in
- Returns String: `"C:/Java/Arucas"`
- Example: `getTime();`

### `len(value)`

- Returns the length of a value passed in, works with strings and lists
- Parameter - String/List/Map - any string or list or map
- Returns Number: `34`
- Example: `len("What is the length of this string?");`

### `runThreaded(function, parameters)`

- This will run a function on a separate thread
- Parameters - Function, List - any function or lambda, a list of parameters (empty list if no parameters)
- Examples: `runThreaded(fun(){ print("cool"); }, []);`, `runThreaded(fun(thing){ print(thing); }, ["cool"]`

### `readFile(path)`

- This will read the contents of a file
- Parameter - String - the path of the file
- Returns String: `"Hi, this was written in a file!"`
- Throws: `"There was an error reading the file: ..."`
- Example: `readFile(getDirectory() + "/cool.arucas");`

### `writeFile(path, string)`

- This will write a string to a file
- Parameters - String, String - the path of the file, the string that you want to write
- Throws: `"There was an error writing the file: ..."`

### `sin(value)`

- This is the sine function
- Parameter - Number - any number (in radians)
- Returns Number: `5`
- Example: `pi = 3.1415926; length = sin(pi/2);` 

### `cos(value)`

- This is the cosine function
- Parameter - Number - any number (in radians)
- Returns Number: `5`
- Example: `pi = 3.1415926; length = cos(pi/2);` 

### `tan(value)`

- This is the tangent function, or (sinθ/cosθ)
- Parameter - Number - any number (in radians)
- Returns Number: `5`
- Example: `pi = 3.1415926; length = tan(pi/2);` 

### `arcsin(value)`

- This is the inverse sine function
- Parameter - Number - any number (in radians)
- Returns Number: `1.570796`
- Example: `angle = arcsin(4/5);` 

### `arccos(value)`

- This is the inverse cosine function
- Parameter - Number - any number (in radians)
- Returns Number: `1.570796`
- Example: `angle = arccos(4/5);` 

### `arctan(value)`

- This is the inverse tangent function
- Parameter - Number - any number (in radians)
- Returns Number: `1.570796`
- Example: `angle = arctan(4/5);` 

### `cosec(value)`

- This is (1/sinθ)
- Parameter - Number - any number (in radians)
- Returns Number: `5`
- Example: `pi = 3.1415926; angle = cosec(pi/2);` 

### `sec(value)`

- This is (1/cosθ)
- Parameter - Number - any number (in radians)
- Returns Number: `5`
- Example: `pi = 3.1415926; angle = sec(pi/2);` 

### `cot(value)`

- This is (cosθ/sinθ)
- Parameter - Number - any number (in radians)
- Returns Number: `5`
- Example: `pi = 3.1415926; angle = cot(pi/2);` 

## Member Functions

Member functions are functions that you call off of other values, for example: `"this is a string".uppercase();`

### Global Member Functions:

These are member functions that apply to all values

### `instanceOf(valueType)`

- This allows you to check if a value is an instance of a ValueType
- Parameter - String - name of a value
- Returns Boolean: `false`
- Example: `str = "string"; if (str.instanceOf("String")) { print("This is a string!"); }`

### `copy()`

- This allows you to copy a value
- Returns - Any value - the value that you want to copy
- Example: `list = [1, 2]; newList = list.copy();`

### `toString()`

- This converts the current value into a string
- Returns - String - the string representation of that value
- Examples: `numberString = 9.toString();`, `listString = [1, 2, 3].toString();`

### String Member Functions

### Number Member Functions

### List Member Functions

### Map Member Functions


### `replaceAll(string, regex, replacement)`

- Returns a string that has had a regex been replaced
- Parameters - String, String, String - the string you want to modify, the regex, the replacement
- Example: `randomString = "this/is/random"; randomString = replaceAll(randomString, "/", " ");`

### `uppercase(string)`

- Returns the string but uppercase
- Parameter - String - the string that you want to be converted
- Example: `randomString = "this is random"; randomString = uppercase(randomString);`

### `lowercase(string)`

- Returns the string but lowercase
- Parameter - String - the string that you want to be converted
- Example: `randomString = "THiS iS rANdOm"; randomString = lowercase(randomString);`


### `stringToList(string)`

- Returns a list of characters from the string
- Parameter - String - any string
- Returns List: `["s", "t", "r", "i", "n", "g", " ", "T", "o", " ", "L", "i", "s", "t"]`
- Example: `stringToList("stringToList");`

### `stringOf(value)`

- Returns string of whatever value input
- Parameter - Value - any value that you want a string of
- Returns String: `"9008"`
- Example: `stringOf(9008);`

### `numberOf(string)`

- Returns number of a string
- Parameter -  String - a number that is in string form
- Returns Number: `8892`
- Example: `numberOf("8892");`

### `isNumber(value)`

- This returns a boolean based on whether value is a number

- Returns Boolean: `false`
- Example: `isNumber("this is not a number");`

### `isString(value)`

- This returns a boolean based on whether value is a string
- Parameter - Value - any value 
- Returns Boolean: `true`
- Example: `isString("this is a string");`

### `isBoolean(value)`

- This returns a boolean based on whether value is a boolean
- Parameter - Value - any value 
- Returns Boolean: `false`
- Example: `isBoolean(80);`

### `isFunction(value)`

- This returns a boolean based on whether value is a function
- Parameter - Value - any value 
- Returns Boolean: `false`
- Example: `isFunction(false);`

### `isList(value)`

- This returns a boolean based on whether value is a list
- Parameter - Value - any value 
- Returns Boolean: `false`
- Example: `isList(null);`

### `getIndex(list, index)`

- This is a list variable specific function, it returns the value at index of a list, index starts at 0
- Parameters - List, Number- the list you want the index of, the index you want
- Returns Value: `"foo"`
- Throws `"Parameter 2 is out of bounds"`
- Example: `var stringList = ["foo", "bar", "baz"]; getIndex(stringList, 0);`

### `removeIndex(list, index)`

- This is a list variable specific function, it removes a value from a list at index
- Parameters - List, Number- the list you want to remove the index of, the index you want to remove
- Returns Value: `"foo"`
- Throws `"Parameter 2 is out of bounds"`
- Example: `var stringList = ["foo", "bar", "baz"]; removeIndex(stringList, 0);`

### `append(list, value)`

- This is a list variable specific function, it allows you to add a value to a list
- Parameters - List, Value - the list you want to append to, the value you want to append
- Example: `var list = []; append(list, 3.14159);`

### `concat(list, otherList)`

- This is a list variable specific function, it allows you to concatenate two lists
- Parameters - List, List - a list you want to concatenate, another list you want to concatenate
- Returns List: `["foo", "bar", "baz"]`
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
