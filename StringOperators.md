## String operators category

This is an example of how to define operators on a class. It is intended to be the first pass at the creation of Eero standard category libraries/frameworks. It is implemented in standard Objective-C, to minimize changes due to Eero language changes.

The source is in the [Eero source repository](https://github.com/eerolanguage/eero/tree/master/examples/StringOperators).

The operators defined in this category are:
<table>
<tr><td><strong>Operator</strong></td><td><strong>Purpose</strong></td></tr>
<tr><td>+</td><td>string concatenation</td></tr>
<tr><td>-</td><td>string by removing substring</td></tr>
<tr><td>&lt;</td><td>string comparison (precedes)</td></tr>
<tr><td>></td><td>string comparison (follows)</td></tr>
<tr><td>&lt;=</td><td>string comparison (precedes or equals)</td></tr>
<tr><td>>=</td><td>string comparison (follows or equals)</td></tr>
<tr><td>[n]</td><td>single-character substring at index n</td></tr>
<tr><td>&lt;&lt;</td><td>mutable string append</td></tr>
<tr><td>>></td><td>mutable string prefix</td></tr>
</table>
