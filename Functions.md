## What are Functions

Functions are an Implementation of the <code>Function</code> interface. The Methods, which are defined by this interface are used on different parts in the parsing or execution process.

Let's take a look at those Methods:

### getFunctionName()

This simply describes the name of the Function you provide. The Parser will match your function and parse out all the arguments correctly. This means, you do not have to do any parsing at all. This simply describes your method Name. Any method-name can only exist once per Parser.

If you have 2 functions with the function Name "foo", the first one will be overriden by the second one.

### calculate(String[] args, Register register)

This is the main-method of a Function. You are asked to calculate your result, based on the provided arguments and the register at Run Time.

You can do anything here, (espacially) including communicating with other java-classes.

It is expected, that you return your result in Form of an String (since Script World only knows Strings). So stating:

```java
return String.valueOf(result);
```

if you actually computed something, or

```java
return NO_RETURN_VALUE;
```

if you just do something without any result, are required.

Feel free to do anything you like in here. For your convenience, the Utility class has multiple functions that allow you to check and get certain types of (primitiv) values of an String. You could of course store serialized Objects in Variables. But you would have to Check for them yourself. Also Note: if you do this, you would habe to Serialize and Deserialize every Object at runtime, which will take up Time and Resources.

In this Method you could do a check for the type or the value of any provided argument. Since variables might be injected into the Script, you can only now (at Run Time) be certain of the type and the value provided. If you detect anything wrong with this, you might throw an ExecutionRuntimException. For Example:

```java
public String calculate(final String[] args, final Register register) {
    for (String arg : args) {
        if (Utility.isDouble(arg, register)) {
            throw new ExecutionRuntimeException(getFunctionName() + " can only handle double values. Provided: " + Arrays.toString(args));
        }
    }
}
```

This would only allow doubles to be passed to this function.

### onParse(String[] args, Parser parser, int lineNumber)

This Method is an Default-Method, which means you do not have to override it, but you may.

This Method is called, after the arguments have been parsed at Parsing Time and before the Function is wrapped and added to the result.

If you (for example) write an Method, that expects a specific amount of arguments, you could check for that right here. To give you an example:

```java
public void onParse(String[] args, Parser parser, int lineNumber) {
    if(args.length <= 1) {
        parser.error(getFunctionName() + " expects at least 2 arguments. Given: " + args.length);
    }
}
```

Our function would now, if called with less then 2 arguments, result in an error at Parsing Time and therefor stop the parsing process with an Exception.

You should not check here for the type or the value of the Arguments. Values might be injected into the Script, which means they are available at Run Time but not at Parsing Time.

Non the less, such basic tests are recommended to do. Since you signal that something is wrong with the raw Script, you allow instances that rely on the parsed Script to use Fallbacks or old Scripts.

### hintReturnValue

This Method might be overidden to tell the utility-class, what your return value will be.

Note: You should override this only, if you return value will under no cirumstance change.

At the current point in time, the only relevant return value is NO_RETURN_VALUE (void).

If you return NO_RETURN_VALUE here, the wrapper will ignore your result and not preserve a register for your return value.