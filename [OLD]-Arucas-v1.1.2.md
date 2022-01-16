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
  - `fun() { print("this is a lambda"); }`

### `return`

- This is used for returning values in functions
- Example: `fun example() { return "foo bar"; }`

### `if`

- This is used to evaluate a conditional statement
- Examples: `if (true) print("bar");`

### `else`

- This is used to further evaluate a conditional statement following an `if`, can also be used in conjuction with `if`
  for an `else if` statement
- Examples: 
```kt
if (false) { 
    print("foo"); 
} 
else if (false) { 
    print("bar"); 
} 
else { 
    print("baz"); 
}
```

### `while`

- This is used to loop while evaluating a conditional statement
- Example: 
```kt
while (true) { 
    print("This infinite loop with crash"); 
}
```

### `foreach`

- This is used to iterate the values in a list
- Example: 
```kt
list = [1, 2, 3, 4]; 
number = 0; 
foreach (listValue : list) { 
    number = number + listValue; 
}
```

### `continue`

- This keyword is used to return to the top of the loop
- Example: `continue;`

### `break`

- This is used to break out of a loop, or a switch statement
- Example: `break;`

### `{`

- This is used to create a scope block that can contain multiple lines, you can also have empty scopes.
- Anything defined inside a scope can only be accessed within the scope, unless for example a variable is defined outside of the scope and you assign it inside the scope it will assign to the variable outside the scope.
- Example: 
```kt
fun example() { 
    print("foo"); print("bar"); print("baz"); 
}
```

### `}`

- This is used after the ending of your code block to close it off
- Example: 
```kt
fun example() { 
    print("foo"); print("bar"); print("baz"); 
}
```

### `try`

- This is used for a try block which is accompanied with a `catch` keyword, used in case the block may throw an error
- Example: 
```kt
try { 
    null(); 
} 
catch (error) { 
    print("You can't call null! It's not a function"); 
}
```

### `catch`

- This must be used with `try` at the end of the block. It has a parameter that will contain the error message, this will only catch `RuntimeError`s
- Example: 
```kt
try { 
    null(); 
} 
catch (error) { 
    print(error); 
}
```

### `switch`

- This allows you to make switch statements which matches values, only Strings and Numbers can be matched
- Example:
```kt
switch (1) {
    case 1 -> { }
}
```

### `case`

- This is used inside of a switch statement to match values, can match multiple values
- Example:
```kt
switch (1) {
    case 1, 2, 3 -> {
        print("One, Two, or Three!");
    }
    case 4 -> {
        print("Four!");
    }
    case 10 -> {
        print("Ten!");
    }
}
```

### `default`

- This is used inside of a switch statement to define a default branch, this will get run if it doesn't get matched with other values
- Example:
```kt
switch ("foo") {
    case "bar" -> {
        // Do something
    }
    case "baz" -> {
        // Do something else
    }
    default -> {
        print("Did not match");
    }
}
```

## Basic Functions:

These are the functions that Arucas Supports:

Anything inside brackets are parameters and these values are used in the function to perform an action

All functions can Throw an error if you input the incorrect Value type

### `run(filePath)`

- This is used to run a `.acuras` file, you can use one script to run other scripts
- Parameter - String: as a file path 
- Example: `run("E:/foo/bar.acuras");`

### `runFromString(string)`

- This allows you execute code directly from a string
- Parameter - String: the code you would like to execute
- Example: `runFromString("pi = 3.14; print(pi)");`

### `stop()`

- This is used to stop a program
- Example: `stop();`

### `sleep(milliseconds)`

- This pauses your program for set amount of ms
- Parameter - Number: any number that you want to sleep for in ms
- Example: `sleep(1000);`

### `print(value)`

- This is used to print a string value to console
- Parameter - Value: any value that you want to print
- Examples: `print("Hello World");`, `print(90);`

### `input(prompt)`

- This is used to take an input from the user in the console
- Parameter - String: the prompt you want to send the user for their input
- Returns - String: the input of the user
	- Examples - `"pizza"`, `"sleep"`
- Example: `input("What's your name? ");`

### `debug(boolean)`

