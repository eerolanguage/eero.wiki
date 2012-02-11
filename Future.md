## Ideas for future changes (in no particular order)

 * More overloadable operators (possibly ~~<<, >>,~~ +=, *=, !^, etc.) <font color="green">-->'<<' and '>>' implemented</font>
 * Method aliases
 * Properties improvement (less redundant syntax)
 * ~~Strict enum types~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Namespaces (not just "NS")~~ <font color="green">--> IMPLEMENTED</font>
 * ~~No @ prefix needed for Objc keywords~~ <font color="green">--> IMPLEMENTED</font>
 * @selector to use commas instead-of/in-addition-to colons
 * Explicit method override notation (produces error if there is no base-class version)
 * Objective-C++ support
 * Improvements to header file support (legacy vs. Eero), if necessary
 * A standard set of Eero categories for things like String operators (+, <, etc.) <font color="green">--> WORK STARTED - see examples section of wiki</font>
  * Make them built in?
 * ~~Can (should?) standard parentheses replace square brackets around nested message passing?~~ <font color="green">--> IMPLEMENTED, but both kinds are allowed</font>
 * Private classes (implicit interface)
 * ~~Conversion from strict enum value to string (for debugging)~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Mutable string '<<' (append) and '>>' (prefix) operators in standard string operator category~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Rules for default arg variable names should probably be the same as those used for the method arg name~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Use "~" (tilde) instead of ":" (colon) for anonymous selectors~~ <font color="green">--> IMPLEMENTED</font>
 * New document: "Eero for Objective-C Programmers"
 * Implicit boxing of primitive data types in initializers, assignments?
 * ~~Eliminate need for colon with variadic method calls~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Possible use of colon as "message pass" operator, removing use of backslash for chaining~~  <font color="green">--> IMPLEMENTED</font>
 * ~~Accept ".." as an ellipsis (same as "...")~~ <font color="green">--> IMPLEMENTED</font>
 * ~~NSRange additions~~ <font color="green">--> IMPLEMENTED</font>
  * ~~*for* loop support for NSRange variables~~
  * ~~Implicit NSRange creation with "0 .. 9" notation~~
  * ~~[] accessor with NSRange subscript~~
 * ~~Allow shorter blocks~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Blocks with function-like definitions?, e.g. `int add(int x, int y) = ...` (essentially nested functions) ...~~ <font color="green">--> IMPLEMENTED</font>
 * ~~Method optional parameters~~ <font color="green">--> IMPLEMENTED</font>
 * *switch/case* for non-integers (at least objects)
 * Should compact blocks use colon instead of vert bar? `id xyblock = ^(int x, int y : return x + y)` instead of `id xyblock = ^(int x, int y | return x + y)`
 * `using prefix XX` instead of `typedef XX.. ..` -- and include all symbols, not just types