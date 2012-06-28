Eero's version of the clang (LLVM) compiler works just like the regular version, except that it recognizes *.eero (and *.ero) files as Eero source code files. Its support for other C-family languages (C, C++, OpenCL, etc.) remains unchanged.

Eero source code files can directly #import Objective-C header files from the standard frameworks (Foundation, Cocoa, UIKit, etc.). 

Other Objective-C headers can be imported by placing them in directories marked when compiling as "system header" include paths. This can be done several ways, including some finer control through specification by subdirectory prefix. Please see the [Clang Compiler User's Manual](http://clang.llvm.org/docs/UsersManual.html#diagnostics_systemheader) for more details.

Imported header files in regular (non-system) include paths will be treated as Eero headers, subject to Eero syntax rules.