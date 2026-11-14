The rules of the [method stereotypes](https://github.com/srcML/stereocode/wiki/Method-Stereotypes), the [free-function stereotypes](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes), and the [class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) hold in Python as in every language of Stereocode. This page gives the forms that the facts of these rules take in Python, the built-in lists that Stereocode reads for Python, and one labeled example of each stereotype. The page [Python and JavaScript](https://github.com/srcML/stereocode/wiki/Python-and-JavaScript) states in full how Stereocode reads data members, types, returned values, and calls in Python.

# Language Facts

* A method reaches its object through its first parameter, named `self` by convention. Every name that a method reaches through the object is a data member, unless the class or an ancestor in the archive defines a method or a class of that name.
* A function without a return annotation returns `None` when no `return` gives a value and `bool` when each returned expression is Boolean by its form. Its return type is otherwise unknown. An unknown type counts as primitive.
* A call of a class creates an object, also under a CapWords name that no free function of the archive has.
* `__init__` and `__new__` get *constructor*, while `__del__` gets *destructor*. Python has no copy constructor.
* A body that holds only comments, a docstring, `pass`, and `...` is empty.
* The functions at the top level of a file, the static methods, and the class methods get the free-function stereotypes with the option `-f`.

# Built-in Lists

Stereocode reads four built-in lists for Python. The list files of the options `-p`, `-c`, `-s`, and `-q` add entries to these lists under the section `[Python]`, as the [README](https://github.com/srcML/stereocode#list-files) states. Each list below opens with a click.

<details>
<summary>Primitive types (12 entries)</summary>

A type of this list makes no method a *collaborator* and no return type of a *factory*.

`Any`, `bool`, `bytearray`, `bytes`, `complex`, `float`, `int`, `Literal`, `None`, `NoneType`, `object`, `str`

</details>

<details>
<summary>Ignored calls (26 entries)</summary>

The rules ignore a call of these names. A name without a qualifier, such as `print`, is ignored only as the whole name of a call.

`bool`, `breakpoint`, `bytearray`, `bytes`, `complex`, `dict`, `enumerate`, `exit`, `float`, `frozenset`, `int`, `isinstance`, `issubclass`, `len`, `list`, `print`, `quit`, `range`, `repr`, `reversed`, `set`, `str`, `sys.exit`, `tuple`, `type`, `zip`

</details>

<details>
<summary>Specifiers and containers (44 entries)</summary>

Stereocode strips these entries from a written type before it reads the names of the type. A container counts by the types of its elements. Each entry is a regular expression, such as `\.\.\.` for `...`.

`<`, `>`, `\.\.\.`, `\|`, `AbstractSet`, `Annotated`, `AsyncGenerator`, `AsyncIterable`, `AsyncIterator`, `Awaitable`, `Callable`, `ChainMap`, `ClassVar`, `Collection`, `Coroutine`, `Counter`, `DefaultDict`, `defaultdict`, `Deque`, `deque`, `Dict`, `dict`, `Final`, `FrozenSet`, `frozenset`, `Generator`, `Iterable`, `Iterator`, `List`, `list`, `Mapping`, `MutableMapping`, `MutableSequence`, `MutableSet`, `Optional`, `OrderedDict`, `Sequence`, `Set`, `set`, `Tuple`, `tuple`, `Type`, `type`, `Union`

</details>

<details>
<summary>Query methods (66 entries)</summary>

A call of these methods only reads the variable that the call is on.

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
