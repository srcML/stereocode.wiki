The stereotype rules read the data members, the types, the returned values, and the calls of each method and free function. The section [Data Members and Calls](https://github.com/srcML/stereocode/wiki/Method-Stereotypes#data-members-and-calls) states how Stereocode determines these facts in C, C++, C#, and Java code. Python and JavaScript code need not declare the data members of a class or the types of its variables, while Python and TypeScript declare a type only where the code writes an annotation. This page therefore states the conventions that replace or add to that section for Python, JavaScript, and TypeScript. Since srcML labels a TypeScript unit with the language JavaScript, each rule for JavaScript applies to TypeScript as well.

# Shared Conventions

### Data members

* A Python method accesses its object through its first parameter, named `self` by convention, while a JavaScript method uses `this`. The first parameter of a Python method counts as no parameter in the rules.
* Every name that a method reaches through the object, such as `self.total` or `this.total`, is a data member of the class, unless the class or an ancestor in the archive defines a method or a class of that name. The body of a class declares further data members, namely the annotated names of a Python class other than those of `ClassVar`, such as `total: int`, the fields of a JavaScript class, and the parameter properties of a TypeScript constructor, such as `width` of `constructor(protected readonly width: number)`. Each ancestor in the archive passes its data members and its methods to the class.
* A name that the body of a Python class assigns outside its methods, such as `count = 0`, and a `static` field of a JavaScript class are globals of the class. The code reaches these globals through the name of the class, while `self.count` and `this.count` name data members, also where the body of the class assigns a default value to the name.
* A Python property, which a decorator such as `@property` or `@<name>.setter` marks, and a JavaScript accessor `get size()` or `set size(value)` are methods with stereotypes of their own. For the other methods, the name of such a property is a data member. `self.area` thus reads a data member where `area` is a property.
* The name of a method used without a call, such as `self.on_done` passed as a callback, refers to the method. Such a reference uses no state of the object.
* Since srcML marks an f-string of Python and a template literal of JavaScript as one literal, Stereocode reads the names in their placeholders from the text. `f"{self.total}"` thus reads the data member `total`.

### Types and variables

* The type of a parameter, a local variable, a data member, or a returned value is the type that its annotation names. Without an annotation, a variable that the code assigns a newly created object has the class of that object. A data member assigned an annotated parameter has the type of that parameter. Any other type is unknown. An unknown type counts as primitive and thus makes no method a *collaborator*.
* The wrappers `Optional`, `Union`, `Final`, `ClassVar`, and `Annotated` of Python and `Readonly`, `Partial`, `Required`, `NonNullable`, and `Awaited` of TypeScript count by the types in their arguments. A container, such as `list[Engine]` or `Map<string, Engine>`, counts by the types of its elements.
* Every parameter other than the object shares its object with the caller, unless its annotation names a primitive type or the parameter gathers arguments, as `*args`, `**kwargs`, and `...rest` do. A write through a shared parameter changes an object of the caller, as does a call on the parameter unless its method is a query method, which only reads the variable that it is called on. A TypeScript parameter of an array, a tuple, or an object type shares its object also where its elements have a primitive type, such as `number[]` or `{ x: number }`.
* A write through a member or an index of a parameter or a local variable, such as `p.x = 1` or `p[i] = 1`, changes the object that the variable refers to.
* The code of a nested function, of a lambda, and of an arrow function counts as code of the enclosing function. Its parameters and its local variables are local variables of that function, while a `return` or a `yield` in its body returns no value of that function. The rules ignore a call of a nested function by its name, since its code already counts. A class defined in a function is a local class and gets no stereotype.
* A variable at the top level of a file is a global of the module of the file. A name without a qualifier refers only to the globals of its own file, while code in another file accesses a global through the name of the module, such as `settings.level`. An imported name is no variable.

### Returned values

* An expression is Boolean by its form when it is a Boolean literal, a negation, a comparison, a call of a built-in function that tests its argument, such as `isinstance` or `Array.isArray`, or a call of a method of a built-in type that tests its object, such as `startswith` or `includes`. A conjunction, a disjunction, or a conditional expression is Boolean by its form when each of its results is Boolean by its form. The value of any other call is not Boolean by its form, since the called function may return any value.
* A `yield` with a value counts as a return of that value. A function without a return annotation returns `void` when no `return` and no `yield` gives a value. `return None` in Python and `return undefined` in JavaScript give no value. Such a function returns a Boolean when each returned expression is Boolean by its form. A function that returns an object that it creates returns the class of that object. Any other function without a return annotation returns an unknown type.

### Calls

* A call on a data member, such as `self.items.append(x)` or `this.items.push(x)`, counts by the method of the type of the data member where that type is a class of the archive. Otherwise the call may change the data member, unless its method is a query method. A call on an element of a variable, such as `self.rows[0].strip()` or `this.parts[0].tighten()`, is a call on the variable.
* A call of a variable, such as `callback()` of a parameter or `self.on_fire()` and `this.onClick()` of a data member that stores a function, reads the variable and counts as a call of a free function.

# Python

### Classes and functions

* Every named class outside the bodies of functions is a type. Its parents are the positional entries of the list after its name, while a keyword entry such as `metaclass=Meta` is no parent.
* Since every Python type is a class, the options of structs, interfaces, unions, and enums (`-t`, `-i`, `-u`, and `-e`) select nothing in Python.
* A function directly in the body of a class is a method, unless the decorator `@staticmethod` or `@classmethod` marks a static method or a class method. `__init__` and `__new__` get the stereotype *constructor*, while `__del__` gets *destructor*. Python has no copy constructor.
* With `-f`, the functions at the top level of a file, the static methods, and the class methods get the stereotypes of free functions. A free function named `main` gets *main*. The first parameter of a class method stands for the class. A name reached through this parameter, such as `cls.count`, is a global of the class.
* A body is empty when it holds nothing but comments, a docstring, `pass`, and `...`.

### Types and variables

* `int`, `float`, `complex`, `bool`, `str`, `bytes`, `bytearray`, `None`, `Any`, `object`, and `Literal` are primitive types. The return annotation `None` is void, while `bool` is Boolean.
* A local variable is a name that the body assigns, such as the target of an assignment, of a `for` loop, of a `with ... as`, of an `except ... as`, of a comprehension, or of the walrus operator. The scope of a local variable is the whole body of the function. A name that a `global` statement of the function declares is the global of that name.
* The globals of `__init__.py` are the globals of its package. Functions and classes are no variables. A call on a global changes the global unless its method is a query method, since Python has no constant globals.
* A write to a variable of another class, such as `Other.count = 1`, makes the method a *collaborator*, while a write to a variable of a module, such as `settings.debug = True`, does not.

### Calls

* The query methods are the methods of the immutable types `str`, `bytes`, `int`, `float`, `tuple`, and `frozenset` and the methods of `list`, `dict`, and `set` that change nothing, such as `copy`, `get`, `items`, `keys`, and `values`.
* `self.m()` calls a method of the object, unless `m` names a data member of the class and no method of the class or of its ancestors has that name. A static method or a class method called through the object is a call of a free function.
* `super().m()` calls a method of a parent, as does a call under the name of the class or of a parent with the object as its first argument, such as `Base.reset(self)` or `dict.__setitem__(self, key, value)`. The class `object` is a parent of every class.
* A call to the object itself whose method no class of the archive defines reads the object when the method is an accessor of `object`, such as `__repr__` or `__eq__`. Such a call also reads the object when its method is a query method and the class has a parent outside the archive, such as `self.get(key)` in a subclass of `dict`. Any other such call may change the object.
* `f()`, `module.f()`, and `cls.f()` are calls of free functions, as is `Name.f()` without the object as its first argument.
* A call creates an object, as `new` does in the other languages, when its name, alone or after the names of modules, is a class of the archive or follows the CapWords convention of class names without naming a free function of the archive. `raise ValueError("x")` thus holds a constructor call. `cls(x)` in a class method, `type(x)()`, and `x.__class__()` create objects as well.
* A name called on the object creates an object only where the name is a class of the archive or a CapWords variable of the class, such as `self.RequestHandlerClass()`. A name called on a data member, a local variable, a parameter, a global, or an element of a variable, such as `Parse` of `self.parser.Parse(data)`, never creates an object.
* A variable whose type is a class of the archive holds an object. A call of such a variable counts as a call to `__call__` of that class.
* The rules ignore the calls of `print`, `exit`, `quit`, `sys.exit`, and `breakpoint`. The built-in functions that stand for an operator, a cast, or the header of a loop in the other languages are ignored as well, namely `len`, `isinstance`, `issubclass`, `type`, `repr`, `int`, `float`, `complex`, `bool`, `str`, `bytes`, `list`, `dict`, `set`, `tuple`, `frozenset`, `bytearray`, `range`, `enumerate`, `zip`, and `reversed`. A listed name is ignored only as the whole name of a call. `cache.set(key)` thus remains a call on `cache`. Other built-in functions, such as `sorted` and `open`, are calls of free functions.

# JavaScript and TypeScript

### Classes and functions

* Every named class declaration outside the bodies of functions is a type, also an abstract or an exported one. Its parents are the names after `extends` and `implements`. A TypeScript interface is a type that Stereocode labels only with `-i`, as in C# and Java. Enums, type aliases, object literals, and class expressions are no types.
* A function in the body of a class is a method unless the keyword `static` marks it, a private method such as `#notify()` included. `constructor` gets the stereotype *constructor*, while JavaScript has no destructor and no copy constructor.
* The `#` of a private name belongs to the name. `this.#count` thus names the data member `#count`.
* A method named `get` or `set`, such as `get(key)`, is an ordinary method, unlike an accessor such as `get size()`.
* A function without a body, such as an abstract method, an overload signature, or a `declare function`, gets no stereotype.
* With `-f`, the function declarations at the top level of a file, the function declarations in a TypeScript namespace, and the `static` methods of a class get the stereotypes of free functions. `this` in a static method names the class, as `cls` in a Python class method does.
* A function assigned to a variable, such as `const f = () => { ... }`, and a method added to a prototype get no stereotype.
* A body is empty when it holds nothing but comments.

### Types and variables

* `number`, `string`, `boolean`, `bigint`, `symbol`, `void`, `undefined`, `null`, `never`, `any`, `unknown`, and `object` are primitive types, as are their wrapper classes, such as `Number`, and the type of a function. A union with `undefined` or `null`, such as `Engine | undefined`, names the class `Engine`. The return types `void`, `undefined`, and `never` are void, while `boolean` is Boolean.
* An `async` function returns the value to which its promise resolves. Its return type `Promise<Matrix>` thus counts as `Matrix`.
* A local variable is a name that `var`, `let`, or `const` declares, a parameter of an arrow function, a `catch` parameter, or a loop variable. A destructuring pattern declares the names of its keys and its elements, such as `b` of `{ a: b }` and `first` of `[first, ...others]`.
* A call on a `const` global of a primitive value changes no global. A module that `require` loads from outside the archive defines no global of the archive.

### Calls

* The query methods are the methods of strings and the methods of arrays, maps, and sets that change nothing, such as `includes`, `indexOf`, `slice`, `map`, `filter`, `get`, and `has`.
* `this.m()` calls a method of the object, unless `m` names a data member of the class and no method of the class or of its ancestors has that name. `super.m()` calls a method of a parent.
* Optional chaining, as in `this.fuel?.fill()`, names the same member as the plain access operator.
* `f()`, `Name.f()`, and `module.f()` are calls of free functions. `new A()` creates an object, also without an argument list.
* The rules ignore the calls of `console.log`, `console.error`, `console.warn`, `console.info`, `console.debug`, `console.trace`, `process.exit`, `alert`, and `require`.
