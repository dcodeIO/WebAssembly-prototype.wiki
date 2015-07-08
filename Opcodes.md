All opcodes are encoded as a single byte. This byte may include both an opcode and a value, the so called "imm". If an imm is present, the top most bit (0x80) is 1.

**Please note:** Opcodes mentioned in this document are based on the polyfill prototype. This document does not reflect the final binary format, which hasn't been drafted yet.

Stmt
-----

### Opcode without Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **SetLoc** | 0 | SetLocal | opcode + local variable index + Expr&lt;local variable type&gt;
| **SetGlo** | 1 | SetGlobal | opcode + global variable index + Expr&lt;global variable type&gt;
| **I32Store8** | 2 | StoreI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; value
| **I32StoreOff8** | 3 | StoreWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset + Expr&lt;I32&gt; value
| **I32Store16** | 4 | StoreI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; value
| **I32StoreOff16** | 5 | StoreWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset + Expr&lt;I32&gt; value
| **I32Store32** | 6 | StoreI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; value
| **I32StoreOff32** | 7 | StoreWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset + Expr&lt;I32&gt; value
| **F32Store** | 8 | StoreF32 | opcode + Expr&lt;I32&gt; F32 heap index + Expr&lt;F32&gt; value
| **F32StoreOff** | 9 | StoreWithOffsetF32 | opcode + Expr&lt;I32&gt; F32 heap index + Expr&lt;I32&gt; heap offset + Expr&lt;F32&gt; value
| **F64Store** | 10 | StoreF64 | opcode + Expr&lt;I32&gt; F64 heap index + Expr&lt;F64&gt; value
| **F64StoreOff** | 11 | StoreWithOffsetF64 | opcode + Expr&lt;I32&gt; F64 heap index + Expr&lt;I32&gt; heap offset + Expr&lt;F64&gt; value
| **CallInt** | 12 | CallInternal | opcode + varint function declaration index + Expr&lt;argument type&gt; for each argument
| **CallInd** | 13 | CallIndirect | opcode + varint function pointer table index + Expr&lt;I32&gt; element index + Expr&lt;argument type&gt; for each argument
| **CallImp** | 14 | CallImport | opcode + varint function import signature index + Expr&lt;argument type&gt; for each argument
| **Ret** | 15 | Return | opcode [ + Expr&lt;function return type&gt; if function return type is not void ]
| **Block** | 16 | Block | opcode + varint count + count * Stmt
| **IfThen** | 17 | IfThen | opcode + Expr&lt;I32&gt; condition + Stmt then
| **IfElse** | 18 | IfElse | opcode + Expr&lt;I32&gt; condition + Stmt then + Stmt else
| **While** | 19 | While | opcode + Expr&lt;I32&gt; condition + Stmt body
| **Do** | 20 | Do | opcode + Stmt body + Expr&lt;I32&gt; condition
| **Label** | 21 | Label | opcode + Stmt body
| **Break** | 22 | Break | opcode only
| **BreakLabel** | 23 | BreakLabel | opcode + label index
| **Continue** | 24 | Continue | opcode only
| **ContinueLabel** | 25 | ContinueLabel | opcode + label index
| **Switch** | 26 | Switch | opcode + varint cases + cases * SwitchCase

### Opcode with Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **SetLoc** | 0 | SetLocal | opcode + local variable index + Expr&lt;local variable type&gt;
| **SetGlo** | 1 | SetGlobal | opcode + global variable index + Expr&lt;global variable type&gt;

Expr&lt;I32&gt;
-----

