The rules of the [method stereotypes](https://github.com/srcML/stereocode/wiki/Method-Stereotypes), the [free-function stereotypes](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes), and the [class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) hold in JavaScript and TypeScript as in every language of Stereocode. This page gives the forms that the facts of these rules take in JavaScript and TypeScript, the built-in lists that Stereocode reads for JavaScript and TypeScript, and one labeled example of each stereotype. The page [Python and JavaScript](https://github.com/srcML/stereocode/wiki/Python-and-JavaScript) states in full how Stereocode reads data members, types, returned values, and calls in JavaScript and TypeScript.

# Language Facts

* srcML marks a TypeScript unit as JavaScript. Each rule for JavaScript therefore holds for TypeScript as well.
* A method reaches its object through `this`. The `#` of a private name belongs to the name, as in `this.#count`.
* A function without a return annotation returns `void`, `boolean`, the class that it creates, or `any`, by its returned values. An `async` function returns the value to which its promise resolves.
* `constructor` gets *constructor*. JavaScript has no destructor and no copy constructor.
* A function without a body, such as an abstract method or an overload signature, gets no stereotype.
* The function declarations at the top level of a file and the `static` methods of a class get the free-function stereotypes with the option `-f`. TypeScript interfaces get their stereotypes with the option `-i`.

# Built-in Lists

Stereocode reads four built-in lists for JavaScript and TypeScript. The list files of the options `-p`, `-c`, `-s`, and `-q` add entries to these lists under the section `[JavaScript]`, as the [README](https://github.com/srcML/stereocode#list-files) states. Each list below opens with a click.

<details>
<summary>Primitive types (18 entries)</summary>

A type of this list makes no method a *collaborator* and no return type of a *factory*.

`any`, `BigInt`, `bigint`, `Boolean`, `boolean`, `Function`, `never`, `null`, `Number`, `number`, `object`, `String`, `string`, `Symbol`, `symbol`, `undefined`, `unknown`, `void`

</details>

<details>
<summary>Ignored calls (9 entries)</summary>

The rules ignore a call of these names. A name without a qualifier, such as `print`, is ignored only as the whole name of a call.

`alert`, `console.debug`, `console.error`, `console.info`, `console.log`, `console.trace`, `console.warn`, `process.exit`, `require`

</details>

<details>
<summary>Specifiers and containers (32 entries)</summary>

Stereocode strips these entries from a written type before it reads the names of the type. A container counts by the types of its elements. Each entry is a regular expression, such as `\.\.\.` for `...`.

`&`, `<`, `>`, `\?`, `\|`, `Array`, `AsyncGenerator`, `AsyncIterable`, `AsyncIterableIterator`, `AsyncIterator`, `Awaited`, `Generator`, `Iterable`, `IterableIterator`, `Iterator`, `keyof`, `Map`, `NonNullable`, `Partial`, `Promise`, `PromiseLike`, `Readonly`, `readonly`, `ReadonlyArray`, `ReadonlyMap`, `ReadonlySet`, `Record`, `Required`, `Set`, `typeof`, `WeakMap`, `WeakSet`

</details>

<details>
<summary>Query methods (52 entries)</summary>

A call of these methods only reads the variable that the call is on.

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
