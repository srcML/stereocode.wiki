The rules of the [method stereotypes](https://github.com/srcML/stereocode/wiki/Method-Stereotypes), the [free-function stereotypes](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes), and the [class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) hold in Java as in every language of Stereocode. This page gives the forms that the facts of these rules take in Java, the built-in lists that Stereocode reads for Java, and one labeled example of each stereotype. The section [Data Members and Calls](https://github.com/srcML/stereocode/wiki/Method-Stereotypes#data-members-and-calls) states in full how Stereocode reads data members, types, returned values, and calls in Java.

# Language Facts

* A method reaches its object through `this`. A member class without `static` counts the data members of its enclosing instances as its own, while `Outer.this` names the enclosing instance of the class `Outer`.
* A parameter of a type that is not primitive shares its object with the caller, as does a variadic parameter such as `int... out`.
* Each component of a record has an accessor of its name. Each method of the body of an enum constant counts as a method of the enum.
* Inside a local or an anonymous class, `this` and `super` name the object of that class. `new Runnable() { }` creates an object.
* A call without an object to a method that no type of the archive defines is a call to the object itself when its name is an accessor of `Object` with its number of arguments, namely `equals`, `hashCode`, `toString`, `getClass`, or `clone`. The same holds when the class has a parent outside the archive.
* Interfaces and enums get their stereotypes with the options `-i` and `-e`.

# Built-in Lists

Stereocode reads four built-in lists for Java. The list files of the options `-p`, `-c`, `-s`, and `-q` add entries to these lists under the section `[Java]`, as the [README](https://github.com/srcML/stereocode#list-files) states. Each list below opens with a click.

<details>
<summary>Primitive types (19 entries)</summary>

A type of this list makes no method a *collaborator* and no return type of a *factory*.

`Boolean`, `boolean`, `Byte`, `byte`, `char`, `Character`, `Double`, `double`, `Float`, `float`, `int`, `Integer`, `Long`, `long`, `Short`, `short`, `String`, `Void`, `void`

</details>

<details>
<summary>Ignored calls (5 entries)</summary>

The rules ignore a call of these names, also after a qualifier, as `std::exit` for `exit` and `System.Console.WriteLine` for `Console.WriteLine`.

`System.err.println`, `System.exit`, `System.out.print`, `System.out.printf`, `System.out.println`

</details>

<details>
<summary>Specifiers and containers (44 entries)</summary>

Stereocode strips these entries from a written type before it reads the names of the type. A container counts by the types of its elements. Each entry is a regular expression, such as `\.\.\.` for `...`.

`<`, `>`, `@\w+`, `\.\.\.`, `\?`, `abstract`, `ArrayDeque`, `ArrayList`, `Collection`, `default`, `Deque`, `EnumMap`, `EnumSet`, `extends`, `final`, `HashMap`, `HashSet`, `Hashtable`, `Iterable`, `Iterator`, `LinkedHashMap`, `LinkedHashSet`, `LinkedList`, `List`, `Map`, `native`, `PriorityQueue`, `private`, `protected`, `public`, `Queue`, `Set`, `SortedMap`, `SortedSet`, `Stack`, `static`, `strictfp`, `super`, `synchronized`, `transient`, `TreeMap`, `TreeSet`, `Vector`, `volatile`

</details>

<details>
<summary>Query methods (10 entries)</summary>

A call of these methods only reads the variable that the call is on.

`contains`, `containsKey`, `equals`, `get`, `getClass`, `hashCode`, `isEmpty`, `length`, `size`, `toString`

</details>

# Examples

Each example below is the declaration of an element from the stereotype cases of Stereocode, whose expected stereotypes are written by hand in `@stereotype` comments. Each link opens the case on the branch `develop`. The second column gives every stereotype of the element. A stereotype without an example has no case in Java.

### Methods

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *get* | `get` | [`public double getCelsius() { return celsius; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/method_accessors.java#L8) |
| *predicate* | `predicate` | [`boolean isZero(int i) { return arr[i] == 0; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/return_values.java#L24) |
| *property* | `property` | [`double offset() { return fahrenheit() - 32; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/calls_to_own_methods.java#L19) |
| *void-accessor* | `void-accessor` | [`void dequantize(int[] dataUnit, int iComp)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/wiki_accessors.java#L72) |
| *set* | `set` | [`void level(double value) { degrees = value; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/calls_to_own_methods.java#L42) |
| *command* | `command` | [`void fill() { level = capacity; capacity++; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L194) |
| *non-void-command* | `non-void-command` | [`default int twice() { return area() * 2; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures.java#L10) |
| *factory* | `factory collaborator stateless` | [`default Widget make() { return new Widget(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L25) |
| *collaborator* | `property collaborator` | [`int scaled(Scale scale) { return value * 2; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L10) |
| *controller* | `controller` | [`void paint(Widget widget) { widget.poke(level); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L57) |
| *wrapper* | `wrapper` | [`void copyToPart() { Store.shared().b = b; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/writes_through_call_results.java#L31) |
| *incidental* | `incidental` | [`void warn(int v) { System.err.println(v); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/calls.java#L10) |
| *stateless* | `controller stateless` | [`void run() { Flowable.just(1).subscribe(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/calls.java#L7) |
| *empty* | `empty` | [`public void close() { /* nothing to release */ }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/method_degenerate.java#L19) |
| *constructor* | `constructor` | [`protected Shape(int count) { sides = count; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/declarations.java#L7) |
| *copy-constructor* | `copy-constructor` | [`Vertex(Vertex other) { kind = other.kind; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/constructors.java#L28) |
| *destructor* | No case | |
| *unclassified* | `unclassified` | [`void print() { System.out.println(count); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/method_unclassified.java#L9) |

TABLE 1. Examples of the method stereotypes in Java.

### Free functions

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *main* | `main` | [`public static void main(String[] args) { report(args.length); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/free_functions.java#L36) |
| *predicate* | `predicate` | [`public static boolean isEven(int value) { return value % 2 == 0; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/free_functions.java#L8) |
| *property* | `property` | [`static int twice(int value) { return 2 * value; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/comment_output.java#L14) |
| *global-command* | `global-command` | [`static void reset() { shown = 0; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/literal_free_functions.java#L14) |
| *command* | `command` | [`static void paramCStyle(int a[]) { a[0] = 1; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/arrays.java#L11) |
| *factory* | `property factory` | [`static Stack create(int start) { Stack made = new Stack(start); return made; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/classes_named_like_containers.java#L12) |
| *literal* | `literal` | [`public static int answer() { return 42; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/free_functions.java#L23) |
| *wrapper* | `wrapper` | [`static void show() { Journal.write(NAME); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/literal_free_functions.java#L11) |
| *empty* | `empty` | [`public static void noop(int value) { }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/free_functions.java#L29) |
| *unclassified* | `unclassified` | [`public static void print(int value) { System.out.println(value); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/free_functions.java#L33) |

TABLE 2. Examples of the free-function stereotypes in Java, which the option `-f` assigns.

### Types

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *boundary* | `boundary` | [`class Exporter`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L70) |
| *commander* | `commander small-interface` | [`interface Shape`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures.java#L5) |
| *controller* | `controller` | [`class Spooler`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L98) |
| *data-class* | `data-class` | [`class Pair`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L171) |
| *data-enum* | `data-provider data-enum small-enum` | [`enum Level`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures.java#L36) |
| *data-interface* | `data-provider data-interface small-interface` | [`interface Chain`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures.java#L29) |
| *data-provider* | `data-provider` | [`class Circle`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L35) |
| *data-record* | `data-provider data-record small-record` | [`record Size(int width)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures.java#L48) |
| *degenerate* | `degenerate small-record` | [`record Pair(int left, int right)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures.java#L22) |
| *empty* | `empty` | [`class Tag`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L198) |
| *entity* | `entity boundary` | [`class Measure`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L5) |
| *factory* | `factory controller` | [`class WidgetFactory`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L84) |
| *large-class* | `large-class` | [`class Box`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_large.java#L12) |
| *large-enum* | `large-enum` | [`enum Mode`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L45) |
| *large-interface* | `large-interface` | [`interface Shape`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L10) |
| *large-record* | `large-record` | [`record Track(int width, java.util.List<String> items)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L85) |
| *lazy-class* | `lazy-class` | [`class Settings`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L129) |
| *lazy-enum* | `lazy-enum` | [`enum Phase`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L65) |
| *lazy-interface* | `data-provider lazy-interface` | [`interface Lazy`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L29) |
| *lazy-record* | `data-provider lazy-record small-record` | [`record Trail(int length)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/structures_large_lazy.java#L100) |
| *minimal-entity* | `minimal-entity commander` | [`class Counter`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L52) |
| *pure-controller* | `pure-controller` | [`class Dispatcher`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_stereotypes.java#L115) |
| *small-class* | `small-class` | [`class Clock`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/lambdas.java#L25) |
| *small-enum* | `data-provider small-enum` | [`enum Mode { ON, OFF;`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/nested_types.java#L32) |
| *small-interface* | `degenerate small-interface` | [`interface Visitor`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/nested_types.java#L37) |
| *small-record* | `data-provider small-record` | [`record Pair(int left, int right)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/records.java#L10) |
| *unclassified* | `unclassified` | [`class Large22`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/java/class_large.java#L44) |

TABLE 3. Examples of the class stereotypes in Java, where *large-class*, *lazy-class*, *data-class*, and *small-class* of a type of another kind take that kind in place of `class`, such as `data-struct`.
