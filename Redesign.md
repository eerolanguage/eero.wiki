Eero is a fully header-and-binary-compatible dialect of Objective-C, implemented with a modified version of the clang/LLVM compiler. It features a streamlined syntax, Python-like indentation, and new operators, for improved readability and reduced code clutter. It also has new features such as limited forms of operator overloading and namespaces. It is inspired by languages such as Smalltalk, Python, and Ruby. “Eero” is pronounced [ˈe-rō] — it is similar to the English word “aero”.

Language Features
=================

General code structure
----------------------

### Optional semicolons

Semicolons serve the same general purpose in Eero as they do in C/Objective-C. That is, they terminate and separate statements and declarations. However, in Eero, they are in most cases optional. Much like Python and Ruby, newlines are relevant in that statements generally end with them, but the parser will handle unambiguous statement continuations onto subsequent lines. Things like dangling commas or arithmetic operators are obvious examples, but the parser handles other situations as well.

_Motiviation_: readability, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself)

### Off-side rule

Like Python (and various other languages), Eero adheres to the [off-side](http://en.wikipedia.org/wiki/Off-side_rule) rule for block scope. The level of indentation is not dictated by the compiler, but must remain consistent for consecutive lines in a particular block. This mechanism completely supplants the use of curly braces as block delimiters.

_Motiviation_: readability, safety, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself), [WYSIWYG](http://en.wikipedia.org/wiki/Wysiwyg)

### Optional parentheses around conditions

The first level of parentheses around conditional expressions is not required in Eero. This applies to _if_, _for_, _while_, _switch_, _catch_, etc..

_Motiviation_: readability, [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself)


### Keywords

Objective-C keywords are recognized as regular language keywords, and do not require an '@' character preceding them.

_Motiviation_: readability



