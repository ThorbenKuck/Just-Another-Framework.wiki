## What this is not

This is not a completed Scripting language. Though it has some pre-build functions and rules, this is not meant to be used as provided (well, if you want to, no one is stopping you). It is meant to be expanded, build upon and so on.

---

## When not to use this

If you just want any scripting language, do NOT use this. There are countless languages (like Javascript), that most likely will already do what you want them to do. This Framework is meant for one of two things:

 1) You want a very close Scripting language, that basically "translates" your scripting language into Java code
 2) No one can change your mind and you ABSOLUTELY want to create your own custom Scripting language in Java, that is unique to you.

For most other cases, there already is a Scripting language, that allows you to do, whatever it is, you want to do.

If you just "want to include a working Scripting language into your project", you may use this framework with its provided functions and rules, but you should note, that this is not the main focus of this framework.

---

## Performance

I do not want to start a debate about how fast Java is, in comparison to other languages. Or whether or not a regex is slow or fast. I just want to point out, that parsing anything with the provided Parser is a lot of String conversion, comparisons and also a lot of regex. This is why the Parser creates a Script instance.

The parsing part is meant to be done, if changes are detected within the script-source (like a database) or a File or something and the Script is to be kept. The Script implementation is build to be executable from different sources. Which leads us to the Script:

The Script is very resource intensive in the memory department. It consists of a chain of instructions, in the form of <code>Consumer</code> instances, which define operations on the Register. How fast this and efficient this really is, has to be evaluated.

So, how fast is this in total? Well, i don't know yet. I might approach this, some time in the future, but for now, i just want to build this foundation. If it turns out to be totally slow or something, i will let you know.