The parser parses not only common constructs of ActionScript 3, but fully complies to the ActionScript 3.0 specification and also supports syntactic constructs from the ASC 2.0 and Flex compiler which are not included in the ActionScript 3.0 specification.

# Meta-data

Meta-data are translated from certain array literals and computed members (`[...][...]`).

Certain meta-data such as `Event` and `SkinPart` may be preceded by their own ASDoc comment.

In the case of conditional compilation, meta-data may be preceded by a constant such as `CONFIG::DEBUG` (more formally, `NS::NAME`), always handling ASDoc comments correctly.

# ASDoc

ASDoc comments precede packages, properties, classes, and certain meta-data.

For most meta-data, the respective ASDoc comment propagates to the respective property or class.

For all ASDoc comments, full locations are available:

* For tags, any text sections have the source location spanning from the `@` tag character to the last non-whitespace.
* For the main body, the text section has the source location spanning from the first non-whitespace to the last non-whitespace.
* For tags containing ActionScript references, the expression nodes have the source location where they appeared in the ASDoc comment relative to the enclosing compilation unit.
* Tags such as `@copy` and `@see` support a reference with an optional instance property fragment (`#x` or `#q::x`), which is composed of a qualified identifier located in the enclosing compilation unit.