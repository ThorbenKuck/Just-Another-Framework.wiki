Let's talk about the "Script World". The "Script World" is the "world" you create.

The world consists of 2 Parts:

 - Functions
 - Rules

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

Rules however are a bit different. Rules are parsed after the rules are parsed.