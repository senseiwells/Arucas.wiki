# Built-in Classes

These are classes that come with Arucas by default. You are able to use any of these values and functions!

# Value classes

This class cannot be constructed, it is the base for all other classes, every other value has these functions

## Member Functions

### `<Value>.instanceOf(valueType)`

-   This allows you to check if a value is an instance of a class
-   Parameter - String: name of a value
-   Returns - Boolean: whether the value is an instance of valueType
    -   Examples -  `true`,  `false`
-   Example:  
```kt
str = "string"; 
if (str.instanceOf("String")) { 
    print("This is a string!"); 
}
```

### `<Value>.getValueType()`

-   This gets the value type
-   Returns - String: the value type of the value
    -   Examples -  `"String"`,  `"Number"`
-   Example:  `[].getValueType();`,  `"foo".getValueType();`


### `<Value>.copy()`

-   This allows you to copy a value, this depends on the value you are copying from, some values cannot be copied so this will just return the original value
-   Returns - Value: the value you called copy from
    -   Examples -  `"foo"`,  `false`,  `[]`
-   Example:  `list = [1, 2]; newList = list.copy();`

### `<Value>.toString()`

-   This converts the current value into a string
-   Returns - String: the string representation of the value
    -   Example -  `"false"`
-   Examples:  `numberString = 9.toString();`,  `listString = [1, 2, 3].toString();`

### `<Value>.hashCode()`

- This returns the hashcode of the value, this is used inside maps to quickly identify matches
- Returns - Number: the hashcode
- Example: `"example".hashCode();`

### `<Value>.equals(other)`

- This returns whether a value is equal to another value. This equals is different to `==`, it is used inside lists and maps to determine if a value is inside. Generally you are safer using this then `==`
- Parameter - Value: another value you are comparing to
- Returns - Boolean: whether the two values are equal
- Example: `"foo".equals("bar");`

# String class

This class cannot be constructed, instead you use string literals to represent strings. Strings are immutable.

## Member Functions

### `<String>.toList()`

- This converts a string to a list of single character strings
- Returns - List: the character list of the string
	- Example -`["h", "e", "l", "l", "o", " ", "w", "o", "r", "l", "d"]`
- Example: `"hello world".toList()`

### `<String>.replaceAll(regex, replacement)`

- This allows you to remove parts of a string using regex
- Parameters - String, String: the string you want to modify, the regex, the replacement
- Returns - String: the string but with a regex replaced
	- Example - `"this is random"`
- Example: `randomString = "this/is/random"; randomString = randomString.replaceAll("/", " ");`

### `<String>.uppercase()`

- This will make the string uppercase
- Returns - String: the uppercase string
	- Example - `"HELLO WORLD"`
- Example: `randomString = "this is random"; randomString = randomString.uppercase();`

### `<String>.lowercase()`

- This will make the string lowercase
- Returns - String: the lowercase string
	- Example - `"hello world"`
- Example: `randomString = "THiS iS rANdOm"; randomString = randomString.lowercase();`

### `<String>.toNumber()`

- This will try to convert a string to a number
- Returns - Number: the number representation of a string
	- Example - `1000`
- Throws: `"Cannot parse ... as a NumberValue"`
- Example: `randomString = "1000"; randomNumber = randomString.toNumber();`

### `<String>.formatted(listOfValues)`

- This will format a string with the values you input, use `"%s"` in your string and any values will replace `"%s"` in order given in the list
- Parameter - List: the list of values you want to insert
- Returns - String: a formatted string
	- Example - `"Hi James! Have a good day!"`
- Throws: `"You are missing values to be formatted!"`
- Example: `"Hi %s! Have a %s day!".formatted(["James", "good"]);`

### `<String>.contains(otherString)`

- This will check whether the string contains another string within it
- Parameter - String: another string
- Returns - Boolean: whether the string contained the other string
- Example: `"coolwords".containsString("words");`

### `<String>.strip()`

- This removes all extra whitespaces from the string
- Returns - String: the stripped down string
	- Example: `"foo bar"`
- Example: `"foo     bar".strip();`

### `<String>.capitalise()`

- This makes the first character of the string capital
- Returns - String: the capitalised string 
	- Example: `"Foo"`
- Example: `"foo".capitalise();`

### `<String>.split(delimiter)`

- This lets you split a string into multiple strings in a list
- Parameter - String: the delimiter you want to use
- Returns - List: the list of string
	- Example: `["foo", "bar", "baz"]`
