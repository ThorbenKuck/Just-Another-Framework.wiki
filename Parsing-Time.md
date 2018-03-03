## What is Parsing Time?

Parsing Time is the time between the call of Parser#parse and the moment, where the Script is finished or an Exception is thrown. Basically, at parsing time, Functions and Rules are evaluated and applied according to your provided Script.

At Parsing-Time, no real register is present. If you want to set variables anyway, you may do so by interacting with the parser, which is injected into the Functions or the Rules you provided.

## What exactly happens at Parsing Time?

The first stepp is, that the parser pre evaluates your Script. This is a basic check, whether you close all the brackets you opend within a provided line. This behaviour might (and possibly will) change in the future.

Then, the Parser has a Set of Line-Implementations, that he iterates over.

For each line, he tries to:

 1) apply each Function you provided.
 2) apply each Rule you provided.    

(1) If you provided Functions, which can found in the current Line, the Parser parses those Functions within the Line in form of an Tree, left to right, bottom to top. This has been explained a bit [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Script-World).

Each function that is evaluated, may check anything at compile time. For that, <code>Function#onParse(String[],
 Parser, int)</code> is called. More details about Functions can be found [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Functions).

Afterwards, the Function is added to the Execution-Script which is only an collection of Consumer<Register> types. The Function is wrapped in an consumer, which executes the function as provided at the right time.

(2) Any Rules that are provided, are applied. In Detail:

All Rules are asked to accept the current Line in the order they where added.

This has been explained [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Script-World).

Rules are completly limited to Parsing Time. Rules define actions, but they are no action. They return a Consumer<Register>, which is added to the Script.

More informations about Rules can be found [here](https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Rules)

## Interactions with the Parser at Parsing Time

The method <code>Parser#parse(LineProvider)</code> is synchronized. The Parser in and of itself is not stateless. He contains informations about the current Line he is checking, whether or not an Error occourt and so on.

At Parsing Time, any Rule and/or Function may interact with this Parser. The instance of which is injected into the Method <code>Rule#apply(LIne, Parser, int)</code> and into the Method <code>Function#onParse(String[], Parser, int)</code>.

Most usefull interactions:

 - <b>Parser#error(String)</b>    
   This Method stopps the Parser and lets the Parser throw an ParsingFailedException with your provided message, pointing to the line
 - <b>Parser#freezeLinePointer</b>    
   Stops the Parser from continue to the next Line and re evaluate the current Line in the next iteration.
 - <b>Parser#setLinePointer(int)</b>    
   Sets the Parser to parse a specific line in the next iteration. Usefull for Loops
 - <b>Parser#setVariable(String, String)</b>    
   This allows Functions and Rules to set certain Variables, that are not visible within the Script. Most usecases include: Error checking at Parsing-Time, Cross-Function/Rule-Communication
 - <b>Parser#insert(Consumer<Register>)</b>    
   Injects an Consumer into the Script at the current state.