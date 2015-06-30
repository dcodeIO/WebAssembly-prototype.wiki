The reader is a writable stream and as such emits what it processes as events, just in time:

* **switchState** (previousState:*number*, newState:*number*, byteOffset:*number*)  
  Indicates that the reader switched its internal state (one of Reader.STATE).

* **header** (size:*number*)  
  Indicates that the header has been processes, emitting the pre-computed size that was present on the wire.

* **constants** (nI32:*number*, nF32:*number*, nF64:*number*)  
  Indicates that the constant section is being processes, emitting the number of constants in the assembly by type.

* **constant** (type:*number*, value:*number*, index:*number*)  
  Indicates that constant has been processed, emitting its type (one of types.Type), its value and its global index.

* **constantsEnd**  
  Indicates that processing of constant is complete.

* **functionSignatures** (count:*number*)  
  Indicates that the function signature section is being processed, emitting the number of signatures in the assembly.

* **functionSignature** (signature:*FunctionSignature*, index:*number*)  
  Indicates that a function signature has been processed, emitting it and its global index.

* **functionSignaturesEnd**  
  Indicates that processing of function signatures is complete.

* **functionImports** (count:*number*, signatureCount:*number*)  
  Indicates that function imports are being processed, emitting the number of function imports and referenced signatures in the assembly.

* **functionImport** (import:*FunctionImport*, index:*number*)  
  Indicates that a function import has been processed, emitting it and its global index.

* **functionImportsEnd**  
  Indicates that processing of function imports is complete.

* **globalVariables** (nI32zero:*number*, nF32zero:*number*, nF64zero:*number*, nI32import:*number*, nF32import:*number*, nF64import:*number*)  
  Indicates that global variables are being processed, emitting the number of variables of each type initialized with zero or from an import.

* **globalVariable** (variable:*GlobalVariable*, index:*number*)  
  Indicates that a global variable has been processed, emitting it and its global index.

* **functionDeclarations** (count:*number*)  
  Indicates that function declarations are being processed, emitting the number of declarations in the assembly.

* **functionDeclaration** (declaration:*FunctionDeclaration*, index:*number*)  
  Indicates that a function declaration has been processed, emitting it and its global index.

* **functionDeclarationsEnd**  
  Indicates that processing of function declarations is complete.

* **functionPointerTables** (count:*number*)  
  Indicates that function pointer tables are being processed, emitting the number of tables in the assembly.

* **functionPointerTable** (table:*FunctionPointerTable*, index:*number*)  
  Indicates that a function pointer table has been processed, emitting it and its global index.

* **functionPointerTablesEnd**  
  Indicates that processing of function pointer tables is complete.

* **functionDefinitions** (count:*number*)  
  Indicates that function definitions are being processed, emitting the number of definitions in the assembly (which is the number of declarations).

* **functionDefinitionPre** (definition:*FunctionDefinition*, index:*number*)  
  Indicates that a function definition header has been processed (knowing the number of local variables), emitting it and its global index (which is the declaration's).

* **functionDefinition** (definition:*FunctionDefinition*, index:*number*)  
  Indicates that a function definition has been processed including its function body (the AST), emitting it and its global index (which is the declaration's).

* **functionDefinitionsEnd**  
  Indicates that processing of function definitions is complete.

* **export** (export:DefaultExport|RecordExport)  
  Indicates that the export section has been processed, emitting it.

* **end** (assembly:*Assembly*)
  Indicates that the reader is complete, emitting the assembly.

* **error** (error:Error)  
  Indicates that an error has occurred, emitting it.