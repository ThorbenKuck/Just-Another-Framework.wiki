## 10000 ++ Opperations

### The raw-script:

```java
String rawScript = "var x = 4;" +
           "loop i 1:10000;" +
           "    ++x;" +
           "endLoop i;" +
           "println(\"x=\", x)";
```

with the following used Package:

```java
Package foundation = PackageBuilder.get()
               .add(new LoopStartRule())
               .add(new LoopEndRule())
               .add(new IncrementRule())
               .add(new VariableInitializerRule())
               .add(new VariableDefinitionRule())
               .add(new PrintLineFunction())
               .create();
```

### The Java-equivalent:

```java
int x = 4;
for (int i = 0; i < 10000; i++) {
    ++ x;
}
System.out.println("x" + x);
```

### Method

Time was stopped for:
 - Script-Creation (how long did it take to create the Script)
 - Script-Execution (how long did it take to run the Script)
 - Java-Code-Execution (how long did java need for this)

Everything ist stated directly within the main method, to compensate the method-call time requirement.

The Test can be found [here][1]

### Results:

| Script-Creation | Script-Execution | Java-Execution |
| :-------------: | :--------------: | :------------: |
| 348 millis | 18 millis | 0 millis |
| 183 millis | 9 millis | 0 millis |
| 111 millis | 6 millis | 0 millis |
| 110 millis | 4 millis | 0 millis |
| 162 millis | 3 millis | 0 millis |
| 120 millis | 2 millis | 1 millis |
| 93 millis | 3 millis | 1 millis |
| 96 millis | 3 millis | 0 millis |
| 97 millis | 2 millis | 0 millis |
| 93 millis | 3 millis | 0 millis |
| 141 millis | 3 millis | 0 millis |
| 143 millis | 4 millis | 0 millis |
| 104 millis | 2 millis | 0 millis |
| 95 millis | 4 millis | 0 millis |
| 98 millis | 1 millis | 0 millis |
| 95 millis | 4 millis | 0 millis |
| 95 millis | 3 millis | 0 millis |
| 92 millis | 3 millis | 0 millis |
| 88 millis | 3 millis | 0 millis |
| 98 millis | 2 millis | 0 millis |
| 91 millis | 4 millis | 0 millis |
| 135 millis | 3 millis | 0 millis |
| 131 millis | 4 millis | 0 millis |
| 91 millis | 3 millis | 0 millis |
| 98 millis | 2 millis | 0 millis |
| 92 millis | 3 millis | 0 millis |
| 89 millis | 4 millis | 0 millis |
| 93 millis | 3 millis | 0 millis |
| 89 millis | 4 millis | 0 millis |
| 101 millis | 1 millis | 0 millis |
| 90 millis | 3 millis | 0 millis |
| 90 millis | 3 millis | 0 millis |
| 97 millis | 2 millis | 0 millis |
| 89 millis | 4 millis | 0 millis |
| 90 millis | 3 millis | 0 millis |
| 96 millis | 3 millis | 0 millis |
| 89 millis | 3 millis | 0 millis |
| 90 millis | 4 millis | 0 millis |
| 91 millis | 3 millis | 0 millis |
| 89 millis | 3 millis | 0 millis |
| 90 millis | 3 millis | 0 millis |
| 90 millis | 3 millis | 0 millis |
| 89 millis | 4 millis | 0 millis |
| 95 millis | 2 millis | 0 millis |
| 88 millis | 3 millis | 0 millis |
| 90 millis | 4 millis | 0 millis |
| 98 millis | 2 millis | 0 millis |
| 95 millis | 4 millis | 0 millis |
| 93 millis | 4 millis | 0 millis |
| 98 millis | 3 millis | 0 millis |

  [1]: https://github.com/ThorbenKuck/Just-Another-Framework/blob/master/src/test/java/com/github/thorbenkuck/scripting/test/BenchmarkTest.java