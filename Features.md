### General code structure

* Optional semicolons
* Off-side rule (indentation indicates block scope)
* Optional parentheses around conditions
* Message passing without square brackets

### Keywords

* Objective-C keywords without '@'
* Logical and bitwise operators _and_, _or_, _not_, etc.
* The goto statement is illegal

### Namespaces

* Built-in symbol search on names with the "NS" prefix
* User-defined prefix namespaces

### Variables and literals

* Object declarations are assumed to be pointers
* Local type inference (with ":=" assignment operator)
* No variable shadowing
* NSString literals using single quotes
* No '@' needed for array and dictionary literals
* Mutable array and dictionary literals (when empty)
* Selector and protocol literals
* NSRange literals and expressions (using '..' or '…')
* NSRange variables and literals in *for* *in* loops
* Underscores permitted in numeric literals
* Stricter *enum* type checking

### Classes

* Default superclass is NSObject
* Method parameter type names are not enclosed in parentheses
* Method parameters have default variable names
* Method return type specified by trailing *return*, *void* by default if omitted
* Methods are instance methods by default
* Optional method parameters and default arguments
* Default return expressions for methods
* No curly braces needed around member-variable declarations
* Declarations of properties of the same type can be grouped together
* Method *instancetype* parameters

### Object operators

* Built-in equality and inequality comparison operators
* Built-in '+' (binary version) and '<<' string concatenation operators
* User-definable binary operators for all objects (effectively, operator overloading)
* Array and dictionary subscript operators with integer and object indexes
* Object subscript operators with NSRange indexes

### Special object casts (boxing and unboxing)

* Converting primitive data types to objects (boxing)
* Converting objects to primitive data types (unboxing)

### Blocks enhancements

* Compact blocks
* Nested functions (*const* blocks)

### The *switch* statement

* No fall-through
* Comma-separated lists of cases
* Case-value ranges

### Loop enhancements
 * *for-in* loop indexing

### The preprocessor

* Direct *#import* of Eero and legacy (Objective-C and C) headers
