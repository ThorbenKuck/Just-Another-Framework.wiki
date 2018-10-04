Can be access by stating the following:

    import com.github.thorbenkuck.scripting.io.IOModule;
    //...
    Package package = IOModule.getPackage();

## Contains

#### PrintFunction ("print")

This functions prints out every argument, that is provided at [Run-Time][2]. Does not end with a new line

Exists the Script parsing, if no arguments are provided within the script.

**Type**: [Function][1]    
**Parameters**: At least 1    
**Use**:

    print("a", "b");

**Result**:

    ab

**Java equivalent**:

    System.out.print();

#### PrintLineFunction ("println")

This functions prints out every argument, that is provided at [Run-Time][2]. Last output will always be a \n.

**Type**: [Function][1]    
**Parameters**: non required    
**Use**:

    println("a", "b");

**Result**:

    ab\n

**Java equivalent**:

    System.out.println();


  [1]: https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Functions
  [2]: https://github.com/ThorbenKuck/Just-Another-Framework/wiki/Run-Time