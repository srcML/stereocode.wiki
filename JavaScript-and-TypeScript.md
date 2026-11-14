The rules of the [method stereotypes](https://github.com/srcML/stereocode/wiki/Method-Stereotypes), the [free-function stereotypes](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes), and the [class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) hold in JavaScript and TypeScript as in every language of Stereocode. Since srcML marks a TypeScript unit as JavaScript, each fact that this page states for JavaScript holds for TypeScript as well. The section [Data Members and Calls](https://github.com/srcML/stereocode/wiki/Method-Stereotypes#data-members-and-calls) of the method stereotypes states the conventions by which Stereocode determines the facts of these rules in every language. JavaScript code need not declare the data members of a class or the types of its variables, while TypeScript declares a type only where the code writes an annotation. The section Language Facts therefore replaces or adds to these conventions for JavaScript and TypeScript. This page also gives the built-in lists that Stereocode reads for JavaScript and TypeScript and one labeled example of each stereotype.

# Language Facts

### Classes and functions

* Every named class declaration outside the bodies of functions is a type, also an abstract or an exported one. Its parents are the names after `extends` and `implements`. A TypeScript interface is a type that Stereocode labels only with `-i`, as in C# and Java. Enums, type aliases, object literals, and class expressions are no types.
* A function in the body of a class is a method unless the keyword `static` marks it, a private method such as `#notify()` included. `constructor` gets the stereotype *constructor*, while JavaScript has no destructor and no copy constructor.
* A method named `get` or `set`, such as `get(key)`, is an ordinary method, unlike an accessor such as `get size()`.
* A function without a body, such as an abstract method, an overload signature, or a `declare function`, gets no stereotype.
* With `-f`, the function declarations at the top level of a file, the function declarations in a TypeScript namespace, and the `static` methods of a class get the stereotypes of free functions. `this` in a static method names the class, as `cls` in a Python class method does.
* A function assigned to a variable, such as `const f = () => { ... }`, and a method added to a prototype get no stereotype.
* A body is empty when it holds nothing but comments.
* A class defined in a function is a local class and gets no stereotype.

### Data members

* A method accesses its object through `this`. The `#` of a private name belongs to the name. `this.#count` thus names the data member `#count`.
* Every name that a method reaches through the object, such as `this.total`, is a data member of the class, unless the class or an ancestor in the archive defines a method or a class of that name. The body of a class declares further data members, namely the fields of the class and the parameter properties of a TypeScript constructor, such as `width` of `constructor(protected readonly width: number)`.
* The code reaches a `static` field, such as `static count = 0;`, through the name of the class. `this.count` names a data member, also where the class declares a `static` field of that name.
* An accessor `get size()` or `set size(value)` is a method with stereotypes of its own. For the other methods, the name of such an accessor is a data member.
* Since srcML marks a template literal as one literal, Stereocode reads the names in its placeholders from the text. `${this.total}` thus reads the data member `total`.

### Types and variables

* The type of a parameter, a local variable, a data member, or a returned value is the type that its annotation names. Without an annotation, a variable that the code assigns a newly created object has the class of that object. A data member assigned an annotated parameter has the type of that parameter. Any other type is unknown. An unknown type counts as primitive and thus makes no method a *collaborator*.
* The type of a function counts as primitive, as do the types of the built-in list of primitive types. A union with `undefined` or `null`, such as `Engine | undefined`, names the class `Engine`. The return types `void`, `undefined`, and `never` are void, while `boolean` is Boolean.
* Every parameter other than the object shares its object with the caller, unless its annotation names a primitive type or the parameter gathers arguments, as `...rest` does. A TypeScript parameter of an array, a tuple, or an object type shares its object also where its elements have a primitive type, such as `number[]` or `{ x: number }`. A write through a shared parameter changes an object of the caller, as does a call on the parameter unless its method is a query method.
* A write through a member or an index of a parameter or a local variable, such as `p.x = 1` or `p[i] = 1`, changes the object that the variable refers to.
* A local variable is a name that `var`, `let`, or `const` declares, a parameter of an arrow function, a `catch` parameter, or a loop variable. A destructuring pattern declares the names of its keys and its elements, such as `b` of `{ a: b }` and `first` of `[first, ...others]`.
* The parameters and the local variables of a nested function or an arrow function are local variables of the enclosing function.
* A variable at the top level of a file is a global of the module of the file. A name without a qualifier refers only to the globals of its own file, while code in another file accesses a global through the name of the module, such as `settings.level`. An imported name is no variable. A module that `require` loads from outside the archive defines no global of the archive.
* A call on a `const` global of a primitive value changes no global.

### Returned values

* An expression is Boolean by its form when it is a Boolean literal, a negation, a comparison, a call of a built-in function that tests its argument, such as `Array.isArray`, or a call of a method of a built-in type that tests its object, such as `includes`. A conjunction, a disjunction, or a conditional expression is Boolean by its form when each of its results is Boolean by its form. The value of any other call is not Boolean by its form, since the called function may return any value.
* A `yield` with a value counts as a return of that value, while a `yield` in a nested function returns no value of the enclosing function. `return undefined` counts as a `return` without a value.
* A function without a return annotation returns `void` when no `return` and no `yield` gives a value. Otherwise, such a function returns a Boolean when each returned expression is Boolean by its form and the class of an object when it returns an object that it creates. Any other such function returns an unknown type.
* An `async` function returns the value to which its promise resolves. Its return type `Promise<Matrix>` thus counts as `Matrix`.

### Calls

* `this.m()` calls a method of the object, unless `m` names a data member of the class and no method of the class or of its ancestors has that name. `this.onClick()` of a data member that stores a function is thus a call of a variable. `super.m()` calls a method of a parent.
* Optional chaining, as in `this.fuel?.fill()`, names the same member as the plain access operator.
* `f()`, `Name.f()`, and `module.f()` are calls of free functions. `new A()` creates an object, also without an argument list.

# Built-in Lists

Stereocode reads four built-in lists for JavaScript and TypeScript. The list files of the options `-p`, `-c`, `-s`, and `-q` add entries to these lists under the section `[JavaScript]`, as the [README](https://github.com/srcML/stereocode#list-files) states. Each list below opens with a click.

<details>
<summary>Primitive types (18 entries)</summary>

A type of this list makes no method a *collaborator* and no return type of a *factory*.

`any`, `BigInt`, `bigint`, `Boolean`, `boolean`, `Function`, `never`, `null`, `Number`, `number`, `object`, `String`, `string`, `Symbol`, `symbol`, `undefined`, `unknown`, `void`

</details>

<details>
<summary>Ignored calls (9 entries)</summary>

The rules ignore a call of these names. A name without a qualifier, such as `alert`, is ignored only as the whole name of a call.

`alert`, `console.debug`, `console.error`, `console.info`, `console.log`, `console.trace`, `console.warn`, `process.exit`, `require`

</details>

<details>
<summary>Specifiers and containers (32 entries)</summary>

Stereocode strips these entries from a written type before it reads the names of the type. A wrapper or a container thus counts by the types in its arguments, such as `Engine` of `Readonly<Engine>` or `Map<string, Engine>`. Each entry is a regular expression, such as `\.\.\.` for `...`.

`&`, `<`, `>`, `\?`, `\|`, `Array`, `AsyncGenerator`, `AsyncIterable`, `AsyncIterableIterator`, `AsyncIterator`, `Awaited`, `Generator`, `Iterable`, `IterableIterator`, `Iterator`, `keyof`, `Map`, `NonNullable`, `Partial`, `Promise`, `PromiseLike`, `Readonly`, `readonly`, `ReadonlyArray`, `ReadonlyMap`, `ReadonlySet`, `Record`, `Required`, `Set`, `typeof`, `WeakMap`, `WeakSet`

</details>

<details>
<summary>Query methods (52 entries)</summary>

A call of these methods only reads the variable that the call is on. The list holds the methods of strings and the methods of arrays, maps, and sets that change nothing.

`at`, `charAt`, `charCodeAt`, `codePointAt`, `concat`, `endsWith`, `entries`, `every`, `filter`, `find`, `findIndex`, `findLast`, `findLastIndex`, `flat`, `flatMap`, `forEach`, `get`, `has`, `includes`, `indexOf`, `join`, `keys`, `lastIndexOf`, `localeCompare`, `map`, `match`, `matchAll`, `normalize`, `padEnd`, `padStart`, `reduce`, `reduceRight`, `repeat`, `replace`, `replaceAll`, `search`, `slice`, `some`, `split`, `startsWith`, `substring`, `toLowerCase`, `toReversed`, `toSorted`, `toSpliced`, `toString`, `toUpperCase`, `trim`, `trimEnd`, `trimStart`, `valueOf`, `values`

</details>

# Examples

Each example below is the declaration of an element from the stereotype cases of Stereocode, whose expected stereotypes are written by hand in `@stereotype` comments. Each link opens the case on the branch `develop`. The second column gives every stereotype of the element. A stereotype without an example has no case in JavaScript and TypeScript.

### Methods

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *get* | `get` | [`getValue(): number \| undefined`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/types.ts#L75) |
| *predicate* | `predicate` | [`isFreezing(): boolean`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_accessors.ts#L24) |
| *property* | `property` | [`read(count?: number): string`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/types.ts#L111) |
| *void-accessor* | `void-accessor` | [`readCelsius(values: number[]): void`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_accessors.ts#L46) |
| *set* | `set` | [`setRadius(radius: number): void`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L46) |
| *command* | `command` | [`increment(): void`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L62) |
| *non-void-command* | `property non-void-command` | [`withdrawAll()`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_mutators.js#L36) |
| *factory* | `factory stateless` | [`find(count: number): Matrix \| undefined`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_creational.ts#L49) |
| *collaborator* | `set collaborator` | [`attach(printer: Printer): void`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_collaborational.ts#L7) |
| *controller* | `controller` | [`sendSecond(printer: Printer): void`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L112) |
| *wrapper* | `wrapper` | [`announce(): void`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_collaborational.ts#L18) |
| *incidental* | `incidental` | [`greeting(name)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/strings.js#L34) |
| *stateless* | `stateless` | [`fail()`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/calls.js#L124) |
| *empty* | `empty` | [`refresh() {}`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_degenerate.js#L24) |
| *constructor* | `constructor` | [`constructor(printer: Printer, pages: number)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/method_collaborational.ts#L46) |
| *copy-constructor* | No case | |
| *destructor* | No case | |
| *unclassified* | `unclassified` | [`show()`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/calls.js#L130) |

TABLE 1. Examples of the method stereotypes in JavaScript and TypeScript.

### Free functions

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *main* | No case | |
| *predicate* | `predicate` | [`async function isReady(value)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/free_functions.js#L61) |
| *property* | `property` | [`export function square(value: number): number`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/comment_output.ts#L31) |
| *global-command* | `global-command` | [`export function raiseLevel()`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/module_globals/settings.js#L7) |
| *command* | `command` | [`function swap([left, right], pair)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/free_functions.js#L86) |
| *factory* | `property factory` | [`function makeWidget(style)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/free_functions.js#L29) |
| *literal* | `literal` | [`function copiedLevel()`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/module_globals/app.js#L20) |
| *wrapper* | `wrapper` | [`function run(callback)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/called_variables.js#L57) |
| *empty* | `empty` | [`function noop(value) {}`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/free_functions.js#L45) |
| *unclassified* | `unclassified` | [`function show(value)`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/free_functions.js#L49) |

TABLE 2. Examples of the free-function stereotypes in JavaScript and TypeScript, which the option `-f` assigns.

### Types

| Stereotype | Stereotypes of the element | Declaration |
|---|---|---|
| *boundary* | `entity boundary` | [`class Measure`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L5) |
| *commander* | `minimal-entity commander` | [`class Counter`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L52) |
| *controller* | `factory controller` | [`class WidgetFactory`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L80) |
| *data-class* | `data-class` | [`class Pair`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L123) |
| *data-provider* | `data-provider` | [`abstract class Base<T> implements Shape`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/types.ts#L13) |
| *empty* | `empty` | [`interface Named`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/comment_output.ts#L25) |
| *entity* | `entity boundary` | [`class Measure`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L5) |
| *factory* | `factory controller` | [`class WidgetFactory`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L80) |
| *minimal-entity* | `minimal-entity commander` | [`class Counter`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L52) |
| *pure-controller* | `pure-controller` | [`class Dispatcher`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/class_stereotypes.ts#L103) |
| *small-class* | `data-provider small-class` | [`class Square<T> extends Base<T>`](https://github.com/srcML/stereocode/blob/develop/test/stereotypes/javascript/types.ts#L37) |

TABLE 3. Examples of the class stereotypes in JavaScript and TypeScript, where *large-class*, *lazy-class*, *data-class*, and *small-class* of a type of another kind take that kind in place of `class`, such as `data-struct`.