### Opcode without Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **LitPool** | 0 | ConstantI32 | opcode + I32 constant index
| **LitImm** | 1 | LiteralI32 | opcode + varint/imm value
| **GetLoc** | 2 | GetLocalI32 | opcode + local I32 variable index
| **GetGlo** | 3 | GetGlobalI32 | opcode + global I32 variable index
| **SetLoc** | 4 | SetLocalI32 | opcode + local I32 variable index + Expr&lt;I32&gt;
| **SetGlo** | 5 | SetGlobalI32 | opcode + global I32 variable index + Expr&lt;I32&gt;
| **SLoad8** | 6 | LoadI | opcode + Expr&lt;I32&gt; type-specific heap index
| **SLoadOff8** | 7 | LoadWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset
| **ULoad8** | 8 | LoadI | opcode + Expr&lt;I32&gt; type-specific heap index
| **ULoadOff8** | 9 | LoadWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset
| **SLoad16** | 10 | LoadI | opcode + Expr&lt;I32&gt; type-specific heap index
| **SLoadOff16** | 11 | LoadWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset
| **ULoad16** | 12 | LoadI | opcode + Expr&lt;I32&gt; type-specific heap index
| **ULoadOff16** | 13 | LoadWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset
| **Load32** | 14 | LoadI | opcode + Expr&lt;I32&gt; type-specific heap index
| **LoadOff32** | 15 | LoadWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset
| **Store8** | 16 | StoreI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; value
| **StoreOff8** | 17 | StoreWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset + Expr&lt;I32&gt; value
| **Store16** | 18 | StoreI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; value
| **StoreOff16** | 19 | StoreWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset + Expr&lt;I32&gt; value
| **Store32** | 20 | StoreI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; value
| **StoreOff32** | 21 | StoreWithOffsetI | opcode + Expr&lt;I32&gt; type-specific heap index + Expr&lt;I32&gt; heap offset + Expr&lt;I32&gt; value
| **CallInt** | 22 | CallInternalI32 | opcode + varint function declaration index + Expr&lt;argument type&gt; for each argument
| **CallInd** | 23 | CallIndirectI32 | opcode + varint function pointer table index + Expr&lt;I32&gt; element index + Expr&lt;argument type&gt; for each argument
| **CallImp** | 24 | CallImportI32 | opcode + varint function import signature index + Expr&lt;argument type&gt; for each argument
| **Cond** | 25 | ConditionalI32 | opcode + Expr&lt;I32&gt; condition + Expr&lt;I32&gt; then + Expr&lt;I32&gt; else
| **Comma** | 26 | CommaI32 | opcode + byte return type + Expr&lt;return type&gt; + Expr&lt;I32&gt;
| **FromF32** | 27 | UnaryF32 | opcode + Expr&lt;F32&gt;
| **FromF64** | 28 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Neg** | 29 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **Add** | 30 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **Sub** | 31 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **Mul** | 32 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **SDiv** | 33 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **UDiv** | 34 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **SMod** | 35 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **UMod** | 36 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **BitNot** | 37 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **BitOr** | 38 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **BitAnd** | 39 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **BitXor** | 40 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **Lsh** | 41 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **ArithRsh** | 42 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **LogicRsh** | 43 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **Clz** | 44 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **LogicNot** | 45 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **EqI32** | 46 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **EqF32** | 47 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **EqF64** | 48 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **NEqI32** | 49 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **NEqF32** | 50 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **NEqF64** | 51 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **SLeThI32** | 52 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **ULeThI32** | 53 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **LeThF32** | 54 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **LeThF64** | 55 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **SLeEqI32** | 56 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **ULeEqI32** | 57 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **LeEqF32** | 58 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **LeEqF64** | 59 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **SGrThI32** | 60 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **UGrThI32** | 61 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **GrThF32** | 62 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **GrThF64** | 63 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **SGrEqI32** | 64 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **UGrEqI32** | 65 | BinaryI32 | opcode + Expr&lt;I32&gt; + Expr&lt;I32&gt;
| **GrEqF32** | 66 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **GrEqF64** | 67 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **SMin** | 68 | MultiaryI32 | opcode + varint count + count * Expr&lt;I32&gt;
| **UMin** | 69 | MultiaryI32 | opcode + varint count + count * Expr&lt;I32&gt;
| **SMax** | 70 | MultiaryI32 | opcode + varint count + count * Expr&lt;I32&gt;
| **UMax** | 71 | MultiaryI32 | opcode + varint count + count * Expr&lt;I32&gt;
| **Abs** | 72 | UnaryI32 | opcode + Expr&lt;I32&gt;

