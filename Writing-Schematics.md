The schematic language has a very similar syntax to Java. To create a schematic, a new text file is created.

A schematic file follows this format:

```
directive*

importStatement*

classDefinition*
```

Where `*` denotes 0 or more of the previous expression.

### Directives
Directives are statements at the start of a schematic file indicating certain rules to the parser and resolver. The following directives are currently available:

| Directive | Parameters | Description |
| - | - | - |
| option | `<name>` `<value>` | Sets the parser/resolver option with the given name to the given value. |

The available options are given below:

| Option | Values (default) | Description |
| - | - | - |
| `access_modifiers` | `strict\|loose` (`strict`) | When resolving classes, if `access_modifiers` is `strict`, classes and fields are required to have the same access modifiers as declared in the schematic. |

### Import Statements
To make writing schematics easier, you can declare type name aliases (_import_ types) at the top of the schematic file. Adding these statements, for example,

```java
import java.lang.String;
import java.io.InputStream;
```

tells the schematic parser to resolve `String` to `java.lang.String` and `InputStream` to `java.io.InputStream`.

### Class Definitions
The main content of a schematic file will likely be the class definitions. These declare patterns to search for within a given set of dex files. Classes are defined almost exactly as in Java but fields must be declared before methods.

A simple example is shown here:

```java
import java.lang.String;
import java.io.InputStream;

class MyClass {
   
    String filePath;
    String parentFilePath;

    InputStream open()
}
```

This class definition will tell dexsearch to find any class in the given dex files which at least has two fields of type `String` and one method with return type `InputStream` (which are mapped to `java.lang.String` and `java.io.InputStream` respectively by the import statements).

It is important to note that the field and method names are **not** enforced here (i.e. they do not have to be `filePath`, `parentFilePath` and `open` in the matched class found in the dex file). To enforce field/method names, they must be prefixed by a `$` as follows:

```java
class MyClass {

    String $filePath;
    String $parentFilePath;

    InputStream $open()
}
```

#### Access Modifiers
Access modifiers for classes, fields and methods can be declared as in Java:

```java
public class MyClass {

    private String $filePath;
    public String $parentFilePath;

    static InputStream $open()
}
```

These are _ignored_ if the `access_modifiers` option is set to `loose`. The `class` keyword can also be substituted for `interface` or `enum` (e.g. `interface MyInterface { ...`).

#### Attributes
Class definitions and their members can be marked with attributes which change the behaviour of the parser and resolver. Attributes are declared before the definition of what they are attributing between a pair of `[]` and are separated by commas:

```java
[exact]
class MyClass {

    Object usefulField;

    [discard]
    String $persistentMethodName()
}
```

Here, we are searching for a class with exactly one field of type `Object` and one `String` method with a name `persistentMethodName` that we know. The `exact` attribute attached to `MyClass` **TBC...**