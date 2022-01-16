# Arucas API

The page of the Wiki is for developers who are interested in implementing the language in their own java projects.

## Usage
[![Release](https://jitpack.io/v/senseiwells/Arucas.svg)](https://jitpack.io/#senseiwells/Arucas)

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.senseiwells:Arucas:version'
}
```

After implementing Arucas you are ready to get started!

To run Arucas you must create a context for the code to run on, this can be done by using `ContextBuilder`. This also allows you to manage built-in extensions and classes, as well as output handlers.
```java
ContextBuilder builder = new ContextBuilder()
    .setDisplayName("MyArucas")           // Sets display name
    .addDefault()                         // Adds default classes and extensions
    .addClasses(MyCustomClass::new)       // Adds your custom classes
    .addExtension(MyCustomExtension::new) // Adds your custom extentions
    .addWrapper(MyCustomWrapper::new)     // Adds your custom wrappers
    .setOutputHandler(MY_LOGGER::info);   // Adds your custom output handler

Context context = builder.build();
```

You can then use context to manage your thread handler, this will manage all threads that Arucas uses.

```java
context.getThreadHandler()
    .setStopErrorHandler(MY_LOGGER::info)    // Output handler for stopping
    .setErrorHandler(MY_LOGGER::error)       // Output handler for errors
    .setFatalErrorHandler(MY_LOGGER::fatal); // Output handler for fatal errors
```

Now you are able to run Arucas!

```java
arucasCode = "print('Printed from Arucas!');"; // This can be any Arucas code
context.getThreadHandler().runOnThread(context, "system", arucasCode, null);
```

## Wrapper Classes

Now that you've implemented Arucas, lets have a go at implementing some wrapper classes. These are classes in java that Arucas can directly access and use as if it were an actual class in Arucas.

Create a new class implementing `IArucasWrappedClass`

```java
public class ArucasExampleWrapper implements IArucasWrappedClass {
    /**
     * This method should return the class name that
     * you will use in Arucas to access this wrapper.
     */
    @Override
    public String getName() {
        return "Example";
    }
}
```

You can use annotations to allow Arucas to access fields and methods in your java class. 
All annotated methods' first parameter **must** be of type `Context`, after will be the parameters passed in by Arucas to call that method. Methods must return `Value<?>` or a subclass of `Value<?>`.
All annotated fields **must** be of type `Value<?>` since Arucas is not statically typed and you will be able to assign any `Value` to a field. Final fields are allowed, they will be able to be accessed in Arucas but not be able to be assigned to.
Both fields and methods can be static, and this will be reflected in Arucas too.
You are also able to create constructors and operator methods, these cannot be static.
Constructors have the same rules as methods except they must return `void`.
Operator methods have the same rules as methods but can only be assigned to valid operations.

```java
public class ArucasExampleWrapper implements IArucasWrappedClass {
    @Override
    public String getName() {
        return "Example";
    }

    @ArucasMember
    public static Value<?> staticMemberField = NullValue.NULL;

    @ArucasMember
    public final Value<?> PI = NumberValue.of(3.1415926);
    @ArucasMember
    public Value<?> memberField = NullValue.NULL;

    @ArucasConstructor
    public void constructor(Context context) {
        System.out.println("Constructing: " + this.getName());
    }

    @ArucasOperator(Token.Type.MINUS)
    public Value<?> unaryMinus(Context context) {
        return NumberValue.of(-10);
    }

    @ArucasOperator(Token.Type.MINUS)
    public Value<?> binaryMinus(Context context, Value<?> other) {
        return StringValue.of("Binary Minus!");
    }

    // These setters are useless because you have direct
    // access to the variables but this is just an example
    @ArucasFunction
    public Value<?> setMemberField(Context context, Value<?> value) {
        this.memberField = value;
    }
    
    @ArucasFunction
    public static Value<?> setStaticMemberField(Context context, Value<?> value) {
        staticMemberField = value;
    }

    // This will override the toString method in Arucas
    @ArucasFunction
    public Value<?> toString(Context context) {
        return this.memberField;
    }
}
```

Now in your context builder you can do this, and it will add your wrapped class into the language!

```java
ContextBuilder builder = new ContextBuilder()
    .setDisplayName("MyArucas")
    .addDefault()
    .addWrapper(ArucasExampleWrapper::new);
```

Now we can run this code in Arucas

```kotlin
example = new Example();                // This will print 'Constructing: Example'
print(example.PI);                      // This will print 3.1415926
print(example - 10);                    // This will print 'Binary Minus!'
example.setMemberField(["foo", "bar"]); // This sets the member field
print(example);                         // This now prints ["foo", "bar"]
```