The reader is a writable stream and as such emits what it processes as events, just in time:

* **switchState** (previousState:*number*, newState:*number*, byteOffset:*number*)  
  Indicates that the reader switched its internal state (one of Reader.STATE).

* **header** (size:*number*)  
  Indicates that the header has been processes, emitting the pre-computed size that was present on the wire.

* **constants** (nI32:*number*, nF32:*number*, nF64:*number*)  
  Indicates that the constant section is being processed, emitting the number of constants in the assembly by type.

* **constant** (constant:*Constant*)  
  Indicates that a constant has been processed, emitting it.

* **constantsEnd**  
  Indicates that processing of constant is complete.

* **functionSignatures** (count:*number*)  
  Indicates that the function signature section is being processed, emitting the number of signatures in the assembly.

* **functionSignature** (signature:*FunctionSignature*)  
  Indicates that a function signature has been processed, emitting it.

* **functionSignaturesEnd**  
  Indicates that processing of function signatures is complete.

* **functionImports** (count:*number*, signatureCount:*number*)  
  Indicates that function imports are being processed, emitting the number of function imports and referenced signatures in the assembly.

* **functionImport** (import:*FunctionImport*)  
  Indicates that a function import has been processed, emitting it.

* **functionImportsEnd**  
  Indicates that processing of function imports is complete.

* **globalVariables** (nI32zero:*number*, nF32zero:*number*, nF64zero:*number*, nI32import:*number*, nF32import:*number*, nF64import:*number*)  
  Indicates that global variables are being processed, emitting the number of variables of each type initialized with zero or from an import.

* **globalVariable** (variable:*GlobalVariable*)  
  Indicates that a global variable has been processed, emitting it.

* **functionDeclarations** (count:*number*)  
  Indicates that function declarations are being processed, emitting the number of declarations in the assembly.

* **functionDeclaration** (declaration:*FunctionDeclaration*)  
  Indicates that a function declaration has been processed, emitting it.

* **functionDeclarationsEnd**  
  Indicates that processing of function declarations is complete.

* **functionPointerTables** (count:*number*)  
  Indicates that function pointer tables are being processed, emitting the number of tables in the assembly.

* **functionPointerTable** (table:*FunctionPointerTable*)  
  Indicates that a function pointer table has been processed, emitting it.

* **functionPointerTablesEnd**  
  Indicates that processing of function pointer tables is complete.

* **functionDefinitions** (count:*number*)  
  Indicates that function definitions are being processed, emitting the number of definitions in the assembly (which is the number of declarations).

* **functionDefinitionPre** (definition:*FunctionDefinition*)  
  Indicates that a function definition header has been processed (knowing the number of local variables), emitting it.

* **functionDefinition** (definition:*FunctionDefinition*)  
  Indicates that a function definition has been processed including its function body (the AST), emitting it.

* **functionDefinitionsEnd**  
  Indicates that processing of function definitions is complete.

* **export** (export:*DefaultExport*|*RecordExport*)  
  Indicates that the export section has been processed, emitting it.

* **end** (assembly:*Assembly*)
  Indicates that the reader is complete, emitting the assembly.

* **error** (error:*Error*)  
  Indicates that an error has occurred, emitting it.