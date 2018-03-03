## What is Run Time?

Run Time is the time period, between calling Script#run and the finish of this method, either by returning or by throwing an <code>ExectionFailedException</code>.

## What exactly happens at Run Time?

The Script executes the Set Consumer<Register> in the correct sequence. Those Consumer<Register> are parsed from the raw Script you provided to the Parser. It also maintains a local Register-instance. 

Functions are encapsulated within an Consumer<Register> as provided to the Parser. For Example:

```java
var x = "hello";
println(x);
```

will execute The PrintLineFunction (provided by the IO-Package) and pass it x as an parameter. This println function is contained within an custom Consumer.

Since Rules are only at Parsing-Time relevant, those Rules have to return an Consumer, that will do stuff at Run Time. This might be (like in the case of the VariableInitializerRule) setting Values of the Register to certain Values under certain circumstances.

And this holds true for every Consumer within the Script. Everything they do, is to set and unset certain variables within the register. They might do different Stuff, like for example the PrintLinFunction, which prints something out to the provided PrintStream, or if you wanted to, you could hook your script to real java code, but thats it. If anything within the Set of Consumer<Register> throws an Exception, the execution is stopped and the Script throws an ExecutionFailedException, encapsulating the reason for the premature Stop.

## Interactions with the Script at Run Time

There are non. The Script is stateless, except for Initial values.

You can inject variables into the Script, by calling <code>Script#setValue(String, String)</code> before you call <code>Script#run</code>, but not after you called run.

The only interaction you can have, is the interaction with the Register, which is localy created for every run of the Script and injected into the Consumer.