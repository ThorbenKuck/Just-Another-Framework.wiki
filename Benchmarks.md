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
| 316 millis | 16 millis | 0 millis |
| 139 millis | 4 millis | 1 millis |
| 109 millis | 3 millis | 0 millis |
| 100 millis | 3 millis | 0 millis |
| 143 millis | 2 millis | 0 millis |
| 100 millis | 2 millis | 0 millis |
| 89 millis | 3 millis | 0 millis |
| 96 millis | 1 millis | 0 millis |
| 92 millis | 1 millis | 0 millis |
| 85 millis | 2 millis | 0 millis |
| 130 millis | 1 millis | 0 millis |
| 97 millis | 1 millis | 0 millis |
| 113 millis | 2 millis | 0 millis |
| 94 millis | 1 millis | 0 millis |
| 89 millis | 1 millis | 0 millis |
| 95 millis | 1 millis | 0 millis |
| 119 millis | 1 millis | 0 millis |
| 115 millis | 1 millis | 0 millis |
| 96 millis | 1 millis | 0 millis |
| 91 millis | 1 millis | 0 millis |
| 91 millis | 1 millis | 0 millis |
| 86 millis | 2 millis | 0 millis |
| 92 millis | 1 millis | 0 millis |
| 87 millis | 2 millis | 0 millis |
| 111 millis | 1 millis | 0 millis |
| 122 millis | 1 millis | 0 millis |
| 94 millis | 2 millis | 0 millis |
| 94 millis | 2 millis | 0 millis |
| 91 millis | 2 millis | 0 millis |
| 98 millis | 1 millis | 0 millis |
| 85 millis | 1 millis | 0 millis |
| 88 millis | 2 millis | 0 millis |
| 88 millis | 2 millis | 0 millis |
| 86 millis | 1 millis | 0 millis |
| 95 millis | 1 millis | 0 millis |
| 88 millis | 2 millis | 0 millis |
| 94 millis | 0 millis | 0 millis |
| 88 millis | 1 millis | 0 millis |
| 87 millis | 2 millis | 0 millis |
| 90 millis | 1 millis | 0 millis |
| 90 millis | 2 millis | 0 millis |
| 91 millis | 1 millis | 0 millis |
| 86 millis | 2 millis | 0 millis |
| 87 millis | 2 millis | 0 millis |
| 87 millis | 1 millis | 0 millis |
| 87 millis | 1 millis | 0 millis |
| 91 millis | 1 millis | 0 millis |
| 87 millis | 2 millis | 0 millis |
| 90 millis | 2 millis | 0 millis |
| 87 millis | 2 millis | 0 millis |

  [1]: https://github.com/ThorbenKuck/Just-Another-Framework/blob/master/src/test/java/com/github/thorbenkuck/scripting/test/BenchmarkTest.java