- This is used to enable debug mode, which just prints all returns to console
- Parameter - Boolean: whether you want it on or of
- Example: `debug(true);`

### `suppressDeprecated(boolean)`

- This is used to suppress deprecation warning printing
- Parameter - Boolean: whether you want it on or of
- Example: `suppressDeprecated(true);`

### `random(bound)`

- This gets a pseudo random integer between 0 and the bound
- Parameter - Number: the maximum bound you want (exclusive)
- Returns - Number: a random number
	- Example - `5`
- Example: `random(10);`

### `getTime()`

- This gets the current time as a string
- Returns - Number: the current time
	- Example - `00:18:00`
- Example: `getTime();`

### `getDirectory()`

- This will get the current directory that the program is running in
- Returns - String: the path of the directory
	- Example - `"C:/Java/Arucas"`
- Example: `getDirectory();`

### `len(value)`

- Returns the length of a value passed in, works with strings and lists
- Parameter - String/List/Map: any string or list or map
- Returns - Number: the length of the value
	- Example - `34`
- Example: `len("What is the length of this string?");`

### `runThreaded(function, parameters)`

- This will run a function on a separate thread
- Parameters - Function, List: any function or lambda, a list of parameters (empty list if no parameters)
- Returns - Number: the thread id, this can be used to stop the thread
- Examples: `runThreaded(fun() { print("cool"); }, []);`, `runThreaded(fun(thing) { print(thing); }, ["cool"]);`

### `stopThread(threadId)`

- This will interupt a thread 
- Parameter - Number: the thread id of the thread you want to stop
- Throws: `"No thread with id ..."` or `"Thread is not alive"`
- Example:
```
threadId = runThreaded(fun() {
    while (true) {
        print("RUNNING");
        sleep(50);
    }
}, []);
sleep(100);
stopThread(threadId);
```

### `callFunctionWithList(function, parameters)`

- This allows you to call a function with a list of values as arguments, similar to `runThreaded` but not on a separate thread
- Parameters - Function, List: any function or lambda, a list of parameters (empty list if no parameters)
- Examples: `callFunctionWithList(print, ["cool"]);`

### `readFile(path)`

- This will read the contents of a file
- Parameter - String: the path of the file
- Returns - String: the contents of the file as a string
	- Example - `"Hi, this was written in a file!"`
- Throws: `"There was an error reading the file: ..."`
- Example: `readFile(getDirectory() + "/cool.arucas");`

### `writeFile(path, string)`

- This will write a string to a file
- Parameters - String, String: the path of the file, the string that you want to write
- Throws: `"There was an error writing the file: ..."`
- Example: `writeFile(getDirectory() + "/cool.arucas", "print('cool');");`

### `createDirectory(path)`

- This will create directories to the specified path
- Parameters - String: the path of the directories
- Returns - Boolean: whether the creation was successful
	- Example - `true`, `false`
- Example: `createDirectory("D:/new/directory");`

### `doesFileExist(path)`

- This will check whether a file exists in a path
- Parameters - String: the path of the file
- Returns - Boolean: whether the file exists
	- Example - `true`, `false`
- Example: `doesFileExist("D:/cool/doesNotExist");`

### `getFileList(path)`

- This will return a list of file names in a path
- Parameters - String: the path of the directory
- Returns - List: list of file names
	- Example: `["clientscript.arucas", "foo.arucas"]`
- Throws: `"Could not find any files"`
- Example: `fileList = getFileList("D:/cool/readDirectory");`

### `sin(value)`

- This is the sine function
- Parameter - Number: any number (in radians)
- Returns - Number: the sine function of value
	- Example - `5`
- Example: `pi = 3.1415926; length = sin(pi/2);` 

### `cos(value)`

- This is the cosine function
- Parameter - Number: any number (in radians)
- Returns - Number: the cosine function of value
	- Example - `5`
- Example: `pi = 3.1415926; length = cos(pi/2);` 

### `tan(value)`

