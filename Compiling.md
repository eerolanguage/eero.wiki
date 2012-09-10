Eero's version of the clang (LLVM) compiler works just like the regular version, except that it recognizes *.eero (and *.ero) files as Eero source code files. Its support for other C-family languages (C, C++, OpenCL, etc.) remains unchanged.

Eero source code files can directly import/include standard Objective-C and C header files. This is done using the *#import* and *#include* preprocessor directives in the usual way: filenames are enclosed in angle brackets (system headers) or double quotes (user headers). 

Filenames enclosed in **single quotes** are processed as Eero header files, and must therefore follow all Eero syntax rules.

System header files, regardless of the type of filename string literal used, are always treated as as C/Objective-C. (Please see the [Clang Compiler User's Manual](http://clang.llvm.org/docs/UsersManual.html#diagnostics_systemheader) for more details on system headers).
