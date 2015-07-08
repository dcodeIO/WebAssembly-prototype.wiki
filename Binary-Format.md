See also: [Binary Encoding](https://github.com/WebAssembly/design/blob/master/BinaryEncoding.md) on the [official repository](https://github.com/WebAssembly/design)

This page contains some low level insights from studying the sources.

Statements and Expressions
--------------------------
There are five different basic types:

* **Stmt**
* **Expr&lt;I32>**
* **Expr&lt;F32>**
* **Expr&lt;F64>** and
* **Expr&lt;Void>**

Each of these has its own set of opcodes, a numerical code that represents the respective operation on the wire, and encloses a variable number of operands.

See also: [Expression/Statement distinction](https://github.com/WebAssembly/design/issues/223)

I'll refer to both statements and expressions as "statements" below.

[OpCodes](./Opcodes)
-------
As already noted, each basic type has its own set of opcodes. Opcodes are not unique between basic types, but unique in their basic type.

Operands
--------
Operands are either integer values (specifying an index, offset, type etc.), another statement or a reflection type. All operands but numbers derive from `stmt.BaseOperand`. While the number of operands is defined by the opcode, some statements may contain a variable amount, described by a leading integer value.