### Opcode with Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **LitPool** | 0 | ConstantI32 | opcode + I32 constant index
| **LitImm** | 1 | LiteralI32 | opcode + varint/imm value
| **GetLoc** | 2 | GetLocalI32 | opcode + local I32 variable index

Expr&lt;F32&gt;
-----

### Opcode without Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **LitPool** | 0 | ConstantF32 | opcode + F32 constant index
| **LitImm** | 1 | LiteralF32 | opcode + float value
| **GetLoc** | 2 | GetLocalF32 | opcode + local F32 variable index
| **GetGlo** | 3 | GetGlobalF32 | opcode + global F32 variable index
| **SetLoc** | 4 | SetLocalF32 | opcode + local F32 variable index + Expr&lt;F32&gt;
| **SetGlo** | 5 | SetGlobalF32 | opcode + global F32 variable index + Expr&lt;F32&gt;
| **Load** | 6 | LoadF32 | opcode + Expr&lt;I32&gt; F32 heap index
| **LoadOff** | 7 | LoadWithOffsetF32 | opcode + Expr&lt;I32&gt; F32 heap index + Expr&lt;I32&gt; heap offset
| **Store** | 8 | StoreF32 | opcode + Expr&lt;I32&gt; F32 heap index + Expr&lt;F32&gt; value
| **StoreOff** | 9 | StoreWithOffsetF32 | opcode + Expr&lt;I32&gt; F32 heap index + Expr&lt;I32&gt; heap offset + Expr&lt;F32&gt; value
| **CallInt** | 10 | CallInternalF32 | opcode + varint function declaration index + Expr&lt;argument type&gt; for each argument
| **CallInd** | 11 | CallIndirectF32 | opcode + varint function pointer table index + Expr&lt;I32&gt; element index + Expr&lt;argument type&gt; for each argument
| **Cond** | 12 | ConditionalF32 | opcode + Expr&lt;I32&gt; condition + Expr&lt;F32&gt; then + Expr&lt;F32&gt; else
| **Comma** | 13 | CommaF32 | opcode + byte return type + Expr&lt;return type&gt; + Expr&lt;F32&gt;
| **FromS32** | 14 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **FromU32** | 15 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **FromF64** | 16 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Neg** | 17 | UnaryF32 | opcode + Expr&lt;F32&gt;
| **Add** | 18 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **Sub** | 19 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **Mul** | 20 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **Div** | 21 | BinaryF32 | opcode + Expr&lt;F32&gt; + Expr&lt;F32&gt;
| **Abs** | 22 | UnaryF32 | opcode + Expr&lt;F32&gt;
| **Ceil** | 23 | UnaryF32 | opcode + Expr&lt;F32&gt;
| **Floor** | 24 | UnaryF32 | opcode + Expr&lt;F32&gt;
| **Sqrt** | 25 | UnaryF32 | opcode + Expr&lt;F32&gt;

### Opcode with Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **LitPool** | 0 | ConstantF32 | opcode + F32 constant index
| **GetLoc** | 1 | GetLocalF32 | opcode + local F32 variable index

Expr&lt;F64&gt;
-----