- Example: `"foo:bar:baz".split(":");`

### `<String>.subString(fromIndex, toIndex)`

- This lets you get a sub string of a string
- Parameters - Number, Number: the index of the start of the sub string, the index of the end of the substring
- Returns - String: the sub string
- Throws: `"Index out of bounds"`
- Example: `str = "foo bar"; str.subString(3, len(str));`

# Number class

This class cannot be constructed, it has a literal representation, just numbers. There are many other Number functions in the [Math class](#math-class)

## Member Functions

### `<Number>.round()`

- This will round the number to the nearest integer
- Returns - Number: a rounded number
	- Example - `10`
- Examples: `9.99.round();`, `number = 8.77; number = number.round();`

### `<Number>.ceil()`

- This will always round the number up
- Returns - Number: the number rounded down
	- Example - `10`
- Examples: `9.1.ceil();`, `number = 8.1; number = number.ceil();` 

### `<Number>.floor()`

- This will always round the number down
- Returns - Number: the number rounded up
	- Example - `10`
- Examples: `10.9.floor();`, `number = 8.77; number = number.floor();` 

### `<Number>.isNan()`

- This will evaluate whether the number is not a number
- Returns - Boolean: whether the number is not a number
	- Examples - `true`, `false`
- Example: `arccos(2).isNan();`

### `<Number>.isInfinite()`

- This will evaluate whether the number is infinite
- Returns - Boolean: whether the number is infinite
	- Examples - `true`, `false`
- Example: `(10/0).isInfinite();`

# Boolean class

This class cannot be constructed, booleans have a literal representation, just `true` or `false`. Booleans have no members, but are able to function with many operators.

# Null class

This class cannot be constructed, null has a literal representation, just `null`. Null does not have any members.

# List class

This class cannot be constructed, it has a literal representation, just `[]`.

## Member Functions

### `<List>.get(index)`

- This will get the value of an index in a list, indexes start at 0
- Parameter - Number: the index you want to get
- Returns - Value: the value at the index
	- Examples - `100`, `"this could be anything!"`, `["another list"]`
- Throws: `"Index is out of bounds"`
- Example: `["very cool list"].getIndex(0);`

### `<List>.remove(index)`

- This will remove the value of an index in a list, it will return the value you removed
- Parameter - Number: the index you want to remove
- Returns - Value: the value at the index
	- Examples - `100`, `"this could be anything!"`, `["another list"]`
- Throws: `"Index is out of bounds"`
- Example: `["very cool list"].removeIndex(0);`

### `<List>.append(value)`

- This will append a Value to the end of the list
- Parameter - Value: any value you want to add to the list
- Returns - List: the modified list
	- Example - `["foo", "bar"]`
- Example: `[].append("first!").append("second!");`

### `<List>.insert(value, index)`

- This will insert a Value into an index in the list
- Parameters - Value, Number: the value you want to insert, the index you want to insert it to
- Returns - List: the modifier list
- Throws: `"Index is out of bounds"`
- Example: `["foo", "bar"].insert("baz", 1);`

### `<List>.concat(otherList)`

- This will concatenate two lists together
- Parameter - List: the other list you want to concatenate with
- Returns - List: the modified list
	- Example - `["foo", "bar"]`
- Example: `[].concat(["first", "second"]).concat(["third"]);` 

### `<List>.contains(value)`

- This allows you to check wether a list contains a certain value
- Parameter - Value - any value you want to check
- Returns - Boolean: whether the list contains value
	- Examples - `true`, `false`
- Example: `["sensei"].contains("sensei");`

### `<List>.containsAll(otherList)`

- This will check whether a list contains all of the values in another list
- Parameter - ListValue: Exmamples - `[1, 2]`, `["foo", "bar"]`
- Returns - Boolean: whether the list contains all of the values in otherList
	- Examples: `true`, `false`
- Example: `["foo", "bar", "baz"].containsAll(["foo", "baz"]);`

### `<List>.isEmpty()`

- This will check whether the list is empty of not
- Returns - Boolean: whether the list is empty
	- Examples: `true`, `false`
- Example: `[].isEmpty();`

### `<List>.clear()`

- This will clear the list of all it's values
- Example: `["foo"].clear();`

# Map class

This class cannot be constructed, it has a literal representation, just `{}`.

## Member Functions

### `<Map>.get(key)`

- This will get the value for a key, cannot be `null`
- Parameter - Value: any value that you want to get the value for
- Returns - Value: the value of the key
	- Examples - `"foo"`, `false`, `[]`
- Throws: `"Cannot get null from a map"`
- Example: `{1 : "one"}.get(1);`

### `<Map>.getKeys()`

- This will return all the keys that are in the map
- Returns - List: a list of all the keys
	- Example - `[1, 2, 3, 4]`
- Example: `{1 : "one", 2 : "two", 3 : "three", 4 : "four"}.getKeys();`

### `<Map>.getValues()`

-  This will return all the values that are in the map
- Returns - List: a list of all the values
	- Example - `["one", "two", "three", "four"]`
- Example: `{1 : "one", 2 : "two", 3 : "three", 4 : "four"}.getValues();`

### `<Map>.put(key, value)`

- This will put a key and value into the map, cannot be null, will return the value that you put in
- Parameters - Value, Value: first parameter being the key, second being any value
- Returns - Value: the value that you inputted
	- Examples - `"foo"`, `true`, `[]`
- Throws: `"Cannot put null into a map"`
- Example: `map = {}; map.put(1, "one");`

### `<Map>.putIfAbsent(key, value)`

- This will put a key and value into the map, only if the key doesn't exist in the map already, cannot be null, will return the value that you put in
- Parameters - Value, Value: first parameter being the key, second being any value
- Returns - Value: the value that you inputted
	- Examples - `"foo"`, `true`, `[]`
- Throws: `"Cannot put null into a map"`
- Example: `map = {1, "one"}; map.putIfAbsent(1, "two");`

### `<Map>.putAll(anotherMap)`

- This allows you to put all keys and values of a map into another map 
- Parameter - Map: the map you want to merge
- Example: `map = {1 : "one"}; map.putAll({2 : "two", 3 : "three"});`

### `<Map>.remove(key)`

- This allows you to remove a key and value from a map
- Parameter - Value: the key value that you want to remove from the map
- Returns - Value: the value that you removed
	- Examples - `"foo"`, `false`, `[]`
- Throws: `"Cannot remove null from a map"`
- Example: `map = {1 : "one"}; map.remove(1);`

### `<Map>.clear()`

- This will empty the map of all it's keys and values
- Example: `map = {1 : "one", 2 : "two"}; map.clear();`

### `<Map>.isEmpty()`

- This will return whether the map is empty
- Example: `{ }.isEmpty();`

# Thread class

This class cannot be constructed, and is used to manipulate threads

## Static Member Functions

### `Thread.getCurrentThread()`

- This gets the current thread that you are currently running on
- Returns - Thread: the thread you are currently on
- Throws: `"Thread is not safe to get"`
- Example: `Thread.getCurrentThread();`

### `Thread.runThreaded(function)`

- This allows you to run a function on a different thread, this will default to giving the name `"Unnamed Arucas Thread"` to the thread
- Parameter - Function: a function that you want to run
- Returns - Thread: the new thread that you just started
- Example:
```kt
branchThread = Thread.runThreaded(fun() {
    print("This is running on a different thread!");
});
```

### `Thread.runThreaded(name, function)`

- This allows you to run a function on a different thread
- Parameters - String, Function: the you want to give the thread, a functino you want to run
- Returns - Thread: the new thread that you just started
- Example:
```kt
fun threadFunction() {
    print("This is running on a different thread!"");
}

myThread = Thread.runThreaded("myThread", threadFunction);
```

## Member Functions

This will be used for all examples:
```kt
thread = Thread.runThreaded("dummy", fun() { });
```

### `<Thread>.isAlive()`

- This allows you to check if a thread is still alive (running)
- Returns - Boolean: whether the thread is alive
- Example: `thread.isAlive();`

### `<Thread>.getAge()`

- This will return the thread's age in milliseconds, the age is the time since it started
- Returns - Number: the age of the thread
- Example: `thread.getAge();`

### `<Thread>.getName()`

- This will return the thread's name
- Returns - String: the name of the thread
- Example: `thread.getName();`

### `<Thread>.stop()`

- This will stop the thread from executing
- Throws: `"Thread is not alive"`
- Example: `thread.stop();`

# File class

This is a constructable class, the File class allows you to manipulate files

## Static Member Functions

### `File.getDirectory()`
-   This will get the current directory that the program is running in
-   Returns - File: a file with the path of the current directory
-   Example:  `File.getDirectory();`

## Constructors

### `new File(path)`

- This creates a new File value with the path given
- Parameter - String: the path of the file (that you want to access or create)
- Returns - File: the constructed File value

## Member Functions

Almost of these methods can throw errors if you are unable to modify files in a path because of your system's security settings.

This will be used for all examples:
```kt
file = new File("D:/cool/realDirectory");
```

### `<File>.getName()`

- This gets the name of the file
- Returns - String: the name of the file
- Example: `file.getName();`

### `<File>.read()`

- This will read the contents of a file
- Returns - String: the contents of the file as a string
- Throws: `"There was an error reading the file: ..."`
- Example: `file.readFile();`
- 
### `<File>.write(string)`

- This will write a string to a file
- Parameters - String: the string that you want to write
- Throws: `"There was an error writing the file: ..."`
- Example: `file.writeFile("this was saved from Arucas!");`

### `<File>.delete()`

- This will try to delete a file
- Throws: `"Could not delete file: ..."`
- Example: `file.delete();`

### `<File>.exists()`

- This will check whether a file exists in a path
- Returns - Boolean: whether the file exists
	- Example - `true`, `false`
- Example: `file.exists();`

### `<File>.getSubFiles()`

- This will return all the sub files in this file
- Returns - List: list of Files
- Throws: `"Could not find any files"`
- Example: `fileList = file .getSubFiles();`

### `<File>.createDirectory()`

- This will create directories to the specified path
- Returns - Boolean: whether the creation was successful
	- Example - `true`, `false`
- Example: `file.createDirectory();`

### `<File>.getPath()`

- This gets the relative path of the file
- Returns - String: the path of the file
- Example: `file.getPath();`

### `<File>.getAbsolutePath()`

- This gets the absolute path of the file
- Returns - String: the absolute path of the file
- Throws: `"..."`
- Example: `file.getAbsolutePath();`

### `<File>.open()`

- This tries to open the file, as if you were to click on the file
- Throws: `"An error occured while opening the file: ..."`
- Example: `file.open();`

# JSON class

This class cannot be directy constructed, but it does have it's own JSON value

## Static Member Functions

### `Json.fromString(string)`

- This converts a string into a Json provided it is formatted correctly
- Parameter - String: the string that you want to parse into a Json
- Returns - Json: the Json parsed form the string
- Throws: `"Json could not be parsed"`
- Example: `Json.fromString("{\"sensei\":10}");`

### `Json.fromList(list)`

- This converts a list into a Json, an important thing to note is that any values that are not Numbers, Booleans, Lists, Maps, or Null will use their `toString()` member to convert them to a string. 
- Parameter - List: the list you want to convert
- Returns - Json: the Json from the list
- Example: `Json.fromList(["sensei", "foo", "bar"]);`

### `Json.fromMap(map)`

- This converts a map into a Json, an important thing to note is that any values that are not Numbers, Booleans, Lists, Maps, or Null will use their `toString()` member to convert them to a string. 
- Parameter - Map: the map you want to convert
- Returns - Json: the Json from the map
- Example: `Json.fromMap({"foo" : ["bar", "baz"]});`

## Member Functions

```kt
json = Json.fromString("{\"foo\": 10, \"baz\": 5}");
```

### `<Json>.getValue()`

- This converts the Json back into a Value
- Returns - String, Number, Boolean, List, Map, Null: the Value parsed from a Json
	- Example: `{"foo" : 10, "baz" : 5}`
- Example: `json.getValue();`

### `<Json>.writeToFile(file)`

- This writes the Json to a file
- Parameter - File: the file you want to write to
- Throws: `"There was an error writing the file: ..."`
- Example: `json.writeToFile(new File("D:/cool/realDirectory"))`

# Math class

This class cannot be constructed, all of it's members are static

## Static Member variables

All of the Math member variables are immutable (you cannot assign to them)

### `Math.pi`

- This returns the value of `pi` - `3.14159265358979323846`

### `Math.e`

- This returns the value of `e` - `2.7182818284590452354`

### `Math.root2`

- This returns the value of `root2` - `1.41421356237309504880` 

## Static Member functions

All parameters for this class are expected to be Numbers

### `Math.round(value)`

-   This will round the number to the nearest integer
-   Returns - Number: a rounded number
    -   Example -  `10`
-   Examples:  `Math.round(9.99);`,  `number = 8.77; number = Math.round(number);`

### `Math.ceil(value)`

-   This will always round the number up
-   Returns - Number: the number rounded down
    -   Example -  `10`
-   Examples:  `Math.ceil(9.1);`,  `number = 8.1; number = Math.ceil(number);`

### `Math.floor(value)`

-   This will always round the number down
-   Returns - Number: the number rounded up
    -   Example -  `10`
-   Examples:  `Math.floor(10.9);`,  `number = 8.77; number = Math.floor(number);`

### `Math.sqrt(value)`

- This will calculate the square root of the value
- Returns - Number: the square root
	- Example - `5`
- Example: `Math.sqrt(25);`

### `Math.abs(value)`

- This returns the absolute value of the value
- Returns - Number: the absolute value
	- Example - `10`
- Example: `Math.abs(-10);`

### `Math.mod(value1, value2)`

- This returns the modulus of value1 by value2
- Returns - Number: the remainder
	- Example - `1`
- Example: `Math.mod(9, 2);`

### `Math.max(value1, value2)`

- This returns the value with the highest number
- Returns - Number: the higher number
	- Example - `25`
- Example: `Math.max(2, 25);`

### `Math.min(value1, value2)`

- This returns the value with the smaller number
- Returns - Number: the lower number
	- Example - `2`
- Example: `Math.min(44, 2);`

### `Math.clamp(value, min, max)`

- This takes the value, if it is smaller than the min then it will return the minimum value, if it is larger than the max then it will return the maximum value, if it is between them, then it will return the value
- Returns - Number: the clamped number
	- Example - `5`
- Example: `Math.clamp(2, 5, 10);`

### `Math.toRadians(value)`

-   This will take the value and convert it to radians (assuming your value was in degrees)
-   Returns - Number: the number converted to radians
    -   Example -  `3.145926`
-   Example:  `Math.toRadians(180);`

### `Math.toDegrees(value)`

-   This will take the value and convert it to degrees (assuming your value was in radians)
-   Returns - Number: the number converted to degrees
    -   Example -  `180`
-   Example:  `Math.toRandians(Math.pi);`

### `Math.log(value)`

- This will calculate the natural logarithm of a value
- Returns - Number: the natural logarithm of the value
- Example: `Math.log(7.3890560);`

### `Math.log(base, value)`

- This will calculate the logarithm with a set base of a value
- Returns - Numer: the log with base of a value
- Example: `Math.log(2, 2);`

### `Math.log10(value)`

- This will calculate the logarithm with base 10 of a value
- Returns - Number: the logarithm with base 10 of a value
- Example: `Math.log10(10);`

### `Math.sin(value)`

- This is the sine function
- Parameter - Number: any number (in radians)
- Returns - Number: the sine function of value
	- Example - `5`
- Example: `length = Math.sin(Math.pi/2);` 

### `Math.cos(value)`

- This is the cosine function
- Parameter - Number: any number (in radians)
- Returns - Number: the cosine function of value
	- Example - `5`
- Example: `length = Math.cos(Math.pi/2);` 

### `Math.tan(value)`

- This is the tangent function, or (sinθ/cosθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the tangent function of value
	- Example - `5`
- Example: `length = Math.tan(Math.pi/2);` 

### `Math.arcsin(value)`

- This is the inverse sine function
- Parameter - Number: any number (in radians)
- Returns - Number: the arcsine function of value
	- Example - `1.570796`
- Example: `angle = Math.arcsin(4/5);` 

### `Math.arccos(value)`

- This is the inverse cosine function
- Parameter - Number: any number (in radians)
- Returns - Number: the arccosine function of value
	- Example - `1.570796`
- Example: `angle = Math.arccos(4/5);` 

### `Math.arctan(value)`

- This is the inverse tangent function
- Parameter - Number: any number (in radians)
- Returns - Number: the arctangent function of value
	- Example - `1.570796`
- Example: `angle = Math.arctan(4/5);` 

### `Math.cosec(value)`

- This is (1/sinθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the cosec function of value
	- Example - `5`
- Example: `angle = Math.cosec(Math.pi/2);` 

### `Math.sec(value)`

- This is (1/cosθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the sec function of value
	- Example - `5`
- Example: `angle = Math.sec(Math.pi/2);` 

### `Math.cot(value)`

- This is (cosθ/sinθ)
- Parameter - Number: any number (in radians)
- Returns - Number: the cot function of value
	- Example - `5`
- Example: `angle = Math.cot(Math.pi/2);` 