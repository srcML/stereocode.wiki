The rules of the [method stereotypes](https://github.com/srcML/stereocode/wiki/Method-Stereotypes), the [free-function stereotypes](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes), and the [class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) hold in Python as in every language of Stereocode. The section [Data Members and Calls](https://github.com/srcML/stereocode/wiki/Method-Stereotypes#data-members-and-calls) of the method stereotypes states the conventions by which Stereocode determines the facts of these rules in every language. Python code need not declare the data members of a class or the types of its variables. The section Language Facts therefore replaces or adds to these conventions for Python. This page also gives the built-in lists that Stereocode reads for Python and one labeled example of each stereotype.

# Language Facts

### Classes and functions

* Every named class outside the bodies of functions is a type. Its parents are the positional entries of the list after its name, while a keyword entry such as `metaclass=Meta` is no parent.
* Since every Python type is a class, the options of structs, interfaces, unions, and enums (`-t`, `-i`, `-u`, and `-e`) select nothing in Python.
* A function directly in the body of a class is a method, unless the decorator `@staticmethod` or `@classmethod` marks a static method or a class method. `__init__` and `__new__` get the stereotype *constructor*, while `__del__` gets *destructor*. Python has no copy constructor.
* With `-f`, the functions at the top level of a file, the static methods, and the class methods get the stereotypes of free functions. A free function named `main` gets *main*. The first parameter of a class method stands for the class. A name reached through this parameter, such as `cls.count`, is a global of the class.
* A body is empty when it holds nothing but comments, a docstring, `pass`, and `...`.
* A class defined in a function is a local class and gets no stereotype.

### Data members

* A method accesses its object through its first parameter, named `self` by convention. This parameter counts as no parameter in the rules.
* Every name that a method reaches through the object, such as `self.total`, is a data member of the class, unless the class or an ancestor in the archive defines a method or a class of that name. The body of a class declares further data members, namely its annotated names other than those of `ClassVar`, such as `total: int`.
* A name that the body of a class assigns outside its methods, such as `count = 0`, is a global of the class. The code reaches such a global through the name of the class, while `self.count` names a data member, also where the body of the class assigns a default value to the name.
* A property, which a decorator such as `@property` or `@<name>.setter` marks, is a method with stereotypes of its own. For the other methods, the name of a property is a data member. `self.area` thus reads a data member where `area` is a property.
* Since srcML marks an f-string as one literal, Stereocode reads the names in its placeholders from the text. `f"{self.total}"` thus reads the data member `total`.

### Types and variables

* The type of a parameter, a local variable, a data member, or a returned value is the type that its annotation names. Without an annotation, a variable that the code assigns a newly created object has the class of that object. A data member assigned an annotated parameter has the type of that parameter. Any other type is unknown. An unknown type counts as primitive and thus makes no method a *collaborator*.
* The return annotation `None` is void, while `bool` is Boolean.
* Every parameter other than the object shares its object with the caller, unless its annotation names a primitive type or the parameter gathers arguments, as `*args` and `**kwargs` do. A write through a shared parameter changes an object of the caller, as does a call on the parameter unless its method is a query method.
* A write through a member or an index of a parameter or a local variable, such as `p.x = 1` or `p[i] = 1`, changes the object that the variable refers to.
* A local variable is a name that the body assigns, such as the target of an assignment, of a `for` loop, of a `with ... as`, of an `except ... as`, of a comprehension, or of the walrus operator. The scope of a local variable is the whole body of the function. A name that a `global` statement of the function declares is the global of that name.
* The parameters and the local variables of a nested function or a lambda are local variables of the enclosing function.
* A variable at the top level of a file is a global of the module of the file. A name without a qualifier refers only to the globals of its own file, while code in another file accesses a global through the name of the module, such as `settings.level`. An imported name is no variable.
* The globals of `__init__.py` are the globals of its package. Functions and classes are no variables. A call on a global changes the global unless its method is a query method, since Python has no constant globals.
* A write to a variable of another class, such as `Other.count = 1`, makes the method a *collaborator*, while a write to a variable of a module, such as `settings.debug = True`, does not.

### Returned values

* An expression is Boolean by its form when it is a Boolean literal, a negation, a comparison, a call of a built-in function that tests its argument, such as `isinstance`, or a call of a method of a built-in type that tests its object, such as `startswith`. A conjunction, a disjunction, or a conditional expression is Boolean by its form when each of its results is Boolean by its form. The value of any other call is not Boolean by its form, since the called function may return any value.
* A `yield` with a value counts as a return of that value, while a `yield` in a nested function or a lambda returns no value of the enclosing function. `return None` counts as a `return` without a value.
* A function without a return annotation returns `void` when no `return` and no `yield` gives a value. Otherwise, such a function returns a Boolean when each returned expression is Boolean by its form and the class of an object when it returns an object that it creates. Any other such function returns an unknown type.

### Calls

* `self.m()` calls a method of the object, unless `m` names a data member of the class and no method of the class or of its ancestors has that name. `self.on_fire()` of a data member that stores a function is thus a call of a variable. A static method or a class method called through the object is a call of a free function.
* `super().m()` calls a method of a parent, as does a call under the name of the class or of a parent with the object as its first argument, such as `Base.reset(self)` or `dict.__setitem__(self, key, value)`. The class `object` is a parent of every class.
* `self.__repr__()` and `self.__eq__(other)` read the object where no class of the archive defines the method, since these methods are accessors of the root class `object`. `self.get(key)` in a subclass of `dict` reads the object as well, since `get` is a query method and `dict` lies outside the archive.
* `f()`, `module.f()`, and `cls.f()` are calls of free functions, as is `Name.f()` without the object as its first argument.
* A call creates an object, as `new` does in the other languages, when its name, alone or after the names of modules, is a class of the archive or follows the CapWords convention of class names without naming a free function of the archive. `raise ValueError("x")` thus holds a constructor call. `cls(x)` in a class method, `type(x)()`, and `x.__class__()` create objects as well.
* A name called on the object creates an object only where the name is a class of the archive or a CapWords variable of the class, such as `self.RequestHandlerClass()`. A name called on a data member, a local variable, a parameter, a global, or an element of a variable, such as `Parse` of `self.parser.Parse(data)`, never creates an object.
* A call of a variable whose type is a class of the archive counts as a call to `__call__` of that class.

# Built-in Lists

Stereocode reads four built-in lists for Python. The list files of the options `-p`, `-c`, `-s`, and `-q` add entries to these lists under the section `[Python]`, as the [README](https://github.com/srcML/stereocode#list-files) states. Each list below opens with a click.

<details>
<summary>Primitive types (12 entries)</summary>

A type of this list makes no method a *collaborator* and no return type of a *factory*.

`Any`, `bool`, `bytearray`, `bytes`, `complex`, `float`, `int`, `Literal`, `None`, `NoneType`, `object`, `str`

</details>

<details>
<summary>Ignored calls (26 entries)</summary>

The rules ignore a call of these names. Besides the calls that only report or end the program, such as `print` and `sys.exit`, the list holds the built-in functions that stand for an operator, a cast, or the header of a loop in the other languages, such as `len` and `range`. A name without a qualifier, such as `print`, is ignored only as the whole name of a call. `cache.set(key)` thus remains a call on `cache`. Other built-in functions, such as `sorted` and `open`, are calls of free functions.

`bool`, `breakpoint`, `bytearray`, `bytes`, `complex`, `dict`, `enumerate`, `exit`, `float`, `frozenset`, `int`, `isinstance`, `issubclass`, `len`, `list`, `print`, `quit`, `range`, `repr`, `reversed`, `set`, `str`, `sys.exit`, `tuple`, `type`, `zip`

</details>

<details>
<summary>Specifiers and containers (44 entries)</summary>

Stereocode strips these entries from a written type before it reads the names of the type. A wrapper or a container thus counts by the types in its arguments, such as `Engine` of `Optional[Engine]` or `list[Engine]`. Each entry is a regular expression, such as `\.\.\.` for `...`.

`<`, `>`, `\.\.\.`, `\|`, `AbstractSet`, `Annotated`, `AsyncGenerator`, `AsyncIterable`, `AsyncIterator`, `Awaitable`, `Callable`, `ChainMap`, `ClassVar`, `Collection`, `Coroutine`, `Counter`, `DefaultDict`, `defaultdict`, `Deque`, `deque`, `Dict`, `dict`, `Final`, `FrozenSet`, `frozenset`, `Generator`, `Iterable`, `Iterator`, `List`, `list`, `Mapping`, `MutableMapping`, `MutableSequence`, `MutableSet`, `Optional`, `OrderedDict`, `Sequence`, `Set`, `set`, `Tuple`, `tuple`, `Type`, `type`, `Union`

</details>

<details>
<summary>Query methods (66 entries)</summary>

A call of these methods only reads the variable that the call is on. The list holds the methods of the immutable types `str`, `bytes`, `int`, `float`, `tuple`, and `frozenset` and the methods of `list`, `dict`, and `set` that change nothing.

`as_integer_ratio`, `bit_count`, `bit_length`, `capitalize`, `casefold`, `center`, `conjugate`, `copy`, `count`, `decode`, `difference`, `encode`, `endswith`, `expandtabs`, `find`, `format`, `format_map`, `get`, `hex`, `index`, `intersection`, `is_integer`, `isalnum`, `isalpha`, `isascii`, `isdecimal`, `isdigit`, `isdisjoint`, `isidentifier`, `islower`, `isnumeric`, `isprintable`, `isspace`, `issubset`, `issuperset`, `istitle`, `isupper`, `items`, `join`, `keys`, `ljust`, `lower`, `lstrip`, `partition`, `removeprefix`, `removesuffix`, `replace`, `rfind`, `rindex`, `rjust`, `rpartition`, `rsplit`, `rstrip`, `split`, `splitlines`, `startswith`, `strip`, `swapcase`, `symmetric_difference`, `title`, `to_bytes`, `translate`, `union`, `upper`, `values`, `zfill`

</details>

# Examples

Each example below is the declaration of an element from the stereotype cases of Stereocode, whose expected stereotypes are written by hand in `@stereotype` comments. Each link opens the case on the branch `develop`. The second column gives every stereotype of the element. A stereotype without an example has no case in Python.

### Methods

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *get* | `get` | [`def is_calibrated(self) -> bool:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_accessors.py#L14) |
| *predicate* | `predicate` | [`def is_larger(self, other: "Garage") -> bool:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/types.py#L74) |
| *property* | `property` | [`def ring(self, width: float) -> float:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/data_members.py#L165) |
| *void-accessor* | `void-accessor` | [`def read_celsius(self, values: list[float]) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_accessors.py#L27) |
| *set* | `set` | [`def set_radius(self, radius: float) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L62) |
| *command* | `command` | [`def withdraw(self, amount: int) -> "Account":`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_mutators.py#L24) |
| *non-void-command* | `non-void-command` | [`def make_handler(self):`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_creational.py#L107) |
| *factory* | `factory stateless` | [`def make_square(self, count: int) -> "Matrix":`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_creational.py#L23) |
| *collaborator* | `get collaborator` | [`def get_pages(self, printer: Printer) -> int:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L97) |
| *controller* | `controller` | [`def send_first(self, printer: Printer) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L136) |
| *wrapper* | `wrapper` | [`def announce(self) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_collaborational.py#L16) |
| *incidental* | `incidental` | [`def greeting(self, name: str) -> str:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/strings.py#L29) |
| *stateless* | `stateless` | [`def fail(self):`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/calls.py#L121) |
| *empty* | `empty` | [`def refresh(self) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_degenerate.py#L21) |
| *constructor* | `constructor` | [`def __init__(self, celsius: float):`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_accessors.py#L5) |
| *copy-constructor* | No case | |
| *destructor* | `destructor` | [`def __del__(self):`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/method_creational.py#L14) |
| *unclassified* | `unclassified` | [`def detach(self, other):`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/uses_of_self.py#L50) |

TABLE 1. Examples of the method stereotypes in Python.

### Free functions

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *main* | `main` | [`def main() -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L129) |
| *predicate* | `predicate` | [`def is_even(value: int) -> bool:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L8) |
| *property* | `property` | [`def perimeter(side: float, sides: int) -> float:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L142) |
| *global-command* | `global-command` | [`def resize(cls, count: int) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L181) |
| *command* | `command` | [`def fill(values: list[int], value: int) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L26) |
| *factory* | `property factory` | [`def make_widget(style: int) -> Widget:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L31) |
| *literal* | `literal` | [`def path_separator():`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/module_globals/app.py#L31) |
| *wrapper* | `wrapper` | [`def report(value: int) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L42) |
| *empty* | `empty` | [`def noop(value: int) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L47) |
| *unclassified* | `unclassified` | [`def show(value: int) -> None:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/free_functions.py#L53) |

TABLE 2. Examples of the free-function stereotypes in Python, which the option `-f` assigns.

### Types

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *boundary* | `boundary` | [`class Exporter:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L92) |
| *commander* | `minimal-entity commander` | [`class Counter:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L67) |
| *controller* | `controller` | [`class Spooler:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L131) |
| *data-class* | `data-class` | [`class Pair:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L226) |
| *data-provider* | `data-provider` | [`class Circle:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L45) |
| *degenerate* | `entity degenerate` | [`class Plugin:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L198) |
| *empty* | `empty` | [`class Tag:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L261) |
| *entity* | `entity boundary` | [`class Measure:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L5) |
| *factory* | `factory controller` | [`class WidgetFactory:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L110) |
| *lazy-class* | `lazy-class` | [`class Settings:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L171) |
| *minimal-entity* | `minimal-entity commander` | [`class Counter:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L67) |
| *pure-controller* | `pure-controller` | [`class Dispatcher:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/class_stereotypes.py#L153) |
| *small-class* | `data-class small-class` | [`class Account:`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/python/comment_output.py#L4) |

TABLE 3. Examples of the class stereotypes in Python, where *large-class*, *lazy-class*, *data-class*, and *small-class* of a type of another kind take that kind in place of `class`, such as `data-struct`.
