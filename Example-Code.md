### Example code

Running a file from command line:

```kt
run("directory/filename.arucas");
```

Loops 100 times printing numbers from 1 to 100:

```kt
for (i = 1; i <= 100; i++) {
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

Taking input from a user and storing it in a file as a Json:

```kt
file = new  File(getDirectory() + "/src/test/resources/code/personMap.txt");
personMap = { };

shouldReadFile = input("Would you like to try and read the file?").lowercase();

if (shouldReadFile == "y" || shouldReadFile == "yes" || shouldReadFile == "true") {
    try {
        json = Json.fromString(file.read());
        personMap = json.getValue();
        print("Successfully read file");
    }
    catch (e) {
        print("Failed to read file");
    }
}
  
while (true) {
    name = input("What is your name?");
    age = null;
    while (true) {
        age = input("How old are you?");
        try {
            age = age.toNumber();
            if (age > 100 || age < 5)
                throwRuntimeError("");
        }
        catch (e) {
            print(e);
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

json = Json.fromMap(personMap);
json.writeToFile(file);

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
    Thread.runThreaded(fun() {   
        sleep(milliseconds);   
        function();   
    });  
}

/*
 Now we can test to see if it works
 */

schedule(1000, fun() {  
    print("This will print second!");  
});  
  
print("This will print first!");
```