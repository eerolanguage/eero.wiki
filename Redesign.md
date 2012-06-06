Eero is a fully header-and-binary-compatible dialect of Objective-C, implemented with a modified version of the clang/LLVM compiler. It features a streamlined syntax, Python-like indentation, and new operators, for improved readability and reduced code clutter. It also has new features such as limited forms of operator overloading and namespaces. It is inspired by languages such as Smalltalk, Python, and Ruby. “Eero” is pronounced [ˈe-rō] — it is similar to the English word “aero”.

Language Features
=================

Optional semicolons
-------------------

Semicolons serve the same general purpose in Eero as they do in C/Objective-C. That is, they terminate and separate statements and declarations. However, in Eero, they are in most cases optional.

*Objective-C:*
```Smalltalk
int count = 0;
while (count < 100) {
    something = false;
    count++;
    i++; j++;
}
```

* *Eero:*
```
int count = 0
while ( count < 100 ) {
    something = false
    count++
    i++; j++
}
```
