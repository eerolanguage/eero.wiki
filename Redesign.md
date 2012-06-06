Eero is a fully header-and-binary-compatible dialect of Objective-C, implemented with a modified version of the clang/LLVM compiler. It features a streamlined syntax, Python-like indentation, and new operators, for improved readability and reduced code clutter. It also has new features such as limited forms of operator overloading and namespaces. It is inspired by languages such as Smalltalk, Python, and Ruby. “Eero” is pronounced [ˈe-rō] — it is similar to the English word “aero”.

Language Features
=================

General code structure
----------------------

### Optional semicolons

Semicolons serve the same general purpose in Eero as they do in C/Objective-C. That is, they terminate and separate statements and declarations. However, in Eero, they are in most cases optional. Much like Python and Ruby, newlines are relevant in that statements generally end with them, but the parser will handle unambiguous statement continuations onto subsequent lines. Things like dangling commas or arithmetic operators are obvious examples, but the parser handles other situations as well.

_Motivation_: readability, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself)

### Off-side rule

Like Python (and various other languages), Eero adheres to the [off-side](http://en.wikipedia.org/wiki/Off-side_rule) rule for block scope. The level of indentation is not dictated by the compiler, but must remain consistent for consecutive lines in a particular block. This mechanism completely supplants the use of curly braces as block delimiters.

_Motivation_: readability, safety, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself), [WYSIWYG](http://en.wikipedia.org/wiki/Wysiwyg)

### Optional parentheses around conditions

The first level of parentheses around conditional expressions is not required in Eero. This applies to _if_, _for_, _while_, _switch_, _catch_, etc..

_Motivation_: readability, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself)


Keywords
--------

### Objective-C keywords without '@'

Objective-C keywords are recognized as regular language keywords, and do not require an '@' character preceding them.

_Motivation_: readability

### Logical and bitwise operators _and_, _or_, _not_, etc.

Eero recognizes the alternative logical and bitwise operators introduced in C++ (they are also available to standard C through inclusion of header iso646.h, introduced to the C90 standard in 1995).

_Motivation_: readability

### The goto statement is illegal

In Eero, _goto_ is still a recognized keyword but its use is forbidden and will result in a compilation error.

_Motivation_: safety

Declarations
------------

### Local type inference

Local variables can be declared and initialized using the Eero-specific **```:=```** operator. For example, the following code declares an integer initialized with a value:
```c++
i := 100
```
The _const_ specifier also works with this operator:
```c++
const name := "Danielle"
```
Variables can still be declared using explicit types in the standard C/Objective-C way:
```c++
int i = 100
```

_Motivation_: readability, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself), safety (reduces temptation to use types like _id_)

Namespaces
----------

Neither C nor Objective-C support namespaces, instead relying on unique prefixes. Eero provides a backward-compatible

