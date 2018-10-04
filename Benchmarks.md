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
| 569 millis | 23 millis | 1 millis |
| 447 millis | 13 millis | 0 millis |
| 312 millis | 8 millis | 1 millis |
| 201 millis | 7 millis | 0 millis |
| 199 millis | 5 millis | 1 millis |
| 292 millis | 7 millis | 0 millis |
| 206 millis | 5 millis | 0 millis |
| 184 millis | 4 millis | 0 millis |
| 195 millis | 5 millis | 0 millis |
| 183 millis | 5 millis | 0 millis |
| 269 millis | 6 millis | 0 millis |
| 260 millis | 4 millis | 0 millis |
| 181 millis | 4 millis | 0 millis |
| 186 millis | 5 millis | 0 millis |
| 193 millis | 3 millis | 0 millis |
| 180 millis | 5 millis | 0 millis |
| 177 millis | 5 millis | 0 millis |
| 185 millis | 5 millis | 0 millis |
| 283 millis | 6 millis | 0 millis |
| 310 millis | 5 millis | 0 millis |
| 199 millis | 5 millis | 0 millis |
| 175 millis | 4 millis | 0 millis |
| 180 millis | 5 millis | 0 millis |
| 186 millis | 5 millis | 0 millis |
| 188 millis | 5 millis | 0 millis |
| 193 millis | 3 millis | 0 millis |
| 178 millis | 5 millis | 0 millis |
| 177 millis | 5 millis | 0 millis |
| 179 millis | 5 millis | 0 millis |
| 184 millis | 5 millis | 0 millis |
| 210 millis | 3 millis | 0 millis |
| 176 millis | 5 millis | 0 millis |
| 176 millis | 4 millis | 0 millis |
| 180 millis | 4 millis | 0 millis |
| 182 millis | 5 millis | 0 millis |
| 178 millis | 5 millis | 0 millis |
| 189 millis | 4 millis | 0 millis |
| 178 millis | 5 millis | 0 millis |
| 186 millis | 6 millis | 0 millis |
| 195 millis | 4 millis | 0 millis |
| 181 millis | 5 millis | 0 millis |
| 187 millis | 3 millis | 0 millis |
| 183 millis | 5 millis | 0 millis |
| 176 millis | 5 millis | 0 millis |
| 181 millis | 5 millis | 0 millis |
| 177 millis | 5 millis | 0 millis |
| 177 millis | 5 millis | 0 millis |
| 182 millis | 4 millis | 0 millis |
| 179 millis | 4 millis | 0 millis |
| 180 millis | 5 millis | 0 millis |

  [1]: https://github.com/ThorbenKuck/Just-Another-Framework/blob/master/src/test/java/com/github/thorbenkuck/scripting/test/BenchmarkTest.java