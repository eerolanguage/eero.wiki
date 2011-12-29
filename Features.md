## Primary syntactic changes from Objective-C

* Terminating semicolons are optional
* Python-like indentation rules instead of curly braces
* Parentheses around conditional constructs are optional
* *\<object>* &nbsp;*\<selector>* and *\<class>* &nbsp;*\<selector>* used for basic message passing (no brackets)
* NSString literals use single-quotes instead of @""
* Simpler method declarations and definitions
* Objects are always pointers (no asterisk after type-name needed for object variables)
* Simpler message passing syntax
* No @ needed for objc keywords and compiler directives
* Message passing expressions can be grouped with parentheses, just like any other expressions
* Concise message chaining via message passing operator (the colon)

## Other changes

* No fall-through in switch cases
* Comma-separated switch case lists
* Switch case ranges (using an ellipsis)
* C++ keyword logical operators *and*, *or*, *not*, etc.
* Blocks (closures) support, including a compact form
* The goto statement is illegal
* Underscores permitted in numeric literals
* ".." treated as "..."

## New features

* User-defined namespace-like prefixes for type names (with 'NS' prefix built in)
* Terminating nil automatically inserted for method calls with variadic arguments
* Operator overloading
* A new operator for object instantiation and message passing with assignment: “:=”
* Strict enumerated types (type safe; overloadable; iteration using *for-in* loops; with *first*, *last*, and *length* attributes; easy conversion to strings)
* "[]" subscript operator for arrays, dictionaries, and KVC
* C-style casts between primitive data types (numeric and C char strings) and Objective-C objects
* Optional method parameters
* Nested functions (treated as blocks)
* Added syntactic support for NSRanges (*for-in* loops; literals using *first .. last*; *object[range]* operator)
