The rules of the [method stereotypes](https://github.com/srcML/stereocode/wiki/Method-Stereotypes), the [free-function stereotypes](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes), and the [class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) hold in C# as in every language of Stereocode. This page gives the forms that the facts of these rules take in C#, the built-in lists that Stereocode reads for C#, and one labeled example of each stereotype. The section [Data Members and Calls](https://github.com/srcML/stereocode/wiki/Method-Stereotypes#data-members-and-calls) states in full how Stereocode reads data members, types, returned values, and calls in C#.

# Language Facts

* A method reaches its object through `this`. The accessors `get` and `set` of a property are methods of the class. The hidden `value` of a setter counts as a parameter.
* A parameter shares its object with the caller when it is a `ref` or `out` parameter or a parameter of a class type, also with the modifier `in`. A struct or an enum of the archive passed by value is a copy.
* A method with the specifier `async` returns the value of its task. `Task` thus counts as void and `Task<T>` as `T`.
* An event without accessors is a data member of its delegate type.
* A call without an object to a method that no type of the archive defines is a call to the object itself when its name is an accessor of `object` with its number of arguments, namely `Equals`, `GetHashCode`, `ToString`, `GetType`, or `MemberwiseClone`. The same holds when the class has a parent outside the archive.
* A function among the top-level statements of a program is a free function. Structs and interfaces get their stereotypes with the options `-t` and `-i`.

# Built-in Lists

Stereocode reads four built-in lists for C#. The list files of the options `-p`, `-c`, `-s`, and `-q` add entries to these lists under the section `[C#]`, as the [README](https://github.com/srcML/stereocode#list-files) states. Each list below opens with a click.

<details>
<summary>Primitive types (37 entries)</summary>

A type of this list makes no method a *collaborator* and no return type of a *factory*.

`bool`, `Boolean`, `Byte`, `byte`, `Char`, `char`, `Decimal`, `decimal`, `Double`, `double`, `float`, `Half`, `int`, `Int128`, `Int16`, `Int32`, `Int64`, `IntPtr`, `long`, `nint`, `nuint`, `SByte`, `sbyte`, `short`, `Single`, `String`, `string`, `uint`, `UInt128`, `UInt16`, `UInt32`, `UInt64`, `UIntPtr`, `ulong`, `ushort`, `Void`, `void`

</details>

<details>
<summary>Ignored calls (8 entries)</summary>

The rules ignore a call of these names, also after a qualifier, as `std::exit` for `exit` and `System.Console.WriteLine` for `Console.WriteLine`.

`Console.Error.WriteLine`, `Console.Write`, `Console.WriteLine`, `Debug.Assert`, `Debug.WriteLine`, `Environment.Exit`, `nameof`, `Trace.WriteLine`

</details>

<details>
<summary>Specifiers and containers (62 entries)</summary>

Stereocode strips these entries from a written type before it reads the names of the type. A container counts by the types of its elements. Each entry is a regular expression, such as `\.\.\.` for `...`.

`<`, `>`, `\*`, `\?`, `abstract`, `async`, `BitArray`, `BlockingCollection`, `ConcurrentBag`, `ConcurrentDictionary`, `ConcurrentQueue`, `ConcurrentStack`, `const`, `Dictionary`, `event`, `explicit`, `extern`, `HashSet`, `HybridDictionary`, `ICollection(?=<)`, `IEnumerable(?=<)`, `IList(?=<)`, `implicit`, `in`, `internal`, `IReadOnlyCollection`, `IReadOnlyList`, `ISet`, `KeyedCollection`, `LinkedList`, `List`, `NameValueCollection`, `new`, `Nullable(?=<)`, `OrderedDictionary`, `out`, `override`, `params`, `partial`, `private`, `protected`, `public`, `Queue`, `readonly`, `ReadOnlyCollection`, `ReadOnlyDictionary`, `ref`, `required`, `scoped`, `sealed`, `SortedList`, `SortedSet`, `Stack`, `static`, `StringCollection`, `StringDictionary`, `this`, `Tuple`, `unsafe`, `ValueTuple`, `virtual`, `volatile`

</details>

<details>
<summary>Query methods (9 entries)</summary>

A call of these methods only reads the variable that the call is on. An entry with a slash, such as `GetValue/1`, holds only for that number of arguments.

`Contains`, `ContainsKey`, `Count`, `Equals`, `GetHashCode`, `GetType`, `GetValue/1`, `ToString`, `TryGetValue`

</details>

# Examples

Each example below is the declaration of an element from the stereotype cases of Stereocode, whose expected stereotypes are written by hand in `@stereotype` comments. Each link opens the case on the branch `develop`. The second column gives every stereotype of the element. A stereotype without an example has no case in C#.

### Methods

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *get* | `get` | [`public override int Count() { return count; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/inherited_calls.cs#L48) |
| *predicate* | `predicate` | [`get { return (bool)GetValue(IsOpenProperty); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/calls_to_parents_outside_archive.cs#L93) |
| *property* | `property` | [`string Describe() { return this.ToString(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/calls_to_parents_outside_archive.cs#L77) |
| *void-accessor* | `void-accessor` | [`void PeekOut(out int r) { r = x; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/parameters.cs#L13) |
| *set* | `set` | [`void Store(int value) { buffer![0] = value; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/null_forgiving_operator.cs#L20) |
| *command* | `command` | [`public void Increment() { count++; steps++; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L64) |
| *non-void-command* | `non-void-command` | [`public int Padded() { return Width("a", "b"); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/overloaded_calls.cs#L94) |
| *factory* | `factory collaborator stateless` | [`public Widget Make() { return new Widget(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures_large_lazy.cs#L25) |
| *collaborator* | `predicate collaborator` | [`public bool IsLast() { return next == null; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/inherited_field_types.cs#L20) |
| *controller* | `controller` | [`void AfterCallThenDot() { Current()?.y.Z(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/null_conditional_chains.cs#L35) |
| *wrapper* | `wrapper` | [`public void FireIfSet() { onFire?.Invoke(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/called_variables.cs#L19) |
| *incidental* | `incidental` | [`public int[] Numbers() { return new int[3]; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/object_creations.cs#L25) |
| *stateless* | `controller stateless` | [`void Trim(Node other) { other.Name!.Trim(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/null_forgiving_operator.cs#L49) |
| *empty* | `empty` | [`public void Close() { /* nothing to release */ }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/method_degenerate.cs#L20) |
| *constructor* | `constructor` | [`protected Shape(int count) { sides = count; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/declarations.cs#L9) |
| *copy-constructor* | `copy-constructor` | [`public Matrix(Matrix other) { rows = other.rows; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/method_creational.cs#L14) |
| *destructor* | `destructor` | [`~Matrix() { }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/method_creational.cs#L17) |
| *unclassified* | `unclassified` | [`public void PrintOwner()`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/interpolated_strings.cs#L13) |

TABLE 1. Examples of the method stereotypes in C#.

### Free functions

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *main* | `main` | [`public static void Main(string[] args) { Report(args.Length); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/free_functions.cs#L37) |
| *predicate* | `predicate` | [`public static bool IsEven(int value) { return value % 2 == 0; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/free_functions.cs#L9) |
| *property* | `property` | [`static int Thrice(int x) { return x * 3; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/top_level_statements.cs#L8) |
| *global-command* | `global-command` | [`public static void Hit(int n) { hits += n; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/static_fields.cs#L32) |
| *command* | `command` | [`public static void Touch(Node p) { p?.y?.Z(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/null_conditional_chains.cs#L41) |
| *factory* | `property factory` | [`public static Widget MakeWidget(int style) { Widget widget = new Widget(style...`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/free_functions.cs#L21) |
| *literal* | `literal` | [`public static int Answer() { return 42; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/free_functions.cs#L24) |
| *wrapper* | `wrapper` | [`public static void Run(Action action) { action(); }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/called_variables.cs#L54) |
| *empty* | `empty` | [`public static void Noop(int value) { }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/free_functions.cs#L30) |
| *unclassified* | `unclassified` | [`static void ResetPlain(Holder h) { h = null; }`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/parameters.cs#L11) |

TABLE 2. Examples of the free-function stereotypes in C#, which the option `-f` assigns.

### Types

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *boundary* | `boundary` | [`public class Exporter`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L74) |
| *commander* | `commander small-class` | [`public abstract partial class Job`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/partial_classes.cs#L4) |
| *controller* | `controller` | [`public class Spooler`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L104) |
| *data-class* | `data-class` | [`public class Account`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/comment_after_code.cs#L4) |
| *data-interface* | `data-provider data-interface small-interface` | [`public interface IChain`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures.cs#L21) |
| *data-provider* | `data-provider` | [`public class Circle`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L37) |
| *data-struct* | `data-provider data-struct small-struct` | [`private struct Pair`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/nested_types.cs#L27) |
| *degenerate* | `entity degenerate` | [`public class Plugin`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L159) |
| *empty* | `empty` | [`public interface IShape`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures.cs#L14) |
| *entity* | `entity boundary` | [`public class Measure`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L5) |
| *factory* | `factory controller` | [`public class WidgetFactory`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L89) |
| *large-class* | `large-class` | [`public class Box`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_large.cs#L14) |
| *large-interface* | `large-interface` | [`public interface IShape`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures_large_lazy.cs#L49) |
| *large-struct* | `large-struct` | [`public struct Frame`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures_large_lazy.cs#L11) |
| *lazy-class* | `lazy-class` | [`public class Settings`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L137) |
| *lazy-interface* | `data-provider lazy-interface` | [`public interface ILazy`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures_large_lazy.cs#L69) |
| *lazy-struct* | `lazy-struct` | [`public struct Slot`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures_large_lazy.cs#L30) |
| *minimal-entity* | `minimal-entity commander` | [`public class Counter`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L55) |
| *pure-controller* | `pure-controller` | [`public class Dispatcher`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_stereotypes.cs#L122) |
| *small-class* | `small-class` | [`class Clock`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/lambdas.cs#L6) |
| *small-interface* | `data-provider data-interface small-interface` | [`public interface IChain`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/structures.cs#L21) |
| *small-struct* | `data-provider data-struct small-struct` | [`private struct Pair`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/nested_types.cs#L27) |
| *unclassified* | `unclassified` | [`public class Large22`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/csharp/class_large.cs#L47) |

TABLE 3. Examples of the class stereotypes in C#, where *large-class*, *lazy-class*, *data-class*, and *small-class* of a type of another kind take that kind in place of `class`, such as `data-struct`.
