In this section, i want to build upon the previously started example. If you missed it, klick [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Idea).

So, as we have seen, without complex thinking, we may add Rules and Functions to our parser and the parser then does the rest for us. Again, our raw script is:

```java
String rawScript = "var y = add(2, x);"
            + "var result = pow(y, y);"
            + "export(result);";
```

However, one thing is still missing. The export function is not defined. I explained what it does, but not how it it is defined. Also, i left out all the possible Exceptions. I want to explain those in detail here.

Good, lets start, where we created the Parser and actually create our export function. I am not going to explain the Function interface in detail here. If you want to know more about the Function interface, click [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Functions)

```java
class ExportFunction implements Function {

    private final List<Double> results;

    public ExportFunction(List<Double> results) {
        this.results = results;
    }

    @Override
    public String getFunctionName() {
        return "export";
    }

    @Override
    public String calculate(final String[] args, final Register register) {
        if(!Utility.isDouble(args[0], register)) {
            throw new ExecutionRuntimeException("Given " + Arrays.toString(args));
        }
        String value = args[0];

        results.add(Utility.toDouble(value, register));
        System.out.println(results);

        return NO_RETURN_VALUE;
    }

    @Override
    public void onParse(final String[] args, final Parser parser, final int lineNumber) {
        if(args.length != 1) {
            parser.error(getFunctionName() + " requires on parameter, " + args.length + " given.");
        }
    }

    @Override
    public String hintReturnValue() {
        return NO_RETURN_VALUE;
    }
}
```

This might look a bit complicated or confusing. Let me explain this Function. It expects exactly one parameter to be passed, else it creates an parsing error.

The method <code>getFunctionName</code> just defines how this method is called. And <code>hintReturnValue</code> is used within the Parser.

The method <code>calculate</code> is what is called, if we run our Script, so let's focus on this. It expects 2 arguments. The Arguments and the Register this Functions should opperate on. The first check in this Method is, whether or not the provided argument or the value safed within the Register is of the double type. The Utility-class has multiple such methods, that takes repetetive work from you.

In the next line we, .. wait a second. What exactly is the <code>result</code> List?

In this verry primitiv example, this is just an arbitrary hook between Java and our scripting language. We basically compute a Number within our scripting language and then add it to the results-list. Since this example is verry arbitrary, we just print the list out. We could (for example) use a [Keller](https://github.com/ThorbenKuck/Keller)-ObservableValue instead and be notfied whenever a new Value is present.

But that is it. We asure, the provided argument is a double variable and then add it to this results list. 

But now, lets also expand our example, so that we actually pass this List to the ExampleFunction. In the Idea section, i simply passed the results variable to the Function without explanation where it came from. 

```java
final List<Double> results = new ArrayList<>();
String rawScript = "var y = add(2, x);"
                 + "var result = pow(y, y);"
                 + "export(result);";

Parser parser = Parser.create();

parser.add(new VariableInitializerRule());
parser.add(new VariableDefinitionRule());
parser.add(MathModule.getPackage());
parser.add(new ExportFunction(results));
```

So, no magic here, just a List with the generic type Double.

Now, let's try to parse our Script. For that, i will now add possible Exceptions to our Script:

```java
try {
    Script script = parser.parse(rawScript);
    script.setValue("x", "1");
    script.run();
    script.setValue("x", "2");
    script.run();
    script.setValue("x", "3");
    script.run();
} catch (ParsingFailedException | ExecutionFailedException e) {
    e.printStackTrace();
}
```

Inside the try-block, we still have exactly the same. The Line parser.parse may throw an ParsingFailedException. Such an Exception is thrown, if any Function/Rule calls parser.error, or you have a basic error in your code, like to many/to less oppening/closing brackets.

If an ParsingFailedException is thrown, we obviously do not have a Script. Thats the reason, the try-block encludes everything until the last script.run.

The second Exception, the ExecutionFailedException may be thrown every time we call script.run. We threw an <code>ExecutionRuntimeException</code> in our ExportFunction, if the porvided argument is not an Double. Such an Exception is caught by the Script and passed to the caller, encapsulated within the ExecutionFailedException. This is done, so that every body knows, that the execution might exit prematurly and not sneekily with an RuntimeException.

And that's it. The total example is available to see in [src/test/java/com/github/thorbenkuck/scripting/test/GithubExample.java](https://github.com/ThorbenKuck/Just-Another-Framework/blob/master/src/test/java/com/github/thorbenkuck/scripting/test/GithubExample.java)

But wait! There is more to it. I left out some explanations for the inner workings of this whole framework. Check out the [Scripting-World](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Script-World) section, to find explanations. If everything is obvious to you, take a look at [Pre defined packages](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Pre-defined-packages), that may be an inspiration for you or even flat out the right thing for your to use.