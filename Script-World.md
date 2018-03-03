Let's talk about the "Script World". The "Script World" is the "world" you create.

The world consists of 2 Parts:

 - Functions
 - Rules

I bring an example here. If you want to follow along, you need to add the following Package to your parser:

```java
Package foundation = PackageBuilder.get()
                .add(new AddFunction())
                .add(new SubtractFunction())
                .add(new PowerFunction())
                .add(new VariableInitializerRule())
                .add(new VariableDefinitionRule())
                .add(new PrintLineFunction())
                .create();
```

## Functions

Functions are like you imagine them. The Parser understands the syntax of it. It is like any function in php, any function call in javascript or any method call in Java. For example:

```
add(a, b)
```

Those functions are parsed in an tree-order, left to right, bottom up. So, for this Example:

```
add(subtract(a, b), pow(c, d));
```

those function-calls are evaluated in the following order at parsing time:

```
F#subtract0 := subtract(a,b)
F#pow1 := pow(c, d)
F#add2 := add(F#subtract0, F#pow1)
```

which mean, the tree looks like this:

```
        add
       /   \
      /     \
  subtract  pow
  /  \      / \
 a    B    c   d
```

As you see, the result (return value) is stored within an register-value, but the value is evaluated at runtime. This means, if you inject any variable, it will be injected correctly at runtime. See the [Runtime](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Run-Time)- or [Function](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Functions)-Section for more informations about this.

Long storry short, at compile-time, function-calls are replaced with register values, that are beeing filled at runtime.

If you want to pre-evaluate at parsing time, feel free to store variables within the parser and check against those. Just note however, that variables can be injected at runtime, which may hinder you on correctly checking at parsing time.

## Rules

Rules however are a bit different. Rules are parsed after the functions are parsed. A rule is defined as anything but a function. For example the VariableInitializationRule. It expexts the following:

```
var a
```

It might be followed by anything afterwards, like the VariableDefinitionRule.

```
var a = "test"
```

Tho the rules are evaluated at parsing time, they return a Consumer<Register>, that is an instruction to the Script. So you may do anything at compile or at runtime. Rules know, which line they are in and may happyli alter the line as they like.

The reason Rules are evaluated after the Functions are, is, that Functions get replaced with register values, they will fill at runtime, or they take up at runtime (if they have no return value). Lets combine both methods, and store the result of our previous example inside an variable called x. To see, what was computed, lets add a simple println of x to the end:

```
(1) var x = add(subtract(a, b), pow(c, d));
(2) println(x);
```

Before diving deeper, lets establish a base line. I did the following in java:

```java
Parser parser = Parser.create();

parser.add(PackageBuilder.get()
                .add(new AddFunction())
                .add(new SubtractFunction())
                .add(new PowerFunction())
                .add(new VariableInitializerRule())
                .add(new VariableDefinitionRule())
                .add(new PrintLineFunction())
                .create());

Script script;
try {
    script = parser.parse(rawScript);

    script.setValue("a", "3");
    script.setValue("b", "2");
    script.setValue("c", "4");
    script.setValue("d", "5");

    script.run();
} catch (ParsingFailedException | ExecutionFailedException e) {
    e.printStackTrace();
}
```

and the output was:

```
1025.0
```

Which is only logical, because our script now essentially becomes the following mathematical expression:

```
x := (2-1) + (4^5)
```

Now, lets look at how the Parser approches those lines. The following shows, how those lines are parsed The number shows, what line the parser is looking at and how it changes.

```
(1) var x = add(F#subtract0, pow(c,d)) // register for subtract is set
(1) var x = add(F#subtract0, F#pow1)   // register for pow is set
(1) var x = F#add2                     // register for pow is set
(1) x = F#add2                         // var x is set to undefined
(1) x                                  // x is set to the value of F#add2
(2) println(x)                         // prints x
```

At runtime, the register Value of x is then set to the register Value of F#add2, which (if you recall) is also calculated at runtime. Since println has no return value, nothing else happens to println. If you take a look at the output of the Script after it is parse (by stating System.out.println(script) in your java code), you get the following output:

```
------ SCRIPT_START
(0): Set register F#subtract0 to subtract([a, b])
(1): Set register F#pow1 to pow([c, d])
(2): Set register F#add2 to add([F#subtract0, F#pow1])
(3): InitializeVariable(x)
(4): SetVariable(x to F#add2)
(5): println([x])
------ SCRIPT_END
```

Here you see the same thing, that happend above. But instead of showing you what happend to the line, here we see what should happen at runtime. This is exactly what will happen. It is the same as everything explained above, but now only expressed in a sequence of statements, consisting of executions.

To conclude: Rules are always applied to a line, after the register Values for the Functions have been calculated.

### Order matters!

Rules are evaluated only once. After the functions are evaluated. Let's say, we wanted to parse and execute the before mentioned Example, but this time, let's switch up the order of the VariableDefinitionRule and the VariableInitilizationRule. So, your Package should now look like this:

```java
Package foundation = PackageBuilder.get()
              .add(new AddFunction())
              .add(new SubtractFunction())
              .add(new PowerFunction())
              .add(new VariableDefinitionRule())
              .add(new VariableInitializerRule())
              .add(new PrintLineFunction())
              .create();
```

How does our output look now? Well, this is what comes out of it:

```
com.github.thorbenkuck.scripting.exceptions.ExecutionFailedException: com.github.thorbenkuck.scripting.exceptions.ExecutionRuntimeException: x is not defined
```

Why is that?

Basically, what the script now did, is the same as above. But, because these 2 Rules are parsed in the sequence they are added, they do not what you want them to do. The output of our Script now looks like this:

```
(0): Set register F#subtract0 to subtract([a, b])
(1): Set register F#pow1 to pow([c, d])
(2): Set register F#add2 to add([F#subtract0, F#pow1])
(3): SetVariable(x to F#add2)
(4): InitializeVariable(x)
(5): SetVariable(x to F#add2)
(6): println([x])
```

Which might look sort of right, but the VariableDefinitionRule expects the variable to be initilized (which means != Register.NULL_VALUE). At line 3, we try to set the variable and at line 4 we initilize it. Which results in line 5, that the variable is set again. Line 3 however results in this Exception, because at this point, we try to set the variable, but it will only be initialized one line later.

If you write your own functions, keep that in Mind. I provided those Functions (the VariableInitializationRule and the VariableDefinitionRule) seperatly, so that you might use either of those. You should compact your functions to the point, where it is nearly impossible to fuck things up.