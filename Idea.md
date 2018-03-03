The Idea of JAF is, simple: You define functions and rules, then you provide you raw script to JAF, that takes your Script and matches it to the provided functions and rules. Then an executable is returned, that contains the parsed Script for you to execute whenever.

So, this is a lot of input. Let me give you an example. By the way, i left out every Exception that might be thrown here. If you want to experience this Example with Exceptions and everything more in detail, this will come later.

We start by defining our raw script and build our language from there. We could also start by defining the language, but i want to take this approach to make this example more understandable.

Our Script, looks like this:

```java
String rawScript = "var y = add(2, x);"
            + "var result = pow(y, y);"
            + "export(result);";
```

Our little Script expects an Variable x to be injected from outside. We add 2 to this variable and our result then is y to the power of y, which we export to Java-code.

This is what we want to parse. So, what next?

Next up, we create our Parser. For that we basically have to do 2 things before we can finally parse our script. We have to create an instance and we have to provide the requested functions. Let's do it!

```java
Parser parser = Parser.create();

parser.add(new VariableInitializerRule());
parser.add(new VariableDefinitionRule());
parser.add(MathModule.getPackage());
parser.add(new ExportFunction(result));
```

We basically define the pow function, which is located in the Math-Package. Also we define <code>var ...</code> (with <code>new VariableInitializerRule()</code>) and <code>... = ...</code> (with <code>new VariableDefinitionRule()</code>). Those rules and functions come from JAF itself, so no worries there. 

The ExportFunction however is a custom function, which are explained in the [Function](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Functions) section within Script-World. For now, everything that is important is, that we extract the calculated variable into Java-code.

Now, we can create our Script. We do so, by stating:

```java
Script script = parser.parse(rawScript);
```

Our Script needs the variable x to be injected. Lets execut our script 3 times, first with x=1, then with x=2 and lastly with x=3. The method Script#setValue will inject any variable for us into the script.

Let's do this:

```java
script.setValue("x", "1");
script.run();
script.setValue("x", "2");
script.run();
script.setValue("x", "3");
script.run();
```

So, in total our code looks like this:

```java
String rawScript = "var y = add(2, x);"
            + "var result = pow(y, y);"
            + "export(result);";

Parser parser = Parser.create();

parser.add(new VariableInitializerRule());
parser.add(new VariableDefinitionRule());
parser.add(MathModule.getPackage());
parser.add(new ExportFunction());

Script script = parser.parse(rawScript);

script.setValue("x", "1");
script.run();
script.setValue("x", "2");
script.run();
script.setValue("x", "3");
script.run();
```

If we run this, we would see something, but to explain why, would require to define the export function. This is done in the next example. Basically, what happens here is, that this script gets executed with all 3 values of x. Click [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Expanded-Example), to see the expanded example.