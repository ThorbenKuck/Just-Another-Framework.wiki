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
 - Java-Code-Execution (how lon did java need for this)

### Results:

| Script-Creation | Script-Execution | Java-Execution  |
| :-------------: |:---------:| :-------:|
| 627 millis      | 22 millis | 1 millis |
| 384 millis      | 15 millis | 1 millis |
| 360 millis      | 8 millis  | 0 millis |
| 239 millis      | 6 millis  | 0 millis |
| 198 millis      | 7 millis  | 0 millis |
| 217 millis      | 4 millis  | 0 millis |
| 179 millis      | 5 millis  | 0 millis |
| 193 millis      | 4 millis  | 0 millis |
| 180 millis      | 5 millis  | 0 millis |
| 191 millis      | 5 millis  | 1 millis |