## Built-in Functions:

These are the functions that Arucas Supports:

These functions do not need any class to be called, just a regular function, Anything inside brackets are parameters and these values are used in the function to perform an action

All functions can Throw an error if you input the incorrect Value type

### `run(filePath)`

- This is used to run a `.acuras` file, you can use one script to run other scripts
- Parameter - String: as a file path 
- Returns - Value: any value that the file returns
- Throws: `"Failed to execute script..."`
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

### `len(value)`

- Returns the length of a value passed in, works with strings and lists
- Parameter - String/List/Map: any string or list or map
- Returns - Number: the length of the value
	- Example - `34`
- Throws: `Cannot pass ... into len()`
- Example: `len("What is the length of this string?");`

### `callFunctionWithList(function, parameters)`

- This allows you to call a function with a list of values as arguments, similar to `runThreaded` but not on a separate thread
- Parameters - Function, List: any function or lambda, a list of parameters (empty list if no parameters)
- Examples: `callFunctionWithList(print, ["cool"]);`

### `throwRuntimeError(message)`

- This allows you to throw a runtime error
- Parameters - String: the message for the error
- Throws: `...`
- Example: `throwRuntimeError("I'm throwing this error!");`