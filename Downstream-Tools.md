Stereocode passes the result of one analysis of a srcML archive, the Extensible Markup Language (XML) form of the code, to other tools in three forms. The annotated archive keeps the code and marks each labeled element with its stereotypes, for tools that query the code with the XML Path Language (XPath). The JavaScript Object Notation (JSON) report lists each labeled type and function with its stereotypes and the facts behind them, for tools in any programming language. The library `libstereocode` runs the analysis inside a tool and returns the annotated archive, each report, and the record of each type and function. The [Usage](https://github.com/srcML/stereocode#-usage) section of `README.md` gives the commands of each form, while this page describes the full content of each form.

# Annotated Archive

The output archive contains every unit of the input, with the stereotypes of each labeled element in the attribute `stereotype` of the namespace `http://www.srcML.org/srcML/stereotype`. The attribute sits on the element of each labeled type, such as `class` or `struct`, and on the element of each labeled method or free function, such as `function` or `constructor`. An element with several stereotypes lists them in one attribute, separated by spaces, as in `st:stereotype="data-provider data-class small-class"`. A unit that already declares the namespace keeps its prefix, while every other unit receives a declaration under the prefix `st`. Stereocode also removes the attributes of an earlier run before it writes the new ones. Therefore, an archive that Stereocode annotates a second time carries only the stereotype attributes of the newest run.

A query selects the elements of one stereotype through a test for a whole word of the attribute, since a comparison with the whole attribute misses each element with several stereotypes. For example, this command lists the names of the classes with the stereotype `entity`. The prefix `src` of the elements of srcML needs no declaration, unlike the prefix `st`, which the option `--xmlns:st` binds to the namespace of the stereotypes.

```bash
srcml --xmlns:st=http://www.srcML.org/srcML/stereotype \
      --xpath "//src:class[contains(concat(' ', @st:stereotype, ' '), ' entity ')]/src:name" \
      my_project.stereotypes.xml  # list the names of the entity classes
```

The option `-m` also inserts a comment `// @stereotype <labels>` (`# @stereotype <labels>` in Python) before each labeled element, for developers who read the code. A later run with `-m` replaces these comments, while a later run without `-m` leaves the comments in place. Since srcML marks each such comment as an element `comment`, these comments change the positions that [Element Locations](#element-locations) describes.

# JSON Report

The option `-n` writes the JSON report to a file or, with `-`, to standard output. The library writes the same document for the report `STEREOCODE_REPORT_JSON`. The report holds every fact of the detailed comma-separated values (CSV) report of `-b` as a value of its JSON type, such as a list as an array and a line as a number.

## Document

The document consists of four members in a fixed order. Its first two members identify the report, as `stereocode_version` names the release that wrote the report, such as `2.0.0`, while `schema_version` names the form of the document and is `1` for the form on this page. The array `types` then lists each labeled type with its methods in the order of the input archive. Last, `free_functions` lists each free function and static method in the same order, an array that remains empty without the option `-f`.

Each record of a type or of a free function holds every member of its table, while the record of a method omits the member `type`. A fact that the archive lacks takes the value `null`. For example, `line` is `null` in the report of an archive that `srcml` wrote without `--position`, as is `return_type` for a constructor. A list without items is an empty array. The lists of calls and of created objects follow the order of the code.

## Element Locations

Each record locates its element in the input archive through an object with two members. Its member `unit` gives the position of the unit in the archive, where the first unit has the number one. Within that unit, `xpath` selects the element, where the unit is the root of a separate document and `/*` selects the unit element. Each step of the path counts elements by their position, as in `/*/*[1]/*[2]`, and depends on no namespace prefix. A type has the array `elements`, with one object for each part of a C# partial type, while a function has the single object `element`.

The positions hold for the input archive and for an output archive without the comments of `-m`, since the stereotype attributes add no element. In contrast, each comment of `-m` is an element of its own and shifts the positions of the later elements. Thus, in an output archive of `-m`, an XPath of the report may select another element.

For example, these Python lines find the element of the first method of the first type with the package lxml. The copy of the unit becomes the root of a separate document, as the XPath expects. An archive of a single unit has no inner units. In that case, the unit itself takes the place of the list.

```python
import copy, json
from lxml import etree

facts   = json.load(open("facts.json"))                       # the JSON report of -n
archive = etree.parse("my_project.xml").getroot()              # the input archive of the report
units   = archive.findall("{http://www.srcML.org/srcML/src}unit") or [archive]

place   = facts["types"][0]["methods"][0]["element"]
unit    = etree.ElementTree(copy.deepcopy(units[place["unit"] - 1]))
element = unit.xpath(place["xpath"])[0]                        # the element of the method
```

## Type Members

Each object of the array `types` contains the members of this table, in this order. The members `name`, `kind`, and `stereotypes` identify the type and its labels, while the further members locate the type and give the facts that the class stereotype rules use. The array `methods` contains the records of the methods, with the members of the next section.

| Member | JSON type | Description |
|---|---|---|
| `name` | string or `null` | Name of the type with the types around it, without generic arguments |
| `kind` | string or `null` | Kind of the type, such as `class`, `struct`, or `interface` |
| `stereotypes` | array of strings | [Class stereotypes](https://github.com/srcML/stereocode/wiki/Class-Stereotypes) of the type |
| `language` | string or `null` | Language of the unit, such as `C++` or `Java` |
| `file` | string or `null` | File of the first part of the type, `null` for a unit without a file name |
| `line` | number or `null` | Line of the type in its file |
| `elements` | array of objects | Unit and XPath of the element of each part of the type |
| `parents` | array of strings | Direct parents of the type |
| `inherited_parents` | array of strings | Parents of each ancestor that the archive defines, each once, including types outside the archive |
| `unknown_parent` | boolean | `true` when a parent or another ancestor is no type of the archive |
| `inherited_method_signatures` | array of strings | Signatures of the methods that the type inherits from its ancestors in the archive |
| `method_count` | number | Methods that the class stereotype rules count |
| `data_members` | array of strings | Data members that the type declares, or that its methods declare in Python and JavaScript, without the static fields, which count as globals |
| `methods` | array of objects | Methods of the type, each with the members of the next table |

## Function Members

Each method and each free function holds the members of this table. The member `type` appears only in a free function. It names the type whose body holds the function, such as the class of a static method, or is `null` for a function outside every type. The section [Data Members and Calls](https://github.com/srcML/stereocode/wiki/Method-Stereotypes#data-members-and-calls) of the method page defines a use, a write, and a call in each language.

| Member | JSON type | Description |
|---|---|---|
| `name` | string or `null` | Name without its type, namespaces, and generic arguments, such as `Count.get` for a C# accessor |
| `signature` | string or `null` | Name and parameter types, where `_` stands for a parameter without a type |
| `stereotypes` | array of strings | [Method](https://github.com/srcML/stereocode/wiki/Method-Stereotypes) or [free function](https://github.com/srcML/stereocode/wiki/Free-Function-Stereotypes) stereotypes of the function |
| `type` | string or `null` | Type whose body holds a free function |
| `language` | string or `null` | Language of the unit |
| `file` | string or `null` | File of the function, `null` for a unit without a file name |
| `line` | number or `null` | First line of the function |
| `end_line` | number or `null` | Last line of the function |
| `element` | object or `null` | Unit and XPath of the element of the function |
| `parameter_list` | string or `null` | Parameter list as the code writes it, on one line |
| `parameter_count` | number | Number of parameters |
| `return_type` | string or `null` | Return type as the code writes it, `null` for a constructor or a destructor |
| `specifiers` | array of strings | Specifiers of the function, such as `static` |
| `attributes` | array of strings | Attributes or annotations of the function |
| `statement_count` | number | Number of statements |
| `object_state_used` | boolean | `true` when the function uses a data member, the object itself, or a method that may read inherited data members |
| `data_members_used` | array of strings | Data members that the function reads or writes |
| `data_members_written` | array of strings | Data members that the function writes |
| `parameters_used` | array of strings | Parameters that the function uses |
| `parameters_written` | array of strings | Parameters that the function changes for the caller |
| `globals_used` | array of strings | Global variables that the function uses |
| `globals_written` | array of strings | Global variables that the function writes |
| `calls_to_own_type` | array of strings | Calls to the methods of its type and of the ancestors of its type |
| `calls_on_data_members` | array of strings | Calls on the data members of its type |
| `calls_to_other_code` | array of strings | Every other call of the function, without the calls that create objects |
| `created_objects` | array of strings | Classes of the objects that the function creates |
| `returns` | array of strings | Kinds of the returned values, among `data-member`, `object`, `created-object`, `parameter`, and `expression` |
| `collaborator_types` | array of strings | Types of other classes that make the function a *collaborator* |

# Library

The library `libstereocode` runs the analysis of the program inside another tool, which then reads the result without output files or a second process. Its header [`stereocode.h`](https://github.com/srcML/stereocode/blob/develop/include/stereocode.h) declares plain C functions in the style of libsrcml. The [Library](https://github.com/srcML/stereocode#library) section of `README.md` shows how a CMake project links the library.

## Steps of a Tool

A tool uses the library in three steps. First, `stereocode_options_create()` creates the default options, which the functions `stereocode_options_*` change. Second, one of four functions analyzes one input with these options and returns the analysis, namely `stereocode_analyze_filename()` for a file, `stereocode_analyze_memory()` for a buffer, `stereocode_analyze_FILE()` for a stream such as standard input, and `stereocode_analyze_archive()` for an archive that the tool opened with libsrcml. Options of `NULL` stand for the defaults. The analysis keeps no reference to the options. Third, the tool obtains the result from the analysis as often as it needs, as an output archive, as a report, or as records, and frees the analysis with `stereocode_analysis_free()`.

For example, these lines label the free functions and structs of an archive, as `-f -t` does, and write the JSON report, as `-n facts.json` does. The options go back to the library right after the analysis, which no longer needs the options. A failed analysis gives `NULL`, for which `stereocode_error_string()` gives the reason.

```c
#include <stdio.h>
#include <stereocode.h>

stereocode_options* options = stereocode_options_create();
stereocode_options_enable(options, STEREOCODE_OPTION_FREE_FUNCTIONS | STEREOCODE_OPTION_STRUCTS);  /* as -f -t */
stereocode_analysis* analysis = stereocode_analyze_filename("my_project.xml", options);
stereocode_options_free(options);
if (!analysis) {
    fprintf(stderr, "%s\n", stereocode_error_string());                                         /* the reason of the failure */
    return 1;
}
stereocode_analysis_write_report_filename(analysis, STEREOCODE_REPORT_JSON, "facts.json");      /* as -n facts.json */
stereocode_analysis_free(analysis);
```

Each option of the program that sets the analysis has its function in the library, as this table shows. The options `-o` and `-d` have none, since a tool selects its outputs through the functions that it calls. The values `STEREOCODE_OPTION_*` of the first rows go to `stereocode_options_enable()`, which also accepts several values joined with `|`. Options that a tool leaves unset keep the defaults of the program, namely classes with their methods, a large-class threshold computed from the analyzed types, and every hardware thread up to eight.

| Option of the program | Function of the library |
|---|---|
| `-f` | `stereocode_options_enable()` with `STEREOCODE_OPTION_FREE_FUNCTIONS` |
| `-t` | `stereocode_options_enable()` with `STEREOCODE_OPTION_STRUCTS` |
| `-i` | `stereocode_options_enable()` with `STEREOCODE_OPTION_INTERFACES` |
| `-u` | `stereocode_options_enable()` with `STEREOCODE_OPTION_UNIONS` |
| `-e` | `stereocode_options_enable()` with `STEREOCODE_OPTION_ENUMS` |
| `-m` | `stereocode_options_enable()` with `STEREOCODE_OPTION_COMMENTS` |
| `-l` | `stereocode_options_set_large_class_threshold()` |
| `-j` | `stereocode_options_set_threads()` |
| `-p`, `-c`, `-s`, `-q` | `stereocode_options_set_user_list_file()` with `STEREOCODE_USER_LIST_PRIMITIVES`, `_IGNORED_CALLS`, `_SPECIFIERS`, or `_QUERY_METHODS` |
| None | `stereocode_options_set_warning_handler()`, for a function that receives each warning |

Each report of the program has its value of `enum stereocode_report` for the functions `stereocode_analysis_write_report_*`, as the next table shows. The output archive comes from the functions `stereocode_analysis_write_archive_*` instead. Each report and the output archive reach a file, a buffer, or a stream through the function that ends in `_filename`, `_memory`, or `_FILE`.

| Option of the program | Report |
|---|---|
| `-r` | `STEREOCODE_REPORT_CSV_TYPES` and `STEREOCODE_REPORT_CSV_FREE_FUNCTIONS` |
| `-x` | `STEREOCODE_REPORT_TEXT_TYPES` and `STEREOCODE_REPORT_TEXT_FREE_FUNCTIONS` |
| `-b` | `STEREOCODE_REPORT_CSV_TYPES_DETAILED`, `STEREOCODE_REPORT_CSV_FREE_FUNCTIONS_DETAILED`, and `STEREOCODE_REPORT_SETTINGS` |
| `-n` | `STEREOCODE_REPORT_JSON` |

## Errors

A function that returns a status gives `STEREOCODE_STATUS_OK` on success, `STEREOCODE_STATUS_INVALID_ARGUMENT` for an invalid argument such as a null pointer, and `STEREOCODE_STATUS_ERROR` for every other failure. In contrast, the four functions that return an analysis give `NULL` on failure. After a failed call, `stereocode_error_string()` gives the reason, which stays valid until the next call on the same thread.

## Memory

The library owns each analysis with its records, which stay valid until `stereocode_analysis_free()`. A buffer from a function `*_memory()` belongs to the tool instead. Such a buffer ends with a null character that its size leaves out. The tool releases the buffer with `stereocode_memory_free()`. An output archive reads the input a second time. For this reason, the file of `stereocode_analyze_filename()` and the buffer of `stereocode_analyze_memory()` stay unchanged until the analysis is freed, while the two other functions keep a copy of their input.

## Threads

An analysis never changes once created. Thus, several threads may read the records of one analysis and write its outputs at the same time. The one exception is `stereocode_analysis_write_archive_filename()` with the name of the input file, which replaces the input only while no other thread writes an archive of the same analysis. After this replacement, the analysis writes no further archive, while its reports and records remain available.

## Records

The records give the facts of the JSON report to a tool without a JSON parser. The functions `stereocode_analysis_get_type_size()` and `stereocode_analysis_get_type()` give the labeled types. Within a type, `stereocode_type_get_method_size()` and `stereocode_type_get_method()` give its methods. For an analysis with `STEREOCODE_OPTION_FREE_FUNCTIONS`, the functions `stereocode_analysis_get_free_function_size()` and `stereocode_analysis_get_free_function()` give the free functions as well.

Four functions read the facts of each record, namely `*_get_text()` for a text, `*_get_number()` for a number, `*_get_list_size()` for the size of a list, and `*_get_list_item()` for an item of a list. Each function takes a value of the enum of its kind of fact, such as `enum stereocode_function_list` for `stereocode_function_get_list_item()`. A value names its fact after the JSON member, such as `STEREOCODE_FUNCTION_DATA_MEMBERS_WRITTEN` for `data_members_written`. The values `STEREOCODE_TYPE_FILENAME` and `STEREOCODE_FUNCTION_FILENAME` stand for `file`, while `STEREOCODE_FUNCTION_TYPE_NAME` stands for `type`.

A few facts take another form than in the JSON report. A fact that is `null` in the JSON report gives `NULL` for a text and `-1` for a number. The two boolean facts `unknown_parent` and `object_state_used` give `1` for true and `0` for false. For a method, `STEREOCODE_FUNCTION_TYPE_NAME` gives the type of the method, a fact that the JSON report leaves to the record of the type.

The element of a function comes from `STEREOCODE_FUNCTION_UNIT` and `STEREOCODE_FUNCTION_XPATH`. For a type, `stereocode_type_get_element_size()` gives the number of its parts. The functions `stereocode_type_get_element_unit()` and `stereocode_type_get_element_xpath()` then give the element of each part. The program [`list_stereotypes.c`](https://github.com/srcML/stereocode/blob/develop/test/integration/library_consumer/list_stereotypes.c), which a test of Stereocode builds with the installed library, prints the stereotypes and the element of each record.

## Archives of libsrcml

A tool that already works with libsrcml passes its own archives to the library. The function `stereocode_analyze_archive()` reads the remaining units of an archive that the tool opened for reading and leaves the archive open. The unit numbers of the records then count from the first unit that the function reads. After the analysis, `stereocode_analysis_write_archive()` appends the units with their stereotypes to an archive that the tool opened for writing, which keeps its own root element and stays open. An archive that libsrcml opened for one solitary unit accepts only the analysis of a single unit.

```c
#include <stdio.h>
#include <srcml.h>
#include <stereocode.h>

struct srcml_archive* input = srcml_archive_create();
srcml_archive_read_open_filename(input, "my_project.xml");              /* open the input archive */
stereocode_analysis* analysis = stereocode_analyze_archive(input, NULL);  /* classify its units with the default options */
if (!analysis) {
    fprintf(stderr, "%s\n", stereocode_error_string());
    return 1;
}

struct srcml_archive* output = srcml_archive_clone(input);              /* an archive with the settings of the input */
srcml_archive_write_open_filename(output, "my_project.stereotypes.xml");
stereocode_analysis_write_archive(analysis, output);                      /* append the units with their stereotypes */

srcml_archive_close(output);
srcml_archive_free(output);
srcml_archive_close(input);
srcml_archive_free(input);
stereocode_analysis_free(analysis);
```

libsrcml reports no damage in an archive that it reads. Therefore, the analysis of a damaged archive through `stereocode_analyze_archive()` ends without an error at the last unit that libsrcml gives. A tool that needs this check analyzes the archive through `stereocode_analyze_filename()`, `stereocode_analyze_memory()`, or `stereocode_analyze_FILE()`, which report a damaged archive as a failed analysis.
