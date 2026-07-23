The processor maintains four general-purpose registers.

```
A    Primary accumulator
X    General-purpose register
Y    General-purpose register
I    Index register
```

The accumulator is intended for arithmetic, logical operations and communication with peripheral hardware.
The X and Y registers provide temporary storage during calculations and address manipulation.
The I register serves as the system index register and is primarily intended for indexed memory addressing.

The processor status is a special register (like instruction pointer) and contains six hardware flags:

**ZERO** <br>
Set whenever the result of an operation equals zero.

**SIGN** <br>
Reflects the most significant bit of the last arithmetic result.

**OVERFLOW** <br>
Indicates signed arithmetic overflow.

**CARRY** <br>
Indicates unsigned carry or borrow.

**INTERRUPT** <br>
Controls interrupt acceptance.

**HALTED** <br>
Indicates that processor execution has stopped until an external event occurs.

## Instruction set
Instructions are organized into functional classes rather than fixed execution units. This arrangement permits a small decoder while maintaining a versatile programming model suitable for systems software, games, and embedded applications.

Most arithmetic instructions operate on the Accumulator Register (A), while X, Y and I provide general-purpose storage and indexed addressing.

Below is the entire instruction set:
```
; Rn = A, X, Y, I
; BLOCK_SYSTEM
NOP
HALT
PUSHF
POPF

INT imm8

MOV SP, Rn
MOV Rn, SP

PUSH Rn
POP Rn

; BLOCK_FLOW
JMP imm32
CALL imm32
RTS
RTI

JMP Rn

JZ imm32
JNZ imm32
JC imm32
JNC imm32
JS imm32
JNS imm32
JO imm32
JNO imm32

; BLOCK_MOVE
MOV Rn, Rn

; BLOCK_LOAD_IMM
MOV Rn, imm8
MOV Rn, imm16
MOV Rn, imm32

; BLOCK_LOAD_IDX
MOV Rn, [I + disp8] (8)
MOV Rn, [I + disp8] (16)
MOV Rn, [I + disp8] (32)

; BLOCK_STORE_IDX
MOV [I + disp8], Rn (8)
MOV [I + disp8], Rn (16)
MOV [I + disp8], Rn (32)

; BLOCK_LOAD_IND
MOV Rn, [I] (8)
MOV Rn, [I] (16)
MOV Rn, [I] (32)

; BLOCK_STORE_IND
MOV [I], Rn (8)
MOV [I], Rn (16)
MOV [I], Rn (32)

; BLOCK_ARITH
ADD A, Rn
ADC A, Rn
SUB A, Rn
SBC A, Rn

; BLOCK_MULDIV
MUL A, Rn
IMUL A, Rn
DIV A, Rn
IDIV A, Rn

; BLOCK_LOGIC
AND A, Rn
OR A, Rn
XOR A, Rn

; BLOCK_SHIFT
SHL A, Rn
SHR A, Rn
ROL A, Rn
ROR A, Rn

; BLOCK_BIT
BIT Rn, imm8
SET Rn, imm8
RES Rn, imm8

; BLOCK_UNARY
INC Rn
DEC Rn
NOT Rn
NEG Rn

; BLOCK_ALU_IMM
ADD A, imm8
ADC A, imm8
SUB A, imm8
SBC A, imm8

SHL A, imm8
SHR A, imm8
ROL A, imm8
ROR A, imm8

; BLOCK_FLAGS
CMP A, Rn
CMP I, Rn
CMP A, imm
CMP I, imm

STC
CLC
STI
CLI
```