- This is the tangent function, or (sinθ/cosθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the tangent function of value
	- Example - `5`
- Example: `pi = 3.1415926; length = tan(pi/2);` 

### `arcsin(value)`

- This is the inverse sine function
- Parameter - Number: any number (in radians)
- Returns - Number: the arcsine function of value
	- Example - `1.570796`
- Example: `angle = arcsin(4/5);` 

### `arccos(value)`

- This is the inverse cosine function
- Parameter - Number: any number (in radians)
- Returns - Number: the arccosine function of value
	- Example - `1.570796`
- Example: `angle = arccos(4/5);` 

### `arctan(value)`

- This is the inverse tangent function
- Parameter - Number: any number (in radians)
- Returns - Number: the arctangent function of value
	- Example - `1.570796`
- Example: `angle = arctan(4/5);` 

### `cosec(value)`

- This is (1/sinθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the cosec function of value
	- Example - `5`
- Example: `pi = 3.1415926; angle = cosec(pi/2);` 

### `sec(value)`

- This is (1/cosθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the sec function of value
	- Example - `5`
- Example: `pi = 3.1415926; angle = sec(pi/2);` 

### `cot(value)`

- This is (cosθ/sinθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the cot function of value
	- Example - `5`
- Example: `pi = 3.1415926; angle = cot(pi/2);` 

## Member Functions

Member functions are functions that you call off of other values, for example: `"this is a string".uppercase();`

### Global Member Functions:

These are member functions that apply to all values

### `Value.instanceOf(valueType)`

- This allows you to check if a value is an instance of a ValueType
- Parameter - String: name of a value
- Returns - Boolean: whether the value is an instance of valueType
	- Examples - `true`, `false`
- Example: `str = "string"; if (str.instanceOf("String")) { print("This is a string!"); }`

### `Value.copy()`

- This allows you to copy a value
- Returns - Value: the value you called copy from
	- Examples - `"foo"`, `false`, `[]`
- Example: `list = [1, 2]; newList = list.copy();`

### `Value.toString()`

- This converts the current value into a string
- Returns - String: the string representation of the value
	- Example - `"false"`
- Examples: `numberString = 9.toString();`, `listString = [1, 2, 3].toString();`

### `Value.getValueType()`

- This gets the value type
- Returns - String: the value type of the value
	- Examples - `"String"`, `"Number"`
- Example: `[].getValueType();`, `"foo".getValueType();`

### String Member Functions

These are members that only apply to String values

### `String.toList()`

- This converts a string to a list of single character strings
- Returns - List: the character list of the string
	- Example -`["h", "e", "l", "l", "o", " ", "w", "o", "r", "l", "d"]`
- Example: `"hello world".toList()`

### `String.replaceAll(regex, replacement)`

- String that has had a regex been replaced
- Parameters - String, String: the string you want to modify, the regex, the replacement
- Returns - String: the string but with a regex replaced
	- Example - `"this is random"`
- Example: `randomString = "this/is/random"; randomString = randomString.replaceAll("/", " ");`

### `String.uppercase()`

- This will make the string uppercase
- Returns - String: the uppercase string
	- Example - `"HELLO WORLD"`
- Example: `randomString = "this is random"; randomString = randomString.uppercase();`

### `String.lowercase()`

- This will make the string lowercase
- Returns - String: the lowercase string
	- Example - `"hello world"`
- Example: `randomString = "THiS iS rANdOm"; randomString = randomString.lowercase();`

### `String.toNumber()`

- This will try to convert a string to a number
- Returns - Number: the number representation of a string
	- Example - `1000`
- Throws: `"Cannot parse ... as a NumberValue"`
- Example: `randomString = "1000"; randomNumber = randomString.toNumber();`

### `String.formatted(listOfValues)`

- This will format a string with the values you input, use `"%s"` in your string and any values will replace `"%s"` in order given in the list
- Parameter - List: the list of values you want to insert
- Returns - String: a formatted string
	- Example - `"Hi James! Have a good day!"`
- Throws: `"You are missing values to be formatted!"`
- Example: `"Hi %s! Have a %s day!".formatted(["James", "good"]);`

### `String.containsString(otherString)` or `String.contains(otherString)`

- This will check whether the string contains another string within it
- Parameter - String: another string
- Returns - Boolean: whether the string contained the other string
- Example: `"coolwords".containsString("words");`

### Number Member Functions

These are members that only apply to numbers

### `Number.round()`

- This will round the number to the nearest integer
- Returns - Number: a rounded number
	- Example - `10`
- Examples: `9.99.round();`, `number = 8.77; number = number.round();`

### `Number.ceil()`

- This will always round the number up
- Returns - Number: the number rounded down
	- Example - `10`
- Examples: `9.1.ceil();`, `number = 8.1; number = number.ceil();` 

### `Number.floor()`

- This will always round the number down
- Returns - Number: the number rounded up
	- Example - `10`
- Examples: `10.9.floor();`, `number = 8.77; number = number.floor();` 

### `Number.modulus(otherNumber)`

- This will divide the number calling the method with the number passed as a paramter and return the remainder
- Returns - Number: the modulus of both numbers
	- Example - `1`
- Examples: `10.modulus(3);`, `number = 10; number = number.modulus(3);`

### `Number.absolute()`

- This will convert the number to it's absolute value.
- Returns - Number: the absolute value of the number
	- Example: `10`
- Example: `(-10).absolute();`

### `Number.toRadians()`

- This will take the number and convert it to radians (assuming your value was in degrees)
- Returns - Number: the number converted to radians
	- Example - `3.145926`
- Example: `180.toRadians();`

### `Number.toDegrees()`

- This will take the number and convert it to degrees (assuming your value was in radians)
- Returns - Number: the number converted to degrees
	- Example - `180`
- Example: `3.145926.toRandians();`

### `Number.isNan()`

- This will evaluate whether the number is not a number
- Returns - Boolean: whether the number is not a number
	- Examples - `true`, `false`
- Example: `arccos(2).isNan();`

### `Number.isInfinite()`

- This will evaluate whether the number is infinite
- Returns - Boolean: whether the number is infinite
	- Examples - `true`, `false`
- Example: `(10/0).isInfinite();`

### List Member Functions

These are members that only apply to lists

### `List.getIndex(index)` or `List.get(index)`

- This will get the value of an index in a list, indexes start at 0
- Parameter - Number: the index you want to get
- Returns - Value: the value at the index
	- Examples - `100`, `"this could be anything!"`, `["another list"]`
- Throws: `"Index is out of bounds"`
- Example: `["very cool list"].getIndex(0);`

### `List.removeIndex(index)` or `List.remove(index)`

- This will remove the value of an index in a list, it will return the value you removed
- Parameter - Number: the index you want to remove
- Returns - Value: the value at the index
	- Examples - `100`, `"this could be anything!"`, `["another list"]`
- Throws: `"Index is out of bounds"`
- Example: `["very cool list"].removeIndex(0);`

### `List.append(value)`

- This will append a Value to the end of the list
- Parameter - Value: any value you want to add to the list
- Returns - List: the modified list
	- Example - `["foo", "bar"]`
- Example: `[].append("first!").append("second!");`

### `List.concat(otherList)`

- This will concatenate two lists together
- Parameter - List: the other list you want to concatenate with
- Returns - List: the modified list
	- Example - `["foo", "bar"]`
- Example: `[].concat(["first", "second"]).concat(["third"]);` 

### `List.contains(value)`

- This allows you to check wether a list contains a certain value
- Parameter - Value - any value you want to check
- Returns - Boolean: whether the list contains value
	- Examples - `true`, `false`
- Example: `["sensei"].contains("sensei");`

### `List.containsAll(otherList)`

- This will check whether a list contains all of the values in another list
- Parameter - ListValue: Exmamples - `[1, 2]`, `["foo", "bar"]`
- Returns - Boolean: whether the list contains all of the values in otherList
	- Examples: `true`, `false`
- Example: `["foo", "bar", "baz"].containsAll(["foo", "baz"]);`

### `List.isEmpty()`

- This will check whether the list is empty of not
- Returns - Boolean: whether the list is empty
	- Examples: `true`, `false`
- Example: `[].isEmpty();`

### Map Member Functions

These are members that only apply to maps

### `Map.get(key)`

- This will get the value for a key, cannot be `null`
- Parameter - Value: any value that you want to get the value for
- Returns - Value: the value of the key
	- Examples - `"foo"`, `false`, `[]`
- Throws: `"Cannot get null from a map"`
- Example: `{1 : "one"}.get(1);`


### `Map.getKeys()`

- This will return all the keys that are in the map
- Returns - List: a list of all the keys
	- Example - `[1, 2, 3, 4]`
- Example: `{1 : "one", 2 : "two", 3 : "three", 4 : "four"}.getKeys();`

### `Map.getValues()`

-  This will return all the values that are in the map
- Returns - List: a list of all the values
	- Example - `["one", "two", "three", "four"]`
- Example: `{1 : "one", 2 : "two", 3 : "three", 4 : "four"}.getValues();`

### `Map.put(key, value)`

- This will put a key and value into the map, cannot be null, will return the value that you put in
- Parameters - Value, Value: first parameter being the key, second being any value
- Returns - Value: the value that you inputted
	- Examples - `"foo"`, `true`, `[]`
- Throws: `"Cannot put null into a map"`
- Example: `map = {}; map.put(1, "one");`


### `Map.putIfAbsent(key, value)`

- This will put a key and value into the map, only if the key doesn't exist in the map already, cannot be null, will return the value that you put in
- Parameters - Value, Value: first parameter being the key, second being any value
- Returns - Value: the value that you inputted
	- Examples - `"foo"`, `true`, `[]`
- Throws: `"Cannot put null into a map"`
- Example: `map = {1, "one"}; map.putIfAbsent(1, "two");`

### `Map.putAll(anotherMap)`

- This allows you to put all keys and values of a map into another map 
- Parameter - Map: the map you want to merge
- Example: `map = {1 : "one"}; map.putAll({2 : "two", 3 : "three"});`


### `Map.remove(key)`

- This allows you to remove a key and value from a map
- Parameter - Value: the key value that you want to remove from the map
- Returns - Value: the value that you removed
	- Examples - `"foo"`, `false`, `[]`
- Throws: `"Cannot remove null from a map"`
- Example: `map = {1 : "one"}; map.remove(1);`


### `Map.clear()`

- This will empty the map of all it's keys and values
- Example: `map = {1 : "one", 2 : "two"}; map.clear();`

### `Map.isEmpty()`

- This will return whether the map is empty
- Example: `{ }.isEmpty();`


##

### Example code

Running a file from command line:

```kt
run("directory/filename.arucas");
```

Loops 100 times printing numbers from 1 to 100:

```kt
i = 0;

while (i < 100) {
    i = i + 1;
    print(i);
}
```

Program that prints "Hello World" every second infinitely:

```kt
while (true) {
    sleep(1000);
    print("Hello World");
}
```

Iterating through a list using `foreach`:

```kt
list = ["value1", "value2", "value3", "value4", "value5"];

foreach (listVal : list) {
    print(listVal);
}
```

Basic function that takes a list and filters it for Strings:

```kt
list = [true, "foo", 9, false, null, "bar"];
stringList = [];

foreach (listVal : list) {
    if (listVal.instanceOf("String")) {
	stringList.append(listVal);
    }
}

print(stringList);
```

Simple program that takes an input from a user and prints it back out:

```kt
name = input("What is your name? ");

print("Hi %s have a good day!".formatted(name));
```

Taking input from a user and storing it in a file:

```kt
personMap = { };  
  
while (true) {  
    name = input("What is your name?");  
    age = null;  
    while (true) {  
        age = input("How old are you?");  
        try {  
            age = age.toNumber();  
            if (age > 100 or age < 5)   
                throwRuntimeError("");  
        }  
        catch (e) {
	    print("That is an invalid age!");
	    continue;
        }
        break;  
    }  
    personMap.put(name, age);  
    exit = input("Would you like to exit? (y/n)");  
    if (exit == "y")
        break;  
}  
  
personMapString = personMap.toString().replaceAll("\\{", "").replaceAll("\\}", "").replaceAll(", ", "\n");  
writeFile(getDirectory() + "/directory/personMap.txt", personMapString);  
  
print("Saved map to file");
```

Passing lambdas as parameters:

```kt
fun runWithDelay(seconds, function) {
    milliseconds = seconds * 1000;
    sleep(milliseconds);
    function();
}

print("program started");

runWithDelay(5, fun() {
    print("lambda");
});

print("program finished");
```

Creating a schedule function:

```kt
/**
 * So here we are just making a function with parameters milliseconds (Number) and function (Function)
 * We then call the function `runThreaded` which will run our code on a separate thread
 * `runThreaded` takes in a Function and a List (this is used to pass in parameters)
 * So we just create a lambda with the parameters ms and func, and inside the lambda we tell it to
 * sleep for ms and then call the func, we also have a list which allows us to pass in the parameters
 * for ms and func. 
 */

fun schedule(milliseconds, function) {  
    runThreaded(fun(ms, func) {   
        sleep(ms);   
        func();   
    }, [milliseconds, function]);  
}

/*
 Now we can test to see if it works
 */

schedule(1000, fun() {  
    print("This will print second!");  
});  
  
print("This will print first!");
```

Here's an example of a Util file:

```kt
/**  
 * Here are some utils for lists  
 */  
  
fun throwIfNot(value, type) {  
    if (!value.instanceOf(type)) {  
        throwRuntimeError("required %s found %s".formatted(type, value.getValueType()));  
    }  
}  
  
return {  
    // This returns a value at a random index in the list  
    "random" : fun(list) {  
        throwIfNot(list, "List");  
        if (list.isEmpty()) {  
            return null;  
        }  
        index = random(len(list));  
        return list.getIndex(index);  
    },  
    // This returns a shuffled list  
    "shuffle" : fun(list) {  
        throwIfNot(list, "List");  
        newList = [];  
        foreach (value : list) {  
            newList.insert(value, random(len(newList) + 1));  
        }  
        return newList;  
    },  
    // This returns a remapped list  
    "remap" : fun(list, function) {  
        throwIfNot(list, "List");  
        throwIfNot(function, "Function");  
        newList = [];  
        foreach (value : list) {  
            newList.append(function(value));  
        }  
        return newList;  
    },  
    // This returns a filtered list  
    "filter" : fun(list, function) {  
        throwIfNot(list, "List");  
        throwIfNot(function, "Function");  
        newList = [];  
        foreach (value : list) {  
            boolean = function(value);  
            if (!boolean.instanceOf("Boolean")) {  
                throwRuntimeError("Function should return boolean");  
            }  
            if (boolean) {  
                newList.append(value);  
            }  
        }  
        return newList;  
    },  
    // This returns a list with only unique values  
    "unique" : fun(list) {  
        throwIfNot(list, "List");  
        newList = [];  
        foreach (value : list) {  
            if (!newList.contains(value)) {  
                newList.append(value);  
            }  
        }  
        return newList;  
    },  
    // This returns a list with values that are in both lists  
    "similarities" : fun(list, otherList) {  
        throwIfNot(list, "List");  
        throwIfNot(otherList, "List");  
        newList = [];  
        foreach (value : list) {  
            if (otherList.contains(value) && !newList.contains(value)) {  
                newList.append(value);  
            }  
        }  
        return newList;  
    },  
    // This return the first index of a value  
    "index" : fun(list, value) {  
        throwIfNot(list, "List");  
        i = 0;  
        while (i < len(list)) {  
            if (list.getIndex(i) == value) {  
                return i;  
            }  
            i++;  
        }  
        return -1;  
    },  
    // This returns all of the indexes for a value  
    "indexes" : fun(list, value) {  
        throwIfNot(list, "List");  
        i = 0;  
        indexes = [];  
        while (i < len(list)) {  
            if (list.getIndex(i) == value) {  
                indexes.append(i);  
            }  
            i++;  
        }  
        return indexes;  
    }  
};
```

^ This will basically just always return a map of functions when it is run so to be able to use these functions from a different file we can do this:
```kt
// You would change this directory to where ever you have your Util file
listUtils = run(getDirectory() + "/src/test/resources/code/ListUtils.arucas");

shuffle = listUtils.get("shuffle");
list = [1, 2, 3, 4, 5, 6, 7, 8];

print(shuffle(list));
```