### Opcode without Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **LitPool** | 0 | ConstantF64 | opcode + F64 constant index
| **LitImm** | 1 | LiteralF64 | opcode + double value
| **GetLoc** | 2 | GetLocalF64 | opcode + local F64 variable index
| **GetGlo** | 3 | GetGlobalF64 | opcode + global F64 variable index
| **SetLoc** | 4 | SetLocalF64 | opcode + local F64 variable index + Expr&lt;F64&gt;
| **SetGlo** | 5 | SetGlobalF64 | opcode + global F64 variable index + Expr&lt;F64&gt;
| **Load** | 6 | LoadF64 | opcode + Expr&lt;I32&gt; F64 heap index
| **LoadOff** | 7 | LoadWithOffsetF64 | opcode + Expr&lt;I32&gt; F64 heap index + Expr&lt;I32&gt; heap offset
| **Store** | 8 | StoreF64 | opcode + Expr&lt;I32&gt; F64 heap index + Expr&lt;F64&gt; value
| **StoreOff** | 9 | StoreWithOffsetF64 | opcode + Expr&lt;I32&gt; F64 heap index + Expr&lt;I32&gt; heap offset + Expr&lt;F64&gt; value
| **CallInt** | 10 | CallInternalF64 | opcode + varint function declaration index + Expr&lt;argument type&gt; for each argument
| **CallInd** | 11 | CallIndirectF64 | opcode + varint function pointer table index + Expr&lt;I32&gt; element index + Expr&lt;argument type&gt; for each argument
| **CallImp** | 12 | CallImportF64 | opcode + varint function import signature index + Expr&lt;argument type&gt; for each argument
| **Cond** | 13 | ConditionalF64 | opcode + Expr&lt;I32&gt; condition + Expr&lt;F64&gt; then + Expr&lt;F64&gt; else
| **Comma** | 14 | CommaF64 | opcode + byte return type + Expr&lt;return type&gt; + Expr&lt;F64&gt;
| **FromS32** | 15 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **FromU32** | 16 | UnaryI32 | opcode + Expr&lt;I32&gt;
| **FromF32** | 17 | UnaryF32 | opcode + Expr&lt;F32&gt;
| **Neg** | 18 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Add** | 19 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **Sub** | 20 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **Mul** | 21 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **Div** | 22 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **Mod** | 23 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **Min** | 24 | MultiaryF64 | opcode + varint count + count * Expr&lt;F64&gt;
| **Max** | 25 | MultiaryF64 | opcode + varint count + count * Expr&lt;F64&gt;
| **Abs** | 26 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Ceil** | 27 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Floor** | 28 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Sqrt** | 29 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Cos** | 30 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Sin** | 31 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Tan** | 32 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **ACos** | 33 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **ASin** | 34 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **ATan** | 35 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **ATan2** | 36 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;
| **Exp** | 37 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Ln** | 38 | UnaryF64 | opcode + Expr&lt;F64&gt;
| **Pow** | 39 | BinaryF64 | opcode + Expr&lt;F64&gt; + Expr&lt;F64&gt;

### Opcode with Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **LitPool** | 0 | ConstantF64 | opcode + F64 constant index
| **GetLoc** | 1 | GetLocalF64 | opcode + local F64 variable index

Expr&lt;Void&gt;
-----

### Opcode without Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **CallInt** | 0 | CallInternalVoid | opcode + varint function declaration index + Expr&lt;argument type&gt; for each argument
| **CallInd** | 1 | CallIndirectVoid | opcode + varint function pointer table index + Expr&lt;I32&gt; element index + Expr&lt;argument type&gt; for each argument
| **CallImp** | 2 | CallImportVoid | opcode + varint function import signature index + Expr&lt;argument type&gt; for each argument

SwitchCase
-----

### Opcode without Imm

| Name | Code | Behavior | Description
|------|------|----------|-------------
| **Case0** | 0 | SwitchCase0 | opcode + signed varint label
| **Case1** | 1 | SwitchCase1 | opcode + signed varint label + Stmt
| **CaseN** | 2 | SwitchCaseN | opcode + signed varint label + varint count + count * Stmt
| **Default0** | 3 | SwitchDefault0 | opcode only
| **Default1** | 4 | SwitchDefault1 | opcode + Stmt
| **DefaultN** | 5 | SwitchDefaultN | opcode + varint count + count * Stmt
