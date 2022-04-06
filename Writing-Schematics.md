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
Class definitions and their members can be marked with attributes which change the behaviour of the parser and resolver. Attributes are declared before the definition of what they are attributing between a pair of square brackets and are separated by commas `[attribute1, attribute2, ...]`.

```java
[exact]
class MyClass {

    Object usefulField;

    [discard]
    String $methodName()
}
```

Here, the `exact` and `discard` attributes have been used as examples on `MyClass` and `methodName` respectively. All attributes and their usages are shown in the following table:

| Attribute | Usage | Description |
| - | - | - |
| `late` | `class`, `field`, `method` | Indicates that the class, field or method should not be resolved naturally. Late objects are resolved only when another object requests it. For example, by an out type or binding event (see Types and Binding Events). |
| `exact` | `class` | Indicates a class' members must match those defined in the schematic _exactly_. If a candidate class has one too few or many fields or methods, it will not be bound. |
| `certain` | `class` | Indicates that a class' resolution is _guaranteed_ to be successful. Certain classes are resolved first and cannot depend on uncertain classes (or their resolution will obviously fail). |
| `fuzzy` | `class` | Indicates a class should be resolved _fuzzily_. This means dexsearch will gather metrics about the _best_ or _closest_ match to the schematic-defined class, but will not bind this best match unless it would be matched had the class not been marked fuzzy. |
| `very_fuzzy` | `class` | Indicates a class should be resolved _very fuzzily_. This is the same as `fuzzy`, except the resolver will actually bind the closest match to the class, even if it would not have been bound non-fuzzily. |
| `expected` | `class` | Indicates that a class should not be bound to any other class than its expected class. See [Expected Bindings](#expected-bindings) |
| `discard` | `class`, `field`, `method` | Indicates the class, field or method should not be included in any mapping or code generation. Discarded objects are still allowed to be referenced in other parts of the schematic, however. |
| `optional` | `field`, `method` | Indicates that the field or method are not _required_ for a successful binding of the parent class. It is often sensible to combine this with `discard` as there is no guarantee optional members will be resolved. |
| `not` | `field`, `method` | Indicates this field or method should _not_ appear in the bound class for the parent class schematic. |
| `conserve` | `instruction` | Indicates this instruction should _not_ consume the instruction it binds to, allowing later instructions to match the same instruction as the one marked with `conserve`. See Method Bodies. |
| `strict` | `instruction` | Indicates this instruction's binding event _must_ be successful for the method containing it to successfully match. |
| `marker` | `none` | **Currently unsupported**. Indicates a marker who's member must be resolved after all previously declared members in the schematic and after all subsequently declared members. |

Note, attribute names are case insensitive.

#### Expected Bindings
If a class name is known to have a persistent name in a dex file across builds, the resolver can be notified to check an _expected_ class first.

```java
import android.content.Context;

class MainActivity expects com.example.ui.MainActivity {

   void $attachBaseContext(Context)
}
```

This will tell the resolver to attempt to bind `MainActivity` to `com.example.ui.MainActivity` before trying every other class. Normal binding will occur, that is `com.example.ui.MainActivity` must contain a method with exact name `attachBaseContext` which has exactly one argument of type `Context`.

If this initial expected binding fails _and_ the class is not marked with the `expected` attribute, dexsearch will attempt to bind `MainActivity` normally, as if the `expects` statement was not present.