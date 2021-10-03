# Welcome to the Arucas wiki!

### What is Arucas? 

Arucas is an interpreted language using Java as it's host language. 

The reference code can be found [here](https://github.com/davidcallanan/py-myopl-code). This is what I based this language off of, however I changed
much of the syntax and logic to work with Java and optimised a lot of the code.

The main purpose of this language was for my Minecraft mod which can be found [here](https://github.com/senseiwells/EssentialClient).

The syntax is very similar to Java, [here](https://cdn.discordapp.com/attachments/559400132710236160/894015460360749056/arucas.xml)
is a link to syntax highlighting for NotePad++ 

##

### What is in Arucas?

#### Keywords:

`var` - This is used for initialising variables

`const` - This is used for initialising a constant

`fun` - This is used for defining a function

`and` or `&&` - This is the logical `AND`

`or` or `||` - This is the logical `OR`

`not` or `!` - This is the logical `NOT`

`if` - This is used to evaluate a conditional statement

`else` - This is used to further evaluate a conditional statement

`then` or `->` - This is used for using `if`'s and `else`'s on one line 

`while` - This is used to loop while evaluating a conditional statement

`return` - This is used to return a value in a function

`continue` - This is used to return to the top of the loop in a `while` statement

`break` - This is used to break out of a loop

`start` or `{` - This is used after a `fun` identifier, `if` conditional statement, or `else`'s

`end` or `}` - This is used to end a `fun` block, `if` block, or `else` block

#### Functions:

`run(path)` - Used to run a `.arucas` files in the terminal 

`stop()` - Used to stop the interpreter

`debug(boolean)` - Used to enable/disable debug mode

`print(text)` - Used to print to the terminal

`sleep(milliseconds)` - Used to pause the program

`schedule(milliseconds, function)` - Used to schedule a function (This function cannot have parameters)

`random(bound)` - Used to get a random number between 0 and bound

`getTime()` - Used to get current time

`isNumber(value)` - Used to evaluate whether a value is a number value

`isString(value)` - Used to evaluate whether a value is a string value

`isBoolean(value)` - Used to evaluate whether a value is a boolean value

`isFunction(value)` - Used to evaluate whether a value is a function value

`isList(value)` - Used to evaluate whether a value is a list value

#### List functions:

`getIndex(list, index)` - Used to get a value from an index of a list

`removeIndex(list, index)` - Used to remove a value from an index of a list

`append(list, value)` - Used to add a value to a list

`concat(list, list)` - Used to concatenate 2 lists together

`len(list)` - Used to get the length of a list

#### Operators

`+` - Adds 2 numbers together, or concatenates 2 strings

`-` - Subtracts 1 number from another

`*` - Multiplies 2 numbers together

`/` - Divides ` number from another

`^` - Exponent of one number to another

`//` - Used to comment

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
