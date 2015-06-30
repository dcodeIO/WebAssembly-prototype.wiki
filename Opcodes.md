All opcodes are encoded as a single byte. This byte may include both an opcode and a value, the so called "imm". If an imm is present, the top most bit (0x80) is 1.

Stmt
-----

### Opcode only

* **SetLoc** = 0
   
* **SetGlo** = 1
   
* **I32Store8** = 2
   
* **I32StoreOff8** = 3
   
* **I32Store16** = 4
   
* **I32StoreOff16** = 5
   
* **I32Store32** = 6
   
* **I32StoreOff32** = 7
   
* **F32Store** = 8
   
* **F32StoreOff** = 9
   
* **F64Store** = 10
   
* **F64StoreOff** = 11
   
* **CallInt** = 12
   
* **CallInd** = 13
   
* **CallImp** = 14
   
* **Ret** = 15
   
* **Block** = 16
   
* **IfThen** = 17
   
* **IfElse** = 18
   
* **While** = 19
   
* **Do** = 20
   
* **Label** = 21
   
* **Break** = 22
   
* **BreakLabel** = 23
   
* **Continue** = 24
   
* **ContinueLabel** = 25
   
* **Switch** = 26
   
### Opcode with Imm

* **SetLoc** = 0
   
* **SetGlo** = 1
   
* **Reserved1** = 2
   
* **Reserved2** = 3
   
Expr&lt;I32&gt;
-----

### Opcode only

* **LitPool** = 0
   
* **LitImm** = 1
   
* **GetLoc** = 2
   
* **GetGlo** = 3
   
* **SetLoc** = 4
   
* **SetGlo** = 5
   
* **SLoad8** = 6
   
* **SLoadOff8** = 7
   
* **ULoad8** = 8
   
* **ULoadOff8** = 9
   
* **SLoad16** = 10
   
* **SLoadOff16** = 11
   
* **ULoad16** = 12
   
* **ULoadOff16** = 13
   
* **Load32** = 14
   
* **LoadOff32** = 15
   
* **Store8** = 16
   
* **StoreOff8** = 17
   
* **Store16** = 18
   
* **StoreOff16** = 19
   
* **Store32** = 20
   
* **StoreOff32** = 21
   
* **CallInt** = 22
   
* **CallInd** = 23
   
* **CallImp** = 24
   
* **Cond** = 25
   
* **Comma** = 26
   
* **FromF32** = 27
   
* **FromF64** = 28
   
* **Neg** = 29
   
* **Add** = 30
   
* **Sub** = 31
   
* **Mul** = 32
   
* **SDiv** = 33
   
* **UDiv** = 34
   
* **SMod** = 35
   
* **UMod** = 36
   
* **BitNot** = 37
   
* **BitOr** = 38
   
* **BitAnd** = 39
   
* **BitXor** = 40
   
* **Lsh** = 41
   
* **ArithRsh** = 42
   
* **LogicRsh** = 43
   
* **Clz** = 44
   
* **LogicNot** = 45
   
* **EqI32** = 46
   
* **EqF32** = 47
   
* **EqF64** = 48
   
* **NEqI32** = 49
   
* **NEqF32** = 50
   
* **NEqF64** = 51
   
* **SLeThI32** = 52
   
* **ULeThI32** = 53
   
* **LeThF32** = 54
   
* **LeThF64** = 55
   
* **SLeEqI32** = 56
   
* **ULeEqI32** = 57
   
* **LeEqF32** = 58
   
* **LeEqF64** = 59
   
* **SGrThI32** = 60
   
* **UGrThI32** = 61
   
* **GrThF32** = 62
   
* **GrThF64** = 63
   
* **SGrEqI32** = 64
   
* **UGrEqI32** = 65
   
* **GrEqF32** = 66
   
* **GrEqF64** = 67
   
* **SMin** = 68
   
* **UMin** = 69
   
* **SMax** = 70
   
* **UMax** = 71
   
* **Abs** = 72
   
### Opcode with Imm

* **LitPool** = 0
   
* **LitImm** = 1
   
* **GetLoc** = 2
   
* **Reserved** = 3
   
Expr&lt;F32&gt;
-----

### Opcode only

* **LitPool** = 0
   
* **LitImm** = 1
   
* **GetLoc** = 2
   
* **GetGlo** = 3
   
* **SetLoc** = 4
   
* **SetGlo** = 5
   
* **Load** = 6
   
* **LoadOff** = 7
   
* **Store** = 8
   
* **StoreOff** = 9
   
* **CallInt** = 10
   
* **CallInd** = 11
   
* **Cond** = 12
   
* **Comma** = 13
   
* **FromS32** = 14
   
* **FromU32** = 15
   
* **FromF64** = 16
   
* **Neg** = 17
   
* **Add** = 18
   
* **Sub** = 19
   
* **Mul** = 20
   
* **Div** = 21
   
* **Abs** = 22
   
* **Ceil** = 23
   
* **Floor** = 24
   
* **Sqrt** = 25
   
### Opcode with Imm

* **LitPool** = 0
   
* **GetLoc** = 1
   
* **Reserved0** = 2
   
* **Reserved1** = 3
   
Expr&lt;F64&gt;
-----

### Opcode only

* **LitPool** = 0
   
* **LitImm** = 1
   
* **GetLoc** = 2
   
* **GetGlo** = 3
   
* **SetLoc** = 4
   
* **SetGlo** = 5
   
* **Load** = 6
   
* **LoadOff** = 7
   
* **Store** = 8
   
* **StoreOff** = 9
   
* **CallInt** = 10
   
* **CallInd** = 11
   
* **CallImp** = 12
   
* **Cond** = 13
   
* **Comma** = 14
   
* **FromS32** = 15
   
* **FromU32** = 16
   
* **FromF32** = 17
   
* **Neg** = 18
   
* **Add** = 19
   
* **Sub** = 20
   
* **Mul** = 21
   
* **Div** = 22
   
* **Mod** = 23
   
* **Min** = 24
   
* **Max** = 25
   
* **Abs** = 26
   
* **Ceil** = 27
   
* **Floor** = 28
   
* **Sqrt** = 29
   
* **Cos** = 30
   
* **Sin** = 31
   
* **Tan** = 32
   
* **ACos** = 33
   
* **ASin** = 34
   
* **ATan** = 35
   
* **ATan2** = 36
   
* **Exp** = 37
   
* **Ln** = 38
   
* **Pow** = 39
   
### Opcode with Imm

* **LitPool** = 0
   
* **GetLoc** = 1
   
* **Reserved0** = 2
   
* **Reserved1** = 3
   
Expr&lt;Void&gt;
-----

### Opcode only

* **CallInt** = 0
   
* **CallInd** = 1
   
* **CallImp** = 2
   
