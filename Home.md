Ever wondert how you could create your own Scripting Language?

Creating an own Scripting language is not very simple. You have to choose, do you want a context free language? And, should it be interpreted "on the fly" (like Javascript), or compiled (like Java)? Then you would have to choose a base language to code this scripting language in.

But after you invested countless hours into creating your own language, you maybe want to change something in this language or change the behavior of something that is inside. And don't get me started on how you could hook this language to another language.

For any more complex task, you could (and possibly should) use Javascript, Lua or anything like this. But maybe there is a reason, why you need to create your own language. Maybe, those other scripting languages do not allow you to execute critical sections. Maybe, the hook between Java and the chosen Scripting language is to weak (that was my problem). Or maybe, you just want to do it!

JAF is a base foundation for you, to create a Java-based Scripting language. It is very basic and follows those principles:

 - Use functions as much as possible
 - Hooks your "custom language" to java-code
 - Change the "signature" of your language in the style of an Strategy Pattern
 - Define functions and rules once in Java and dynamically change the parsed code.

The difference to other Scripting languages is, that not the language defines the Possibilities, but the other way around. The only thing that is set in stone is, that functions look like this: [Anything](...). The Rest is up to you.

You have every possibility, to create any kind of language you want. Maybe you want to work only with rules, that describe the behavior of your language, though this might take a while to build. Or you like the idea of simply creating custom functions and adding those to be parsed. But note, that certain parts are more easy than other parts.

However you imagine your language, this wiki guides you, to creating your own language.